Kathará depends on Docker. If you already have it installed you can skip to the [installation steps](#installation-steps) section.
## Prerequisite
1. Install [Docker](https://www.docker.com/) from [here](https://hub.docker.com/editions/community/docker-ce-desktop-mac).

**Please note that Docker runs on MacOS inside virtual machine running Linux and managed by a proprietary hypervisor.**

## Installation Steps
You can install Kathará downloading a release package from GitHub or using homebrew.

### GitHub Release 
1. Download the setup file to a directory of your choice from a [Release](https://github.com/KatharaFramework/Kathara/releases).
2. Run the setup wizard and follow the instructions.
3. Remember to run Docker before using Kathará.

> **Note:** The Kathará app is not signed, so macOS may block it on first launch. You can allow it from **System Settings → Privacy & Security → “Open Anyway”**. For full instructions, see the official Apple guide: [https://support.apple.com/en-us/102445](https://support.apple.com/en-us/102445)

### Homebrew
To install Kathará from Homebrew type the following commands:
```bash
brew tap KatharaFramework/kathara
brew install --cask kathara
```

