<!-- markdownlint-disable -->

# <kbd>module</kbd> `Kathara.model.ExternalLink`




**Global Variables**
---------------
- **MAX_INTERFACE_NAME_LENGTH**


---

## <kbd>class</kbd> `ExternalLink`
A Kathara external collision domain. It is used to create a collision domain attached to a host interface. 

### <kbd>method</kbd> `__init__`

```python
__init__(interface: str, vlan: Optional[int] = None) → None
```








---

### <kbd>method</kbd> `get_full_name`

```python
get_full_name() → str
```

Return the external link full name: <name>.<vlan-tag> 



**Returns:**
 
 - <b>`(str)`</b>:  external link full name 

---

### <kbd>method</kbd> `get_name_and_vlan`

```python
get_name_and_vlan() → Tuple[str, Optional[int]]
```

Return a tuple composed by the name of the attached interface and, if present, the vlan tag. The interface name is computed appending the interface name to the vlan tag (if present). If the length of interface name + vlan tag is more than 15 chars, the interface name is truncated in order to fit the whole string in 15 chars. 



**Returns:**
 
 - <b>`Tuple[str, Optional[int]]`</b>:  a tuple composed by the name of the attached interface and the vlan tag. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
