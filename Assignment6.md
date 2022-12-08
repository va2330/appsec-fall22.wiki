**Assignment instructions are case-sensitive**

**Some of the tasks for the assignments are purposefully buried in the instructions.** 

**READ THE INSTRUCTIONS CAREFULLY BEFORE PERFORMING ANY TASK.**

### Synopsis
The goal of this assignment is to familiarize students with the fundamentals of android application security and reverse engineering. 

## Preparation

**IMPORTANT NOTE:** The malware sample in this 

###  Binary

In this assignment, you will work on a binary called `bomb` which should be defused in multiple phases with different passwords. You are supposed to extract the passwords from the binary. 

Each student will work on their individualized binary. To download your binary, connect to NYU VPN, then go to `ag.poly.edu:15213` and enter your **NetID** and email address. Your netID will show up in the scoreboard and we will use that to grade your assignment. The scoreboard is available at `ag.poly.edu:15213/scoreboard`. 

### Tools & Environment
 
 **Important Note**: the binary of this assignment is an ELF binary and only runs in Linux. You can use the same virtual machine you used for Assignment 3. Your machine should have access to the Internet so that the binary can reach the server. 

 **Important Note**: your machine should have access to the Internet and should be connected to NYU VPN so that the binary can reach the server. 

 **Important Note**: if you lose your binary for any reason, you will most probably have to start from scratch because your second binary will differ. 

You can use the reverse engineering tool of your choosing. Some tools that can be used for this assignment are [radare2](https://rada.re/n/radare2.html), [Ghidra](https://ghidra-sre.org/), `IDA Pro` (paid), [Cutter](https://cutter.re/), [OllyDbg](https://www.ollydbg.de/download.htm), [x64dbg](https://x64dbg.com/), etc. 

## Report

25% of the grade of this assignment is for the report: 
- Make sure to update your report WHILE you are working on the binary. 
- Make sure to include screenshots where necessary. 
- If you performed some calculations on the paper, include that as well. 

## `radare2` mini Cheat Sheet

While a lot of resources and well-written cheat sheets are available for radare2 online (such as [this](https://github.com/radareorg/radare2/blob/master/doc/intro.md) or [that](https://scoding.de/uploads/r2_cs.pdf)), we will outline the commands that were used in the demo session on Nov 15, 2022:

- Radare2 command is `r2`.
- Open a file in radare2 using `r2 <BINARY>`.
- Inside radare2, you can use `aaa` to perform analysis on the binary. Alternatively, you can open the binary using `r2 -A <BINARY>` to immediately analyze upon opening it.
- Using the `?` goes a long way. radare2 is self-documented and you can get a lot of information about a command and its subcommands using `?`. 
- You can get a list of functions using `afl`.
- You can navigate (seek) to an address or a symbol using `s <ADDRESS>` or `s <SYMBOL>`.
- You can print the disassembly at the current address using `pdf`. You can directly print a symbol using `pdf @<symbol>`. 
- You can enter the visual mode using `V` (Upper letter) and switch modes using `p` (lower letter). The most useful view is the one that shows the registers on the top (even though you are not running the binary in debug mode).
- When in Visual mode, you can press another `V` (upper letter) and you will get into the visual graph mode. 
- You can use `q` at any point to quit a view/page/program.
- Whenever you are stuck at any window press `?` or `q`. 
- Using pen and paper during analysis goes a long way.
- Finally, make sure to use Ed-Discussion to ask questions.  

## Submission

**This assignment is graded manually. Therefore when you submit it to the autograder, you wouldn't get any grade on the spot.**

* Commit your report to GitHub to the assignment5 folder (create the folder):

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
https://ag.engineering.nyu.edu/web/project/5
```



## Grading

* First phase: 25%
* Second phase: 25%
* Third phase: 25%
* Report: 25%