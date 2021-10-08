<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/model/ExternalLink#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.ExternalLink`




**Global Variables**
---------------
- **MAX_INTERFACE_NAME_LENGTH**


---

<a href="../scripts/pydoc/Kathara/model/ExternalLink/ExternalLink#L6"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ExternalLink`
A Kathara external collision domain. It is used to create a collision domain attached to a host interface. 

<a href="../scripts/pydoc/Kathara/model/ExternalLink/__init__#L12"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ExternalLink.__init__`

```python
__init__(interface: str, vlan: Optional[int] = None) → None
```








---

<a href="../scripts/pydoc/Kathara/model/ExternalLink/get_full_name#L37"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ExternalLink.get_full_name`

```python
get_full_name() → str
```

Return the external collision domain full name in the format: |name|.|vlan_tag| 



**Returns:**
 
 - <b>`(str)`</b>:  The external collision domain full name 

---

<a href="../scripts/pydoc/Kathara/model/ExternalLink/get_name_and_vlan#L16"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ExternalLink.get_name_and_vlan`

```python
get_name_and_vlan() → Tuple[str, Union[int, NoneType]]
```

Return a tuple composed by the name of the attached interface and, if present, the vlan tag. The interface name is computed appending the interface name to the vlan tag (if present). If the length of interface name + vlan tag is more than 15 chars, the interface name is truncated in order to fit the whole string in 15 chars (due to Linux limitations). 



**Returns:**
 
 - <b>`Tuple[str, Optional[int]]`</b>:  A tuple composed by the name of the attached interface and the vlan tag. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
