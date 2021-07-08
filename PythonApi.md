# Kathará Python API

Kathará provides also Python APIs, that allow you to interact with Kathará within Python apps. 

## Installation 
The latest stable version is [available on PyPI](https://pypi.org/project/kathara/). 

```
python3 -m pip install kathara
```

## Getting Started

To interact with Kathará, you first need to create a 
network scenario.

```python
from Kathara.model.Lab import Lab
from Kathara.manager.Kathara import Kathara

lab = Lab("kathara network scenario")
```

You can now create devices. 

```python
pc1 = lab.get_or_new_machine("pc1")
pc2 = lab.get_or_new_machine("pc2")
```

You can connect them. 

```python
lab.connect_machine_to_link(pc1.name, "A")
lab.connect_machine_to_link(pc2.name, "A")
```

Now you are ready to deploy the network scenario. 

```python
Kathara.get_instance().deploy_lab(lab)
```

You can check that the devices are up and running. 

```python
print(next(Kathara.get_instance().get_formatted_lab_info(lab.hash)))
```

This is the output. 

```
TIMESTAMP: 2021-07-08 12:34:46.974611

╔════════════════════════╦═════════╦═════════════╦═════════╦═══════╦═══════════════════╦═══════╦═══════════════╗
║ LAB HASH               ║ USER    ║ DEVICE NAME ║ STATUS  ║ CPU % ║ MEM USAGE / LIMIT ║ MEM % ║ NET I/O       ║
╠════════════════════════╬═════════╬═════════════╬═════════╬═══════╬═══════════════════╬═══════╬═══════════════╣
║ j7CX6Y6grTLV4tO63dCvXw ║ kathara ║ pc1         ║ running ║ 0.00% ║ 2.39 MB / 7.72 GB ║ 0.03% ║ 3.17 KB / 0 B ║
╠════════════════════════╬═════════╬═════════════╬═════════╬═══════╬═══════════════════╬═══════╬═══════════════╣
║ j7CX6Y6grTLV4tO63dCvXw ║ kathara ║ pc2         ║ running ║ 0.00% ║ 5.9 MB / 7.72 GB  ║ 0.07% ║ 3.4 KB / 0 B  ║
╚════════════════════════╩═════════╩═════════════╩═════════╩═══════╩═══════════════════╩═══════╩═══════════════╝
```

This is just an example of what you can do with Kathará Python API. 

For more information, see the [docs](PythonAPI/ApiDocs). 