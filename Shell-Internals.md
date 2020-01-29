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

TODO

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

Install the `bittorrent` package. The package comes with a `bttrack` program (Bittorrent tracker). Use `nohup` and `disown` to start the `bttrack` as a dettached / background process.

Run `tmux` and create three panes. In one pane run vim, in another one go to the `/etc/` folder and in another start an HTTP server using the command:

    python -m SimpleHTTPServer

Detach from the `tmux` session. Create a new `tmux` session named `bitorrent`. Create two panes, in one pane you start `bttrack`; in another you list all processes.

Detach from the `tmux` session named `bittorrent`. List all `tmux` sessions; attach and deattach to each of them.
