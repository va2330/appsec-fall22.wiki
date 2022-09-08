

**NOTE: Assignment instructions are case-sensitive**

**NOTE: The tasks for the assignments are purposefully burried in the instructinos.** 

**READ THE INSTRUCTIONS CAREFULLY BEFORE START IMPLEMENTING**

### Synopsis
The goal of this assignment is to familiarize students with GitHub actions, Continuous Integration, assignment submission workflow and the Autograder.

## Preparation

### Submodule Update & Assignment Files

After changing the directory (`cd`) to your repository, update the submodule: 

```
$ git submodule update --remote
```

Then copy the files for assignment 1 to the root of your repository:

```
$ cp -r appsec-fall22/assignment1 .
```

### Create a Virtual Environment

**Note: if you are using `zsh`, change the instructions accordingly. **
>TIP: Check the name of your shell using `echo "$SHELL"`.*


We use Python 3 in this course. It's always a good idea to create a separate virtual environment for each Python project regardless of the overlap between them. Create a virtual environment as follows:

```
$ python3 -m venv ~/ENV1
```

Create an alias for it in your `bashrc`:

```
$ echo "ENV='source ~/ENV/bin/activate'" >> ~/.bashrc
```

Activate the environment:

```
$ source ~/.bashrc
$ ENV
```

Then install `pytest`:

```
$ pip install --upgrade pip
$ pip install pytest
```

## Tasks

### Code

There are three files in the `assignment1` folder:

```
$ ls
action
merger.py
merger_test.py
```

The `merger.py` file is an implementation of merge-sort algorithm. Try running it after changing the permission:

```
$ chmod +x merger.py
$ ./merger.py
[1, 3, 5]
[2, 4, 6]
[1, 2, 3, 4, 5, 6]
```

There are two tests written for you, one of which is commented out. **Do NOT UNcomment the second test yet**:

```shell
$ pytest
===================================== test session starts =====================================
platform linux -- Python 3.10.4, pytest-7.1.3, pluggy-1.0.0
rootdir: /mnt/c/Users/vafaa/gitrepos/appsec-fall22-test/assignment1
collected 1 item

merger_test.py .                                                                        [100%]

====================================== 1 passed in 0.03s ======================================
```

As you can see one test is passing. 

### GitHub Actions

We get to know basics of GitHub Actions in this assignment. You can read about GitHub Actions [here](https://docs.github.com/en/actions/quickstart).

**Move (do not copy)** the action file to the correct location with the correct name (based on the action link above) and add/commit/push your new files. If you go to the "Action" tab in GitHub you should see the status of your CI build/test which should be passing. Alternatively, you can see the status/result of the CI in the main page of your repo just next to your commit's hash:

![Screenshot](./images/a1_i1.png)

Change the name of the test in the action file to something meaningful, and commit and push again.
As you probably noticed, the workflow is not running yet. Read the action file and find out why is that the case? (this may be a quiz question)  


### Uncommenting the Test

Uncomment the commented test, then commit and push. Did you notice any change to the CI result? 

### Fix the Code

**IMPORTANT NOTE: You are not allowed to use the change the logic. The target function should implement a merge sort. While codes are automatically graded, they will be checked and if the logic is changed, you will have to resubmit assignment with late submisison penalty**
Fix the code, write tests for more corner cases, check the result, and repeat until you are confident the code is perfectly working.

## Submission

* Commit your code to GitHub:

```
git add <LIST OF FILES YOU WANT TO COMMIT SEPARATED BY SPACE>
git commit -m "<MESSAGE IN DOUBLE QUOTES>"
git push origin main
```


* Create a text file on your local machine namely `commit_hash.txt` and copy YOUR FULL COMMIT URL in it For example, the content of the file should look like this:

```
https://github.com/AppSec-FA22/appsec-YOURUSERNAME/commit/1f707f4e66f0a0973656f14g9317f1474e6d660b
```

You can get the full URL by going to the list of commits and clicking on a commit hash.
If you use MacOS, make sure it's not a rich text file. 

* Connect to NYU VPN to access the autograder website. 

* Submit your `commit_hash.txt` file (plain text) with the target commit hash to the following Autograder project: 

```
https://ag.engineering.nyu.edu/web/project/1
```

* Make sure that the following users has been added as a collaborator to your repository so we can access and grade your assignment:

```
va2330
```


## Grading

* CI passing in Github: 20 points 
* Tests passing in Autograder: 100 points
* Total: 120 points
* Grade weight of the assignment is available in Brightspace