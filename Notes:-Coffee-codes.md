`cfs_open (const char *name, int flags)`

flags can be `CFS_READ + CFS_WRITE + CFS_APPEND`

`cfs_seek (int fd, cfs_offset_t offset, int whence)`

whence can be `CFS_SEEK_SET`: beginning; `CFS_SEEK_END`: end; `CFS_SEEK_CUR`: current position
