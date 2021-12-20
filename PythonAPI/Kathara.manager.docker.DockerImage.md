<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerImage`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L11"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerImage`
Class responsible for interacting with Docker Images. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L15"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.__init__`

```python
__init__(client: docker.client.DockerClient) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L98"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.check`

```python
check(image_name: str) → None
```

Check the existence of the specified image. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of a Docker Image. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L109"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.check_and_pull_from_list`

```python
check_and_pull_from_list(images: Union[List[str], Set[str]]) → None
```

Check and pull a list of specified images. 



**Args:**
 
 - <b>`images`</b> (Union[List[str], Set[str]]):  A list of Docker images name to pull. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L59"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.check_for_updates`

```python
check_for_updates(image_name: str) → None
```

Update the specified image. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of a Docker Image. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L18"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.get_local`

```python
get_local(image_name: str) → Image
```

Return the specified Docker Image. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of a Docker Image. 



**Returns:**
 
 - <b>`docker.models.images.Image`</b>:  A Docker Image 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L29"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.get_remote`

```python
get_remote(image_name: str) → RegistryData
```

Gets the registry data for an image. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of the image. 



**Returns:**
 
 - <b>`docker.models.images.RegistryData`</b>:  The data object. 



**Raises:**
 
 - <b>``docker.errors.APIError``</b>:  If the server returns an error. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L43"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.pull`

```python
pull(image_name: str) → Image
```

Pull and return the specified Docker Image. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of a Docker Image. 



**Returns:**
 
 - <b>`docker.models.images.Image`</b>:  A Docker Image 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
