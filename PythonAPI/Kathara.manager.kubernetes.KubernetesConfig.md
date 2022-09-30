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
 
 - <b>`str`</b>:  The name of the current cluster user. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/kubernetes/KubernetesConfig.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesConfig.load_kube_config`

```python
load_kube_config() → None
```

Load the in-cluster config if launched on a master. Otherwise, setup the config for a remote master. 



**Returns:**
  None 



**Raises:**
 
 - <b>`ConnectionError`</b>:  If there is an error while reading the Kubernetes configuration. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
