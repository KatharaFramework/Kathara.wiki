<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.model.FilesystemMixin`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `FilesystemMixin`
Abstraction to manage filesystems of devices and network scenarios. 



**Attributes:**
 
 - <b>`fs`</b> (FS):  An object referencing a filesystem. Can be both real OS or a memory fs. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.__init__`

```python
__init__()
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L180"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.copy_directory_from_path`

```python
copy_directory_from_path(src_path: str, dst_path: str) → None
```

Copy a directory from a src_path in the host filesystem into a dst_path in this fs. 



**Args:**
 
 - <b>`src_path`</b> (str):  The source path of the directory to copy. 
 - <b>`dst_path`</b> (str):  The destination path where to copy the directory. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L84"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.create_file_from_list`

```python
create_file_from_list(lines: List[str], dst_path: str) → None
```

Create a file in the fs object from a list of strings. 



**Args:**
 
 - <b>`lines`</b> (List[str]):  The list of strings representing the content of the file to create. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L127"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.create_file_from_path`

```python
create_file_from_path(src_path: str, dst_path: str) → None
```

Create a file in the fs object from an existing file on the host filesystem. 



**Args:**
 
 - <b>`src_path`</b> (str):  The path of the file on the host filesystem to copy in the fs object. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L150"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.create_file_from_stream`

```python
create_file_from_stream(stream: Union[BinaryIO, TextIO], dst_path: str) → None
```

Create a file in the fs object from a stream. 



**Args:**
 
 - <b>`stream`</b> (Union[BinaryIO, TextIO]):  The stream representing the content of the file to create. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`UnsupportedOperation`</b>:  If the stream is opened without read permissions. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L41"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.create_file_from_string`

```python
create_file_from_string(content: str, dst_path: str) → None
```

Create a file in the fs object from a string. 



**Args:**
 
 - <b>`content`</b> (str):  The string representing the content of the file to create. 
 - <b>`dst_path`</b> (str):  The absolute path of the fs where create the file. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L276"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.delete_line`

```python
delete_line(
    file_path: str,
    line_to_delete: str,
    first_occurrence: bool = False
) → int
```

Delete a specified line in a file. 



**Args:**
 
 - <b>`file_path`</b> (str):  The path of the file to delete the line. 
 - <b>`line_to_delete`</b> (str):  A string or a regex representing the line to delete. 
 - <b>`first_occurrence`</b> (bool):  Deletes only first occurrence. Default is False. 



**Returns:**
 
 - <b>`int`</b>:  Number of times the line has been deleted. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.FileExpected`</b>:  If the path is not a file. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path does not exist. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L33"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.fs_path`

```python
fs_path() → Optional[str]
```

Return the path of the filesystem, if fs has a path on the host. Else, return None 



**Returns:**
 
 - <b>`Optional`</b> (str):  The path of the filesystem in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.fs_type`

```python
fs_type() → Optional[str]
```

Return the name of the class of the fs object, if present. Else, return None. 



**Returns:**
 
 - <b>`Optional`</b> (str):  The name of the class of the fs object. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L107"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.update_file_from_list`

```python
update_file_from_list(lines: List[str], dst_path: str) → None
```

Update a file in the fs object from a list of strings. 



**Args:**
 
 - <b>`lines`</b> (List[str]):  The list of strings representing the content for updating the file. 
 - <b>`dst_path`</b> (str):  The absolute path on the fs of the file to upload. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L64"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.update_file_from_string`

```python
update_file_from_string(content: str, dst_path: str) → None
```

Update a file in the fs object from a string. 



**Args:**
 
 - <b>`content`</b> (str):  The string representing the content for updating the file. 
 - <b>`dst_path`</b> (str):  The absolute path on the fs of the file to update. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path is not found in the fs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L237"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.write_line_after`

```python
write_line_after(
    file_path: str,
    line_to_add: str,
    searched_line: str,
    first_occurrence: bool = False
) → int
```

Write a new line after a specific line in a file. 



**Args:**
 
 - <b>`file_path`</b> (str):  The path of the file to add the new line. 
 - <b>`line_to_add`</b> (str):  The new line to add after the searched line. 
 - <b>`searched_line`</b> (str):  A string or a regex representing the searched line. 
 - <b>`first_occurrence`</b> (bool):  Inserts line only after the first occurrence. Default is False. 



**Returns:**
 
 - <b>`int`</b>:  Number of times the line has been added. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.FileExpected`</b>:  If the path is not a file. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path does not exist. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/model/FilesystemMixin.py#L199"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `FilesystemMixin.write_line_before`

```python
write_line_before(
    file_path: str,
    line_to_add: str,
    searched_line: str,
    first_occurrence: bool = False
) → int
```

Write a new line before a specific line in a file. 



**Args:**
 
 - <b>`file_path`</b> (str):  The path of the file to add the new line. 
 - <b>`line_to_add`</b> (str):  The new line to add before the searched line. 
 - <b>`searched_line`</b> (str):  A string or a regex representing the searched line. 
 - <b>`first_occurrence`</b> (bool):  Inserts line only before the first occurrence. Default is False. 



**Returns:**
 
 - <b>`int`</b>:  Number of times the line has been added. 



**Raises:**
 
 - <b>`InvocationError`</b>:  If the fs is None. 
 - <b>`fs.errors.FileExpected`</b>:  If the path is not a file. 
 - <b>`fs.errors.ResourceNotFound`</b>:  If the path does not exist. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
