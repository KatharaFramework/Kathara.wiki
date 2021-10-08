<!-- markdownlint-disable -->

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine#L0"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

# <kbd>module</kbd> `Kathara.manager.kubernetes.KubernetesMachine`




**Global Variables**
---------------
- **stream**
- **RP_FILTER_NAMESPACE**
- **STARTUP_COMMANDS**
- **SHUTDOWN_COMMANDS**


---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/KubernetesMachine#L109"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

## <kbd>class</kbd> `KubernetesMachine`
Class responsible for managing Kathara devices representation in Kubernetes. 

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/__init__#L115"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.__init__`

```python
__init__(
    kubernetes_namespace: Kathara.manager.kubernetes.KubernetesNamespace.KubernetesNamespace
) → None
```








---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/connect#L494"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.connect`

```python
connect(
    lab_hash: str,
    machine_name: str,
    shell: Union[str, List[str]] = None,
    logs: bool = False
) → None
```

Open a stream to the Kubernetes PoD specified by machine_name using the specified shell. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device to connect. 
 - <b>`shell`</b> (Union[str, List[str]):  The path to the desired shell. 
 - <b>`logs`</b> (bool):  If True, print the logs of the startup command. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/copy_files#L633"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.copy_files`

```python
copy_files(
    deployment: kubernetes.client.models.v1_deployment.V1Deployment,
    path: str,
    tar_data: bytes
) → None
```





---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/create#L187"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.create`

```python
create(machine: Kathara.model.Machine.Machine) → None
```

Create a Kubernetes deployment and a PoD representing the machine and assign it to machine.api_object. 



**Args:**
 
 - <b>`machine`</b> (Kathara.model.Machine.Machine):  a Kathara device. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/deploy_machines#L123"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.deploy_machines`

```python
deploy_machines(lab: Kathara.model.Lab.Lab) → None
```

Deploy all the devices contained in lab.machines 



**Args:**
 
 - <b>`lab`</b> (Kathara.model.Lab.Lab):  A Kathara network scenario. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/exec#L576"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.exec`

```python
exec(
    lab_hash: str,
    machine_name: str,
    command: Union[str, List],
    tty: bool = False,
    stdin: bool = False,
    stdin_buffer: List[str] = None,
    stderr: bool = False
) → Union[Tuple[str, str], NoneType]
```

Execute the command on the Kubernetes PoD specified by the lab_hash and the machine_name. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario containing the device. 
 - <b>`machine_name`</b> (str):  The name of the device. 
 - <b>`command`</b> (str):  The command to execute. 
 - <b>`tty`</b> (bool):  If True, open a new tty. 
 - <b>`stdin`</b> (bool):  If True, open the stdin channel. 
 - <b>`stdin_buffer`</b> (List[str]):  List of command to pass to the stdin. 
 - <b>`stderr`</b> (bool):  If True, return the stderr. 



**Returns:**
 
 - <b>`Optional[Tuple[str, str]]`</b>:  A tuple formed by (stdout, stderr) relative to the commands to exec. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/get_deployment_name#L795"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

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

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/get_env_var_value_from_pod#L545"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_env_var_value_from_pod`

```python
get_env_var_value_from_pod(
    pod: kubernetes.client.models.v1_pod.V1Pod,
    var_name: str
) → Union[str, NoneType]
```

Return the value of an environment variable of the Kubernetes PoD. 



**Args:**
 
 - <b>`pod`</b> (client.V1Pod):  A Kubernetes PoD. 
 - <b>`var_name`</b> (str):  The name of the environment variable. 



**Returns:**
 
 - <b>`Optional[str]`</b>:  The value of the environment variable. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/get_machine_api_object#L674"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_machine_api_object`

```python
get_machine_api_object(lab_hash: str, machine_name: str) → V1Pod
```

Return the Kubernetes PoD specified by lab_hash and machine_name. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. 



**Returns:**
 
 - <b>`client.V1Pod`</b>:  A Kubernets PoD. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/get_machine_info#L694"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_machine_info`

```python
get_machine_info(machine_name: str, lab_hash: str = None) → Dict[str, Any]
```

Return a dict containing the machine info. 



**Args:**
 
 - <b>`machine_name`</b> (str):  The name of a device 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, search only the devices in the corresponding scenario. 



**Returns:**
 
 - <b>`Dict[str, Any]`</b>:  A dict containing the machine info. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/get_machines_api_objects_by_filters#L645"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_machines_api_objects_by_filters`

```python
get_machines_api_objects_by_filters(
    lab_hash: str = None,
    machine_name: str = None
) → List[kubernetes.client.models.v1_pod.V1Pod]
```

Return the List of Kubernetes PoD. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the Kubernetes PoD in the scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified Kubernetes PoD of the scenario. 



**Returns:**
 
 - <b>`List[client.V1Pod]`</b>:  A list of Kubernetes PoDs. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/get_machines_info#L717"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.get_machines_info`

```python
get_machines_info(
    lab_hash: str,
    machine_name: str = None
) → Generator[Dict[str, Any], NoneType, NoneType]
```

Return a generator containing the info of the specified device. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of a network scenario. If specified, return all the devices in the scenario. 
 - <b>`machine_name`</b> (str):  The name of a device. If specified, return the specified container of the scenario. 



**Returns:**
 
 - <b>`Generator[Dict[str, Any], None, None]`</b>:  A generator containing the info of the specified device. 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/undeploy#L391"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.undeploy`

```python
undeploy(lab_hash: str, selected_machines: Optional[Set[str]] = None) → None
```

Undeploy all the running Kubernetes deployments and PoDs contained in the network scenario defined by the lab_hash. If selected_machines is not None, undeploy only the specified devices. 



**Args:**
 
 - <b>`lab_hash`</b> (str):  The hash of the network scenario to undeploy. 
 - <b>`selected_machines`</b> (Optional[Set[str]]):  If not None, undeploy only the specified devices. 



**Returns:**
 None 

---

<a href="../scripts/pydoc/Kathara/manager/kubernetes/KubernetesMachine/wipe#L429"><img align="right" style="float:right;" src="https://img.shields.io/badge/-source-cccccc?style=flat-square"></a>

### <kbd>method</kbd> `KubernetesMachine.wipe`

```python
wipe() → None
```

Undeploy all the running Kubernetes deployments and PoDs. 



**Returns:**
  None 




---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
