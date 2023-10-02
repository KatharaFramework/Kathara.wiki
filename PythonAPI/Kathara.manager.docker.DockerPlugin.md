<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerPlugin`




**Global Variables**
---------------
- **LINUX_PLUGIN_NAME**
- **VDE_PLUGIN_NAME**
- **HOSTTMP_KEY**
- **XTABLES_CONFIGURATION_KEY**
- **XTABLES_LOCK_PATH**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerPlugin`
Class responsible for interacting with Docker Plugins. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L28"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.__init__`

```python
__init__(client: docker.client.DockerClient)
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L32"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L99"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.exec_by_version`

```python
exec_by_version(fun_vde: Callable, fun_bridge: Callable) → Any
```

Executes the callback depending on the enabled plugin version. 



**Returns:**
 
 - <b>`Any`</b>:  The result of the callback. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L90"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.is_bridge`

```python
is_bridge() → bool
```

Check if the current enabled plugin is the Linux bridge version. 



**Returns:**
 
 - <b>`bool`</b>:  True if the running plugin is the Linux bridge version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.is_vde`

```python
is_vde() → bool
```

Check if the current enabled plugin is the VDE version. 



**Returns:**
 
 - <b>`bool`</b>:  True if the running plugin is the VDE version. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L110"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.plugin_pid`

```python
plugin_pid() → int
```

Get the plugin process PID from the plugin state file. 



**Returns:**
 
 - <b>`int`</b>:  The plugin process PID. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/docker/DockerPlugin.py#L119"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerPlugin.plugin_store_path`

```python
plugin_store_path() → str
```

Get the plugin storage path (VDE only) from the plugin settings. 



**Returns:**
 
 - <b>`str`</b>:  The plugin storage path. 



**Raises:**
 
 - <b>`FileNotFoundError`</b>:  If the storage path mount point cannot be found. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
