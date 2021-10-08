<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesManager#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesManager`






---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesManager/KubernetesManager#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesManager`
Class responsible for interacting with Kubernetes API. 

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesManager/__init__#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.__init__`

```python
__init__() → None
```








---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesManager/deploy_lab#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.deploy_lab`

```python
deploy_lab(
    lab: Kathara.model.Lab.Lab,
    selected_machines: Set[str] = None
) → None
```

Deploy a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Set[str]):  If not None, deploy only the specified devices. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesManager/get_formatted_manager_name#L366"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesManager.get_formatted_manager_name`

```python
get_formatted_manager_name() → str
```

Return a formatted string containing the current manager name. 



**Returns:**
 
 - <b>`str`</b>:  A formatted string containing the current manager name. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
