<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.manager.terminal.core.IConsoleAdapter`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `IConsoleAdapter`
Interface for a platform console adapter. Implementations provide the glue between a manager event loop and the underlying platform's console/terminal IO mechanisms. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.enter_raw`

```python
enter_raw() → None
```

Put the terminal into raw mode. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.exit_raw`

```python
exit_raw() → None
```

Restore the terminal to its previous mode (reverts "enter_raw"). 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.install_input_reader`

```python
install_input_reader(
    loop: 'Any',
    on_bytes: 'Callable[[bytes], None]',
    on_close: 'Callable[[], None]'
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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L43"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.remove_input_reader`

```python
remove_input_reader(loop: 'Any') → None
```

Stop reading stdin previously configured by "install_input_reader". 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to deregister. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L80"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.unwatch_resize`

```python
unwatch_resize(loop: 'Any') → None
```

Stop monitoring terminal resize events. 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to deregister signal handlers or callbacks. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L67"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.watch_resize`

```python
watch_resize(loop: 'Any', cb: 'Callable[[int, int], None]') → None
```

Start monitoring terminal resize events. 



**Args:**
 
 - <b>`loop`</b> (Any):  The asyncio event loop instance used to register signal handlers or callbacks. 
 - <b>`cb`</b> (Callable[[int, int], None]):  Callback to handle the resize. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/IConsoleAdapter.py#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `IConsoleAdapter.write_stdout`

```python
write_stdout(data: 'bytes') → None
```

Write bytes to stdout. 



**Args:**
 
 - <b>`data`</b> (bytes):  Bytes to write to stdout. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
