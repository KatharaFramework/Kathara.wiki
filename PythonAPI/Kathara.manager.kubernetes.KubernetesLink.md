<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesLink`




**Global Variables**
---------------
- **MAX_K8S_LINK_NUMBER**
- **K8S_NET_GROUP**
- **K8S_NET_VERSION**
- **K8S_NET_PLURAL**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesLink`
The class responsible for deploying Kathara collision domains as Kubernetes networks and interact with them. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L35"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.__init__`

```python
__init__(
    kubernetes_namespace: Kathara.manager.kubernetes.KubernetesNamespace.KubernetesNamespace
) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L105"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.create`

```python
create(link: Kathara.model.Link.Link, network_id: int) → None
```

Create a Kubernetes Network representing the collision domain object and assign it to link.api_object. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link.Link):  A Kathara collision domain. 
 - <b>`network_id`</b> (int):  The Network ID. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L42"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.deploy_links`

```python
deploy_links(
    lab: Kathara.model.Lab.Lab,
    selected_links: Set[str] = None,
    excluded_links: Set[str] = None
) → None
```

Deploy all the links contained in lab.links. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 
 - <b>`selected_links`</b> (Set[str]):  A set containing the name of the collision domains to deploy. 
 - <b>`excluded_links`</b> (Set[str]):  A set containing the name of the collision domains to exclude. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If both `selected_links` and `excluded_links` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L198"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.get_links_api_objects_by_filters`

```python
get_links_api_objects_by_filters(
    lab_hash: str = None,
    link_name: str = None
) → List[Any]
```

Return the List of Kubernetes networks. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return only the networks in the scenario, else  return the networks in the 'default' namespace. 
 - <b>`link_name`</b> (str):  The name of a network. If specified, return the specified network of the scenario. 



**Returns:**
 
 - <b>`List[Any]`</b>:  A list of Kubernetes networks. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L231"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.get_links_stats`

```python
get_links_stats(
    lab_hash: str = None,
    link_name: str = None
) → Generator[Dict[str, Kathara.manager.kubernetes.stats.KubernetesLinkStats.KubernetesLinkStats], NoneType, NoneType]
```

Return a generator containing the Kubernetes networks' stats. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the stats of the networks in the  scenario. 
 - <b>`link_name`</b> (str):  The name of a device. If specified, return the specified network stats. 



**Returns:**
 
 - <b>`Generator[Dict[str, KubernetesLinkStats], None, None]`</b>:  A generator containing network names as keys and  KubernetesLinkStats as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L354"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.get_network_name`

```python
get_network_name(name: str) → str
```

Return the name of a Kubernetes Network. 



**Args:**
 
 - <b>`name`</b> (str):  The name of a Kathara collision domain. 



**Returns:**
 
 - <b>`str`</b>:  The name of the Kubernetes Network in the format "<net_prefix>-<name><suffix>". 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L132"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.undeploy`

```python
undeploy(lab_hash: str, selected_links: Optional[Set[str]] = None) → None
```

Undeploy all the links of the scenario specified by lab_hash. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_links`</b> (Set[str]):  If specified, delete only the collision domains contained in the set. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesLink.py#L158"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.wipe`

```python
wipe() → None
```

Undeploy all the running networks of the specified user. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
