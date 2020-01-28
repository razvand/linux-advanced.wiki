# Working with Files

Files are the most visibile part of the operating system. We use file to store configuration information, to store data and to store programs / applications. Files are structured in a hierarchical fashion called the file system.

In this section we into how files are internally managed, file permissions and special permission bits. We look into useful but uncommon file properties and operations.

## Contents

* file permissions
* special file permissions (setuid, setgid, sticky)
* access control
* I/O interface
* file descriptors, pipes, lsof
* links
* file truncation
* capabilities
* file limitations

## Demos

file descriptiors, lsof

file attributes, stat

access control, DAC, MAC, chmod, chown, POSIX ACL, capabilities

privilege escalation, setuid, capabilities, sudo

file contents, file size, truncation

file limitations, /etc/security/limits.conf

file system hierarchy, find, special device files (/dev/)

file system interface, local filesystems, remote filesystems, virtual filesystems

## Tasks

### File Information and Listing

Enter the `find/` subfolder. Let's first create a hierarchy using the command:

    tar xf etc.tar.gz

After the command above there will be an `etc/` folder. We use `find` to browse the `etc/` hierarchy.

Let's use the commands below to show certain entries:

    find etc/
    find etc/ -type f
    find etc/ -type f -name 'a*'
    find etc/ -type f -name 'a*.*'

**TODO**: List all symbolic entries in `etc/`. List all symbolic entries starting with `a`.

We can apply certain operations to a given files, such as the ones below:

    find etc/ -type f -exec stat -c "%s" {} \;
    find etc/ -type f -exec stat -c "%s,%n" {} \;
    find etc/ -type f -exec stat -c "%s,%n" {} \; | sort -n
    find etc/ -type f -exec stat -c "%s,%n" {} \; | sort -n | tail -10

**TODO**: Remove all symbolic entries in `etc/` starting with `a`.

We can select certain entries after permisions. For example, to list all files with execution permissions for all users, we use:

    find etc/ -type f -perm -111
    find etc/ -type f -perm -111 -exec ls -l {} \;

**TOOD**: Remove execution permissions for all above files.

We can select files after access time, such as:

    find etc/ -type f -mtime -25
    find etc/ -type f -newer etc/apt/trusted.gpg

**TODO**: List all files of size `0`. Then list all files with size greater than `20KB`. Use the `-size` option for the `find` command.

List the first 10 regular files in the `/etc` hierarchy (i.e. including files in folders, subfolders, subsubfolder) sorted by size.

### File Truncation

Create a 10GB file using truncation.

Create a 100MB file filled with zeroes.

### Users and Permissions

Create a group `leaders`. Create a folder named `team/` and add the `setgid` bit to it and change the group ownership to `leaders`. Create subfolders in the `team/` folder.

Create a user named `jeff`. Configure `/etc/security/limits.conf` to limit the maximum size of a file created by `jeff` to 10MB. Does it work for truncated files?

### Special Files

Use `mknod` to create a `my_random` special device file in the current folder that generates random data.

### Permission Challenges

Go to the `perm-setup` folder and run the `setup` script. Do not look at the script, just run it.

Find the contents of the `flag` file without using `sudo` or accessing the `root` account.

### Challenges

Enter the `graybox/` subfolder. Check the `graybox.c` file. Run the `graybox` executable and provide the correct flag. Do it in two ways.

Enter the `blackbox/` subfolder. Run the `blackbox` executable and provide the correct flag. Do it in two ways.
