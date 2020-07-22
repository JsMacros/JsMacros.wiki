## 1.1.8+
## JS Only
* use `import os` and stuff in python... it's probably better anyway.

the FS methods are as follows:

## list(String) *1.1.8+*
*Example:* `fs.list("./")`

returns a String[] of the directory.

## exists(String) *1.1.8+*
*Example:* `fs.exists(path)`

returns a boolean of whether the file exists.

## isDir(String) *1.1.8+*
*Example:* `fs.isDir(path)`

returns a bool of whether the path is a directory.

## getName(String) *1.1.8+*
*Example:* `fs.getName(path)`

returns the last part of the path name.

## makeDir(String) *1.1.8+*
*Example:* `fs.makeDir(path)`

makes a directory

## move(String, String) *1.1.8+*
*Example:* `fs.move(from, to)`

move a file

## copy(String, String) *1.1.8+*
*Example:* `fs.copy(from, to)`

copy a file

## delete(String) *1.1.8+*
*Example:* `fs.delete(path)`

deletes a file

## combine(String, String) *1.1.8+*
*Example:* `fs.combine(partial, path)`

combines partial paths

## getDir(String) *1.1.8+*
*Example:* `fs.getDir(path)`

get the parent directory of the path

## open(String) *1.1.8+*
*Example:* `fs.open(path)`

returns a [FileHandler](https://github.com/wagyourtail/JsMacros/wiki/FileHandler-Class) for the file.