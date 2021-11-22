List of inotify events received for different use cases.

These results have been found by using the `tools/inotify_events.py` tool.

# Parent file

## Self updated
```
Event(wd=1, mask=4, cookie=0, name='') flags.ATTRIB
```
#### Actions
* Trigger the `file_updated` event


## Self modified
```
Event(wd=1, mask=32, cookie=0, name='') flags.OPEN
Event(wd=1, mask=2, cookie=0, name='') flags.MODIFY
Event(wd=1, mask=8, cookie=0, name='') flags.CLOSE_WRITE
```
#### Actions
* The `flags.OPEN` is ignored
* Trigger the `file_modified` event
* The `flags.CLOSE_WRITE` is ignored


## Self deleted
```
Event(wd=1, mask=4, cookie=0, name='') flags.ATTRIB
Event(wd=1, mask=1024, cookie=0, name='') flags.DELETE_SELF
Event(wd=1, mask=32768, cookie=0, name='') flags.IGNORED
```
#### Actions
* Trigger the `file_updated` event
* Trigger the `file_deleted` event
* Remove the descriptor


## Self moved
```
Event(wd=1, mask=2048, cookie=0, name='') flags.MOVE_SELF
```


# Parent directory

## Self updated
```
Event(wd=1, mask=1073741828, cookie=0, name='') flags.ATTRIB flags.ISDIR
```
#### Actions
* Trigger the `dir_updated` event


## Self deleted
```
Event(wd=1, mask=1024, cookie=0, name='') flags.DELETE_SELF
Event(wd=1, mask=32768, cookie=0, name='') flags.IGNORED
```
#### Actions
* Trigger the `dir_deleted` event
* Remove the descriptor
* Manage the childs


## Self moved
```
Event(wd=1, mask=2048, cookie=0, name='') flags.MOVE_SELF
```


# Child file

## Child file created
```
Event(wd=1, mask=256, cookie=0, name='new_file') flags.CREATE
vent(wd=1, mask=32, cookie=0, name='new_file') flags.OPEN
Event(wd=1, mask=8, cookie=0, name='new_file') flags.CLOSE_WRITE
```


## Child file updated
```
Event(wd=1, mask=4, cookie=0, name='file') flags.ATTRIB
```
#### Actions
* Trigger the `file_updated` event


## Child file modified
```
Event(wd=1, mask=32, cookie=0, name='file') flags.OPEN
Event(wd=1, mask=2, cookie=0, name='file') flags.MODIFY
Event(wd=1, mask=8, cookie=0, name='file') flags.CLOSE_WRITE
```
#### Actions
* The `flags.OPEN` is ignored
* Trigger the `file_modified` event
* The `flags.CLOSE_WRITE` is ignored


## Child file moved
```
Event(wd=1, mask=64, cookie=129035, name='file') flags.MOVED_FROM
Event(wd=1, mask=128, cookie=129035, name='new_file') flags.MOVED_TO
```


## Child file deleted
```
Event(wd=1, mask=512, cookie=0, name='file') flags.DELETE
```
#### Actions
* Trigger the `file_deleted` event
* Remove the descriptor


## Child file moved outside
```
Event(wd=1, mask=64, cookie=129067, name='file') flags.MOVED_FROM
```


## Child file moved inside
```
Event(wd=1, mask=128, cookie=129309, name='new_file') flags.MOVED_TO
```


# Child directory

## Child directory created
```
Event(wd=1, mask=1073742080, cookie=0, name='new_dir') flags.CREATE flags.ISDIR
```


## Child directory updated
```
Event(wd=1, mask=1073741828, cookie=0, name='dir') flags.ATTRIB flags.ISDIR
```
#### Actions
* Trigger the `dir_updated` event


## Child directory moved
```
Event(wd=1, mask=1073741888, cookie=129281, name='dir') flags.MOVED_FROM flags.ISDIR
Event(wd=1, mask=1073741952, cookie=129281, name='new_dir') flags.MOVED_TO flags.ISDIR
```


## Child directory deleted
```
Event(wd=1, mask=1073742336, cookie=0, name='dir') flags.DELETE flags.ISDIR
```
#### Actions
* Trigger the `dir_deleted` event
* Remove the descriptor
* Manage the childs


## Child directory moved outside
```
Event(wd=1, mask=1073741888, cookie=129282, name='dir') flags.MOVED_FROM flags.ISDIR
```


## Child directory moved inside
```
Event(wd=1, mask=1073741952, cookie=129357, name='new_dir') flags.MOVED_TO flags.ISDIR
```