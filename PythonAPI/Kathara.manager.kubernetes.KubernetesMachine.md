<!-- markdownlint-disable -->

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesMachine`




**Global Variables**
---------------
- **RP_FILTER_NAMESPACE**
- **MAX_RESTART_COUNT**
- **MAX_TIME_ERROR**
- **STARTUP_COMMANDS**
- **SHUTDOWN_COMMANDS**


---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L134"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesMachine`
Class responsible for managing Kathara devices representation in Kubernetes. 

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L138"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.__init__`

```python
__init__(
    kubernetes_namespace: Kathara.manager.kubernetes.KubernetesNamespace.KubernetesNamespace
) → None
```








---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L696"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.connect`

```python
connect(
    lab_hash: str,
    machine_name: str,
    shell: Union[str, List[str]] = None,
    logs: bool = False
) → None
```

Open a stream to the Kubernetes Pod specified by machine_name using the specified shell. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`shell`</b> (Union[str, List[str]]):  The path to the desired shell. 
 - <b>`logs`</b> (bool):  If True, print the logs of the startup command. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineNotReadyError`</b>:  If the device is not ready. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L922"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.copy_files`

```python
copy_files(
    machine_api_object: kubernetes.client.models.v1_deployment.V1Deployment,
    path: str,
    tar_data: bytes
) → None
```

Copy the files contained in tar_data in the Kubernetes deployment path specified by the machine_api_object. 



**Args:**
 
 - <b>`machine_api_object`</b> (client.V1Deployment):  A Kubernetes deployment. 
 - <b>`path`</b> (str):  The path of where copy the tar_data. 
 - <b>`tar_data`</b> (bytes):  The data to copy in the deployment. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L297"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.create`

```python
create(machine: Kathara.model.Machine.Machine) → None
```

Create a Kubernetes deployment and a Pod representing the device and assign it to machine.api_object. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  a Kathara device. 



**Returns:**
 None 



**Raises:**
 
 - <b>`MachineAlreadyExistsError`</b>:  If a device with the name specified already exists. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L146"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.deploy_machines`

```python
deploy_machines(
    lab: Kathara.model.Lab.Lab,
    selected_machines: Set[str] = None,
    excluded_machines: Set[str] = None
) → None
```

Deploy all the devices contained in lab.machines. 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 
 - <b>`selected_machines`</b> (Set[str]):  A set containing the name of the devices to deploy. 
 - <b>`excluded_machines`</b> (Set[str]):  A set containing the name of the devices to exclude. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If both `selected_machines` and `excluded_machines` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L791"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.exec`

```python
exec(
    lab_hash: str,
    machine_name: str,
    command: Union[str, List],
    tty: bool = False,
    stdin: bool = False,
    stdin_buffer: List[Union[str, bytes]] = None,
    stderr: bool = False,
    is_stream: bool = True
) → Union[Kathara.manager.kubernetes.exec_stream.KubernetesExecStream.KubernetesExecStream, Tuple[bytes, bytes, int]]
```

Execute the command on the Kubernetes Pod specified by the lab_hash and the machine_name. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`command`</b> (Union[str, List]):  The command to execute. 
 - <b>`tty`</b> (bool):  If True, open a new tty. 
 - <b>`stdin`</b> (bool):  If True, open the stdin channel. 
 - <b>`stdin_buffer`</b> (List[Union[str, bytes]]):  List of command to pass to the stdin. 
 - <b>`stderr`</b> (bool):  If True, return the stderr. 
 - <b>`is_stream`</b> (bool):  If True, return a KubernetesExecStream object.  If False, returns a tuple containing the complete stdout, the stderr, and the return code of the command. 



**Returns:**
 
 - <b>`Union[KubernetesExecStream, Tuple[bytes, bytes, int]]`</b>:  A KubernetesExecStream object or a tuple containing the stdout, the stderr and the return code of the command. 



**Raises:**
 
 - <b>`MachineNotRunningError`</b>:  If the specified device is not running. 
 - <b>`MachineBinaryError`</b>:  If the command specified is not found on the device. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L1054"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_deployment_name`

```python
get_deployment_name(name: str) → str
```

Return the name of the Kubernetes deployment corresponding to 'name'. 



**Args:**
 
 - <b>`name`</b> (str):  The name of a Kathara device. 



**Returns:**
 
 - <b>`str`</b>:  The name for the Kubernetes deployment. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L761"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_env_var_value_from_pod`

```python
get_env_var_value_from_pod(
    pod: kubernetes.client.models.v1_pod.V1Pod,
    var_name: str
) → Optional[str]
```

Return the value of an environment variable of the Kubernetes Pod. 



**Args:**
 
 - <b>`pod`</b> (client.V1Pod):  A Kubernetes Pod. 
 - <b>`var_name`</b> (str):  The name of the environment variable. 



**Returns:**
 
 - <b>`Optional[str]`</b>:  The value of the environment variable. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L983"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_machines_api_objects_by_filters`

```python
get_machines_api_objects_by_filters(
    lab_hash: str = None,
    machine_name: str = None
) → List[kubernetes.client.models.v1_pod.V1Pod]
```

Return the List of Kubernetes Pods. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the Kubernetes Pod in the scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified Kubernetes Pod of the scenario. 



**Returns:**
 
 - <b>`List[client.V1Pod]`</b>:  A list of Kubernetes Pods objects. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L1011"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_machines_stats`

```python
get_machines_stats(
    lab_hash: str = None,
    machine_name: str = None
) → Generator[Dict[str, Kathara.manager.kubernetes.stats.KubernetesMachineStats.KubernetesMachineStats], NoneType, NoneType]
```

Return a generator containing the Kubernetes devices' stats. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the stats of the devices in the  scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified device stats. 



**Returns:**
 
 - <b>`Generator[Dict[str, KubernetesMachineStats], None, None]`</b>:  A generator containing device name as keys and  KubernetesMachineStats as values. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L948"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.retrieve_files`

```python
retrieve_files(
    machine_api_object: kubernetes.client.models.v1_deployment.V1Deployment,
    src: str,
    dst: str
) → None
```

Get the file or directory from the Docker container specified by the machine_api_object into dst. 



**Args:**
 
 - <b>`machine_api_object`</b> (docker.models.containers.Container):  A Docker container. 
 - <b>`src`</b> (str):  The path of the file or folder to copy from the device. 
 - <b>`dst`</b> (str):  The destination path on the host. 



**Returns:**
 None 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L570"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.undeploy`

```python
undeploy(
    lab_hash: str,
    selected_machines: Set[str] = None,
    excluded_machines: Set[str] = None
) → None
```

Undeploy all the running Kubernetes deployments and Pods contained in the scenario defined by the lab_hash. 

If selected_machines is not None, undeploy only the specified devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_machines`</b> (Set[str]):  A set containing the name of the devices to undeploy. 
 - <b>`excluded_machines`</b> (Set[str]):  A set containing the name of the devices to exclude. 



**Returns:**
 None 



**Raises:**
 
 - <b>`InvocationError`</b>:  If both `selected_machines` and `excluded_machines` are specified. 

---

<a href="https://github.com/KatharaFramework/Kathara/tree/main/src/Kathara/manager/kubernetes/KubernetesMachine.py#L641"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.wipe`

```python
wipe() → None
```

Undeploy all the running Kubernetes deployments and Pods. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
