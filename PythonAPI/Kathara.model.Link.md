<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Link.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.Link`




**Global Variables**
---------------
- **BRIDGE_LINK_NAME**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Link.py#L9"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Link`
A Kathara collision domain. 

Contains information about the collision domain and the API object to interact with the Manager. 



**Attributes:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network Scenario of the collision domain. 
 - <b>`name`</b> (str):  The name of the collision domain. 
 - <b>`external`</b> (List[Kathara.model.ExternalLink]):  List of the ExternalLinks attached to this collision domain. 
 - <b>`api_object`</b> (Any):  To interact with the current Kathara Manager. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/model/Link.py#L22"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Link.__init__`

```python
__init__(lab: 'LabPackage.Lab', name) → None
```











---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
