## Linux users
Update the package using the apt package manager:
1. `sudo apt update`
2. `sudo apt install kathara`, doing this you will upgrade only Kathará and not the whole OS

## Windows and MacOS users
1. Download the [Latest Release](https://github.com/KatharaFramework/Kathara/releases).
2. (usually optional) Run `kathara wipe -a` and `kathara wipe -s`.
3. Run the setup as explained in Installation Guide ([Windows](Windows), [Mac](Macos)).

# Upgrading from the previous Kathará version (<2.0.0)
1. Completely uninstall Kathará
    * Run `$NETKIT_HOME/lwipe` to clean the installed version
    * Delete the environment variable `$NETKIT_HOME`
    * Delete the folder containing Kathará
2. Install the new version as explained in Installation Guide ([Linux](Linux), [Windows](Windows), [Mac](Macos)).