# Shell Internals

The command line is traditionally the way the user interacts with the operating system. Though less user friendly than the GUI, the CLI is more resource friendly and provides features that makes it is easy to rapidly complete tasks: command chaining, scripting, keyboard shortcuts, command completion.

We look into shell internals, particularly Bash, including customization, shell startup, scripting and one liners, common pitfals. We insist on efficient and effective use of shell functionality.

## Contents

* starting the shell, startup scripts
* prompt personalization
* shell (environment) variables
* internal / external commands
* shell shortcuts, libreadline
* locales
* subshells
* redirections
* here documents, here strings
* expansions
* process persistence, tmux, nohup

## Demos

shell startup

shell process creation, process execution from shell

shell processing of command line arguments, variables, special characters, redirections

foreground, background, terminal access

process termination in shell, Ctrl+d (close shell) vs. terminal close

daemonizing processes, persistent sessions

variables, environment variables, inheritance

subshells, shell scripting

## Tasks

### Call Tracing

Use `strace` to trace the `open` system call when running `ls` and `ls -l`. Notice what files are different. Why?

Use `strace` to connect to a running shell instance (you need the shell PID) and monitor the `execve` and `clone` system calls. Run some builtin command and some external commands and see the difference.

### Startup Scripts

Add a persistent alias configuration for `go` and `open` aliases running the command `xdg-open`.

Create a persistent prompt configuration on a prompt you like. Use the `PS1` environment variable. Create your prompt [here](http://ezprompt.net/).

Intall [grip]() using the command

    pip install --user grip

`grip` is installed in `/home/student/.local/bin`. Persistently add `/home/student/.local/bin` to `PATH`. Run `grip`.

### Signals, Detaching, Daemons

Start the `sleep 100` process in background. Close the shell (using `exit` or `logout` or `Ctrl+d`). What happened to the `sleep 100` process? Investigate from another shell.

Start the `sleep 100` process in background. Close the terminal emulator (using the GUI interface or `Shift+Ctrl+w`). What happened to the `sleep 100` process? Investigate from another shell.

Install the `bittorrent` package. The package comes with a `bttrack` program (Bittorrent tracker). Use `nohup` and `disown` to start the `bttrack` as a dettached / background process.

Run `tmux` and create three panes. In one pane run vim, in another one go to the `/etc/` folder and in another start an HTTP server using the command:

    python -m SimpleHTTPServer

Detach from the `tmux` session. Create a new `tmux` session named `bitorrent`. Create two panes, in one pane you start `bttrack`; in another you list all processes.

Detach from the `tmux` session named `bittorrent`. List all `tmux` sessions; attach and deattach to each of them.

### Subshells

Enter the `subshell/` directory and run the `list` and `exit` scripts. What's wrong? Why does it happen? How would you fix it?

### Shell Versions

Enter the `sh-bash/` folder and run the `avatar` script. What's wrong? Why does it happen?

### Fun Stuff

Check the contents of the `batman` script. Then start the script and send the appropriate signals to the script to make it print the string `go ahead make my day`.
