<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/TerminalRunner.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.foundation.manager.terminal.core.TerminalRunner`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/TerminalRunner.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `TerminalRunner`
Bridge class between a console adapter and a terminal session. 



**Attributes:**
 
 - <b>`console`</b> (IConsoleAdapter):  OS-specific console adapter. 
 - <b>`session`</b> (ITerminalSession):  Wrapper of the manager terminal session. 
 - <b>`_loop`</b> (Optional[asyncio.AbstractEventLoop]):  Event loop from asyncio used by the runner. 
 - <b>`_closed`</b> (bool):  Boolean flag indicating whether the runner is terminated. 
 - <b>`_tasks`</b> (list[asyncio.Task]):  List of asyncio tasks created by the runner. 
 - <b>`_session_fd`</b> (Optional[int]):  File descriptor from session.fileno() when available. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/TerminalRunner.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `TerminalRunner.__init__`

```python
__init__(
    console: Kathara.foundation.manager.terminal.core.IConsoleAdapter.IConsoleAdapter,
    session: Kathara.foundation.manager.terminal.core.ITerminalSession.ITerminalSession
) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/TerminalRunner.py#L174"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `TerminalRunner.close`

```python
close() → None
```

Stop the runner and perform cleanup. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/foundation/manager/terminal/core/TerminalRunner.py#L33"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `TerminalRunner.start`

```python
start() → None
```

Start the bridge and block until the runner stops. 

This method: 
    - creates and sets a new asyncio loop 
    - enters console raw mode 
    - starts watching resize and input 
    - starts pumping session output to stdout 
    - runs the loop forever until close() is invoked 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
