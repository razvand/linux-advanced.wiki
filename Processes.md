# Processes

Almost every action happenning in an operating system is (part of) a process. A process is the abstraction of activity in the operating system: it gets created from a program / executable that stores the action action, it uses computing resources (memory, CPU, I/O) and ends up with a result.

We focus on process startup, process resource consumption (investigating and limitation) and process monitoring for the well being of the system.

## Contents

* TODO

## Demos

TODO

## Tasks

### Process Information

List all processes belonging to the `student` user. List all processes whose parent process ID is `1`. Then use `pgrep` (not `ps`) to get the PIDs for these processes.

List all processes **not** belonging to the `student` user. Print the PID, complete command, PPID, CPU running time, phyisical memory (RSS - _resident set size_). Sort these processes by RSS.

Run `top`, `htop` and `iotop` to monitor process I/O actions in the system.

Use the commands `iostat`, `pidstat`, `vmstat`, `mpstat` to monitor (once every 5 seconds) system processes and their activity.

Use `strace` to see which files from `/proc` are opened, respectively, by `lsof`, `pmap` and `free`.

### Processes and Executables

We can use `chroot` to isolate a process in a given filesystem.

Create a C source code file named `hello.c` and compile it:

```
gcc -static -o hello-static hello.c
gcc -o hello hello.c
```

Create a `jail` folder, copy the files in there:
```
mkdir jail
cp hello-static hello jail/
```

Now try running both of them using chroot:
```
sudo chroot jail/ /hello-static
sudo chroot jail/ /hello
```

Make the last command work. You have to copy all dynamic libraries full path in the chroot environment. See documentation [here](https://www.geeksforgeeks.org/chroot-command-in-linux-with-examples/).

Run the `netstat` command inside a chroot environment.

### Scheduling, Measurements

Use `/usr/bin/time -v` to get information about running the two commands below (yes, the same command running twice):

    find /usr
    find /usr

Do the same thing for the commands:

    find /usr
    find /usr > /dev/null

Explain the differences.

Access the `yield/` folder. See the `yield.c` and the `run-many` files. Use `make` to compile the C source code. Then run the `run-many` script with different arguments:

    ./run-many 1
    ./run-many 2
    ./run-many 3
    ./run-many 4
    ./run-many 5

Explain the results.

Access the `nice/` folder. See the `cpu.c` and the `start-all` files. Use `make` to compile the C source code. Then run the `start-all` script. Explain the results.

### Limitations

Create a program that allocates `1024` bytes in an infinite loop and compile it for 32 bits:
```
gcc -m32 -o malloc malloc.
```

What is the amount of memory allocated?

### Challenge

Find the flag by running the `black-hole/black-hole` executable.
