#### Log file structure
Log file is a APPEND-only file with file holes. Field lengths shown in bits.
```
[BOF] hpfs_version(16) | first_record_offset(off_t) | last_record_offset(off_t) | last_checkpoint_offset(off_t) | ...holes... | <first_record>...<last_record> [EOF]
```

#### Log record structure
A log record is a variable length record. We do not expect log readers needing to "hop" over records hence there's no "record length" header.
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
| 11 | write | `[buf_size(size_t)] [offset(off_t)] [buf]` |
| 12 | truncate | `[size(off_t)]` |
