<!-- markdownlint-disable -->

# <kbd>module</kbd> `Kathara.model.Link`




**Global Variables**
---------------
- **BRIDGE_LINK_NAME**


---

## <kbd>class</kbd> `Link`
A Kathara collision domain. Contains information about the collision domain and the API object to interact with the manager. 



**Attributes:**
 
 - <b>`lab`</b> (Kathara.model.Lab):  The Kathara network Scenario of the collision domain. 
 - <b>`name`</b> (str):  The name of the collision domain. 
 - <b>`external`</b> (List[Kathara.model.ExternalLink]):  List of the ExternalLinks attached to this collision domain. 
 - <b>`api_object`</b> (Any):  To interact with the current Kathara manager. 

### <kbd>method</kbd> `__init__`

```python
__init__(lab: 'Lab', name) → None
```











---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
