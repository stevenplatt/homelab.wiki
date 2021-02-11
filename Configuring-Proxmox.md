This guide assumes that a base image of Proxmox is already installed. Instructions for initial installation can be found on the [Proxmox website](https://pve.proxmox.com/wiki/Installation). 

# Creating an Ubuntu Server 20.04 LTS Machine Template Using Cloud-Init

Virtual machines within the Kubernetes clusters all run Ubuntu Server 20.04 LTS. Creating a machine template for this allow fast cloning to add additional virtual machine nodes to the Kubernetes cluster. Cloud-Init is used to create the image, as this accommodates adding a ssh public key that can be used later by Ansible for customizing the virtual machine for a specific role. 
