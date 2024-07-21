This section shows how to build and install the popcorn-compiler toolchain for Dapper-compatible applications.

## Get compiler using Docker (highly recommended, ~15 min)
First, you need to install [docker](https://docs.docker.com/engine/install/). You can find the method to install docker on Ubuntu [here](https://docs.docker.com/engine/install/ubuntu/).

Next, you can directly use a pre-built docker [image](https://hub.docker.com/layers/xgwang9/popcorn-compiler/dapper/images/sha256-3f01cae511a55e0dc1b4b5eae39507a298995b41d8b9fd10aa540792a6577340?context=explore):
```
docker pull xgwang9/popcorn-compiler:dapper
```

Finally, you can build a test application using the docker image built from the 2nd step. Consider the application to be built is in `./app`, build the application with:
```
❯ ls ./app
Makefile test.c
❯ docker run --rm --user "$(id -u):$(id -g)" \
    -v $(pwd)/app:/code/app popcorn-compiler:dapper \
    make -C /code/app
make: Entering directory '/code/app'
 [MKDIR] build_aarch64/
 [CC] test.c
 [LD] build_aarch64/test_aarch64 (vanilla)
 [MKDIR] build_x86-64/
 [LD] build_x86-64/test_x86-64 (vanilla)
 [ALIGN] build_aarch64/aligned_linker_script_arm.x
 [LD] test_aarch64 (aligned)
 [ALIGN] build_x86-64/aligned_linker_script_x86.x
 [LD] test_x86-64 (aligned)
 [POST_PROCESS] test_aarch64 test_x86-64
make: Leaving directory '/code/app'
❯ ls ./app
build_aarch64  build_x86-64  Makefile  test_aarch64  test_aarch64.o  test.c  test_x86-64  test_x86_64.o
```

**Note**: The command runs a temporary Docker container, mounts the app directory from the current working directory to `/code/app` inside the container, and finally runs the `make -C /code/app` to build the application.

## Build the compiler docker image locally (for advanced users, ~25min)

You can also build the docker image locally. If you choose this approach, you need to use the `Dockerfile` for the `popcorn compiler`. Find the Dockerfile [here](https://raw.githubusercontent.com/ssrg-vt/popcorn-compiler/stack_pop/docker/Dockerfile), or download the entire popcorn-compiler repository as follows:
```
git clone -b stack_pop --single-branch https://github.com/ssrg-vt/popcorn-compiler.git
cd popcorn-compiler/docker
docker build -t popcorn-compiler:dapper .
```

## Build the compiler locally without using Docker (for more advanced users, ~40min)
Clone the popcorn compiler and check out the `stack_pop` [branch](https://github.com/ssrg-vt/popcorn-compiler/tree/stack_pop) locally. 

Install all the popcorn compiler prerequisites and run
```
python3 install_compiler.py --install-all
```
This will take a while and will build and install the popcorn-compiler toolchain required to build binaries that can be migrated on the Dapper environment. The toolchain will be installed under `/usr/local/stack_pop/`.

Create a soft link of the stack_pop directory and call it popcorn.
```
sudo ln -s /usr/local/stack_pop/ /usr/local/popcorn
```
This is necessary as we have configured the compiler name as popcorn, in the benchmark makefile recipes.