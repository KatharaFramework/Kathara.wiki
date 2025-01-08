<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/stats/DockerMachineStats.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.stats.DockerMachineStats`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/stats/DockerMachineStats.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerMachineStats`
The class responsible to handle Docker Machine statistics. 



**Attributes:**
 
 - <b>`machine_api_object`</b> (Container):  The Docker Container associated with this statistics. 
 - <b>`stats`</b> (Generator[Dict[str, Any], None, None]):  A generator containing dicts with the Docker statistics 
 - <b>`lab_hash`</b> (str):  The hash identifier of the network scenario of the Docker Container. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`container_name`</b> (str):  The Docker Container Name. 
 - <b>`user`</b> (str):  The user that deployed the associated Docker Network. 
 - <b>`image`</b> (str):  The Docker Image used for deploying the Docker Container. 
 - <b>`status`</b> (Optional[str]):  The status of the Docker Container. 
 - <b>`pids`</b> (Optional[int]):  The number of PIDs associated with the Docker Container. 
 - <b>`interfaces`</b> (str):  The interfaces connected to this Docker Container. 
 - <b>`cpu_usage`</b> (str):  The cpu usage of the Docker Container. 
 - <b>`mem_usage`</b> (str):  The memory usage of the Docker Container. 
 - <b>`mem_percent`</b> (str):  The memory usage of the Docker Container as a percentage. 
 - <b>`net_usage`</b> (str):  The network usage of the Docker Container. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/stats/DockerMachineStats.py#L32"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachineStats.__init__`

```python
__init__(machine_api_object: docker.models.containers.Container)
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/stats/DockerMachineStats.py#L106"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachineStats.to_dict`

```python
to_dict() → Dict[str, Any]
```

Transform statistics into a dict representation. 



**Returns:**
 
 - <b>`Dict[str, Any]`</b>:  Dict containing statistics. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/stats/DockerMachineStats.py#L52"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachineStats.update`

```python
update() → None
```

Update dynamic statistics with the current ones. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
