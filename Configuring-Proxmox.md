This guide assumes that a base image of Proxmox is already installed. Instructions for initial installation can be found on the [Proxmox website](https://pve.proxmox.com/wiki/Installation). 

# Creating an Ubuntu Server 20.04 LTS Machine Template

Virtual machines within the Kubernetes clusters all run Ubuntu Server 20.04 LTS. Creating a machine template for this allow fast cloning to add additional virtual machine nodes to the Kubernetes cluster. Cloud-Init is used to create the image, as this accommodates adding a ssh public key that can be used later by Ansible for customizing the virtual machine for a specific role. 

`# download the image
wget https://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img

# create a new VM
qm create 9000 --memory 2048 --net0 virtio,bridge=vmbr0

# import the downloaded disk to local-lvm storage
qm importdisk 9000 bionic-server-cloudimg-amd64.img local-lvm

# finally attach the new disk to the VM as scsi drive
qm set 9000 --scsihw virtio-scsi-pci --scsi0 local-lvm:vm-9000-disk-1`

