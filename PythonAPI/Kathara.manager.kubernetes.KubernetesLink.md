<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesLink`




**Global Variables**
---------------
- **MAX_K8S_LINK_NUMBER**
- **K8S_NET_GROUP**
- **K8S_NET_VERSION**
- **K8S_NET_PLURAL**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L27"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesLink`
Class responsible for interacting with Kubernetes. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L91"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.create`

```python
create(link: Kathara.model.Link.Link, network_id: int) → None
```

Create a Docker Network representing the link object and assign it to link.api_object. 



**Args:**
 
 - <b>`link`</b> (Kathara.model.Link.Link):  A Kathara collision domain. 
 - <b>`network_id`</b> (int):  The Network ID. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L36"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.deploy_links`

```python
deploy_links(
    lab: Kathara.model.Lab.Lab,
    selected_links: Dict[str, Kathara.model.Link.Link] = None
) → None
```

Deploy all the links contained in lab.links. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 
 - <b>`selected_links`</b> (Dict[str, Link]):  Keys are Link names, values are Link objects. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L196"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.get_links_api_objects_by_filters`

```python
get_links_api_objects_by_filters(
    lab_hash: str = None,
    link_name: str = None
) → List[Any]
```

Return the List of Kubernetes networks. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return only the networks in the scenario, else return the networks in the 'default' namespace. 
 - <b>`link_name`</b> (str):  The name of a network. If specified, return the specified networks of the scenario. 



**Returns:**
 
 - <b>`List[Any]`</b>:  A list of Kubernetes networks. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L285"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.get_network_name`

```python
get_network_name(name: str) → str
```

Return the name of a Kubernetes Network. 



**Args:**
 
 - <b>`name`</b> (str):  The name of a Kathara Link. 



**Returns:**
 
 - <b>`str`</b>:  The name of the Kubernetes Network in the format "<net_prefix>-<name><suffix>". 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.undeploy`

```python
undeploy(lab_hash: str, networks_to_delete: Optional[Set] = None) → None
```

Undeploy all the links of the scenario specified by lab_hash. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`networks_to_delete`</b> (Set):  If specified, delete only the networks that contained. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesLink.py#L153"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLink.wipe`

```python
wipe() → None
```

Undeploy all the running networks of the specified user. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
