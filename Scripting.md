# Scripting

When using a system we do repetitive tasks. We want to shorten the time taken for executing these tasks or, ideally, automate them altogether. Automation is often done via (shell) scripting. A shell script is a collection of command and shell features tied together to get you to a given outcome.

We look into best practices and common uses of specific commands for automation and text filtering. We use them to build one-liners and full fledged shell scripts.

If you haven't done this already, clone the repository:
```
git clone https://github.com/razvand/linux-advanced
```
and enter the `07-scripting/` folder:
```
cd linux-advanced/07-script/
```
This is where all support files are located.

## Demos and Concepts

Enter the `00-basics/` subfolder in the repository. It contains the `students.csv` and `students.txt` files:

```
.../linux-advanced/07-scripting$ cd 00-basics/
.../linux-advanced/07-scripting/00-basics$ ls
students.csv  students.txt
```

### Regular Expressions

Regular expressions are used to search / select only certain parts in text files or text input. We say we do regular expression (regex) matching. Matching is usually done for each line of text. In a regulare expression, certain characters posses a special role, such as below:

| Construct | Regex Effect |
|----------|----------------------------|
| `^` | start of line |
| `$` | end of line |
| `.` | any character |
| `*` | previous expression, any number of times, possibly never |
| `+` | previous expression, any number of times, at least once |
| `[ajt]` | any character in the set `a`, `j`, `t` |
| `[^ajt]` | any character **except** for the `a`, `j`, `t` characters |
| `\|` | previous expression **or** next expression (one of the two) |
| `?` | previous expression once or never |

[Here](http://regexr.com/) is an online tool for interactive view of the effect of regexes. Use it to get a better grip of regular expressions.

#### Regular Expressions vs Globbing

|  Construct  |  RegExp  |  Glob  |
|-------------|----------|--------|
|  `.` |  any character  |  `.` character |
|  `.*` |  any ccharacter any times, possibly never |  anything starting with `.`  |
|  `?` |  previous expression once or never |  any character |
|  `a+` |  `a` character any number of times, at least once |  `a` character followed by a `+`  |

#### Regular Expressions and Grep

In the session folder there is a file named `students.txt` that we use as a support file. It stores a list of students with their names (first column), group (second column), and grades (final grade - third column, exam grade - fourth column, practice grade - fifth column); fields are separate by the Tab character.

We use `grep` to search (and select) certain lines in the `students.txt` file. `grep` uses regular expressions. To selecte students whose name has `z` letter, we use:
```
$ grep 'z' students.txt
GHECENCO F. Răzvan	312CC	8	8.75	4.67
MARIN N. Răzvan	312CC	5	3.5	4.2
```

**It is advised that the argument passed as a regular expression to the `grep` command be placed under single quotes `'` for escaping. This way, characters in the regular expression will be passed in their intended form to the `grep` process, and not be interpreted by the shell.**

In the run above we only match `z` but not `Z` (capital). To select students whose name has either a `z` or a `Z` in their name we use the `[zZ]` regular expression:
```
$ grep '[zZ]' students.txt
PAJARCU Z.P. Raul-Constantin	312CC	2	0.5	1.7
GHECENCO F. Răzvan	312CC	8	8.75	4.67
MARIN N. Răzvan	312CC	5	3.5	4.2
ZINCULESCU C. Marius-Valentin	313CC	7	4.75	5.7
```
The `[zZ]` regular expression matches the set of character with both `z` and `Z` in it. This way we have two new lines in the output: one with the string `ZINCULESCU` another one with sthe string `Z.P.`, both using `Z` (capital).

If we want to select students whose surname starts with letter `F`, we use the `^F` regular expression:
```
$ grep '^F' students.txt
FLOREA N. Monica-Andreea	313CC	9	7.5	8.5
FULGER P. Alexandru-Gabriel	315CC	7	4.25	5
```

If we want to select students whose first name starts with letter `F`, we need a different approach. We can see from the text that the first name is preceeded by either a space (*blank* character or the minus (`-`) character. We will use the `[ -]F` regex that matches either blank or minus followed by `F`:
```
$ grep '[ -]F' students.txt
ONEA I. Flavia-Katilina	311CC	7	6.5	4.33
PLEȘEA Fl. Alexandru	311CC	9	9.25	7.9
GHECENCO F. Răzvan	312CC	8	8.75	4.67
EPURE P. Andi-Florin	314CC	8	9.5	3.67
NEACȘU C. Florin-Mărgărit	314CC	10	9	9
COSTEA I. Florin Traian	315CC	4	3.5	3.7
CHIȚESCU E. Bogdan-Florentin	315CC	9	7.75	6.89
```

It also matches the `Fl.` string and the `F.` string, the initials. We also now that first name uses only small letters and **does not** end in a dot (`.`). So we extend the regex to `[ -]F[a-z]+[^\.]`. The regex matches a string that:
  * starts with either blank or minus (the set `[ -]`)
  * it is followed by `F`
  * it is followed by small letters (the set `[a-z]`)
  * small letters may occur multiple times, at least once (using the `+` character)
  * continue with any character different than dot (`.`) (using the `[^\.]` construct). We use backslash (`\`) to escape the dot (`.`) character; otherwise it would have meant *any character*

**In *basic regular expressions*, certain characters lose their special role by default. It's the case of the `+` character; this is also the case for the `?`, `{`, `(`, `)` and `|` characters. To retain their special roles, these characters have to be preceeded by backslash (`\`): `\+`, `\?`, `\{`, `\(`, `\)` and `\|`. This is mentioned in the manual page of the `grep` command. Look for the `Basic vs Extended` string.**

Finally, the command to select students whose first name starts with letter `F` is:
```
$ grep '[ -]F[a-z]\+[^\.]' students.txt
ONEA I. Flavia-Katilina	311CC	7	6.5	4.33
EPURE P. Andi-Florin	314CC	8	9.5	3.67
NEACȘU C. Florin-Mărgărit	314CC	10	9	9
COSTEA I. Florin Traian	315CC	4	3.5	3.7
CHIȚESCU E. Bogdan-Florentin	315CC	9	7.75	6.89
```

**If we would have wanted to match a letter we would have used the `[a-zA-Z]` construct. If we would have wanted to match a letter or a digit we would have used the `[a-zA-Z0-9]` construct.**

### tr & sed

The `tr` tool is used for transliteration, removing and manipulating characters provided as input.

The `sed` tool is a *stream editor*, used to transform strings from the input. `sed` uses regular expressions. We call `sed` a more advanced (and more featureful) version of `tr`.

Both `tr` and `sed` are used to replace the comma character (`,`) with the Tab character in the `students.csv` file:

```
$ cat students.csv | tr , "\t" > students.out
$ cat students.out
VLĂDUȚU I. Liviu-Alexandru	311CC	6	3.5	5.22
GEORGIU V. Alexandra-Maria	311CC	10	10	9.67
PĂUNOIU N. Gabriel	311CC	7	6.5	3.5
BĂCÎRCEA A. Andrei	311CC	7	5.5	4.44
[...]

$ sed 's/,/\t/g' students.csv > students.out
$ cat students.out
VLĂDUȚU I. Liviu-Alexandru	311CC	6	3.5	5.22
GEORGIU V. Alexandra-Maria	311CC	10	10	9.67
PĂUNOIU N. Gabriel	311CC	7	6.5	3.5
BĂCÎRCEA A. Andrei	311CC	7	5.5	4.44
[...]
```

The two commands above do the same thing. However, `tr` cannot be used to replace a string with another string. In the sample command below, `1` is transliterated to `2`, `C` into `A` and so on:
```
$ cat students.csv | tr "311CC" "312CA" > students.out
$ cat students.out
VLĂDUȚU I. Liviu-Alexandru,322AA,6,3.5,5.22
GEORGIU V. Alexandra-Maria,322AA,20,20,9.67
PĂUNOIU N. Gabriel,322AA,7,6.5,3.5
BĂAÎRAEA A. Andrei,322AA,7,5.5,4.44
[...]
```

`sed` is able to do string-level replacement:
```
$ sed "s/311CC/312CA/g" students.csv > students.out
$ cat students.out
VLĂDUȚU I. Liviu-Alexandru,312CA,6,3.5,5.22
GEORGIU V. Alexandra-Maria,312CA,10,10,9.67
PĂUNOIU N. Gabriel,312CA,7,6.5,3.5
BĂCÎRCEA A. Andrei,312CA,7,5.5,4.44
[...]
```

### cut & awk

We can use `cut` to select coloumns from a table-like input:
```
$ cat /etc/passwd | cut -d':' -f1,6 | head -3
root:/root
daemon:/usr/sbin
bin:/bin
```

[awk](https://linux.die.net/man/1/awk) is able to do what **cut** does, and much more. For example, `awk` can use a regular expression as field separator, while `cut` can only use a single character:
```
$ netstat -i
Kernel Interface table
Iface   MTU Met   RX-OK RX-ERR RX-DRP RX-OVR    TX-OK TX-ERR TX-DRP TX-OVR Flg
eth0       1500 0      1955      0      0 0           521      0      0      0 BMRU
lo        65536 0       359      0      0 0           359      0      0      0 LRU

$ netstat -i | cut -d' ' -f1,2
Kernel Interface
Iface
eth0
lo

$ netstat -i | awk -F' *' '{print $1,$2,$4}'
Kernel Interface
Iface MTU RX-OK
eth0 1500 2029
lo 65536 359
```

**[AWK](https://en.wikipedia.org/wiki/AWK) is considered a programming language useful for processing text. There are complex awk scripts similar to C programs.**

### sort & uniq

If we wish to sort students by their names we use `sort`:
```
$ sort students.csv
ALECU C. Ionuț-Gabriel,312CC,7,4.5,6.4
ASĂVOAEI P. Cătălin,315CC,8,6.75,7
BĂCÎRCEA A. Andrei,311CC,7,5.5,4.44
BADEA P. Bogdan,314CC,4,2.75,1.56
[...]
```

Often used options of `sort` are:
  * `-t` for the field separator
  * `-k` for the index, key id or column id we use for sorting
  * `n` for numerical sorting (by default, sorting is literal)
  * `-r` reverse sorting (by default it's ascending)

We want to sort numerically, descending, by the final grade (third column) and then sort by group (so all `10` grades will be at the beginning, but sorted by their groups). We will use the comma separator (`,`):
```
$ sort -t ',' -k 3,3nr -k 2,2 students.csv
GEORGIU V. Alexandra-Maria,311CC,10,10,9.67
MUȘATESCU V. Alexandru-Petrișor,311CC,10,8.5,9
RADU L. Alina,311CC,10,10,7.89
GONDOȘ I. Gabriel,312CC,10,9,7.33
[...]
```

In case of duplicate lines we can use the `uniq` tool together with `sort`; `uniq` removes duplicates. If we add a duplicate line in the `students.csv` file:
```
VLĂDUȚU I. Liviu-Alexandru,311CC,6,3.5,5.22
GEORGIU V. Alexandra-Maria,311CC,10,10,9.67
[...]
VLĂDUȚU I. Liviu-Alexandru,311CC,6,3.5,5.22
BENE D. Adrian,312CC,9,10,5
[...]
```

Then we use the commands:
```
$ sort -t ',' -k 3,3nr -k 2,2 students.csv | wc -l
93
$ sort -t ',' -k 3,3nr -k 2,2 students.csv | uniq | wc -l
92
$ uniq students.csv | wc -l
93
```

**`uniq` remove adjacent duplicate lines. If they are not previously sorted (to be adjacent), it won't work.**

### Shell Scripting

A shell script is a text file storing command and shell specific constructs. A shell script typically starts with the shebang construct (`#!/bin/bash`) that points to the script interpreter; in our case the interpreter is the Bash shell. If no interpreter is specified, the default shell (set in `/etc/passwd` for the current user) will be used.

A one liner can be added literally in a script. We can break multiple lines using the backslash (`\`) character, used as a continuation character.

The script below is an expansion of a one liner. The script creates an archive of all filesystem contents and it's useful when you want to back up the entire system.

**DO NOT create and run the script below. It's just to show you how a script looks like.**

```
#!/bin/bash

export DATE=$(date +20%y%m%d) && \
mkdir -p /usr/share/snapshots && \
tar -cvpzf /usr/share/snapshots/$HOSTNAME_$DATE.tar.gz \
    --exclude=/proc --exclude=/lost+found \
    --exclude=/sys --exclude=/mnt \
    --exclude=/media --exclude=/dev \
    --exclude=/share/Archive /
```

**In the above construct there can't be any character after backslash (`\`), not even a blank / space character.**

A shell script consists of commands used in shell and other that we typically use un shell scripts: `while`, `if`, `for`. The are not instructions, they are also shell (builtin) commands; if the syntax is correct, they can also be used in the command line.

#### Shell Script Arguments

A script inherits shell variables such as `HOME`, `BASH`, `IFS`, `USER`. We can use them in a script:
```
#!/bin/bash

echo $HOME
```

Apart from inherited shell variables, a script may use optional command line arguments. The constructs below refer shell script arguments:

   * `$1, $2 ... $n` is each argument in the script
   * `$*` is a string that concatenates all script arguments (`$1, $2 ... $n`)
   * `$@` is a list of all script arguments
   * `$0` is the script name
   * `$#` is the number of arguments passed to the script

Let us look at the `arguments.sh` script:
```
#!/bin/bash

echo There are $# arguments to $0: $*
echo first argument: $1
echo second argument: $2
echo third argument: $3
echo the list of arguments: $@
```

If we call the script with four arguments, we get:
```
$ ./arguments.sh bananas cherries peaches potatoes
   There are 4 arguments to arguments.sh: bananas cherries peaches potatoes
   first argument: bananas
   second argument: cherries
   third argument: peaches
   the list of arguments: bananas cherries peaches potatoes
```

#### The while read Construct

To parse shell input we use the `while read ...` construct. It is followed by the names of the variables that will stored parsed data. As a sample, we use the `students.csv` file, a CSV (*Comma Separated Value*) file; it uses comma (`,`) as a separator. We use the `extract-name` script to extract only the student names:
```
$ ./extract-name
VLĂDUȚU I. Liviu-Alexandru
GEORGIU V. Alexandra-Maria
PĂUNOIU N. Gabriel
BĂCÎRCEA A. Andrei
[...]
```

Becase we use comma (`,`) as field separator, we define the IFS (*Input Field Separator*) internal shell variable:
```
IFS=','
```

To extend the script to also print the name and group we use:
```
#!/bin/bash

IFS=','
while read name group final_grade test_grade practical_grade; do
    echo "$name,$group"
done < students.csv
```

The above steps could have been done with `cut`. However, there are two advantages when using `while read`:
  * we can print columns in any order; `cut` is limited to printing columns in their input order
  * we can continue processing data, in the `while read` block. For example, we can print somethin like "Student ... is part of ...".

#### if Statement

We can extend the `extract-name` script to only print students with grades greater than `5`:
```
#!/bin/bash

IFS=','
while read name group final_grade test_grade practical_grade; do
    if test "$final_grade" -gt 5; then
        echo "$name,$group,$final_grade"
    fi
done < students.csv
```

#### for Loop

Shells use the `for` command for loops and walking lists. A common use case is walking a list of files and process each file. For example, if we want to back up all files in a folder passed as argument, we use the script below.

**DO NOT create and run the script below. It's just to show you how a script looks like.**

**If you really want to run it, please make sure you pass it a folder as an argument.**

```
#!/bin/bash

for file in $1/*
do
    if test -f $file; then
        stat --print="%a %F %n\n" $file
        cp $file $file.bkp
    fi
done
```

We can also iterated on the output of a command as in the script below. You can create and run this script to test it:
 
```
#!/bin/bash

for file in $(find /usr/share/pixmaps/ -type f -iname '*.jpg')
do
    echo $file
done
```

## Tasks

Access the `07-scripting/` folder for tasks. Some are tutorial (already solved). Others are tasks (marked as **TODO**). Tutorials get you used to commands, shell features and working with scripts; tasks are for you to practice.

Go through tasks orderly.

<!---

### 01. Aliases

Here we use aliases to optimize our shell actions.

For starters, use the `xdg-open` command as below:

```
xdg-open .
xdg-open http://google.com
xdg-open ../07-extend-scripts/convert/Orar1CA.xls
```

The above commands open, respectively, a file browser, a web browser and LibreOffice.

To make things faster, we use an alias. We create the aliases `open` and `go` pointing to the `xdg-open` command as below:

```
alias open='xdg-open'
alias go='xdg-open'
```

What we did was simplify the `xdg-open` command to commands that are easier to type and easier to remember.

**TODO**: Now use the `open` command or the `go` command (they are aliases) for the three actions above (of opening a file browser, a web browser and LibreOffice).

--->

### 02. One liners

Enter the `02-one-liners/` subfolder.

#### convert

Enter the `convert/` subfolder. The `convert/` subfolder contains multiple SVG files, with the `.svg` extensions. We want to convert them to PNG format. We use `inkscape` for this.

**If `inkscape` is unavailable, you will have to install it by issuing `sudo apt install inkscape`.**

To convert `acl.svg` to `acl.png` we use:
```
inkscape --export-png=acl.png acl.svg
```

As an outcome of the above command, we now have the `acl.png` file. We check to see if it's indeed a PNG file by issuing:
```
file acl.png
identify acl.png
```

To convert **all** SVG files in the current folder to PNG we use the one liner:
```
for i in *.svg; do inkscape --export-png=$(basename "$i" .svg).png "$i"; done
```

After running the above command, all SVG files are converted to PNG files. The PNG files are created by adding the `.png` extension.

**TODO**: Use `inkscape` with the proper options to convert the `acl.svg` to `acl.pdf` (PDF format).

**TODO**: Convert all SVG files in the current folder to PDF.

#### Indexed Names

Enter the `indexed-names/` subfolder. We want to automate file system operations using `for` and one-liners.

Run:

```
for i in $(seq -f "%02g" 1 3); do touch test-"$i".txt; done
for i in $(seq -f "%02g" 0 12); do mkdir uso-curs-"$i"; done
```

Running these commands result in 3 text files (for 3 tests) and 13 folders for 13 lectures. We used `seq` to create a list of items and `for` to walk all items.

**TODO**: Create a one-liner that creates 13 folders and, as part of each folder, creates a subfolder named `slides/`, a file named `grades.txt` and another file named `resources.txt`.

#### Rename

Enter the `rename/` subfolder. Copy files from the `src/` subfolders in the current folder:
```
cp src/* .
```

We want to rename all files with the `.c` extension to have the `uso_` prefix in the name. We use the one-liner below:

```
for i in *.c; do mv "$i" uso_"$i"; done
```

Files named `uso_....c` will be created.

Now remove the newly created files and copy them again from the `src/` folder:
```
rm *.c
cp src/*.c .
```

**TODO**: Create a one-liner that renames all files with the `.c` extension and adds the `_uso` suffix to the name. So the `ptr.c` file becomes `ptr_uso.c`.

### 03. One-liners vs commands

Enter the `03-one-liners-vs-commands/` folder in the session folder. We want to compare on-liners to simple commands.

We run the commands below to generate a 16 characters password and to print the PIDs of processes belonging to the `thales` user:
```
tr -dc 'a-zA-Z0-9~!@#$%^&*_()+}{?></";.,[]=-' < /dev/urandom | fold -w 32 | head -n 1
ps -ef | grep thales | tr -s ' ' | cut -d ' ' -f 2
```

We can get the same result by using dedicated commands and their optiosn, without chaining commands and using `|` (the *pipe* operator):
```
pwgen -y 16 1
ps -u <TODO_user> -o pid --no-header
```

**Replace `<TODO_user>` with the name of the current user.**

**Generally, where there is the case, it is preferred we use a command with options instead of chaining commands with `|` (the *pipe* operator).**

#### Indexed Names

Enter the `indexed-names/` subfolder. We want to create similar actions to the *Indexed Names* task above.

Using the commands below:
```
for i in $(seq -f "%02g" 1 3); do touch test-"$i".txt; done
for i in $(seq -f "%02g" 0 12); do mkdir uso-curs-"$i"; done
```
gives us the same results as using the commands below:
```
touch $(seq -f "test-%02g.txt" 1 3)
mkdir $(seq -f "uso-curs-%02g" 0 12)
```

The second set of commands is useful because it creates a single process (`touch` or `mkdir`). The fist set of commands is useful because we can add multiple (different) commands to be executed on each item in the `foor` loop.

### 04. Regular Expressions

Enter the `04-regex/` subfolder in the session folder. We want to use regular expressions to process the `students.csv` and `students.txt` files.

**TODO**: Use `grep` to extract, respectively, the following from the `students.csv` file:
  * students in the group `315CC`
  * students in the group `315CC` and whose first grade is `9` (out of the 3 columns)
  * students in the group `315CC` and whose second grade starts with the `7` digit (out of the 3 columns)
  * students in the group `315CC` and whose third grade starts with the `6` digits (out of the 3 columns)

Below are the results of the 4 commands you have to use above:
```
$ grep TODO students.csv
ȚIFREA C. Alexandru-Nicolae,315CC,7,7,6.25
BOGDAN O.Gh. Ana,315CC,5,4.5,1.89
COSTEA I. Florin Traian,315CC,4,3.5,3.7
OLTEANU Ș. Ionuț-Mihăiță,315CC,7,4.25,4.7
FULGER P. Alexandru-Gabriel,315CC,7,4.25,5
DUȘE-VASILIU V. Andra,315CC,8,7,6.4
CHIȚESCU E. Bogdan-Florentin,315CC,9,7.75,6.89
MAVRODIN I. Andrei,315CC,9,7,6.4
DRĂGOI M. Ovidiu-Alexandru,315CC,8,8,3.44
MANEA A. Mihail-Alin,315CC,7,6.75,6.22
TRACHE M. Ana-Maria,315CC,7,4.75,4.9
IORDACHE M. Tiberiu-Constantin,315CC,8,8.25,4.56
BARBU I. Ștefan,315CC,10,10,7.56
MĂNOIU I. Ioana-Veronica,315CC,10,10,8.6
STOICA I.D. Aurel-Octavian,315CC,7,3.75,5.4
IUȘAN V. Bogdan-Cosmin,315CC,9,7.25,8
BURCEANU D.N. Radu-Gabriel,315CC,8,8.75,7
ASĂVOAEI P. Cătălin,315CC,8,6.75,7
ȘTIRBĂȚ A. Steliana,315CC,10,10,10

$ grep TODO students.csv
CHIȚESCU E. Bogdan-Florentin,315CC,9,7.75,6.89
MAVRODIN I. Andrei,315CC,9,7,6.4
IUȘAN V. Bogdan-Cosmin,315CC,9,7.25,8

$ grep TODO students.csv
ȚIFREA C. Alexandru-Nicolae,315CC,7,7,6.25
DUȘE-VASILIU V. Andra,315CC,8,7,6.4
CHIȚESCU E. Bogdan-Florentin,315CC,9,7.75,6.89
MAVRODIN I. Andrei,315CC,9,7,6.4
IUȘAN V. Bogdan-Cosmin,315CC,9,7.25,8

$ grep TODO students.csv
ȚIFREA C. Alexandru-Nicolae,315CC,7,7,6.25
DUȘE-VASILIU V. Andra,315CC,8,7,6.4
CHIȚESCU E. Bogdan-Florentin,315CC,9,7.75,6.89
MAVRODIN I. Andrei,315CC,9,7,6.4
MANEA A. Mihail-Alin,315CC,7,6.75,6.22
ASĂVOAEI P. Cătălin,315CC,8,6.75,7
```

### 05. find

Enter the `05-find/` subfolder in the session folder.

For startes, we create a file hierarchy:
```
tar xf etc.tar.gz
```
After running this command we get a subfolder named `etc/`. We use `find` to traverse all entries in the `etc/` hierarchy.

Run the commands below to list only certain entries:
```
find etc/
find etc/ -type f
find etc/ -type f -name 'a*'
find etc/ -type f -name 'a*.*'
```

**TODO**: Print all symbolic link entries in the `etc/` file hierarchy. Then print all symbolic links in the `etc/` file hierarchy whose name starts with `a`.

To print other information on given files, such as their size, we use commands such as:
```
find etc/ -type f -exec stat -c "%s" {} \;
find etc/ -type f -exec stat -c "%s,%n" {} \;
find etc/ -type f -exec stat -c "%s,%n" {} \; | sort -n
find etc/ -type f -exec stat -c "%s,%n" {} \; | sort -n | tail -10
```

**TODO**: Remove symbolic link entries in the `etc/` hierarchy whose name starts with `a`.

We can select files by their permissions. For example, to print all files with execute permissions for all users (that is the `x` bit is enabled for `user`, `group` and `others`), we use:
```
find etc/ -type f -perm /111
find etc/ -type f -perm /111 -exec ls -l {} \;
```

**TODO**: Remove the execution permissions on all files that have execute permissions for all users.

We can select files by their access time, such as below:
```
find etc/ -type f -mtime -25
find etc/ -type f -newer etc/apt/trusted.gpg
```

**TODO**: Print all files of `0` size in the `etc/` hierarchy. The print all files larger than `20KB`. Use the `-size` option of the `find` command (see more in the manual page).

### 06. Simple Scripts

Enter the `06-simple-scripts/` subfolder in the session folder. It contains sample practical scripts. Go through all scripts (no need to run) and see what each script does.

<!---

**TODO**: To disable mounting of USB sticks we use:
```
sudo rmmod uas
sudo rmmod usb_storage
```

Then, to reenable mounting, we use:
```
sudo modprobe usb_storage
sudo modprobe uas
```

Create the scripts `disable-usb` and `enable-usb` to enable and disable USB stick mounting. Run them for validation.

--->

**TODO**: Create a new script named `system-info` that prints sytems information such as below:
```
date: 2019-11-05
kernel: 5.0.0-32-generic
version: Ubuntu 18.04.3 LTS
num_processes: 336
```

### 07. Extend Scripts

Enter the `07-extend-scripts/` in the session folder.

#### convert

Enter the `convert/` subfolder. There are 4 `.xls` files for 1st year timetable. We convert these files in `PDF` using the `solution` script:
```
./solution
```

There will be a PDF file for each. Use `file` to check the file type:
```
file Orar1CA.pdf
```

#### PDF Stitching

Enter the `pdf-stitch/` subfolder. We want to get all timetable files; we use the `download` script for this:
```
./download
```

The run the script above to convert the download `.xls` files to PDF files:
```
../convert/solution
```

To stitch together multiple PDF files we use the `pdftk` coomand. For example, if we want to stitch together all files for year 1 timetable, we use:
```
mkdir out
pdftk Orar1*.pdf cat output out/Orar1.pdf
```

Now the `out/Orar1.pdf` file contains all stitched timetables, ready to be printed. We use the `pdfinfo` command:
```
pdfinfo out/Orar1.pdf
```

**TODO**: Create a script named `solution` that creates 6 PDF files for timetables for each of the 6 years.

#### Wiki Concatenate

Enter the `wiki-cat/`. There are multiple wiki files that we want to concatenate.

To obtain a wiki file for lab 1, we use:
```
cat 01-fs/{concepts,demo,recap,basics,need-to-know,nice-to-know,get-a-life,summary}.wiki > 01-fs.wiki
```

**TODO**: Create a `do-all` script that generates wiki files for all 4 labs in the folder. Use `for` to go through all the 4 folders.

#### Diacritics

Enter the `diacritics/` subfolder. The `in/` folder stores files that use "bad" diacritics (*cedilla below*); we want to use the "right" diacritics (*comma below*) as in the `expected/` folder. The complete list of diacritics in the `diacritice_ro.txt` file.

To see the binary UTF-8 code for diacritics we use:
```
xxd diacritice_ro.txt
```

In the `solution` script, we use `sed` to convert `ş` (//cedilla below//) in `ș` (//comma below//).

**TODO**: Extend the `solution` script to convert the other three diacritics: `ţ`, `Ş` și `Ţ`.

**TODO**: Create a script `do-all` that converts all files in the `in/` folder in the //comma below// diacritics. Use `for` to go through all files. To check, use the `cmp` command and compare the files with the ones in the `expected/` folder.

### 08. Sample Scripts

Enter the `08-sample-real-scripts/` in the session folder. These are sample scripts that you use in practice. Go through all scripts and understand them.

### 09. Script Arguments

Enter the `09-args/` subfolder in the session folder.

#### Timetable

Enter the `timetable/` subfolder. The `download` script downloads timetable files. Run to script to test it:
```
./download
```
This results in downloading the `.xls` timetable files.

**TODO**: Create a script named `solution` that is passed two arguments: the academic year (e.g. `2017_2018`, `2018_2019`, `2019_2020`, etc.) and the semester (`sem1` or `sem2`). The script downloads the timetable files from the timetable URL: http://acs.pub.ro/~cpop/

Running the `solution` script without arguments should show a message such as:
```
$ ./solution
Usage: ./solution <academic-year> <semester>
  Example: ./solution 2017_2018 sem1
```

#### Average

Enter the `average/` subfolder.

The `compute` script computes the average of the second grade for **all** students in the file `../../04-regex/students.csv`:
```
$ ./compute
Average: 6.72
```

**TODO**: Create a script named `solution` that is passed the group as argument. It then computes the average of the second grade for students only in the group. A sample run:
```
$ ./solution 314CC
Average: 7.56
```

### 10. String Replacement

Enter the `10-replace/` subfolder in the session folder.

The `template_reader.c` file stores the template of a C file. In this file the `__TEMPLATE__` construct must be replace by a *"secret message*. This *"secret message"* is generated from a string in which each letter is replaced by its ASCII value minus `0x41` (in hexadecimal). To make this replacement we use the `generate` script:
```
./generate
```
Running the script results in the `reader.c` file being generated from the `template_reader.c` file. No we can compile the C file using the `Makefile` file:
```
make
```
Running this creates the `reader` executable that can now be run:
```
./reader
```

**TODO**: Read through the `generate` script and understand what it does.

### 11. Effective Shell Scripting

Enter the `11-practical/` subfolder in the session folder.

Each of the three subfolders in it is a challenge. Each challenge uses a file named `flag` storing a hidden message. You will have to "decode" that message. To understand how that message was encoded, see the `encode` script; it is used to generate the `flag` file from an initial message (the one that you need to find).

**TODO**: Choose a challenge (or more) and create the corresponding `decode` script that decodes the hidden message in the `flag` file and prints it.

**TODO**: Think for yourself of a challenge that you find fun and interesting. Create the corresponding `encode` and `decode` scripts and auxiliary files.

### 12. Shell vs Python

Enter the `12-shell-vs-python/` subfolder in the session folder.

We want to see how a shell script compares to a Python script.

The `generate` script is the one we used in section `10. String Replacement`. The `generate.py` script does the same thing, but it's written in Python and the initial message is read in the `in` file.

**TODO**: Read the two scripts files (`generate` and `generate.py`), find similarities and differences.

**Generally, for simple actions, we use shell scripting. For string processing and more complex actions, a more powerful scripting language, such as Python, is recommended.**
