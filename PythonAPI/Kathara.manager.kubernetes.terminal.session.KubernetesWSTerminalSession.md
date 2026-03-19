<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.terminal.session.KubernetesWSTerminalSession`




**Global Variables**
---------------
- **RESIZE_CHANNEL**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesWSTerminalSession`




<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesWSTerminalSession.__init__`

```python
__init__(handler: Any, client: Any = None) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L89"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesWSTerminalSession.close`

```python
close() → None
```

Close the session and release resources. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesWSTerminalSession.fileno`

```python
fileno() → Optional[int]
```

Return an OS-level file descriptor for the session, if available. 



**Returns:**
 
 - <b>`Optional[int]`</b>:  The file descriptor, or None if the session cannot be polled via fd-based readiness APIs. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L21"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesWSTerminalSession.read`

```python
read(n: int = 4096) → bytes
```

Read up to n bytes from the session output stream. 



**Args:**
 
 - <b>`n`</b> (int):  Maximum number of bytes to read. 



**Returns:**
 
 - <b>`bytes`</b>:  Data read from the session. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L70"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesWSTerminalSession.resize`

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/terminal/session/KubernetesWSTerminalSession.py#L53"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesWSTerminalSession.write`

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
