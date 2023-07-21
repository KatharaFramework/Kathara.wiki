<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/ExtParser.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.parser.netkit.ExtParser`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/ExtParser.py#L10"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `ExtParser`
Class responsible for parsing lab.ext file. 




---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/parser/netkit/ExtParser.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `ExtParser.parse`

```python
parse(
    path: str
) → Optional[Dict[str, List[Kathara.model.ExternalLink.ExternalLink]]]
```

Parse the lab.ext and return a Dict. Keys are name of collision domain and values are List of ExternalLink attached to that interface. 



**Args:**
 
 - <b>`path`</b> (str):  The path to lab.ext file. 



**Returns:**
 
 - <b>`Optional[Dict[str, List[ExternalLink]]]`</b>:  Keys are name of collision domain and values are List of  ExternalLink attached to that interface. 



**Raises:**
 
 - <b>`IOError`</b>:  If lab.ext file cannot be opened. 
 - <b>`ValueError`</b>:  If the VLAN ID is not allowed. 
 - <b>`SyntaxError`</b>:  If lab.ext file is malformed. 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
