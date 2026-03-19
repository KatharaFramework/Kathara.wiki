<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.manager.terminal.core.ITerminalSession`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L5"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ITerminalSession`
Abstract interface representing an interactive terminal session. Instances should wrap a manager session (bidirectional byte stream) with resize support. 



**Attributes:**
 
 - <b>`_handler`</b> (Any):  A manager-specific handler of the session. 
 - <b>`_client`</b> (Optional[Any]):  Manager client instance. 
 - <b>`_closed`</b> (bool):  Boolean flag indicating whether session termination was requested. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L17"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ITerminalSession.__init__`

```python
__init__(handler: Any, client: Any) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L68"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ITerminalSession.close`

```python
close() → None
```

Close the session and release resources. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L23"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ITerminalSession.fileno`

```python
fileno() → Optional[int]
```

Return an OS-level file descriptor for the session, if available. 



**Returns:**
 
 - <b>`Optional[int]`</b>:  The file descriptor, or None if the session cannot be polled via fd-based readiness APIs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ITerminalSession.read`

```python
read(n: int = 4096) → bytes
```

Read up to n bytes from the session output stream. 



**Args:**
 
 - <b>`n`</b> (int):  Maximum number of bytes to read. 



**Returns:**
 
 - <b>`bytes`</b>:  Data read from the session. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ITerminalSession.resize`

```python
resize(cols: int, rows: int) → None
```

Resize the session terminal dimensions. 



**Args:**
 
 - <b>`cols`</b> (int):  Terminal width in columns. 
 - <b>`rows`</b> (int):  Terminal height in rows. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/ITerminalSession.py#L43"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ITerminalSession.write`

```python
write(data: bytes) → None
```

Write bytes to the session input stream. 



**Args:**
 
 - <b>`data`</b> (bytes):  Data to send to the session. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
