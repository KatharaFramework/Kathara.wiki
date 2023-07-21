<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesNamespace`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesNamespace`
Class responsible for interacting with Kubernetes namespaces. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.create`

```python
create(
    lab: Kathara.model.Lab.Lab
) → Optional[kubernetes.client.models.v1_namespace.V1Namespace]
```

Return a Kubernetes namespace from a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 



**Returns:**
 
 - <b>`Optional[client.V1Namespace]`</b>:  The Kubernetes namespace for the network scenario. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L66"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.get_all`

```python
get_all() → Iterable[kubernetes.client.models.v1_namespace.V1Namespace]
```

Return an Iterable containing all the Kubernetes namespaces related to Kathara. 



**Returns:**
 
 - <b>`Iterable[client.V1Namespace]`</b>:  an Iterable containing all the Kubernetes namespaces related to Kathara. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L74"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.get_namespace`

```python
get_namespace(
    lab_hash: str
) → Optional[kubernetes.client.models.v1_namespace.V1Namespace]
```

Return an Iterable containing all the Kubernetes namespaces related to Kathara. 



**Returns:**
 
 - <b>`Iterable[client.V1Namespace]`</b>:  an Iterable containing all the Kubernetes namespaces related to Kathara. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesNamespace.py#L53"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesNamespace.wipe`

```python
wipe() → None
```

Delete all the Kathara Kubernetes namespaces. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
