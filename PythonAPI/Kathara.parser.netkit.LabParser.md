<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/LabParser.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.parser.netkit.LabParser`




**Global Variables**
---------------
- **LAB_METADATA**
- **RESERVED_MACHINE_NAMES**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/LabParser.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `LabParser`
Class responsible for parsing the lab.conf file. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/LabParser.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `LabParser.parse`

```python
parse(path: str) → Lab
```

Parse the lab.conf and return the corresponding Kathara network scenario. 



**Args:**
 
 - <b>`path`</b> (str):  The path to lab.conf file. 



**Returns:**
 
 - <b>`Kathara.model.Lab.Lab`</b>:  A Kathara network scenario. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
