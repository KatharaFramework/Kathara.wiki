<!-- markdownlint-disable -->

# API Overview

- [`Kathara.Kathara`](Kathara.manager.Kathara#class-kathara): Facade class for interacting with Kathara. It is a proxy
  for the selected virtualization manager.
- [`DockerImage.DockerImage`](Kathara.manager.docker.DockerImage#class-dockerimage): Class responsible for interacting
  with Docker Images.
- [`DockerLink.DockerLink`](Kathara.manager.docker.DockerLink#class-dockerlink): The class responsible for deploying
  Kathara collision domains as Docker networks and interact with them.
- [`DockerMachine.DockerMachine`](Kathara.manager.docker.DockerMachine#class-dockermachine): The class responsible for
  deploying Kathara devices as Docker container and interact with them.
- [`DockerManager.DockerManager`](Kathara.manager.docker.DockerManager#class-dockermanager): The class responsible to
  interact between Kathara and the Docker APIs.
- [`DockerPlugin.DockerPlugin`](Kathara.manager.docker.DockerPlugin#class-dockerplugin): Class responsible for
  interacting with Docker Plugins.
- [`DockerTTYTerminal.DockerTTYTerminal`](Kathara.manager.docker.terminal.DockerTTYTerminal#class-dockerttyterminal)
- [`KubernetesConfig.KubernetesConfig`](Kathara.manager.kubernetes.KubernetesConfig#class-kubernetesconfig): Class
  responsible for loading Kubernetes configurations.
- [`KubernetesConfigMap.KubernetesConfigMap`](Kathara.manager.kubernetes.KubernetesConfigMap#class-kubernetesconfigmap):
  Class responsible for interacting with Kubernetes ConfigMap.
- [`KubernetesLink.KubernetesLink`](Kathara.manager.kubernetes.KubernetesLink#class-kuberneteslink): Class responsible
  for interacting with Kubernetes
- [`KubernetesMachine.KubernetesMachine`](Kathara.manager.kubernetes.KubernetesMachine#class-kubernetesmachine): Class
  responsible for managing Kathara devices representation in Kubernetes.
- [`KubernetesManager.KubernetesManager`](Kathara.manager.kubernetes.KubernetesManager#class-kubernetesmanager): Class
  responsible for interacting with Kubernetes API.
- [`KubernetesNamespace.KubernetesNamespace`](Kathara.manager.kubernetes.KubernetesNamespace#class-kubernetesnamespace):
  Class responsible for interacting with Kubernetes namespaces.
- [`KubernetesWSTerminal.KubernetesWSTerminal`](Kathara.manager.kubernetes.terminal.KubernetesWSTerminal#class-kuberneteswsterminal)
- [`ExternalLink.ExternalLink`](Kathara.model.ExternalLink#class-externallink): A Kathara external collision domain. It
  is used to create a collision domain attached to a host interface.
- [`Lab.Lab`](Kathara.model.Lab#class-lab): A Kathara network scenario, containing information about devices and
  collision domains.
- [`Link.Link`](Kathara.model.Link#class-link): A Kathara collision domain. Contains information about the collision
  domain and
- [`Machine.Machine`](Kathara.model.Machine#class-machine): A Kathara device. Contains information about the device and
  the API object to interact with the Manager.
- [`Setting.Setting`](Kathara.setting.Setting#class-setting): Class responsible for interacting with Kathara Settings.

