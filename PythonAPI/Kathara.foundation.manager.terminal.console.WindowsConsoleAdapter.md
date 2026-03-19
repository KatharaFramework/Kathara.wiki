<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter`




**Global Variables**
---------------
- **STD_INPUT_HANDLE**
- **STD_OUTPUT_HANDLE**
- **KEY_EVENT**
- **WINDOW_BUFFER_SIZE_EVENT**
- **ANSI_ESC**
- **KEYCODES**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L17"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KEY_EVENT_RECORD`
ctypes mapping of Win32 KEY_EVENT_RECORD structure. 





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `COORD`
ctypes mapping of Win32 COORD structure (X, Y). 





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L34"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `WINDOW_BUFFER_SIZE_RECORD`
ctypes mapping of Win32 WINDOW_BUFFER_SIZE_RECORD structure. 





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L39"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `EVENT_UNION`
ctypes union mapping the Win32 INPUT_RECORD.Event union. 





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L47"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `INPUT_RECORD`
ctypes mapping of Win32 INPUT_RECORD structure. 





---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L87"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `WindowsConsoleAdapter`
Windows-specific console adapter. 



**Attributes:**
 
 - <b>`_term_handle`</b> (Optional[int]):  Handle to STD_INPUT for ReadConsoleW. 
 - <b>`_orig_mode`</b> (Optional[int]):  Original input mode bits to restore on exit_raw(). 
 - <b>`_stdout_handle`</b> (int):  Handle to STD_OUTPUT for WriteConsoleW. 
 - <b>`_input_task`</b> (Optional[asyncio.Task]):  Asyncio task pumping input events. 
 - <b>`_resize_cb`</b> (Optional[Callable[[int, int], None]]):  Callback invoked on console resize. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L99"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L108"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.enter_raw`

```python
enter_raw() → None
```

Put the terminal into raw mode. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L131"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.exit_raw`

```python
exit_raw() → None
```

Restore the terminal to its previous mode (reverts "enter_raw"). 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L189"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.install_input_reader`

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L223"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.remove_input_reader`

```python
remove_input_reader(loop: Any) → None
```

Stop reading stdin previously configured by "install_input_reader". 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to deregister. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L272"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.unwatch_resize`

```python
unwatch_resize(loop: Any) → None
```

Stop monitoring terminal resize events. 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to deregister signal handlers or callbacks. 



**Returns:**
 None 



**Notes:**

> Unused, resize is read from console events. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L257"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.watch_resize`

```python
watch_resize(loop: Any, cb: Callable[[int, int], NoneType]) → None
```

Start monitoring terminal resize events. 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to register signal handlers or callbacks. 
 - <b>`cb`</b> (Callable[[int, int], None]):  Callback to handle the resize. 



**Returns:**
 None 



**Notes:**

> Unused, resize is read from console events, only installs the callback. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/console/WindowsConsoleAdapter.py#L238"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `WindowsConsoleAdapter.write_stdout`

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
