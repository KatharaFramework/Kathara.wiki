<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.setting.Setting`




**Global Variables**
---------------
- **AVAILABLE_DEBUG_LEVELS**
- **AVAILABLE_MANAGERS**
- **ONE_WEEK**
- **DEFAULTS**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L35"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Setting`
Class responsible for interacting with Kathara Settings. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L58"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L143"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.check`

```python
check() → None
```

Chek if Kathara is correctly working. 

Check if the the selected manager and terminal are available. Check the presence of Kathara updates. Check the correctness and validity of the net_prefix, device_prefix and debug level. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L210"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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
 
 - <b>`ConnectionError`</b>:  The image is not locally available and there is no connection to a remote image repository. 
 - <b>`Exception`</b>:  The image is not found. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L195"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.check_manager`

```python
check_manager() → None
```

Check if the selected manager is available. 



**Returns:**
  None 



**Raises:**
 
 - <b>`SettingsError`</b>:  "Manager Type not allowed." 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L229"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.check_terminal`

```python
check_terminal(terminal: 'str' = None) → bool
```

Check that the selected terminal is available. 



**Args:**
 
 - <b>`terminal`</b> (str):  The selected terminal path. If None, check the availability of the default terminal. 



**Returns:**
 
 - <b>`bool`</b>:  True if the selected terminal is TMUX (that do not require path), else False. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L46"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.get_instance`

```python
get_instance() → Setting
```

Return an instance of Setting. 



**Returns:**
 
 - <b>`Kathara.setting.Setting`</b>:  An instanche of Setting. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L86"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.load`

```python
load() → None
```

Load the Kathara settings from disk. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L263"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.load_settings_addon`

```python
load_settings_addon() → None
```

Load a setting addon to the base settings. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L132"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.save`

```python
save() → None
```

Saves settings to a config.json file in the Kathara path. 



**Returns:**
  None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/setting/Setting.py#L122"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Setting.wipe`

```python
wipe() → None
```

Remove the all saved settings from disk. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
