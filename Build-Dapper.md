## Prerequisite
You need to install the required package on **each node** (e.g., VMs) first. For detailed information, refer to the criu project [page](https://criu.org/Installation). Here is an example of the packages needed for Ubuntu 20.04:
```
sudo apt install -y libprotobuf-dev libprotobuf-c-dev protobuf-c-compiler protobuf-compiler python-protobuf \
    pkg-config libnl-3-dev libnet-dev libcap-dev libbsd-dev python3-pip cmake
```
Please also install the following Python packages:
```
python3 -m pip install pyelftools jsonpath-ng pyro4 psutil scp protobuf==3.20 capstone keystone keystone-engine
```
## Build Dapper
It's recommended to clone the Dapper code to the **_same location_** on each VM and build Dapper:
```
❯ pwd
/home/dapper/
❯ git clone https://github.com/dapper-project/dapper.git
❯ cd dapper; make
```
Or you can just pull the repo if you are using our pre-built VMs:
```
❯ pwd
/home/dapper/
❯ cd dapper; git pull origin main; make
```
After this step, you should have CRIU/CRIT binaries generated:
```
❯ find . -type f \( -name criu -o -name crit \)
./criu-3.15/crit/crit
./criu-3.15/criu/criu
❯ ls tools
attach_pid  debugger  tracer ...
```
## Update the vDSO Template
CRIU dumps vDSO pages within the `pages.img` file and verifies their magic values during restoration. If the vDSO in memory does not match the embedded value, restoration may fail.

To ensure compatibility, we recommend using the **Virtual Machines provided**. If you need to try different Linux kernels, update the vDSO templates as follows:

#### 1.	Update the vDSO Template on Each VM:
On each VM, execute:
```
./vdso/vdso.sh
```
This updates the vDSO template file:
- On the `x86` VM: `criu-3.15/lib/py/templates/x86_64_vdso.img.tmpl`
- On the `arm` VM: `criu-3.15/lib/py/templates/aarch64_vdso.img.tmpl`

#### 2.	Copy Templates for Cross-Architecture Migration:
- For process migration from `x86` to `arm`, copy `aarch64_vdso.img.tmpl` from the `arm` VM to the `x86` VM.
- For process migration from `arm` to `x86`, copy `x86_64_vdso.img.tmpl` from the `x86` VM to the `arm` VM.

This ensures the vDSO templates are correctly synchronized for successful cross-architecture process migration.
