

## Synopsis
The goal of this assignment is to design a small system and perform a comprehensive threat model on it. 

## Context 

Password reuse is one of the major security risks for users. When a user uses the same password for multiple accounts, even if just one website is compromised, all of their other accounts are compromised as well. To address this, password managers have become an important asset of our digital ecosystem in recent years. 

In this assignment, you will design a password manager and perform a comprehensive threat model on it. 

## Requirements

* The report should be typed, 1 1/2 spaced, 11 pt font, with margins of 1" on all sides.
* The reports should NOT exceed 12 pages (including the diagrams) and should not have more than 5 pages of diagrams. 
* You can have your choice of architecture. It could be only a mobile password manager or it could be a web app or a cross-platform application.
* To submit your report, you should create a folder named `assignment4` (case sensitive) in your repository and add/commit your report in PDF format to GitHub (more details below).
* Diagrams should be clear and informative enough to allow the reader to get a fairly accurate idea of the system (enough to allow them to reasonably implement the system).
* You can use `draw.io` or `Lucidchart` to draw the diagrams and include them in your report.
* Your report should include one or more of the following forms of diagrams:
  * You may use multiple state diagrams for more granularity.
  * The Data flow diagram helps you to keep track of data between the components of your system.
  * The Swimlane diagram can be used to describe the interaction between the user and your system.
* Your report should include a table that enumerates AT LEAST 12 attacks (2 for each of the STRIDE) for the system. Make sure to include the vulnerable component and STRIDE category for each attack. 
* Your report should include at least one attack tree for an attack that you find most damaging to your system. 

## Submission

**This assignment is graded manually. Therefore when you submit it to the autograder, you wouldn't get any grade on the spot.**

* Create a folder named `assignment4` (case sensitive) in your repository and add/commit your report in PDF format to GitHub:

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
https://ag.engineering.nyu.edu/web/project/4
```

