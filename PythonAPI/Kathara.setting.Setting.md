<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.setting.Setting`




**Global Variables**
---------------
- **AVAILABLE_DEBUG_LEVELS**
- **AVAILABLE_MANAGERS**
- **ONE_WEEK**
- **DEFAULTS**
- **SETTINGS_FILENAME**
- **DEFAULT_SETTINGS_PATH**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L38"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Setting`
Class responsible for interacting with Kathara Settings. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L61"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L173"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.check`

```python
check() → None
```

Check if Kathara is correctly working. 

Check if the selected manager is available. Check the presence of Kathara updates. Check the correctness and validity of the net_prefix, device_prefix and debug level. 



**Returns:**
  None 



**Raises:**
 
 - <b>`SettingsError`</b>:  If the Networks Prefix does not contain only lowercase letters and underscore. 
 - <b>`SettingsError`</b>:  If the Device Prefix does not contain only lowercase letters and underscore. 
 - <b>`SettingsError`</b>:  If the Debug Level specified is not allowed. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L241"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.check_image`

```python
check_image(image: 'str' = None) → None
```

Check if the specified image is valid. 



**Args:**
 
 - <b>`image`</b> (str):  The name of the image to check. If None, check the default image. 



**Returns:**
 None 



**Raises:**
 
 - <b>`ConnectionError`</b>:  If the image is not locally available and there is no connection to a remote image repository. 
 - <b>`ImageNotFoundError`</b>:  If the image is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L260"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.check_terminal`

```python
check_terminal(terminal: 'str' = None) → bool
```

Check that the selected terminal is available. 



**Args:**
 
 - <b>`terminal`</b> (str):  The selected terminal path. If None, check the availability of the default terminal. 



**Returns:**
 
 - <b>`bool`</b>:  True if the selected terminal is TMUX (that do not require path), else False. 



**Raises:**
 
 - <b>`SettingError`</b>:  If the terminal emulator specified is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L46"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.get_instance`

```python
get_instance() → Setting
```

Return an instance of Setting. 



**Returns:**
 
 - <b>`Kathara.setting.Setting`</b>:  An instance of Setting. 



**Raises:**
 
 - <b>`InstantiationError`</b>:  If two instances of the class are created. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L147"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.load_from_dict`

```python
load_from_dict(settings: 'Dict[str, Any]') → None
```

Load settings from a dict. 



**Args:**
 
 - <b>`settings`</b> (Dict[str, Any]):  A dict containing the settings name as key and its value. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L86"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.load_from_disk`

```python
load_from_disk(path: 'Optional[str]' = None) → None
```

Load settings from a specific path on disk. 



**Args:**
 
 - <b>`path`</b> (Optional[str]):  A path where the kathara.conf file is stored. If None, default path is used. 



**Returns:**
 None 



**Raises:**
 
 - <b>`SettingsNotFound`</b>:  If the Settings file is not found in specified path. 
 - <b>`SettingsError`</b>:  If the specified file is not a valid JSON. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L296"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.load_settings_addon`

```python
load_settings_addon() → None
```

Load a setting addon to the base settings. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L118"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.save_to_disk`

```python
save_to_disk(path: 'Optional[str]' = None) → None
```

Saves settings to a kathara.conf file in the specified path on disk. 



**Args:**
 
 - <b>`path`</b> (Optional[str]):  A path where the kathara.conf file will be stored. If None, default path is used. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L163"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.wipe_from_disk`

```python
wipe_from_disk() → None
```

Remove settings from the default settings path on disk. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
