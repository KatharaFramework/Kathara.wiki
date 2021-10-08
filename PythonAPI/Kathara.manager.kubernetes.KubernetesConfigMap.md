<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesConfigMap#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesConfigMap`




**Global Variables**
---------------
- **MAX_FILE_SIZE**


---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesConfigMap/KubernetesConfigMap#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesConfigMap`
Class responsible for interacting with Kubernetes ConfigMap. 

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesConfigMap/__init__#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.__init__`

```python
__init__() → None
```








---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesConfigMap/build_name_for_machine#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.build_name_for_machine`

```python
build_name_for_machine(machine_name: str, machine_namespace: str) → str
```

Return the name for the Kubernetes deployment. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of a Kathara device. 
 - <b>`machine_namespace`</b> (str):  the name of the namespace the machine belongs to. 



**Returns:**
 
 - <b>`str`</b>:  The name for the ConfigMap in the format '<machine_name>-<machine_namespace>-files'. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesConfigMap/delete_for_machine#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.delete_for_machine`

```python
delete_for_machine(machine_name: str, machine_namespace: str) → None
```

Delete the Kubernetes ConfigMap associated with the device. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of a Kathara device. 
 - <b>`machine_namespace`</b> (str):  the name of the namespace the machine belongs to. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesConfigMap/deploy_for_machine#L23"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfigMap.deploy_for_machine`

```python
deploy_for_machine(
    machine: Kathara.model.Machine.Machine
) → Union[kubernetes.client.models.v1_config_map.V1ConfigMap, NoneType]
```

Deploy and return a Kubernetes ConfigMap for the machine. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 



**Returns:**
 
 - <b>`Optional[client.V1ConfigMap]`</b>:  A Kubernetes ConfigMap. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
