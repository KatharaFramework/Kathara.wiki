<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesNamespace`






---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace/KubernetesNamespace#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesNamespace`
Class responsible for interacting with Kubernetes namespaces. 

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace/__init__#L17"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.__init__`

```python
__init__() → None
```








---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace/create#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.create`

```python
create(
    lab: Kathara.model.Lab.Lab
) → Union[kubernetes.client.models.v1_namespace.V1Namespace, NoneType]
```

Return a Kubernetes namespace from a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 



**Returns:**
 
 - <b>`Optional[client.V1Namespace]`</b>:  The Kubernetes namespace for the network scenario. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace/get_all#L67"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.get_all`

```python
get_all() → Iterable[kubernetes.client.models.v1_namespace.V1Namespace]
```

Return an Iterable containing all the Kubernetes namespaces relatively to Kathara. 



**Returns:**
 
 - <b>`Iterable[client.V1Namespace]`</b>:  an Iterable containing all the Kubernetes namespaces relatively to Kathara. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace/undeploy#L40"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.undeploy`

```python
undeploy(lab_hash: str = None) → None
```

Delete the Kubernetes namespace corresponding to the lab_hash. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a Kathara network scenario. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesNamespace/wipe#L55"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.wipe`

```python
wipe() → None
```

Delete all the Kathara Kubernetes namespaces. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
