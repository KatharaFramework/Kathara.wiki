<!-- markdownlint-disable -->

# API Overview


- [`EventDispatcher.EventDispatcher`](Kathara.event.EventDispatcher#class-eventdispatcher): Class implementing an event dispatcher for custom events.
- [`Kathara.Kathara`](Kathara.manager.Kathara#class-kathara): Facade class for interacting with Kathara. It is a proxy for the selected Manager.
- [`DockerImage.DockerImage`](Kathara.manager.docker.DockerImage#class-dockerimage): Class responsible for interacting with Docker Images.
- [`DockerLink.DockerLink`](Kathara.manager.docker.DockerLink#class-dockerlink): The class responsible for deploying Kathara collision domains as Docker networks and interact with them.
- [`DockerMachine.DockerMachine`](Kathara.manager.docker.DockerMachine#class-dockermachine): The class responsible for deploying Kathara devices as Docker container and interact with them.
- [`DockerManager.DockerManager`](Kathara.manager.docker.DockerManager#class-dockermanager): The class responsible to interact between Kathara and the Docker APIs.
- [`DockerPlugin.DockerPlugin`](Kathara.manager.docker.DockerPlugin#class-dockerplugin): Class responsible for interacting with Docker Plugins.
- [`DockerLinkStats.DockerLinkStats`](Kathara.manager.docker.stats.DockerLinkStats#class-dockerlinkstats): The class responsible to handle Docker Networks statistics.
- [`DockerMachineStats.DockerMachineStats`](Kathara.manager.docker.stats.DockerMachineStats#class-dockermachinestats): The class responsible to handle Docker Machine statistics.
- [`DockerTTYTerminal.DockerTTYTerminal`](Kathara.manager.docker.terminal.DockerTTYTerminal#class-dockerttyterminal)
- [`KubernetesConfig.KubernetesConfig`](Kathara.manager.kubernetes.KubernetesConfig#class-kubernetesconfig): Class responsible for loading Kubernetes configurations.
- [`KubernetesConfigMap.KubernetesConfigMap`](Kathara.manager.kubernetes.KubernetesConfigMap#class-kubernetesconfigmap): Class responsible for interacting with Kubernetes ConfigMap.
- [`KubernetesLink.KubernetesLink`](Kathara.manager.kubernetes.KubernetesLink#class-kuberneteslink): The class responsible for deploying Kathara collision domains as Kubernetes networks and interact with them.
- [`KubernetesMachine.KubernetesMachine`](Kathara.manager.kubernetes.KubernetesMachine#class-kubernetesmachine): Class responsible for managing Kathara devices representation in Kubernetes.
- [`KubernetesManager.KubernetesManager`](Kathara.manager.kubernetes.KubernetesManager#class-kubernetesmanager): Class responsible for interacting with Kubernetes API.
- [`KubernetesNamespace.KubernetesNamespace`](Kathara.manager.kubernetes.KubernetesNamespace#class-kubernetesnamespace): Class responsible for interacting with Kubernetes namespaces.
- [`KubernetesLinkStats.KubernetesLinkStats`](Kathara.manager.kubernetes.stats.KubernetesLinkStats#class-kuberneteslinkstats): The class responsible to handle Kubernetes Networks statistics.
- [`KubernetesMachineStats.KubernetesMachineStats`](Kathara.manager.kubernetes.stats.KubernetesMachineStats#class-kubernetesmachinestats): The class responsible to handle Kubernetes Machine statistics.
- [`KubernetesWSTerminal.KubernetesWSTerminal`](Kathara.manager.kubernetes.terminal.KubernetesWSTerminal#class-kuberneteswsterminal)
- [`ExternalLink.ExternalLink`](Kathara.model.ExternalLink#class-externallink): A Kathara external collision domain. It is used to create a collision domain attached to a host interface.
- [`Lab.Lab`](Kathara.model.Lab#class-lab): A Kathara network scenario, containing information about devices and collision domains.
- [`Link.Link`](Kathara.model.Link#class-link): A Kathara collision domain.
- [`Machine.Machine`](Kathara.model.Machine#class-machine): A Kathara device.
- [`Setting.Setting`](Kathara.setting.Setting#class-setting): Class responsible for interacting with Kathara Settings.
- [`DockerHubApi.DockerHubApi`](Kathara.webhooks.DockerHubApi#class-dockerhubapi)
- [`GitHubApi.GitHubApi`](Kathara.webhooks.GitHubApi#class-githubapi)

