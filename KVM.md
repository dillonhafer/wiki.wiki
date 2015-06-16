## Creating a VM from an ISO

The simplest way to create a VM is to install from an ISO.

```
sudo virt-install \
  --connect qemu:///system \
  --name ender \
  --vcpus 2 \
  --ram 2048 \
  --disk ~/ender,size=30 \
  --cdrom ~/ubuntu-10.04.3-server-amd64.iso \
  --vnc \
  --os-type linux \
  --os-variant virtio26 \
  --noautoconsole
```

This will create and start a VM. A VNC server will be listening on localhost:5900 (or the first available port after that if other VM's are already running). Connect to the VNC server and install the OS normally.

Be sure to install acpid so the guest will do a graceful shutdown when the host is shutdown.

## Creating a VM via Script

A light-weight VM can be created by using the vmbuilder script. I believe it uses debbootstap in a chroot to set up a core install.

This would be the way to go if we wanted to create a lot of VM's, but I have found it simpler just to run through the normal install.

```
sudo vmbuilder kvm ubuntu \
  --suite lucid \
  --flavour virtual \
  --arch amd64 \
  --cpus 2 \
  --mem 1024 \
  -o \
  --libvirt qemu:///system \
  --ip 10.250.2.28 \
  --mask 255.255.0.0 \
  --net 10.250.0.0 \
  --bcast 10.250.255.255 \
  --gw 10.250.2.2 \
  --dns 10.250.2.254 \
  --user dhafer \
  --name 'Dillon Hafer' \
  --pass secret \
  --addpkg git-core \
  --addpkg etckeeper \
  --addpkg htop \
  --addpkg diakonos \
  --addpkg ack-grep \
  --addpkg tmux \
  --addpkg openssh-server \
  --addpkg acpid
```
