<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/exec_stream/KubernetesExecStream.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.exec_stream.KubernetesExecStream`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/exec_stream/KubernetesExecStream.py#L6"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesExecStream`
Kubernetes-specific class for handling the commands stream exec. 



**Attributes:**
 
 - <b>`_stream`</b> (Generator):  The generator yielding the output of the stream exec. 
 - <b>`_stream_api_object`</b> (Any):  The specific API object to interact with the underlying stream. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/exec_stream/KubernetesExecStream.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesExecStream.exit_code`

```python
exit_code() → int
```

Return the exit code of the execution. 



**Returns:**
 
 - <b>`int`</b>:  The exit code of the execution. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/exec_stream/KubernetesExecStream.py#L14"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesExecStream.stream_next`

```python
stream_next() → Iterator
```

Return the next element from the stream. 



**Returns:**
 
 - <b>`Iterator`</b>:  The output iterator from the stream. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
