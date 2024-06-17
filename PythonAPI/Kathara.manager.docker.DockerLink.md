<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerLink`




**Global Variables**
---------------
- **BRIDGE_LINK_NAME**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerLink`
The class responsible for deploying Kathara collision domains as Docker networks and interact with them. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.__init__`

```python
__init__(
    client: docker.client.DockerClient,
    docker_plugin: Kathara.manager.docker.DockerPlugin.DockerPlugin
) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L95"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.create`

```python
create(link: Kathara.model.Link.Link) → None
```

Create a Docker network representing the collision domain object and assign it to link.api_object. 

It also connects external collision domains, if present. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link.Link):  A Kathara collision domain. 



**Returns:**
 None 



**Raises:**
 
 - <b>`OSError`</b>:  If the link is attached to external interfaces and the host OS is not LINUX. 
 - <b>`PrivilegeError`</b>:  If the link is attached to external interfaces and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L33"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.deploy_links`

```python
deploy_links(
    lab: Kathara.model.Lab.Lab,
    selected_links: Set[str] = None,
    excluded_links: Set[str] = None
) → None
```

Deploy all the network scenario collision domains as Docker networks. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 
 - <b>`selected_links`</b> (Set[str]):  A set containing the name of the collision domains to deploy. 
 - <b>`excluded_links`</b> (Set[str]):  A set containing the name of the collision domains to exclude. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If both `selected_links` and `excluded_links` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L219"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.get_docker_bridge`

```python
get_docker_bridge() → Optional[docker.models.networks.Network]
```

Return the Docker bridged network. 



**Returns:**
 
 - <b>`Union[None, docker.models.networks.Network]`</b>:  The Docker bridged network if exists, else None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L228"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.get_links_api_objects_by_filters`

```python
get_links_api_objects_by_filters(
    lab_hash: str = None,
    link_name: str = None,
    user: str = None
) → List[docker.models.networks.Network]
```

Return the Docker networks specified by lab_hash and user. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the networks in the scenario. 
 - <b>`link_name`</b> (str):  The name of a network. If specified, return the specified network of the scenario. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, return only the networks of the user. 



**Returns:**
 
 - <b>`List[docker.models.networks.Network]`</b>:  A list of Docker networks. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L250"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.get_links_stats`

```python
get_links_stats(
    lab_hash: str = None,
    link_name: str = None,
    user: str = None
) → Generator[Dict[str, Kathara.manager.docker.stats.DockerLinkStats.DockerLinkStats], NoneType, NoneType]
```

Return a generator containing the Docker networks' stats. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the stats of the networks in the scenario. 
 - <b>`link_name`</b> (str):  The name of a device. If specified, return the specified network stats. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, return only the stats of the specified user. 



**Returns:**
 
 - <b>`Generator[Dict[str, DockerMachineStats], None, None]`</b>:  A generator containing network names as keys and DockerLinkStats as values. 



**Raises:**
 
 - <b>`PrivilegeError`</b>:  If user param is None and the user does not have root privileges. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L399"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.get_network_name`

```python
get_network_name(link: Kathara.model.Link.Link) → str
```

Return the name of a Docker network. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link):  A Kathara collision domain. 



**Returns:**
 
 - <b>`str`</b>:  The name of the Docker network in the format "|net_prefix|_|username_prefix|_|name|". 
 - <b>`If shared collision domains, the format is`</b>:  "|net_prefix|_|lab_hash|". 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L154"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.undeploy`

```python
undeploy(lab_hash: str, selected_links: Optional[Set[str]] = None) → None
```

Undeploy all the collision domains of the scenario specified by lab_hash. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_links`</b> (Set[str]):  If specified, delete only the collision domains contained in the set. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerLink.py#L184"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerLink.wipe`

```python
wipe(user: str = None) → None
```

Undeploy all the Docker networks of the specified user. If user is None, it undeploy all the Docker networks. 



**Args:**
 
 - <b>`user`</b> (str):  The name of a current user on the host 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
