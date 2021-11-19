List of inotify events received for different use cases:

# Parent file

## Parent file: Updated
```
Event(wd=1, mask=4, cookie=0, name='') flags.ATTRIB
```

## Parent file: Modified
```
Event(wd=1, mask=32, cookie=0, name='') flags.OPEN
Event(wd=1, mask=2, cookie=0, name='') flags.MODIFY
Event(wd=1, mask=8, cookie=0, name='') flags.CLOSE_WRITE
```

## Parent file: Deleted
```
Event(wd=1, mask=4, cookie=0, name='') flags.ATTRIB
Event(wd=1, mask=1024, cookie=0, name='') flags.DELETE_SELF
Event(wd=1, mask=32768, cookie=0, name='') flags.IGNORED
```

## Parent file: Gone
```
Event(wd=1, mask=2048, cookie=0, name='') flags.MOVE_SELF
```

# Parent directory

## Parent directory: Updated

## Parent directory: Deleted

## Parent directory: Gone

# Child file

## Child file: Created
```
Event(wd=1, mask=256, cookie=0, name='file_1') flags.CREATE
Event(wd=1, mask=32, cookie=0, name='file_1') flags.OPEN
Event(wd=1, mask=8, cookie=0, name='file_1') flags.CLOSE_WRITE
```

## Child file: Updated

## Child file: Modified

## Child file: Moved

## Child file: Deleted

## Child file: Gone

# Child directory

## Child directory: Created

## Child directory: Updated

## Child directory: Moved

## Child directory: Deleted

## Child directory: Gone