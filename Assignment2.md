

**NOTE: Assignment instructions are case-sensitive**

**NOTE: Some of the tasks for the assignments are purposefully buried in the instructions.** 

**READ THE INSTRUCTIONS CAREFULLY BEFORE STARTING IMPLEMENTING**

### Synopsis
The goal of this assignment is to familiarize students with fuzzing.

## Preparation

### Submodule Update & Assignment Files

After changing the directory (`cd`) to your repository, update the submodule: 

```
$ git submodule update --remote
```

Then copy the files for assignment 1 to the root of your repository:

```
$ cp -r appsec-fall22/assignment2 .
```

## Tasks

### Files

There is one file in the `assignment2` folder which will be used in this assignment:

```
$ ls
template_test.fuzz
template.fuzz
.gitignore
```


### Implementing the FuzzGen

Your goal is to implement a naive mutation-based fuzzer in `C` called FuzzGen. FuzzGen will read the input file given to you and will change the file and add characters using a specific guideline. The output of FuzzGen should be deterministic and you should read and follow this guideline to make sure of that.  
#### Compilation

Assuming that you are writing this assignment in a single compilation unit called `fuzzgen.c `, use the following command to compile your code (otherwise modify the command accordingly):

```
$ gcc fuzzgen.c -Wall -Wextra -Werror -o fuzzgen
```

This command surfaces the warnings (which in most cases will cause undefined behaviors) so that you can fix them. The generated executable is called `fuzzgen`. 

#### Part 0: Argument Handling

The program you write is called `fuzzgen` and should support 3 modes: `bgen`, `cgen` and `fuzzer`. We will discuss each of these in the following sections. All of the calls to the program with wrong arguments should print the usage message to `stderr` (find out how) and end up with a non-zero exit code. 

When you run the program with no arguments, it should print the main usage message (the indent is just a space character and the message should not include a `\t` character):

```
$ ./fuzzgen
Usage: fuzzgen <command> [<args>]
modes of the program (i.e., commands):
 bgen: Generates a number of booleans based on a probability and a seed.
 cgen: Generates a number of characters based on a seed.
 fuzz: Generates a new fuzzed template based on a seed, an iteration, a probability and a given template.
```

Running the program in `bgen` mode should show the following message:

```
$ ./fuzzgen bgen
Usage: fuzzgen bgen <seed> <probability> <count>
 seed: Seed of the random number generator.
 probability: Probability of generating "true".
 count: Number of booleans to generate.
```

Running the program in `cgen` mode should show the following message:

```
$ ./fuzzgen cgen
Usage: fuzzgen cgen <seed> <count>
 seed: Seed of the random number generator.
 count: Number of generated random characters.
```

Running the program in `fuzz` mode should show the following message:

```
$ ./fuzzgen fuzz
Usage: fuzzgen fuzz <seed> <iterations> <probability> <filename>
 seed: Seed of the random number generator.
 iterations: Number of iterations to run the fuzzer.
 probability: Probability of over-writing a character.
 filename: Name of the template file.
```

All of these commands should accept the correct number of arguments. For example, if you run `fuzzgen cgen` which takes 2 arguments and pass 3 or more arguments, it should print the same usage message:
```
$ ./fuzzgen cgen 4 4 44 4
Usage: fuzzgen cgen <seed> <count>
 seed: Seed of the random number generator.
 count: Number of generated random characters.
```

Your code will be tested for argument handling.

#### Part 1: Probability-based Boolean Generator

In this mode, FuzzGen will set the seed based on the first argument (Google and read about how to set the random number generator seed in `C`). To make sure the output of FuzzGen is deterministic, boolean is picked by the following statement:

```
...
... rand() < probability * ((double)RAND_MAX + 1.0);
...
```

Let's try to generate 10 booleans with a probability of 50% and set the seed to 10. Your program should create an output like this: 

```
./fuzzgen bgen 10 0.5 10
Next pick: 0
Next pick: 0
Next pick: 0
Next pick: 1
Next pick: 0
Next pick: 1
Next pick: 0
Next pick: 1
Next pick: 1
Next pick: 1
```

Note that although this is a probability-based boolean generation, your program output should be exactly as above with those exact arguments. Another example:

```
./fuzzgen bgen 5000 0.8 6
Next pick: 1
Next pick: 1
Next pick: 1
Next pick: 1
Next pick: 1
Next pick: 1
```

#### Part 2: Random Character Generator

In this mode, the program will generate random characters based on a seed. For the sake of simplicity, use only generate characters between the range of 32 and 127 (decimal) from the [ascii table](https://www.asciitable.com/). Again to make sure we are all generating the random based using the same method, use the following statement: 

```
...
... rand()%((nMax+1)-nMin) + nMin;
...
```

The output of your random character generator should look like this:

```
$ ./fuzzgen cgen 123 10
Next pick: !
Next pick: U
Next pick: 1
Next pick: >
Next pick: G
Next pick: {
Next pick: K
Next pick: >
Next pick: j
Next pick: A
```
Another example:

```
$ ./fuzzgen cgen 12 5
Next pick: p
Next pick: R
Next pick: R
Next pick: `
Next pick: {
```

#### Part 3: Mutation-based Fuzzer

**Before starting on this task, you have to make sure the previous two tasks are done and working flawlessly.**

The fuzz mode of the program takes to following parameters:
```
Usage: fuzzgen fuzz <seed> <iterations> <probability> <filename>
```
We already talked about `seed` argument. The `iterations` arguments determine how many iterations your program performs the fuzzing tasks (tasks are mentioned next in this section). The `filename` is a template file your program should read and perform some operation on its content in the memory.

After running the fuzzer, it will read the file **from end to start** and in each iteration, it will try to change all the characters in the file by a probability indicated by the `probability` argument. Note that this is all happening in memory and not on disk. After every 500 iterations, the fuzzer will add a random string of length 20, that is generated using the random character generator built in part 2. This random string will be added to a random location in the template. The location is determined using the same random statement from part 2 which could be anywhere from beginning of the file to the end of the file. After adding the 20 characters, the program will go over all the characters again and change them randomly (in the same iteration).

Finally, the fuzzer will save the mutated file to the same folder as `template_new.fuzz`

You have to make sure your fuzzer is working in a deterministic manner, i.e., if you run the program multiple times, you should still get the same result despite all the random functions (randomness is determined by the seed argument). For this reason, you can test your code's output against [this binary](https://drive.google.com/file/d/1-K2d0R5VGJ9PShrEpHlXWucoYHn367-N/view?usp=sharing) which is an implementation of this assignment. 

Here's an example with a test template. We run the fuzzer with 1 iteration and a probability of 10% for changing the content. We check the exit code of the program which is `0` meaning that the program finished with no error, and check the output stored in `template_new.fuzz`:

```
$ cat template_test.fuzz
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB
$ ./fuzzgen fuzz 321 1 0.1 template_test.fuzz
$ echo $?
0
$ cat template_new.fuzz
AAAAAAAA"AAAAAAAAAA6AAAAAAAAAA,AAAAoSAAAABAAAAAAA
BBBB2BBBsBBBBBBBBoBBBBBBBBBB[BBBBBBBBBtBBBBBBBBB
```

Another example with 1200 iterations :
```
$ cat template_test.fuzz
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB
$ ./fuzzgen fuzz 321 1600 0.08 template_test.fuzz
$ cat template_new.fuzz
=Sw}rPItqN0(;kWk8qQ>E"NF-X${KRR(_K6MzJs~h6jkAy[y[#^}@cdg/u@l%*hwa4|".5<Z"P
UiC+*,Zm@:hZKv.Q=-]I\.8_.F#[40I!Rz57#DG>+,)SzQqpFwU})idQNRraX<NOO\cm-#cqF)Im$p$ezH~*u(IB;nYpb07C@TNVbSe
```


## Submission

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
https://ag.engineering.nyu.edu/web/project/2
```

## Grading

This assignment is fully graded in the autograder:
* Argument handling: 15 points 
* Boolean generator: 15 points
* Character generator: 15 points
* fuzzer: 55 points
* Total: 100 points
* Grade weight of the assignment is available in Brightspace