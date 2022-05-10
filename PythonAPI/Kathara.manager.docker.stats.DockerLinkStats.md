<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/stats/DockerLinkStats.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.stats.DockerLinkStats`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/stats/DockerLinkStats.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerLinkStats`
The class responsible to handle Docker Networks statistics. 



**Attributes:**
 
 - <b>`link_api_object`</b> (Network):  The Docker Network associated with this statistics. 
 - <b>`lab_hash`</b> (str):  The hash identifier of the network scenario of the Docker Network. 
 - <b>`name`</b> (str):  The name of the collision domain. 
 - <b>`network_name`</b> (str):  The Docker Network Name. 
 - <b>`user`</b> (str):  The user that deployed the associated Docker Network. 
 - <b>`enable_ipv6`</b> (bool):  True if ipv6 is enabled, else None. 
 - <b>`external`</b> (List[str]):  A list with the name of the attached external networks. 
 - <b>`containers`</b> (List[Container]):  A list of the Docker Container associated with the Docker Network. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/stats/DockerLinkStats.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLinkStats.__init__`

```python
__init__(link_api_object: docker.models.networks.Network)
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/stats/DockerLinkStats.py#L46"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLinkStats.to_dict`

```python
to_dict() → Dict[str, Any]
```

Transform statistics into a dict representation. 



**Returns:**
 
 - <b>`Dict[str, Any]`</b>:  Dict containing statistics. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/stats/DockerLinkStats.py#L36"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLinkStats.update`

```python
update() → None
```

Update dynamic statistics with the current ones. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
