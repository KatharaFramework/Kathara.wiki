<!-- markdownlint-disable -->

# API Overview

- [`Kathara.Kathara`](./Kathara.manager.Kathara.md#class-kathara): Facade class for interacting with Kathara. It is a proxy for the selected Manager.
- [`DockerImage.DockerImage`](./Kathara.manager.docker.DockerImage.md#class-dockerimage): Class responsible for interacting with Docker Images.
- [`DockerLink.DockerLink`](./Kathara.manager.docker.DockerLink.md#class-dockerlink): The class responsible for deploying Kathara collision domains as Docker networks and interact with them.
- [`DockerMachine.DockerMachine`](./Kathara.manager.docker.DockerMachine.md#class-dockermachine): The class responsible for deploying Kathara devices as Docker container and interact with them.
- [`DockerManager.DockerManager`](./Kathara.manager.docker.DockerManager.md#class-dockermanager): The class responsible to interact between Kathara and the Docker APIs.
- [`DockerPlugin.DockerPlugin`](./Kathara.manager.docker.DockerPlugin.md#class-dockerplugin): Class responsible for interacting with Docker Plugins.
- [`DockerLinkStats.DockerLinkStats`](./Kathara.manager.docker.stats.DockerLinkStats.md#class-dockerlinkstats): The class responsible to handle Docker Networks statistics.
- [`DockerMachineStats.DockerMachineStats`](./Kathara.manager.docker.stats.DockerMachineStats.md#class-dockermachinestats): The class responsible to handle Docker Machine statistics.
- [`KubernetesConfig.KubernetesConfig`](./Kathara.manager.kubernetes.KubernetesConfig.md#class-kubernetesconfig): Class responsible for loading Kubernetes configurations.
- [`KubernetesConfigMap.KubernetesConfigMap`](./Kathara.manager.kubernetes.KubernetesConfigMap.md#class-kubernetesconfigmap): Class responsible for interacting with Kubernetes ConfigMap.
- [`KubernetesLink.KubernetesLink`](./Kathara.manager.kubernetes.KubernetesLink.md#class-kuberneteslink): The class responsible for deploying Kathara collision domains as Kubernetes networks and interact with them.
- [`KubernetesMachine.KubernetesMachine`](./Kathara.manager.kubernetes.KubernetesMachine.md#class-kubernetesmachine): Class responsible for managing Kathara devices representation in Kubernetes.
- [`KubernetesManager.KubernetesManager`](./Kathara.manager.kubernetes.KubernetesManager.md#class-kubernetesmanager): Class responsible for interacting with Kubernetes API.
- [`KubernetesNamespace.KubernetesNamespace`](./Kathara.manager.kubernetes.KubernetesNamespace.md#class-kubernetesnamespace): Class responsible for interacting with Kubernetes namespaces.
- [`KubernetesLinkStats.KubernetesLinkStats`](./Kathara.manager.kubernetes.stats.KubernetesLinkStats.md#class-kuberneteslinkstats): The class responsible to handle Kubernetes Networks statistics.
- [`KubernetesMachineStats.KubernetesMachineStats`](./Kathara.manager.kubernetes.stats.KubernetesMachineStats.md#class-kubernetesmachinestats): The class responsible to handle Kubernetes Machine statistics.
- [`ExternalLink.ExternalLink`](./Kathara.model.ExternalLink.md#class-externallink): A Kathara external collision domain. It is used to create a collision domain attached to a host interface.
- [`Lab.Lab`](./Kathara.model.Lab.md#class-lab): A Kathara network scenario, containing information about devices and collision domains.
- [`Link.Link`](./Kathara.model.Link.md#class-link): A Kathara collision domain.
- [`Machine.Machine`](./Kathara.model.Machine.md#class-machine): A Kathara device.
- [`Setting.Setting`](./Kathara.setting.Setting.md#class-setting): Class responsible for interacting with Kathara Settings.
- [`DockerSettingsAddon.DockerSettingsAddon`](./Kathara.setting.addon.DockerSettingsAddon.md#class-dockersettingsaddon)
- [`KubernetesSettingsAddon.KubernetesSettingsAddon`](./Kathara.setting.addon.KubernetesSettingsAddon.md#class-kubernetessettingsaddon)
