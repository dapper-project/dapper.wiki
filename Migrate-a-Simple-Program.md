## Live Migrate a Program Cross Architectures (~20 minutes)

We provide a simple [`loop` program](https://github.com/dapper-project/dapper/blob/main/test/loop/loop.c) to demonstrate cross-architecture live process migration, along with pre-built binaries for you to try.

Since the VMs in the docker setup do not have dedicated IP addresses, we use the `ssh -t` to execute a program or command **remotely** with a pseudo-terminal (PTY). Follow these steps by first **opening two terminal windows on your host machine**:


#### Step 0: Pull the Latest Code and Set Up the `loop` Program on Both VMs
In **terminal 1**, run the following commands to pull the latest code and set up the `loop` program on both VMs:
```
ssh -p 2222 dapper@localhost -t "cd ~/dapper/; git pull origin main"
ssh -p 2223 dapper@localhost -t "cd ~/dapper/; git pull origin main"
ssh -p 2222 dapper@localhost -t "cd ~/dapper/test/loop; cp loop_x86-64 loop"
ssh -p 2223 dapper@localhost -t "cd ~/dapper/test/loop; cp loop_aarch64 loop"
```

#### Step 1: Remotely Start the `loop` Program on the `x86` VM
In **terminal 1**, execute:
```
ssh -p 2222 dapper@localhost -t "~/dapper/test/loop/loop"
```

This starts the `loop` program on the `x86` VM. You should see output like:
```
$ ssh -p 2222 dapper@localhost -t "~/dapper/test/loop/loop"
pid: 13068.
[1] Executing func1 on: x86_64
[1] Executing func2 on: x86_64
[2] Executing func1 on: x86_64
[2] Executing func2 on: x86_64
... ...
```
#### Step 2: Dump and Transform the Process
In **terminal 2**, execute:
```
ssh -p 2222 dapper@localhost -t "~/dapper/dump.sh loop"
```
This checkpoints the `loop` process and rewrites the process images into the `aarch64` folder under `/home/dapper`. Example output:
```
INFO  Thread 1 has id: 13068   at main (tracer.c:611) 
INFO  Binary path found: /home/dapper/dapper/test/loop/loop   at main (tracer.c:615)
... ...
INFO  Thread 13068: process suspended   at trace_thread (tracer.c:569) 
Dump process: 13068
Warn  (criu/files-reg.c:1510): Couldn't find the build-id note for file with fd 14
Transformed the process images.
```

#### Step 3: Copy Process Images to the `arm` VM
In **terminal 2**, copy the `aarch64` folder to the `arm` VM::
```
ssh -p 2222 dapper@localhost "tar -cf - -C /home/dapper/ aarch64" | ssh -p 2223 dapper@localhost "tar -xf - -C /home/dapper/"
```
The transformed process images will now be available under `/home/dapper/aarch64` on the `arm` VM.

At this point, the loop program terminates on the `x86` VM, and you will see this in **Terminal 1**:
```
... ...
[12] Executing func1 on: x86_64
[12] Executing func2 on: x86_64
Connection to localhost closed.
```

#### Step 4: Restore the Process on the `arm` VM
In **terminal 1**, restore the process on the `arm` VM:
```
ssh -p 2223 dapper@localhost -t "~/dapper/restore.sh ~/aarch64"
```
This restarts the `loop` program on the `arm` VM. You should see:
```
[13] Executing func1 on: aarch64
[13] Executing func2 on: aarch64
... ...
```

#### Step 5: Terminate the Process on the `arm` VM
In **terminal 1**, execute the following command to `kill` the `loop` process:
```
ssh -p 2223 dapper@localhost "sudo pkill -f loop"
```
