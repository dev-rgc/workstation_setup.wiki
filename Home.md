Welcome to the workstation_setup wiki!


## SYSTEM UPDATE & UPGRADE
### LINUX DEBIAN-BASED(UBUNTU,POP_OS)
```
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
```
_Note: For Red Hat/Fedora use `dnf`_

## TERMINAL SETUP
## Terminal Customization
### Installing ZSH
- Terminal:
- Install zsh 
```
sudo dnf install zsh -y
```
- Verify zsh
```
zsh --version
```
> Re-login account to take effect ~$ = bash | ~% = zsh
- Change shell
```
sudo chsh $USER
```
- Source: [Installing ZSH](https://github.com/ohmyzsh/ohmyzsh/wiki/Installing-ZSH)


### Installing oh my zsh (Note: Install git first)
- Terminal:
```
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```
> Reference: [https://github.com/ohmyzsh/ohmyzsh](https://ohmyz.sh/#install) [Documentation](https://github.com/ohmyzsh/ohmyzsh/wiki) [Auto Complete Plugins](https://gist.github.com/n1snt/454b879b8f0b7995740ae04c5fb5b7df) | re-open the terminal and type ps ax you will notice auto completion and suggestions


## GIT SETUP [[ref](https://git-scm.com/install/linux)/[docs](https://git-scm.com/docs)]
### Install Git  
```
apt-get install git
```   

### Config Git  
```
git config --global user.name value
git config --global user.email value
```

### Verify Git
```
git --version
git config --list
```






## VS CODE SETUP
### DOWNLOAD & INSTALL VS CODE [[ref](https://code.visualstudio.com/download)]

## DEV ENVIRONMENT SETUP
## DOCKER SETUP [[ref](https://docs.docker.com/desktop/setup/install/linux/debian/)]
### Install Docker Desktop
```
sudo apt-get install ./docker-desktop-amd64.deb
```

_Note: At the end of the installation process, apt displays an error due to installing a downloaded package. You can ignore this error message._  
`N: Download is performed unsandboxed as root, as file '/home/user/Downloads/docker-desktop.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)`

By default, Docker Desktop is installed at /opt/docker-desktop

### Launch Docker Desktop
```
systemctl --user start docker-desktop
```

### PYTHON SETUP
* python3 - On Linux distros like Fedora or Pop!_OS, the preinstalled python3 is used by the system.
> If you modify it or upgrade it manually, you can break system tools.  
> Example things that depend on system Python:  
> * dnf (on Fedora)
> * OS utilities
> * desktop tools
> * package managers
>
> So developers avoid touching system Python.

* pyenv - Keeps your dev python separate.
1. Install pyenv
```
curl https://pyenv.run | bash
```
2. Add to .bashrc or .zshrc
```
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
```
3. Install python (can install many version)
```
pyenv install 3.12
pyenv global 3.12
```
4. Verify
```
python --version
```
5. Switch python version
```
pyenv local 3.12
```
```
pyenv global 3.12
```
> What `pyenv global` actually does?
> A: Use Python 3.12 by default in my shell, but it does NOT replace the system Python.

* uv - is a super fast Python package manager and environment manager created by the company Astral.
Install uv
```
curl -Ls https://astral.sh/uv/install.sh | sh
```
Verify
```
uv --version
```

* venv - stands for VirtualEnvironment for Python.  
It’s a built-in tool that creates an isolated Python environment for a specific project so its packages don’t interfere with other projects or with your system Python.  

Create Project Environment
```
uv venv
```
Activate/Use
```
source .venv/bin/activate
```
Install Packages
```
uv pip install fastapi uvicorn
```


> Summary:  
> pyenv      → manage Python versions  
> uv         → install packages (fast pip)  
> venv       → isolate projects

### NODE SETUP

### MONGO DB SETUP

### EXPRESS SETUP

### REACT SETUP

