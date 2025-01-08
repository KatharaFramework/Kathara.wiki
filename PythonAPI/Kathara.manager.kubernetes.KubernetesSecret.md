<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesSecret.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesSecret`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesSecret.py#L12"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesSecret`
Class responsible for interacting with Kubernetes secrets. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesSecret.py#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesSecret.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesSecret.py#L19"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesSecret.create`

```python
create(
    lab: Kathara.model.Lab.Lab
) → List[kubernetes.client.models.v1_secret.V1Secret]
```

Create the Kubernetes secrets for a Kathara network scenario. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 



**Returns:**
 
 - <b>`List[client.V1Secret]`</b>:  A list of created Kubernetes secrets for the network scenario. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
