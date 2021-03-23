## Plans

- Iterate on my existing bash script and make some improvements
- Learn more bash and get more comfortable with it (read documentation, guides, watch videos as I go)
- Potentially create a new branch and recreate this in python (time permitting, I may get lost in improvements in bash)

## Log

### 3/22/21
- Iterate on my existing bash script and make some improvements

I want to add a check to my bash script to ensure they necessary packages exist and are invokeable on the command line. Probably use `which` for this and determine result either from exit code or parsing output text or something else. Bonus: Make it a function and check each package, report back which packages were not detected.

Progress today: https://github.com/davidnuzik/cowsaywut/commit/627cb252ae4bbb56a4833f901a49ed0261475cc7
It took me a while to figure out this better method of running a check. At first I had 3 if statements but then put this in a function.
This is much better but I'd like to be able to check each (and not halt) and then report to the user which prereqs are needed THEN exit... I'll probably need to store values for each check and then check if those values are a specific value or not null to do this.

### 3/23/21
- Continue with 3/22 iteration.

So, I wanted to take what I had done yesterday and actually store each prereq check in a value. This way I may accomplish my check for each package with the which_check function, and when complete report to the user which package(s) are not on PATH. I at first thought this would require me to first initialize each variable (ex: $cowsay_check $fortune_check $lolcat_check) but it turns out you do not need to do this. If a var is not initialized (does not exist) and you try to read from it bash will just give null output rather than fail. This is different from most other interrupters which would fail on an attempt to read the value of a non-exisitent variable. For example, python will not allow this and output a NameError indicating the variable is not defined.

So, I can just create the necessary vars with not-null values if the which_check passes the test (meaning that the prereq is NOT on the path (which is not good)).  The tl;dr here is that this makes things a little more efficient and cleaner so I can avoid lines to initialize these vars. Hope this makes sense :)

So I will modify my which_check function and if it passes (prereq is not on path) create the var and assign a value (so it's not-null). If the vars are not-null then OUTSIDE the function and AFTER the for loop, report to the user that the package is not on PATH and may need to be installed thereby completing my mission for this pre-req package check.

Progress today: https://github.com/davidnuzik/cowsaywut/commit/b2e32d03550c0743eccbf4c6cd646e6b98412ff9
I was thinking along the correct lines, but for hours had a hard time determining how to best implement these checks. Brian Downs helped me out and we met for a while and he taught me a few things. I was able to break down what we were doing and run thru it with him and ensure I understood what we did. The changes here could still be improved and cleaned up some so that can keep me busy if I wish to pursue this.

- Finally, time permitting today: I want to add a check for the term to be in at least 256 color mode (needed for lolcat), if not then warn the user perhaps prompt with a y/n to proceed if is not in at least 256 color mode. I tend to get lost in learning more about bash (lots of reading docs) and finagling with the script so this might have to wait until tomorrow though (I ended up not having enough time today to do this yet).