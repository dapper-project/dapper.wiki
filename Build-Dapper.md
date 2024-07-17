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
/home/ubuntu/
❯ git clone https://github.com/dapper-project/dapper.git
❯ cd dapper; make
```
After this step, you should have CRIU/CRIT binaries generated:
```
❯ find . -type f \( -name criu -o -name crit \)
./criu-3.15/crit/crit
./criu-3.15/criu/criu
❯ ls tools
attach_pid  debugger  tracer ...
```
