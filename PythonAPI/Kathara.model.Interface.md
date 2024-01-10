<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Interface.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.model.Interface`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Interface.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `Interface`
Interface object associated to a Machine network interface. 



**Attributes:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  The machine associated to this interface. 
 - <b>`link`</b> (Kathara.model.Link.Link):  The collision domain associated to this interface. 
 - <b>`num`</b> (int):  The interface number. 
 - <b>`mac_address`</b> (Optional[str]):  The MAC address of the interface. If None, a generated MAC address  is associated when the Machine is started. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/model/Interface.py#L23"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `Interface.__init__`

```python
__init__(
    machine: 'MachinePackage.Machine',
    link: 'LinkPackage.Link',
    num: int,
    mac_address: Optional[str] = None
) → None
```











---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
