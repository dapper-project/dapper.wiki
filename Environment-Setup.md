## VMs setting
We tested running Dapper on `Ubuntu 20.04`. This page demonstrates how to get an `x86-64` + `aarch64` emulated environment setup. It is very important that both `x86-64` and `aarch64` kernels are of the same version and have the same CGROUPs.

---

### Setup VMs using `Docker` (Recommended, ~20 minutes)
#### **Prerequisites:**

Install [docker](https://docs.docker.com/engine/install/), `docker compose`, and [run docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user).

#### **Step 1**. Clone the repository and download the pre-built QEMU VM images:
```
git clone https://github.com/dapper-project/dapper.git
cd dapper/docker
./setup_vm_images.sh -p
```
On success, you should be able to see:
```
... ...
Contents of x86 directory:
  Dockerfile
  start.sh
  x86.img
Contents of arm directory:
  Dockerfile
  arm.img
  start.sh
Setup complete. Images are stored in 'x86' and 'arm' directories.
```

#### **Step 2**. Build and run the Docker container:

```
docker compose up --build
```

#### **Step 3**. Access the VMs via SSH:

Access the x86 VM:
```
ssh dapper@localhost -p 2222
```

Access the arm VM:
```
ssh dapper@localhost -p 2223
```
The password of the VMs is `dapper`. 

#### **Notes:** (optional, but highly recommended)

1. Enabling KVM for Improved Performance:

If you are running `Dapper` on a physical machine with hardware virtualization support, you can enable KVM for better performance. To do so, uncomment the last line in `x86/start.sh` by modifying the `-enable-kvm` option as follows:

```
  ... ...
  -nographic \                                                                                       
  #-enable-kvm  -->  -enable-kvm
```
After making this change, rebuild and start the environment using:
```
docker compose up --build
```

2. Simplifying SSH Login:

To avoid entering a password every time you log in via SSH, you can generate an SSH key pair on your host machine and copy the public key to the VMs. Follow these steps:
```
# Generate an SSH key pair
ssh-keygen -t rsa -b 2048 -f ~/.ssh/id_rsa -N ""
```
Use the `ssh-copy-id` command to copy your public key to the VMs. You will be prompted to enter the password (default is `dapper`) once for each VM during this step.

```
# Copy the public key to the VM
ssh-copy-id -p 2222 dapper@localhost
ssh-copy-id -p 2223 dapper@localhost
```

---

### Setup VMs manually (For Expert, ~40 minutes)

You can also get vanilla Ubuntu cloud images from [here](https://cloud-images.ubuntu.com/releases/focal/release/) or use the following command to download the Ubuntu 20.04 VM images:
```
wget https://cloud-images.ubuntu.com/releases/focal/release/ubuntu-20.04-server-cloudimg-amd64.img
wget https://cloud-images.ubuntu.com/releases/focal/release/ubuntu-20.04-server-cloudimg-arm64.img
```

Install the QEMU emulator for `x86-64` and `aarch64` guests on an `x86-64` host:
```
sudo apt-get install -y qemu-system-x86-64
sudo apt-get install -y qemu-system-arm qemu-efi
```

Before launching VMs, you need to follow this [link](https://serverfault.com/a/940686) to set up the password for Ubuntu images.


Once the VM password is set, use the following command to run the `x86-64` VM:
```
sudo qemu-system-x86_64 \
-enable-kvm -cpu host -smp 2 -m 4096 -nographic \
-drive id=root,media=disk,file=focal-server-cloudimg-amd64.img \
-device e1000,netdev=net0 -netdev user,id=net0,hostfwd=tcp:127.0.0.1:2222-:22
```

Use the following command to launch the `aarch64` VM:
```
qemu-system-aarch64 \
-smp 2 -m 1024 -M virt -cpu cortex-a57 -nographic \
-bios /usr/share/qemu-efi-aarch64/QEMU_EFI.fd \
-device virtio-blk-device,drive=image -drive if=none,id=image,file=focal-server-cloudimg-arm64.img \
-device e1000,netdev=net0 -netdev user,id=net0,hostfwd=tcp:127.0.0.1:2223-:22
```
This hosts the `x86-64` and `aarch64` cloud images and forwards their SSH port to 2222 and 2223, respectively.

<!---
The following are the credentials for both the VMs:
user: root
password: ubuntu
--->

