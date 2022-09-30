<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerPlugin.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerPlugin`




**Global Variables**
---------------
- **PLUGIN_NAME**
- **XTABLES_CONFIGURATION_KEY**
- **XTABLES_LOCK_PATH**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerPlugin.py#L17"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerPlugin`
Class responsible for interacting with Docker Plugins. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerPlugin.py#L21"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.__init__`

```python
__init__(client: docker.client.DockerClient)
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerPlugin.py#L24"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.check_and_download_plugin`

```python
check_and_download_plugin() → None
```

Check the presence of the Kathara Network Plugin and download it or upgrade it, if needed. 



**Returns:**
  None 



**Raises:**
 
 - <b>`DockerPluginError`</b>:  If the Kathara Network Plugin is not found on remote Docker connection. 
 - <b>`DockerPluginError`</b>:  If the Kathara Network Plugin is not enabled on remote Docker connection. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
