hpfs maintains a block hash map of all the virtual files in the filesystem so it can calcuate a root hash of the entire filesystem. [Blake2 hashing](https://libsodium.gitbook.io/doc/hashing/generic_hashing) is used to compute data hashes. XOR is used to calcualte composite hashes in a performance-efficient manner.

1. Block hashes are calculated for each 4MB block of each file.
   - `block_hash = blake2(block_offset + block_data)`
1. File hash is calculated using file name and all the block hashes of the file.
   - `file_hash = XOR(blake2(file_name), block_hashes)`
1. Directory hash is calculated using directory name and all the file and directory hashes in that directory.
   - `dir_hash = XOR(blake2(directory_name), children_hashes)`
1. Filesystem root hash is the `dir_hash` of the filesystem root directory.


## Intialization

1. During **RW session** initialization, hpfs attempts to load the filesystem hashmap from a saved cache.
1. If saved haspmap cache is not available, it rebuilds the hash map by traversing the entire virtual filesystem.

## Updating file hash
The following filesystem operations cause the file hash to be changed: `create`, `write`, `truncate`, `rename`.
1. **create**: `file_hash = blake2(file_name)`
1. **write**: `file_hash = XOR(old_file_hash, old_block_hash, new_block_hash)`
1. **rename**: `file_hash = XOR(blake2(new_file_name), block_hashes)`
1. **truncate**:
   - If file size increased: `file_hash = XOR(old_file_hash, old_last_block_hash, effected_new_block_hashes)`
   - If file size reduced: `file_hash = XOR(old_file_hash, effected_old_block_hashes, new_last_block_hash)`

## Updating parent directory hash
The following filesystem operations cause the parent directory hash to be changed: `mkdir`, `rmdir`, `unlink` and any file hash update caused by `create`, `write`, `truncate`, `rename`.
1. **mkdir**: `dir_hash = XOR(dir_hash, new_child_dir_hash)` [`new_child_dir_hash = blake2(new_child_dir_name)`]
1. **rmdir**: `dir_hash = XOR(dir_hash, removed_child_dir_hash)`
1. **unlink**: `dir_hash = XOR(dir_hash, removed_file_hash)`
1. **create**: `dir_hash = XOR(dir_hash, new_file_hash)`
1. **write**: `dir_hash = XOR(dir_hash, old_file_hash, new_file_hash)`
1. **rename**:
   - Source parent dir: `dir_hash = XOR(dir_hash, old_file_hash)`
   - Target parent dir: `dir_hash = XOR(dir_hash, new_file_hash)`
1. **truncate**: `dir_hash = XOR(dir_hash, old_file_hash, new_file_hash)`

## Hash map inquiry
During **RW session**, hpfs supports inquiring about hash map information of the virtual filesystem. The query interface is provided via a virtual file path in the RW session virtual filesystem. The following information can be queried:

### Directory children hashes
List of child file/dir hashes under a specified directory.

**Request**: Perform `read()` of `/hashmap.hpfs/<dir_path>`

**Response**: List of entries of `[ entry_name (256 bytes) | is_file | entry_hash (32 bytes) ]`

### File block hashes
List of block hashes of a specified file.

**Request**: Perform `read()` of `/hashmap.hpfs/<file_path>`

**Response**: List of entries of `[ block_hash (32 bytes) ]`
