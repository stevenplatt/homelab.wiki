Welcome to the Homelab network testbed wiki!

This guide assumes that a base image of Proxmox is already installed. Instructions for initial installation can be found on the [Proxmox website](https://pve.proxmox.com/wiki/Installation). 

## Download Required ISO Images
To deploy the Proxmox testbed environment, the following ISO images will be needed, and can be downloaded to Proxmox local storage using the commands below. 

1. Ubuntu Desktop 20.04 LTS: `wget https://releases.ubuntu.com/20.04/ubuntu-20.04.2.0-desktop-amd64.iso`

2. Ubuntu Server 20.04 LTS: `wget https://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img`

3. Fedora Workstation 33: `wget https://download.fedoraproject.org/pub/fedora/linux/releases/33/Workstation/x86_64/iso/Fedora-Workstation-Live-x86_64-33-1.2.iso`

4. Windows VirtIO Drivers: `wget https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`

## Create an Ubuntu Server Template Using Cloud-Init

Virtual machines within the Kubernetes clusters all run Ubuntu Server 20.04 LTS. Creating a machine template for this allow fast cloning to add additional virtual machine nodes to the Kubernetes cluster. Cloud-Init is used to create the image, as this accommodates adding a ssh public key that can be used later by Ansible for customizing the virtual machine for a specific role. 
