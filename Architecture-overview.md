## Overview
- RO/RW sessions are implemented as individual processes hosting single-threaded FUSE-based virtual filesystem as of relevant checkpoint state.
- Merge operation is also implemented as an individual process.
- The system keeps track of filesystem activity in an activity log file accessible to all hpfs processes.
- The system makes use of file offset range locks on the log file to coordinate activity between multiple processes.

## Activity log file
- Keeps a sequential list of operations (log records) that were performed on top of the seed state in order to reach the current state.
- Log records include all the operations that would change the state of the filesystem (eg. create(), write(), chmod(), rename() etc...).
- Each log record is a back-to-back variable length record which encompasses all the information about that operation.
- This log can be played-back up to the desired point in order to form a "view" of the state of the filesystem at that point in time.
- A special 'checkpoint' marker is used to track the log entry that marks the completion of RW sessions. RO sessions will always be based off of the latest 'checkpoint' log entry.
- RO/RW sessions and merge operation may place read/write locks (F_RDLCK/F_WRLCK) on relevent log records to avoid race conditions with managing the log records.
- The log file is implemented as a single file with the ability to purge portions of the file using [Linux File Holes](https://www.halolinux.us/kernel-reference/file-holes.html). Efficient purge ability is useful for merging operation (see below).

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
| write(A) **[chk]**    |           |            |

*When a RW session is completed, the system marks the last log record as the latest checkpoint. The RW session also releases the rw locks it had placed on the log records. If there was a merge operation waiting on the locks, it can now proceed to purge the newly released log records.*

**5.** Start RO session
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A) **[chk]**    | rdlock    | rosession1   |
*When a RO session starts, it places read lock (F_RDLCK) on the latest checkpoint record. This would prevent a merge operation from merging the log file beyond this point.*

**6.** General scenario after few more operations
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A)    | rdlock    | rosession1 |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

*Another checkpoint have been made in the log history. Latest ReadWrite session is still ongoing. The previous ReadOnly session is still holding on to the old checkpoint by placing the read lock. A potential merge operation will have to wait until the rosession1 is over to merge beyond that point.*

## Merge operation
At any given time, the oldest log record (top of log file) can be merged with seed state as long as that log record is not being locked by any RO/RW session. The merge operation works by playing back each log record on top of the seed state. It will acquire RW locks on each log record it is currently playing back in order to make sure no other RO/RW session is making use of that particular log record at the same time. As it succesfully plays back log records one by one, it will keep on purging those records by creating file holes via `fallocate()` with `FALLOC_FL_PUNCH_HOLE`.

Here's the earlier example again but with `rosession1` no longer in the picture. The merge operation can now merge log records from top of the log file until it encounters a locked record.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A)    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

**1.** Merge operations starts. It places exclusive r/w lock on the first log record it is going to play back.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| create(B)   | rwlock    | merge      |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A)    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

First log record is played back. This means that a physical file named "B" gets created within the seed state. After that, the merge operation "punches a hole" through the first log record. This allows the system to free up log file space from the top without effecting rest of the byte offsets (hpfs will also internally move the log file HEAD pointer to the byte offset marking the begining of the next log record). Keeping all the byte offsets constant all the time is crucial in ensuring unbroken behavior in log file read/write pointers maintained by all hpfs processes.

**2.** Situation after playback of first record. The first record becomes a "hole".
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| [-hole-]    |           |            |
| write(B)    |           |            |
| setattr(A)  |           |            |
| write(A)    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk]**    |           |            |
| remove(A)   | rwlock    | rwsession  |
| remove(B)   | rwlock    | rwsession  |

**3.** Merge operation then locks the second record (now the first record in fact) and its corresponding data blocks.
| Log records | Lock type | Lock owner |
| ----------- | :-------: | :--------: |
| [-hole-]    |           |            |
| write(B)    | rwlock    | merge      |
| setattr(A)  |           |            |
| write(A)    |           |            |
| write(B)    |           |            |
| write(B)    |           |            |
| write(A) **[chk]**    |           |            |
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
