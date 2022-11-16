

**NOTE: Assignment instructions are case-sensitive**

**NOTE: Some of the tasks for the assignments are purposefully buried in the instructions.** 

**READ THE INSTRUCTIONS CAREFULLY BEFORE PERFORMING ANY TASK.**

### Synopsis
The goal of this assignment is to familiarize students with  the fundamentals of low-level application security in the context of binary analysis and reverse engineering. 

## Preparation

###  Binary

In this lab you will work on a binary called `bomb` which should be defused in multiple phases with different passwords. You are supposed to extract the passwords from the binary. 

Each student will work on their individualized binary. To download your binary, connect to NYU VPN, then go to `ag.poly.edu:15213` enter your **NetID** and email address. Your netID will show up in the scoreboard and we will use that to grade your assignment. The scoreboard is available at `ag.poly.edu:15213/scoreboard`.




### Tools & Environment
 
 **Important Note**: the binary of this assignment is an ELF binaries and only run in Linux. You can use the same virtul machine you used for Assignment 3. Your machine should have access to the Internet so that the binary can reach to the server. 


You can use the reverse engineering tool of your choosing. Some tools that can be used for this assignment are [radare2](https://rada.re/n/radare2.html), [Ghidra](https://ghidra-sre.org/), `IDA Pro` (paid), [Cutter](https://cutter.re/), [OllyDbg](https://www.ollydbg.de/download.htm), [x64dbg](https://x64dbg.com/), etc. 

## Report

30% of the grade of this assignment is for the report: 
- Make sure to update your report WHILE you are working on the binary. 
- Make sure to include screenshots where necessary 

## Submission

**This assignment is graded manually. Therefore when you submit it to the autograder, you wouldn't get any grade on the spot.**

* Commit your report to GitHub:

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

* First phase: 15%
* Second phase: 25%
* Third phase: 30%
* Report: 30%