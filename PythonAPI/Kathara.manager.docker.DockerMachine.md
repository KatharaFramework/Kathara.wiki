<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.docker.DockerMachine`




**Global Variables**
---------------
- **BRIDGE_LINK_NAME**
- **RP_FILTER_NAMESPACE**
- **STARTUP_COMMANDS**
- **SHUTDOWN_COMMANDS**


---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/DockerMachine#L87"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `DockerMachine`
The class responsible for deploying Kathara devices as Docker container and interact with them. 

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/__init__#L93"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.__init__`

```python
__init__(
    client: docker.client.DockerClient,
    docker_image: Kathara.manager.docker.DockerImage.DockerImage
) → None
```








---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/connect#L447"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.connect`

```python
connect(
    lab_hash: str,
    machine_name: str,
    user: str = None,
    shell: str = None,
    logs: bool = False
) → None
```

Open a stream to the Docker container specified by machine_name using the specified shell. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`user`</b> (str):  The name of a current user on the host. 
 - <b>`shell`</b> (str):  The path to the desired shell. 
 - <b>`logs`</b> (bool):  If True, print the logs of the startup command. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/copy_files#L538"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.copy_files`

```python
copy_files(
    machine_api_object: docker.models.containers.Container,
    path: str,
    tar_data: bytes
) → None
```

Copy the files contained in tar_data in the Docker container path specified by the machine_api_object. 



**Args:**
 
 - <b>`machine_api_object`</b> (docker.models.containers.Container):  A Docker container. 
 - <b>`path`</b> (str):  The path of the container where copy the tar_data. 
 - <b>`tar_data`</b> (bytes):  The data to copy in the container. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/create#L167"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.create`

```python
create(machine: Kathara.model.Machine.Machine) → None
```

Create a Docker container representing the device and assign it to machine.api_object. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/deploy_machines#L98"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.deploy_machines`

```python
deploy_machines(lab: Kathara.model.Lab.Lab) → None
```

Deploy all the lab devices as Docker containers. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/exec#L508"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.exec`

```python
exec(
    lab_hash: str,
    machine_name: str,
    command: str,
    user: str = None,
    tty: bool = True
) → Tuple[str, str]
```

Execute the command on the Docker container specified by the lab_hash and the machine_name. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`user`</b> (str):  The name of a current user on the host. 
 - <b>`command`</b> (str):  The command to execute. 
 - <b>`tty`</b> (bool):  If True, open a new tty. 



**Returns:**
 
 - <b>`Tuple[stdout`</b>:  str, stderr: str]: A tuple containing the stdout and stderr. 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/get_container_name#L723"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_container_name`

```python
get_container_name(name: str, lab_hash: str) → str
```

Return the name of a Docker container. 



**Args:**
 
 - <b>`name`</b> (str):  The name of a Kathara device. 
 - <b>`lab_hash`</b> (str):  The hash of a running scenario. 



**Returns:**
 
 - <b>`str`</b>:  The name of the Docker container in the format "|dev_prefix|_|username_prefix|_|name|_|lab_hash|". 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/get_machine_api_object#L576"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_machine_api_object`

```python
get_machine_api_object(
    lab_hash: str,
    machine_name: str,
    user: str = None
) → Container
```

Return the Docker container object specified by lab_hash and machine_name. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. 
 - <b>`user`</b> (str):  The name of a current user on the host. 



**Returns:**
 
 - <b>`docker.models.containers.Container`</b>:  A Docker container. 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/get_machine_info#L599"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_machine_info`

```python
get_machine_info(
    machine_name: str,
    lab_hash: str = None,
    user: str = None
) → List[Dict[str, Any]]
```

Return a list of dicts containing the devices info. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of a device 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, search only the devices in the corresponding scenario. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, search only the containers of the user. 



**Returns:**
 
 - <b>`List[Dict[str, Any]]`</b>:  A list of dicts containing the devices info. 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/get_machines_api_objects_by_filters#L553"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_machines_api_objects_by_filters`

```python
get_machines_api_objects_by_filters(
    lab_hash: str = None,
    machine_name: str = None,
    user: str = None
) → List[docker.models.containers.Container]
```

Return the Docker containers objects specified by lab_hash, machine_name and user. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the devices in the scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified container of the scenario. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, return only the containers of the user. 



**Returns:**
 
 - <b>`List[docker.models.containers.Container]`</b>:  A list of Docker containers. 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/get_machines_info#L624"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.get_machines_info`

```python
get_machines_info(
    lab_hash: str = None,
    machine_name: str = None,
    user: str = None
) → Generator[Dict[str, Any], NoneType, NoneType]
```

Return a generator containing the info of the specified device. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the devices in the scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified container of the scenario. 
 - <b>`user`</b> (str):  The name of a user on the host. If specified, return only the containers of the user. 



**Returns:**
 
 - <b>`Generator[Dict[str, Any], None, None]`</b>:  A generator containing the info of the specified device. 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/start#L316"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.start`

```python
start(machine: Kathara.model.Machine.Machine) → None
```

Start the Docker container representing the device. Connect the container to the networks, run the startup commands and open a terminal (if requested). 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/undeploy#L370"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.undeploy`

```python
undeploy(lab_hash: str, selected_machines: Set[str] = None) → None
```

Undeploy the devices contained in the network scenario defined by the lab_hash. If a set of selected_machines is specified, undeploy only the specified devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_machines`</b> (Optional[Set[str]]):  If not None, undeploy only the specified devices. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/update#L291"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.update`

```python
update(machine: Kathara.model.Machine.Machine) → None
```

Update the Docker container representing the machine creating a new Docker network for each link contained in machine.interfaces that is not already attached to the container. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  A Kathara device. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/docker/DockerMachine/wipe#L409"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `DockerMachine.wipe`

```python
wipe(user: str = None) → None
```

Undeploy all the running devices of the specified user. If user is None, it undeploy all the running devices. 



**Args:**
 
 - <b>`user`</b> (str):  The name of a current user on the host. 



**Returns:**
 None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
