<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.utils`




**Global Variables**
---------------
- **MAC_OS**
- **WINDOWS**
- **LINUX**
- **LINUX2**
- **EXCLUDED_FILES**
- **RESERVED_MACHINE_NAMES**

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `check_python_version`

```python
check_python_version() → None
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L46"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `class_for_name`

```python
class_for_name(module_name: str, class_name: str) → Any
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L51"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `generate_urlsafe_hash`

```python
generate_urlsafe_hash(string: str) → str
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L58"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_absolute_path`

```python
get_absolute_path(path: str) → str
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L63"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_executable_path`

```python
get_executable_path(exec_path: str) → Optional[str]
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L87"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `re_search_fail`

```python
re_search_fail(expression: str, line: str) → Match
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L96"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `list_chunks`

```python
list_chunks(iterable: List, size: int) → Generator
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L104"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `chunk_list`

```python
chunk_list(iterable: Union[List, Iterable], size: int) → List[List]
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L108"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_pool_size`

```python
get_pool_size() → int
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L112"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `check_single_not_none_var`

```python
check_single_not_none_var(**kwargs) → None
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L119"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `check_required_single_not_none_var`

```python
check_required_single_not_none_var(**kwargs) → None
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L129"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_platform`

```python
is_platform(desired_platform: str) → bool
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L133"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `exec_by_platform`

```python
exec_by_platform(
    fun_linux: Callable,
    fun_windows: Callable,
    fun_mac: Callable
) → Any
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L142"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `pywintypes_import_stub`

```python
pywintypes_import_stub() → module
```

Stub module of pywintypes for Unix systems (so it won't raise any `module not found` exception). 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L151"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `pywintypes_import_win`

```python
pywintypes_import_win() → module
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L156"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `import_pywintypes`

```python
import_pywintypes() → module
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L160"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `wait_user_input_linux`

```python
wait_user_input_linux() → list
```

Non-blocking input function for Linux and macOS. 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L167"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `wait_user_input_windows`

```python
wait_user_input_windows() → bool
```

Return True if an Enter keypress is waiting to be read. Only for Windows. 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L173"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `convert_win_2_linux`

```python
convert_win_2_linux(filename: str, write: bool = False) → Optional[bytes]
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L196"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `is_admin`

```python
is_admin() → bool
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L207"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_current_user_home`

```python
get_current_user_home() → str
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L218"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_current_user_uid_gid`

```python
get_current_user_uid_gid() → (<class 'int'>, <class 'int'>)
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L226"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_current_user_name`

```python
get_current_user_name() → str
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L240"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_current_user_info`

```python
get_current_user_info() → Any
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L260"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_architecture`

```python
get_architecture() → str
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L280"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `human_readable_bytes`

```python
human_readable_bytes(size_bytes: int) → str
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L293"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `pack_file_for_tar`

```python
pack_file_for_tar(
    file_obj: Union[str, io.IOBase],
    arc_name: str
) → (<class 'tarfile.TarInfo'>, <class 'bytes'>)
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L313"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `pack_files_for_tar`

```python
pack_files_for_tar(guest_to_host: Dict) → bytes
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/utils.py#L327"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `parse_cd_mac_address`

```python
parse_cd_mac_address(value) → Tuple[str, str]
```








---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
