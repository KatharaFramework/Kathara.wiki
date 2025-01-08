<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/stats/KubernetesMachineStats.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.stats.KubernetesMachineStats`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/stats/KubernetesMachineStats.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesMachineStats`
The class responsible to handle Kubernetes Machine statistics. 



**Attributes:**
 
 - <b>`machine_api_object`</b> (V1Pod):  The Kubernetes Pod associated with this statistics. 
 - <b>`lab_hash`</b> (str):  The hash identifier of the network scenario of the Kubernetes Pod. 
 - <b>`name`</b> (str):  The name of the device. 
 - <b>`pod_name`</b> (str):  The Kubernetes Pod Name. 
 - <b>`image`</b> (str):  The Image used for deploying the Kubernetes Pod. 
 - <b>`interfaces`</b> (str):  The interfaces connected to this Kubernetes Pod. 
 - <b>`status`</b> (Optional[str]):  The status of the Kubernetes Pod. 
 - <b>`assigned_node`</b> (Optional[str]):  The cluster node assigned to this Kubernetes Pod. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/stats/KubernetesMachineStats.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachineStats.__init__`

```python
__init__(machine_api_object: kubernetes.client.models.v1_pod.V1Pod)
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/stats/KubernetesMachineStats.py#L83"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachineStats.to_dict`

```python
to_dict() → Dict[str, Any]
```

Transform statistics into a dict representation. 



**Returns:**
 
 - <b>`Dict[str, Any]`</b>:  Dict containing statistics. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/stats/KubernetesMachineStats.py#L47"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachineStats.update`

```python
update() → None
```

Update dynamic statistics with the current ones. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
