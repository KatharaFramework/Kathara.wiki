<!-- markdownlint-disable -->

# API Overview

## Classes

- [`EventDispatcher.EventDispatcher`](Kathara.event.EventDispatcher#class-eventdispatcher): Class implementing an event dispatcher for custom events.
- [`IManager.IManager`](Kathara.foundation.manager.IManager#class-imanager): Interface to be implemented in the virtualization managers
- [`IExecStream.IExecStream`](Kathara.foundation.manager.exec_stream.IExecStream#class-iexecstream): Interface for handling the commands stream exec
- [`ILinkStats.ILinkStats`](Kathara.foundation.manager.stats.ILinkStats#class-ilinkstats): Interface for handling the statistics of deployed collision domains
- [`IMachineStats.IMachineStats`](Kathara.foundation.manager.stats.IMachineStats#class-imachinestats): Interface for handling the statistics of deployed devices
- [`UnixConsoleAdapter.UnixConsoleAdapter`](Kathara.foundation.manager.terminal.console.UnixConsoleAdapter#class-unixconsoleadapter): Unix-specific console adapter.
- [`WindowsConsoleAdapter.COORD`](Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter#class-coord): ctypes mapping of Win32 COORD structure (X, Y).
- [`WindowsConsoleAdapter.EVENT_UNION`](Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter#class-event_union): ctypes union mapping the Win32 INPUT_RECORD.Event union.
- [`WindowsConsoleAdapter.INPUT_RECORD`](Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter#class-input_record): ctypes mapping of Win32 INPUT_RECORD structure.
- [`WindowsConsoleAdapter.KEY_EVENT_RECORD`](Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter#class-key_event_record): ctypes mapping of Win32 KEY_EVENT_RECORD structure.
- [`WindowsConsoleAdapter.WINDOW_BUFFER_SIZE_RECORD`](Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter#class-window_buffer_size_record): ctypes mapping of Win32 WINDOW_BUFFER_SIZE_RECORD structure.
- [`WindowsConsoleAdapter.WindowsConsoleAdapter`](Kathara.foundation.manager.terminal.console.WindowsConsoleAdapter#class-windowsconsoleadapter): Windows-specific console adapter.
- [`IConsoleAdapter.IConsoleAdapter`](Kathara.foundation.manager.terminal.core.IConsoleAdapter#class-iconsoleadapter): Interface for a platform console adapter. Implementations provide the glue between a manager event loop
- [`ITerminalSession.ITerminalSession`](Kathara.foundation.manager.terminal.core.ITerminalSession#class-iterminalsession): Abstract interface representing an interactive terminal session.
- [`TerminalRunner.TerminalRunner`](Kathara.foundation.manager.terminal.core.TerminalRunner#class-terminalrunner): Bridge class between a console adapter and a terminal session.
- [`FilesystemMixin.FilesystemMixin`](Kathara.foundation.model.FilesystemMixin#class-filesystemmixin): Abstraction to manage filesystems of devices and network scenarios.
- [`LabFilesystemMixin.LabFilesystemMixin`](Kathara.foundation.model.LabFilesystemMixin#class-labfilesystemmixin): Abstraction to manage filesystems of network scenarios.
- [`Kathara.Kathara`](Kathara.manager.Kathara#class-kathara): Facade class for interacting with Kathara. It is a proxy for the selected Manager.
- [`DockerImage.DockerImage`](Kathara.manager.docker.DockerImage#class-dockerimage): Class responsible for interacting with Docker Images.
- [`DockerLink.DockerLink`](Kathara.manager.docker.DockerLink#class-dockerlink): The class responsible for deploying Kathara collision domains as Docker networks and interact with them.
- [`DockerMachine.DockerMachine`](Kathara.manager.docker.DockerMachine#class-dockermachine): The class responsible for deploying Kathara devices as Docker container and interact with them.
- [`DockerManager.DockerManager`](Kathara.manager.docker.DockerManager#class-dockermanager): The class responsible to interact between Kathara and the Docker APIs.
- [`DockerPlugin.DockerPlugin`](Kathara.manager.docker.DockerPlugin#class-dockerplugin): Class responsible for interacting with Docker Plugins.
- [`DockerExecStream.DockerExecStream`](Kathara.manager.docker.exec_stream.DockerExecStream#class-dockerexecstream): Docker-specific class for handling the commands stream exec.
- [`DockerLinkStats.DockerLinkStats`](Kathara.manager.docker.stats.DockerLinkStats#class-dockerlinkstats): The class responsible to handle Docker Networks statistics.
- [`DockerMachineStats.DockerMachineStats`](Kathara.manager.docker.stats.DockerMachineStats#class-dockermachinestats): The class responsible to handle Docker Machine statistics.
- [`DockerTTYTerminalSession.DockerTTYTerminalSession`](Kathara.manager.docker.terminal.session.DockerTTYTerminalSession#class-dockerttyterminalsession)
- [`KubernetesConfig.KubernetesConfig`](Kathara.manager.kubernetes.KubernetesConfig#class-kubernetesconfig): Class responsible for loading Kubernetes configurations.
- [`KubernetesConfigMap.KubernetesConfigMap`](Kathara.manager.kubernetes.KubernetesConfigMap#class-kubernetesconfigmap): Class responsible for interacting with Kubernetes ConfigMap.
- [`KubernetesLink.KubernetesLink`](Kathara.manager.kubernetes.KubernetesLink#class-kuberneteslink): The class responsible for deploying Kathara collision domains as Kubernetes networks and interact with them.
- [`KubernetesMachine.KubernetesMachine`](Kathara.manager.kubernetes.KubernetesMachine#class-kubernetesmachine): Class responsible for managing Kathara devices representation in Kubernetes.
- [`KubernetesManager.KubernetesManager`](Kathara.manager.kubernetes.KubernetesManager#class-kubernetesmanager): Class responsible for interacting with Kubernetes API.
- [`KubernetesNamespace.KubernetesNamespace`](Kathara.manager.kubernetes.KubernetesNamespace#class-kubernetesnamespace): Class responsible for interacting with Kubernetes namespaces.
- [`KubernetesSecret.KubernetesSecret`](Kathara.manager.kubernetes.KubernetesSecret#class-kubernetessecret): Class responsible for interacting with Kubernetes secrets.
- [`KubernetesExecStream.KubernetesExecStream`](Kathara.manager.kubernetes.exec_stream.KubernetesExecStream#class-kubernetesexecstream): Kubernetes-specific class for handling the commands stream exec.
- [`KubernetesLinkStats.KubernetesLinkStats`](Kathara.manager.kubernetes.stats.KubernetesLinkStats#class-kuberneteslinkstats): The class responsible to handle Kubernetes Networks statistics.
- [`KubernetesMachineStats.KubernetesMachineStats`](Kathara.manager.kubernetes.stats.KubernetesMachineStats#class-kubernetesmachinestats): The class responsible to handle Kubernetes Machine statistics.
- [`KubernetesWSTerminalSession.KubernetesWSTerminalSession`](Kathara.manager.kubernetes.terminal.session.KubernetesWSTerminalSession#class-kuberneteswsterminalsession)
- [`ExternalLink.ExternalLink`](Kathara.model.ExternalLink#class-externallink): A Kathara external collision domain. It is used to create a collision domain attached to a host interface.
- [`Interface.Interface`](Kathara.model.Interface#class-interface): Interface object associated to a Machine network interface.
- [`Lab.Lab`](Kathara.model.Lab#class-lab): A Kathara network scenario, containing information about devices and collision domains.
- [`Link.Link`](Kathara.model.Link#class-link): A Kathara collision domain.
- [`Machine.Machine`](Kathara.model.Machine#class-machine): A Kathara device.
- [`Networking.Networking`](Kathara.os.Networking#class-networking): Class responsible for managing ExternalLink objects attaching Kathara collision domain to host interfaces.
- [`DepParser.DepParser`](Kathara.parser.netkit.DepParser#class-depparser): Class responsible for parsing the lab.dep file.
- [`ExtParser.ExtParser`](Kathara.parser.netkit.ExtParser#class-extparser): Class responsible for parsing lab.ext file.
- [`FolderParser.FolderParser`](Kathara.parser.netkit.FolderParser#class-folderparser): Class responsible for parsing the folder in the network scenario directory.
- [`LabParser.LabParser`](Kathara.parser.netkit.LabParser#class-labparser): Class responsible for parsing the lab.conf file.
- [`OptionParser.OptionParser`](Kathara.parser.netkit.OptionParser#class-optionparser): Class responsible for parsing the network scenario options from CLI.
- [`Setting.Setting`](Kathara.setting.Setting#class-setting): Class responsible for interacting with Kathara Settings.
- [`types.SharedCollisionDomainsOption`](Kathara.types#class-sharedcollisiondomainsoption): Enum representing options for shared collision domains option.

## Functions

- [`decorators.privileged`](Kathara.decorators#function-privileged): Decorator function to execute a method with proper privileges. They are then dropped when method is executed.
- [`UnixConsoleAdapter.get_terminal_size_unix`](Kathara.foundation.manager.terminal.console.UnixConsoleAdapter#function-get_terminal_size_unix): Get the current terminal size (Unix).
- [`DockerManager.check_docker_status`](Kathara.manager.docker.DockerManager#function-check_docker_status): Decorator function to check if Docker daemon is running properly.
- [`strings.formatted_strings`](Kathara.strings#function-formatted_strings)
- [`utils.check_directory_permissions`](Kathara.utils#function-check_directory_permissions): Check directory permissions across different platforms.
- [`utils.check_python_version`](Kathara.utils#function-check_python_version)
- [`utils.check_required_single_not_none_var`](Kathara.utils#function-check_required_single_not_none_var)
- [`utils.check_single_not_none_var`](Kathara.utils#function-check_single_not_none_var)
- [`utils.chunk_list`](Kathara.utils#function-chunk_list)
- [`utils.class_for_name`](Kathara.utils#function-class_for_name)
- [`utils.convert_win_2_linux`](Kathara.utils#function-convert_win_2_linux)
- [`utils.exec_by_platform`](Kathara.utils#function-exec_by_platform)
- [`utils.generate_urlsafe_hash`](Kathara.utils#function-generate_urlsafe_hash)
- [`utils.get_absolute_path`](Kathara.utils#function-get_absolute_path)
- [`utils.get_architecture`](Kathara.utils#function-get_architecture)
- [`utils.get_current_user_home`](Kathara.utils#function-get_current_user_home)
- [`utils.get_current_user_info`](Kathara.utils#function-get_current_user_info)
- [`utils.get_current_user_name`](Kathara.utils#function-get_current_user_name)
- [`utils.get_current_user_uid_gid`](Kathara.utils#function-get_current_user_uid_gid)
- [`utils.get_executable_path`](Kathara.utils#function-get_executable_path)
- [`utils.get_pool_size`](Kathara.utils#function-get_pool_size)
- [`utils.human_readable_bytes`](Kathara.utils#function-human_readable_bytes)
- [`utils.import_pywintypes`](Kathara.utils#function-import_pywintypes)
- [`utils.is_admin`](Kathara.utils#function-is_admin)
- [`utils.is_platform`](Kathara.utils#function-is_platform)
- [`utils.is_wsl_platform`](Kathara.utils#function-is_wsl_platform)
- [`utils.list_chunks`](Kathara.utils#function-list_chunks)
- [`utils.pack_file_for_tar`](Kathara.utils#function-pack_file_for_tar)
- [`utils.pack_files_for_tar`](Kathara.utils#function-pack_files_for_tar)
- [`utils.parse_cd_mac_address`](Kathara.utils#function-parse_cd_mac_address)
- [`utils.parse_docker_engine_version`](Kathara.utils#function-parse_docker_engine_version)
- [`utils.pywintypes_import_stub`](Kathara.utils#function-pywintypes_import_stub): Stub module of pywintypes for Unix systems (so it won't raise any `module not found` exception).
- [`utils.pywintypes_import_win`](Kathara.utils#function-pywintypes_import_win)
- [`utils.re_search_fail`](Kathara.utils#function-re_search_fail)
- [`utils.slug`](Kathara.utils#function-slug)
- [`utils.wait_user_input_linux`](Kathara.utils#function-wait_user_input_linux): Non-blocking input function for Linux and macOS.
- [`utils.wait_user_input_windows`](Kathara.utils#function-wait_user_input_windows): Return True if an Enter keypress is waiting to be read. Only for Windows.


---

_This file was automatically generated via [lazydocs](https://github.com/ml-tooling/lazydocs)._
