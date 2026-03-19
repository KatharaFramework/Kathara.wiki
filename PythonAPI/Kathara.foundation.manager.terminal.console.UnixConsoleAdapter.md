<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.manager.terminal.console.UnixConsoleAdapter`





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `get_terminal_size_unix`

```python
get_terminal_size_unix() → Tuple[int, int]
```

Get the current terminal size (Unix). 



**Returns:**
 
 - <b>`Tuple[int, int]`</b>:  a tuple containing (cols, rows). 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `UnixConsoleAdapter`
Unix-specific console adapter. 



**Attributes:**
 
 - <b>`_stdin_fd`</b> (int):  File descriptor for stdin. 
 - <b>`_stdout_fd`</b> (int):  File descriptor for stdout. 
 - <b>`_orig_term_attrs`</b> (Optional[list]):  Saved terminal attributes for restoring on exit_raw(). 
 - <b>`_resize_handler_installed`</b> (bool):  Whether resize watching is active. 
 - <b>`_stdin_reader_installed`</b> (bool):  Whether stdin reader is installed. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L47"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.enter_raw`

```python
enter_raw() → None
```

Put the terminal into raw mode. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L56"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.exit_raw`

```python
exit_raw() → None
```

Restore the terminal to its previous mode (reverts "enter_raw"). 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L66"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.install_input_reader`

```python
install_input_reader(
    loop: Any,
    on_bytes: Callable[[bytes], NoneType],
    on_close: Callable[[], NoneType]
) → None
```

Start reading from stdin and route incoming bytes to callbacks (connected to the manager handler). 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to register readers/tasks. 
 - <b>`on_bytes`</b> (Callable[[bytes], None]):  Callback to handle received input bytes. 
 - <b>`on_close`</b> (Callable[[], None]):  Callback to handle stdin closing or errors. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L96"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.remove_input_reader`

```python
remove_input_reader(loop: Any) → None
```

Stop reading stdin previously configured by "install_input_reader". 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to deregister. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L149"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.unwatch_resize`

```python
unwatch_resize(loop: Any) → None
```

Stop monitoring terminal resize events. 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to deregister signal handlers or callbacks. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L126"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.watch_resize`

```python
watch_resize(loop: Any, cb: Callable[[int, int], NoneType]) → None
```

Start monitoring terminal resize events. 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to register signal handlers or callbacks. 
 - <b>`cb`</b> (Callable[[int, int], None]):  Callback to handle the resize. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/UnixConsoleAdapter.py#L115"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `UnixConsoleAdapter.write_stdout`

```python
write_stdout(data: bytes) → None
```

Write bytes to stdout. 



**Args:**
 
 - <b>`data`</b> (bytes):  Bytes to write to stdout. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
