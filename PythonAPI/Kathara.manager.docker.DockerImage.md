<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerImage`






---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L13"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerImage`
Class responsible for interacting with Docker Images. 

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L17"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.__init__`

```python
__init__(client: docker.client.DockerClient) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L95"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.check`

```python
check(image_name: str) → None
```

Check the existence of the specified image. 



**Args:**
 
 - <b>`image_name`</b> (str):  The name of a Docker Image. 



**Returns:**
 None 



**Raises:**
 
 - <b>`ConnectionError`</b>:  If there is a connection error while pulling the Docker image from Docker Hub. 
 - <b>`DockerImageNotFoundError`</b>:  If the Docker image is not available neither on Docker Hub nor in local repository. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L61"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L110"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerImage.check_from_list`

```python
check_from_list(images: Union[List[str], Set[str]]) → None
```

Check a list of specified images. 



**Args:**
 
 - <b>`images`</b> (Union[List[str], Set[str]]):  A list of Docker images name to pull. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L20"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L31"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="https://github.com/KatharaFramework/Kathara/tree/master/src/Kathara/manager/docker/DockerImage.py#L45"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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
