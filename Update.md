# Linux 

## Debian-based
Update the package using the apt package manager:
```bash
sudo apt update
sudo apt install kathara
```

## Red-Hat-based
1. Download the [Latest Release](https://github.com/KatharaFramework/Kathara/releases).
2. Run the setup as explained in the [Installation Guide](https://github.com/KatharaFramework/Kathara/wiki/Linux#red-hat-based).

## Arch-based
### GitHub Release
If you installed Kathará from a GitHub release:
1. Download the [Latest Release](https://github.com/KatharaFramework/Kathara/releases).
2. Run the setup as explained in the [Installation Guide](https://github.com/KatharaFramework/Kathara/wiki/Linux#from-binary-file).

### AUR
If you installed Kathará from AUR, type this command:
```bash
sudo pacman -S kathara 
```

# Windows
1. Download the [Latest Release](https://github.com/KatharaFramework/Kathara/releases).
2. Run the setup as explained in the [Installation Guide](Windows).

# macOS
### GitHub Release
1. Download the [Latest Release](https://github.com/KatharaFramework/Kathara/releases).
2. Run the setup as explained in the [Installation Guide](Macos).

### Homebrew
If you installed Kathará from Homebrew, type this command:
```bash
brew upgrade --cask kathara
```

# Upgrading from the previous Kathará version (<2.0.0)
1. Completely uninstall Kathará
    * Run `$NETKIT_HOME/lwipe` to clean the installed version
    * Delete the environment variable `$NETKIT_HOME`
    * Delete the folder containing Kathará
2. Install the new version as explained in Installation Guide ([Linux](Linux), [Windows](Windows), [Mac](Macos)).