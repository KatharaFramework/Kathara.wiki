<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfigMap.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesConfigMap`




**Global Variables**
---------------
- **MAX_FILE_SIZE**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfigMap.py#L15"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesConfigMap`
Class responsible for interacting with Kubernetes ConfigMap. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfigMap.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfigMap.py#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.build_name_for_machine`

```python
build_name_for_machine(machine_name: str, machine_namespace: str) → str
```

Return the name for the Kubernetes deployment. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of a Kathara device. 
 - <b>`machine_namespace`</b> (str):  the name of the namespace the device belongs to. 



**Returns:**
 
 - <b>`str`</b>:  The name for the ConfigMap in the format '|machine_name|-|machine_namespace|-files'. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfigMap.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.delete_for_machine`

```python
delete_for_machine(machine_name: str, machine_namespace: str) → None
```

Delete the Kubernetes ConfigMap associated with the device, if it exists. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of a Kathara device. 
 - <b>`machine_namespace`</b> (str):  the name of the namespace the device belongs to. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfigMap.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.deploy_for_machine`

```python
deploy_for_machine(
    machine: Kathara.model.Machine.Machine
) → Optional[kubernetes.client.models.v1_config_map.V1ConfigMap]
```

Deploy and return a Kubernetes ConfigMap for the device. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 



**Returns:**
 
 - <b>`Optional[client.V1ConfigMap]`</b>:  A Kubernetes ConfigMap. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
