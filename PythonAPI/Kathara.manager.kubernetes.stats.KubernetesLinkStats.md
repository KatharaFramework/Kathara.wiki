<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/stats/KubernetesLinkStats.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.stats.KubernetesLinkStats`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/stats/KubernetesLinkStats.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesLinkStats`
The class responsible to handle Kubernetes Networks statistics. 



**Attributes:**
 
 - <b>`link_api_object`</b> (Any):  The Kubernetes Network associated with this statistics. 
 - <b>`lab_hash`</b> (str):  The hash identifier of the network scenario of the Kubernetes Network. 
 - <b>`name`</b> (str):  The name of the collision domain. 
 - <b>`network_name`</b> (str):  The Kubernetes Network Name. 
 - <b>`vxlan_id`</b> (str):  The VXLAN Identifier associated to this network. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/stats/KubernetesLinkStats.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLinkStats.__init__`

```python
__init__(link_api_object: Any)
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/stats/KubernetesLinkStats.py#L34"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLinkStats.to_dict`

```python
to_dict() → Dict[str, Any]
```

Transform statistics into a dict representation. 



**Returns:**
 
 - <b>`Dict[str, Any]`</b>:  Dict containing statistics. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/stats/KubernetesLinkStats.py#L26"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesLinkStats.update`

```python
update() → None
```

Update dynamic statistics with the current ones. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
