<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/DepParser.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.parser.netkit.DepParser`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/DepParser.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DepParser`
Class responsible for parsing the lab.dep file. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/DepParser.py#L14"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DepParser.parse`

```python
parse(path: str) → Optional[List[str]]
```

Parse the lab.dep file and return a List of string containing the names of the device ordered considering the dependencies. 



**Args:**
 
 - <b>`path`</b> (str):  The path to the lab.dep file. 



**Returns:**
 
 - <b>`Optional[List[str]]`</b>:  A List of string containing the names of the device ordered considering the  dependencies. 



**Raises:**
 
 - <b>`IOError`</b>:  If there is an error while opening lab.dep file. 
 - <b>`SyntaxError`</b>:  If there is a syntax error in lab.dep file. 
 - <b>`MachineDependencyError`</b>:  If there is a Machines dependency loop in lab.dep file. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
