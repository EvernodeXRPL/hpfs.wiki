hpfs is a [FUSE](https://www.kernel.org/doc/html/latest/filesystems/fuse.html)-based userspace virtual filesystem intended for [Hot Pocket](https://github.com/HotPocketDev/core) state management. This is a checkpointing filesystem where you start with a seed (initial) state and subsequent writes will always be logged under separately tracked checkpoints without overriding seed state. Reads can be performed on any checkpoint giving the illusion of a coherent filesystem containing all the changes done up to the checkpoint. hpfs also offers the ability to merge-forward the seed state with logged writes thereby "collapsing" the logged writes onto the seed state.

### Supported operations
- **ReadWrite session start** - This will create a session where write operations performed will not overwrite existing last-known state of the filesystem. Instead any new writes would be tracked/stored separately. Any reads performed within the RW session will see a consistent filesystem including the writes performed within the session.

- **ReadWrite session complete** - This will end the RW session by creating checkpoint which includes all the modifications that was captured during the session.

- **ReadOnly session start** - ReadOnly session can be initiated on any checkpoint. Any reads performed within the RO session will see a consistent filesystem which includes filesystem state ONLY UPTO the checkpoint specified during session start. RO session will not see any changes made by any ongoing RW session.

- **ReadOnly session complete** - This will end the RO session thereby freeing the checkpoint from this RO session. Merge operation (see below) can only be performed up to the oldest checkpoint that is serving a RO session.

- **Merge forward** - This will merge the seed state with the oldest checkpoint if there are no ongoing RO sessions associated with that checkpoint. This can be performed repeatedly until all the checkpoints are exhausted which would make the seed state contain the latest physical state of all files and folders.

### Guarantees/restrictions
- Seed state can always be READ without going through hpfs. It's a regular set of files and folders solely managed by the physical filesystem. (Modifying the seed state manually may lead to corruption of hpfs virtual filesystem)
- Simultaneous ReadOnly sessions can happen on multiple checkpoints.
- Simultaneous ReadOnly sessions can happen on same checkpoint.
- Only a single ReadWrite session can happen at any given time.
- ReadWrite session will always be based off of the latest state of the filesystem.
- Merge operation can only be peformed up to the point of oldest checkpoint that is serving a ReadOnly session.

### Example flow
Virtual filesystem always starts with a seed state.
```
seed
```

Perform **ReadWrite session start**
```
seed -> rwsession
```

Perform **ReadWrite session complete**
```
seed -> checkpoint1
```

Perform **ReadWrite session start**
```
seed -> checkpoint1 -> rwsession
```

Perform **ReadOnly session start** on `checkpoint1`
```
seed -> checkpoint1 -> rwsession
             |
        (rosession1)
```

Perform **ReadWrite session complete**
```
seed -> checkpoint1 -> checkpoint2
             |
        (rosession1)
```

Perform **ReadWrite session start**
```
seed -> checkpoint1 -> checkpoint2 -> rwsession
             |
        (rosession1)
```

Perform **ReadOnly session complete** on `rosession1`
```
seed -> checkpoint1 -> checkpoint2 -> rwsession
```

Perform **Merge forward** up to `checkpoint1`
```
seed -> checkpoint2 -> rwsession
  |
(now includes checkpoint1)
```

Perform **ReadWrite session complete**
```
seed -> checkpoint2 -> checkpoint3
```

### General usage scenario
```
seed -> checkpoint1 -> checkpoint2 -> checkpoint3 -> checkpoint4 -> rwsession
             |                                            |
  (rosession1,rosession2)                            (rosession3)
```

# Architecture
- RO/RW sessions are implemented as individual processes hosting single-threaded FUSE-based virtual filesystem as of relevant checkpoint state.
- Merge operation is also implemented as an individual process.
- The system keeps track of filesystem activity in an activity log file accessible to all hpfs processes.
- The system makes use of file byte offset range locks on the log file to coordinate activity between multiple processes.

## Activity log file
- Keeps a sequential list of operations (log records) that were performed on top of the seed state in order to reach the current state.
- Log records include all the operations that would change the state of the filesystem (eg. create(), write(), chmod(), rename() etc...).
- Each log record is a back-to-back variable length record which encompasses all the information about that operation.
- This log can be played-back up to the desired point in order to form a "picture" of the state of the filesystem at that point in time.
- Special 'checkpoint' markers are used to label log entries that marks the completion of RW sessions. RO sessions will always be based off of any of these 'checkpoint' markers.
- RO/RW sessions and merge operation may place read/write locks (F_RDLCK/F_WRLCK) on relevent log records to avoid race conditions with managing the log records.
- The log file is implemented as an APPEND-only (O_APPEND) file with the ability to purge portions of the file using [Linux File Holes](https://www.halolinux.us/kernel-reference/file-holes.html). Efficient purge ability is useful for merging operation (see below).

Following example shows how the activity log is built up over time. In this example, the system begins with the seed state containing a single existing file (file A) and an empty activity log file.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| (empty)     |           |            |

**1.** Start RW session and perform `create(B)` (create a new file called 'B')
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   | rwlock    | rwsession  |

*RW session places exclusive read/write locks (F_WRLCK) on every log record it appends during the session. The idea is to prevent a competing merge operation from purging these log records.*

**2.** Perform `write(B)`.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   | rwlock    | rwsession  |
| write(B)    | rwlock    | rwsession  |

**3.** Perform `chmod(A)`, `write(A)` (A = existing file in seed state).
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   | rwlock    | rwsession  |
| write(B)    | rwlock    | rwsession  |
| setattr(A)  | rwlock    | rwsession  |
| write(A)    | rwlock    | rwsession  |

**4.** Complete RW session
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A) **[chk1]**    |           |            |

*When a RW session is completed, the system marks the last log record with the checkpoint label. The RW session also releases the rw locks it had placed on the log records. If there was a merge operation waiting on the locks, it can now proceed to purge the newly released log records.*

**5.** General scenario after few more operations
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   | rdlock    | rosession1 |
| write(B)    | rdlock    | rosession1 |
| setattr(A)  | rdlock    | rosession1 |
| write(A) **[chk1]**    | rdlock      | rosession1 |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk2]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

*Two checkpoints have been made in the log history. Latest ReadWrite session is still ongoing. A ReadOnly session is currently utilizing the log records upto checkpoint1 by placing read locks (F_RDLCK) on the relevant records. A potential merge operation will have to wait until the rosession1 is over to acquire lock on top most log records and purge them.*

## Merge operation
At any given time, the oldest log record (top of log file) can be merged with seed state as long as that log record is not being locked by any RO/RW session. The merge operation works by playing back each log record on top of the seed state. It will acquire RW locks on each log record it is currently playing back in order to make sure no other RO/RW session is making use of that particular log record at the same time. As it succesfully plays back log records one by one, it will keep on purging those records by creating file holes via `fallocate()` with `FALLOC_FL_PUNCH_HOLE`.

Here's the earlier example again but with `rosession1` no longer in the picture. The merge operation can now merge log records from top of the log file until it encounters a locked record.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A) **[chk1]**    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk2]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

**1.** Merge operations starts. It places exclusive r/w lock on the first log record it is going to play back.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   | rwlock    | merge      |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A) **[chk1]**    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk2]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

First log record is played back. This means that a physical file named "B" gets created within the seed state. After that, the merge operation "punches a hole" through the first log record. This allows the system to free up log file space from the top without effecting rest of the byte offsets (hpfs will also internally move the log file HEAD pointer to the byte offset marking the begining of the next log record). Keeping all the byte offsets constant all the time is crucial in ensuring unbroken behavior in log file read/write pointers maintained by all hpfs processes.

**2.** Situation after playback of first record. The first record becomes a "hole".
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| [-hole-]    |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A) **[chk1]**    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk2]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

**3.** Merge operation then locks the second record (now the first record in fact) and its corresponding data blocks.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| [-hole-]    |           |            |
| write(B)    | rwlock    | merge      |
| setattr(A)  |           |            |
| write(A) **[chk1]**    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk2]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

This lock/playback/purge process is repeated until an existing lock is encountered. Assuming there were no new locks, the merge operation would proceed up to checkpoint 2.

**4.** Final situation. At this point, the seed state would have incorporated all the changes that were recorded in the purged log records.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| [-hole-]    |           |            |
| [-hole-]    |           |            |
| [-hole-]    |           |            |
| [-hole-]    |           |            |
| [-hole-]    |           |            |
| [-hole-]    |           |            |
| [-hole-]    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

Because hpfs internally keeps incrementing starting log record byte offset, the log file will virtually look like this:
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

## Log file data format

#### Log file structure
Log file is a APPEND-only file with file holes. Field lengths shown in bits.
```
[BOF] hpfs_version(16) | first_record_offset(64) | ...holes... | <first_record>...<last_record> [EOF]
```

#### Log record structure
A log record is a vraiable length record. We do not expect log readers needing to "hop" over records hence there's no "record length" header.
```
| timestamp(64) | flags(16) | vpath_len(16) | vpath | operation(8) | payload_len(64) | payload |
```
- **timestamp**: Used as the unique record id. This is useful if we want to search log records up to a specific point in time.
- **flags**: 16 bit field which tracks status flags for the log record. `| is_checkpoint | <15 bits unused> |`
- **vpath_len**: The length of the file/folder path on the virtual filesystem that this log record corresponds to.
- **vpath**: The virtual file/folder path.
- **operation**: The operation that was performed on the vpath (eg: create(), write(), setattr() etc...).
- **payload_len**: The length of the operation payload.
- **payload**: The operation payload which contains all the information required to perform the operation.

#### Operations and payloads

| Id  | Operation | Payload |
| --- | --------- | ------- |
| 1  | mkdir | `[mode(mode_t)]` |
| 2  | rmdir | `<no payload>` |
| 3  | rename | `[to_path_len(16)] [to_path]` |
| 4  | symlink | `[to_path_len(16)] [to_path]` |
| 5  | link | `[to_path_len(16)] [to_path]` |
| 6  | unlink | `<no payload>` |
| 7  | chmod | `[mode(mode_t)]` |
| 8  | chown | `[uid(uid_t)] [gid(gid_t)]` |
| 9  | utimens | `[timestamp(timespec*2)]` |
| 10 | create | `[mode(mode_t)]` |
| 11 | write | `[offset(off_t)] [buf_size(size_t)] [buf]` |
| 12 | truncate | `[size(off_t)]` |
| 13 | fallocate | `[mode(int)] [offset(off_t)] [length (off_t)]` |
