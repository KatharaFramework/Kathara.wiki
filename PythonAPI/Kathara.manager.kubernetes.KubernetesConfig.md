<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfig.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesConfig`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfig.py#L6"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesConfig`
Class responsible for loading Kubernetes configurations. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfig.py#L8"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfig.get_cluster_user`

```python
get_cluster_user() → str
```

Return the name of the current cluster user. 



**Returns:**
  str: 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfig.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfig.load_kube_config`

```python
load_kube_config() → None
```

Load a Kubernetes Configuration if Kathara is launched on a k8s master. 



**Returns:**
  None 



**Raises:**
 
 - <b>`ConnectionError`</b>:  Cannot read Kubernetes configuration. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
