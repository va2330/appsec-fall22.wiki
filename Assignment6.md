**Assignment instructions are case-sensitive**

**Some of the tasks for the assignments are purposefully buried in the instructions.** 

**READ THE INSTRUCTIONS CAREFULLY BEFORE PERFORMING ANY TASK.**

### Synopsis
The goal of this assignment is to familiarize students with the fundamentals of android application security and reverse engineering. 

## Preparation

**IMPORTANT NOTE:** The malware sample in this assignment is a real malware. DO NOT ATTEMPT TO INSTALL IT ON YOUR PHONE. 

###  Malware Sample

**THIS IS A REAL PIECE OF MALWARE.**

**DO NOT ATTEMPT TO INSTALL IT ON YOUR PHONE AND ONLY ANALYZE IT WITH YOUR COMPUTER**. 

You can download the malware sample from [here](https://drive.google.com/file/d/1ZXgesURDcIIzKbwZlp3NSZOHwdiT2Meg/view?usp=share_link). The password for the zip file is `Malware@AppSec2022`.

### Tools & Environment

You install the [jadx](https://github.com/skylot/jadx) (GUI version) and load the apk file in it for analysis. 

## Analysis

Your report will contain the answer to the following questions. Analyze the malware according to the instructions to answer each question in your report: 

1) Find the `AndroidManifest.xml` file and checkout the permissions. By just looking at the permissions, try to come up with at least 3 possible malicious behaviors that this malware may have. **Your answer does not need to be correct as we will figure out the behavior of the malware eventually.** 

2) There is an intent indicated in the manifest file. What is the name of the intent and do some research to see what it does? 

3) Now that you know what that intent is, you can look look into the code for any piece of code that performs an action based on that intent. You can use the `Text Search` button in `JADX GUI` for this purpose. This is the questions that takes the most time from you. So here's some hints:
    - Some useful keywords are `Recevie` and `Intent` (case sensitive). Your goal is to find a function that performs some action. You can assume that the function is a `public` function. Use regex search based on this information to find the target function. 
    - You can make sure you are in the right function by checking this behavior: in the target function some information is being processed to be collected. You will see some string manipulation that uses linebreak in the target function. 
4) There is another function called at the end of the target function. Analyze that and figure out where it is being sent (what's the address) and what's the parameter format for the the remote malicious server. 
5) Based on your analysis, what's your conclusion on the behvaior of the malware? 
6) Finally, if you wanted to create an automated approach to detect such malware, what would you do (describe the suggested system in at least 250 words). 

## Report & Grading

100% of the grade of this assignment is for the report: 
- Make sure to answer questions in the same order that is presented above.
- Make sure to answer all questions in full. 

Rubric: 
- Question 1 - 5: 15% each (75% total)
- Question 6: 25%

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
https://ag.engineering.nyu.edu/web/project/6
```


