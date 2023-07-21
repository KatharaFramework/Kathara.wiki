<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.event.EventDispatcher`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L7"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `EventDispatcher`
Class implementing an event dispatcher for custom events. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L28"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `EventDispatcher.__init__`

```python
__init__() → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L65"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `EventDispatcher.dispatch`

```python
dispatch(event: 'str', **kwargs: 'Any') → None
```

Dispatch a given event. 



**Args:**
 
 - <b>`event`</b> (str):  Name of the event. 
 - <b>`kwargs`</b> (Any):  Arguments to pass to the event callback. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `EventDispatcher.get_instance`

```python
get_instance() → EventDispatcher
```

Get an instance of the Dispatcher. 



**Returns:**
 
 - <b>`EventDispatcher`</b>:  An instance of the class. 



**Raises:**
 
 - <b>`InstantiationError`</b>:  If two instances of the class are created. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L36"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `EventDispatcher.get_subscribers`

```python
get_subscribers(event: 'str') → List[Callable]
```

Return subscribers of a given event. 



**Args:**
 
 - <b>`event`</b> (str):  Name of the event. 



**Returns:**
 
 - <b>`List[Callable]`</b>:  Subscribed callbacks for the event. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L47"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `EventDispatcher.register`

```python
register(event: 'str', obj: 'Any', method: 'Optional[str]' = None) → None
```

Register a subscriber for a given event. Subscriber is composed of a class instance and an optional method name. If method name is not provided, by default the `run` method is searched. 



**Args:**
 
 - <b>`event`</b> (str):  Name of the event. 
 - <b>`obj`</b> (Any):  instance of a class of a subscriber. 
 - <b>`method`</b> (Optional[str]):  method name of the subscriber to run as callback. If method name is not provided,  by default the `run` method is searched. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/event/EventDispatcher.py#L81"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `EventDispatcher.unregister`

```python
unregister(event: 'str') → None
```

Unregister all callbacks of a given event. 



**Args:**
 
 - <b>`event`</b> (str):  Name of the event. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
