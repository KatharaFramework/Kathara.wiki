<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/manager/docker/DockerPlugin#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerPlugin`




**Global Variables**
---------------
- **PLUGIN_NAME**
- **XTABLES_CONFIGURATION_KEY**
- **XTABLES_LOCK_PATH**


---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerPlugin/DockerPlugin#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerPlugin`
Class responsible for interacting with Docker Plugins. 

<a href="../scripts/pydoc/Kathara/manager/docker/DockerPlugin/__init__#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.__init__`

```python
__init__(client: docker.client.DockerClient)
```








---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerPlugin/check_and_download_plugin#L25"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.check_and_download_plugin`

```python
check_and_download_plugin() → None
```

Check the presence of the Kathara Network Plugin and download it or upgrade it, if needed. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
