

**NOTE: Assignment instructions are case-sensitive**

**NOTE: Some of the tasks for the assignments are purposefully buried in the instructions.** 

**READ THE INSTRUCTIONS CAREFULLY BEFORE STARTING IMPLEMENTING**

### Synopsis
The goal of this assignment is to familiarize students with Berkeley Packet Filter (BPF/eBPF). This assignment is mainly based on the `bcc` python module which simplifies the BPF programming significantly. What you need to write in this assignment is much easier than what we reviewed in the slides during the class. Yet, you should still be familiar with that material for the midterm. 
You are strongly encouraged to heavily rely on their user doc and examples that are available [here](https://github.com/iovisor/bcc/blob/master/INSTALL.md#ubuntu---binary). 

## Preparation


### Development Environment

Since your script directly interacts with the Kernel and for the sake of consistency, we are not using autograder for this assignment. Instead, you will run your code in an Ubuntu 18 virtual machine (Virtual Box). You can prepare and install your virtual machine, or you can use [this vanilla Ubuntu 18.04 box](https://drive.google.com/file/d/1kdZQJTvlz43yfl0w1nMhhWfOvTto1GY9/view?usp=sharing) (the password for the VM is the same as the username). Note that even with this box, you will need to install the required packages. 

### Prepare the Virtual Machine and Run `bcc`
 
We will use the [`bcc` python module](https://github.com/iovisor/bcc) for this assignment. After preparing the Ubuntu virtual machine, follow [these instructions](https://github.com/iovisor/bcc/blob/master/INSTALL.md#ubuntu---binary) to install the `bcc` module.

After installing the module, to make sure your installation is correct and the environment is ready, open two terminals. In the first terminal run the following Python script (as **sudo**). Note that while it is possible to use Python 3, it is slightly easier to run the script with Python 2.7, so you can write this assignment fully in **Python 2.7**:

```
from bcc import BPF

# This may not work for 4.17 on x64, you need replace kprobe__sys_clone with kprobe____x64_sys_clone
BPF(text='int kprobe__sys_clone(void *ctx) { bpf_trace_printk("Hello, World!\\n"); return 0; }').trace_print()
```

In the second terminal run any command, e.g. `ls`. After that, you should see the following output in the first terminal:

```
            bash-8607    [000] .... 20038.453884: 0: Hello, World!
```

### Submodule Update & Assignment Files

After changing the directory (`cd`) to your repository, update the submodule: 

```
$ git submodule update --remote
```

Then copy the files for assignment 1 to the root of your repository:

```
$ cp -r appsec-fall22/assignment3 .
```

## Tasks

### Files

There is one file in the `assignment3` folder which will be used in this assignment:

```
$ ls
profiler.py
```

### Profiler Template

The template profiler looks like this: 

```
from bcc import BPF
[IMPORT OTHER MODULES IF NEEDED]

BPF_PROGRAM = r"""
[ADD YOUR CODE, IF ANY]
"""

bpf = BPF(text=BPF_PROGRAM)
[ADD YOUR CODE, IF ANY]

while True:
    [MODIFY THIS LOOP TO RUN FOR ONLY 7 SECONDS]
    try:
        [ADD YOUR CODE, IF ANY] = bpf.trace_fields()
        [ADD YOUR CODE, IF ANY]

    except ValueError:
        continue
```

### Profiler Requirements

[This user doc](https://github.com/iovisor/bcc/blob/master/docs/reference_guide.md) is extremely helpful for this assignment. Since you are writing the BPF program in python, you can get some help from some of python's powerful features. 
The requirements for the profiler are as follows:
The profilers terminate in two ways:
    1) Automatically after 7 seconds
    2) With keyboard interrupt, i.e., Ctrl + C
* After termination (whether with keyboard interrupt or with timeout), the profiler writes the information to a file called `stats.txt` in the following format:
    ```
    stats:
    number of non-bash processes: ?
    number of SYS folders: ?
    number of opened p-files: ?
    ```
* Next we will review how each line is calculated:
  * `number of non-bash processes`: is the number of created processes whose task name is not `bash`. For example, the `ls` command (followed by pressing Enter) in a terminal would be a bash task, but `mkdir` and `man` have different task names. (regardless of running it as a sudo or non-sudo command).
  *  `number of created SYS folders`:  is the number of created folders that are called `SYS` (case sensitive) regardless of the path they are created in, e.g. `/opt/SYS` or `/usr/lib/SYS`.
  *  `number of opened p-files` is the number of files that are opened and their name starts with `p` and has either `.txt`` or `.sh` extension, e.g., `p111.txt`, `proc.sh` (you can rely on `sys_enter_openat` syscall for this task).

You can check the available syscalls to use at this path: `/sys/kernel/debug/tracing/events/syscalls`, i.e., use `ls` to see what syscalls are available, filter them based on your need to find those that fit your BPF filter and select between them. Finally, create sample files and write other programs to test your profiler. For example, create a test file called `p123.txt` and write another c program that opens a file using this:  

```
fptr = open("./p123.txt", O_RDONLY, 0644);
```

## Submission

**This assignment is graded manually. Therefore when you submit it to the autograder, you wouldn't get any grade on the spot.**

* Commit your code to GitHub:

```
git add <LIST OF FILES YOU WANT TO COMMIT SEPARATED BY SPACE>
git commit -m "<MESSAGE IN DOUBLE QUOTES>"
git push origin main
```

* Create a text file on your local machine namely `commit_url.txt` and copy YOUR FULL COMMIT URL in it For example, the content of the file should look like this:

```
https://github.com/YOURUSERNAME/appsec-FA22/commit/1f707f4e66f0a09a365ef14g9317f0174e6d660b
```

You can get the full URL by going to the list of commits and clicking on a commit hash.
If you use MacOS, make sure it's not a rich text file. 

* Connect to NYU VPN to access the autograder website. 

* Submit your `commit_url.txt` file (plain text) with the target commit hash to the following Autograder project: 

```
https://ag.engineering.nyu.edu/web/project/3
```



## Grading

* Termination: 10 points 
* Process count: 30 points
* Folders count: 30 points
* p-file count: 30 points