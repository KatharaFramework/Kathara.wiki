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
parse(path: str, conf_name: str = 'lab.conf') → Lab
```

Parse the lab configuration identified by conf_name and return the corresponding Kathara network scenario. 



**Args:**
 
 - <b>`path`</b> (str):  The path to the directory containing the configuration file. 
 - <b>`conf_name`</b> (str):  The name of the network scenario configuration file (default is 'lab.conf'). 



**Returns:**
 
 - <b>`Kathara.model.Lab.Lab`</b>:  A Kathara network scenario. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
