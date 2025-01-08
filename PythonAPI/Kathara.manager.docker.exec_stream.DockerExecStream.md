<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/exec_stream/DockerExecStream.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.exec_stream.DockerExecStream`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/exec_stream/DockerExecStream.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerExecStream`
Docker-specific class for handling the commands stream exec. 



**Attributes:**
 
 - <b>`_stream`</b> (Generator):  The generator yielding the output of the stream exec. 
 - <b>`_stream_api_object`</b> (Any):  The specific API object to interact with the underlying stream. 
 - <b>`_client`</b> (DockerClient):  The Docker client object to interact with the stream. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/exec_stream/DockerExecStream.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerExecStream.__init__`

```python
__init__(
    stream: Generator,
    stream_api_object: str,
    client: docker.client.DockerClient
) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/exec_stream/DockerExecStream.py#L32"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerExecStream.exit_code`

```python
exit_code() → int
```

Return the exit code of the execution. 



**Returns:**
 
 - <b>`int`</b>:  The exit code of the execution. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/exec_stream/DockerExecStream.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerExecStream.stream_next`

```python
stream_next() → Iterator
```

Return the next element from the stream. 



**Returns:**
 
 - <b>`Iterator`</b>:  The output iterator from the stream. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
