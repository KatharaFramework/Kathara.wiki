<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerManager`




**Global Variables**
---------------
- **BRIDGE_LINK_NAME**

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L27"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `pywin_import_stub`

```python
pywin_import_stub()
```

Stub module of pywintypes for Unix systems (so it won't raise any `module not found` exception). 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L35"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `pywin_import_win`

```python
pywin_import_win()
```






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>function</kbd> `check_docker_status`

```python
check_docker_status(method)
```

Decorator function to check if Docker daemon is running properly. 


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L63"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerManager`
The class responsible to interact between Kathara and the Docker APIs. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L493"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L313"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_link_api_object`

```python
get_link_api_object(
    link_name: str,
    lab_hash: str = None,
    lab_name: str = None,
    all_users: bool = False
) → Network
```

Return the corresponding API object of a collision domain in a network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The name of the collision domain. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name.  If None, lab_hash should be set. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`docker.models.networks.Network`</b>:  Docker API object of the network. 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 
 - <b>`Exception`</b>:  Collision Domain not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L438"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_link_stats`

```python
get_link_stats(
    link_name: str,
    lab_hash: str = None,
    lab_name: str = None,
    all_users: bool = False
) → Generator[Kathara.manager.docker.stats.DockerLinkStats.DockerLinkStats, NoneType, NoneType]
```

Return information of the specified deployed network in a specified network scenario. 



**Args:**
 
 - <b>`link_name`</b> (str):  The link name. 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name.  If None, lab_name should be set. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_hash.  If None, lab_hash should be set. 
 - <b>`all_users`</b> (bool):  If True, search the network among all the users networks. 



**Returns:**
 
 - <b>`Generator[DockerLinkStats, None, None]`</b>:  A generator containing DockerLinkStats objects with the network  statistics. 



**Raises:**
 
 - <b>`Exception`</b>:  You must specify a running network scenario hash or name. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L347"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_links_api_objects`

```python
get_links_api_objects(
    lab_hash: str = None,
    lab_name: str = None,
    all_users: bool = False
) → List[docker.models.networks.Network]
```

Return API objects of collision domains in a network scenario. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about collision domains of all users. 



**Returns:**
 
 - <b>`List[docker.models.networks.Network]`</b>:  Docker API objects of networks. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L418"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_links_stats`

```python
get_links_stats(
    lab_hash: str = None,
    lab_name: str = None,
    link_name: str = None,
    all_users: bool = False
) → Generator[Dict[str, Kathara.manager.docker.stats.DockerLinkStats.DockerLinkStats], NoneType, NoneType]
```

Return information about deployed Docker networks. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_hash. 
 - <b>`link_name`</b> (str):  If specified return all the networks with link_name. 
 - <b>`all_users`</b> (bool):  If True, return information about the networks of all users. 



**Returns:**
 
 - <b>`Generator[Dict[str, DockerLinkStats], None, None]`</b>:  A generator containing dicts that has API Object  identifier as keys and DockerLinksStats objects as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerManager.py#L295"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerManager.get_machines_api_objects`

```python
get_machines_api_objects(
    lab_hash: str = None,
    lab_name: str = None,
    all_users: bool = False
) → List[docker.models.containers.Container]
```

Return API objects of running devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`lab_name`</b> (str):  The name of the network scenario. Can be used as an alternative to lab_name. 
 - <b>`all_users`</b> (bool):  If True, return information about devices of all users. 



**Returns:**
 
 - <b>`List[docker.models.containers.Container]`</b>:  Docker API objects of devices. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
