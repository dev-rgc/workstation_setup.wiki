Welcome to the workstation_setup wiki!


## SYSTEM UPDATE & UPGRADE
### LINUX DEBIAN-BASED(UBUNTU,POP_OS)
`sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y`  

_Note: For Red Hat/Fedora use `dnf`_

## GIT SETUP [[ref](https://git-scm.com/install/linux)/[docs](https://git-scm.com/docs)]
### Install Git  
`apt-get install git`   

### Config Git  
`git config set --global name value`  
`git config set --global email value`  

## DOCKER SETUP [[ref](https://docs.docker.com/desktop/setup/install/linux/debian/)]
### Install Docker Desktop
`sudo apt-get install ./docker-desktop-amd64.deb`  

_Note: At the end of the installation process, apt displays an error due to installing a downloaded package. You can ignore this error message._  
`N: Download is performed unsandboxed as root, as file '/home/user/Downloads/docker-desktop.deb' couldn't be accessed by user '_apt'. - pkgAcquire::Run (13: Permission denied)`

By default, Docker Desktop is installed at /opt/docker-desktop

### Launch Docker Desktop
`systemctl --user start docker-desktop`

## TERMINAL SETUP

## VS CODE SETUP
### DOWNLOAD & INSTALL VS CODE [[ref](https://code.visualstudio.com/download)]

## DEV ENVIRONMENT SETUP

## PYTHON SETUP
### Download Python [[here](https://www.python.org/downloads/)]
### Move Python to Bin
`sudo mv ~/Downloads/Python-3.14.3/Python-3.14.3/ /bin/`
### Add to Path
``

### NODE SETUP

### MONGO DB SETUP

### EXPRESS SETUP

### REACT SETUP

