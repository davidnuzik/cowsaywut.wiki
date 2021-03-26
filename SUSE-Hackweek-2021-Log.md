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

### 3/24/21
- Add a check to the script to ensure that TERM supports sufficient amount of colors for lolcat.
I added some logic to ensure that output we get from `tput colors` is 1. not an error (doesn't exit with non-zero) and 2. is a value of -1 or greater than 7. This should be safe to assume if this is true lolcat will display correctly. Most of today I went down a rabbit hold learning about terminals and terminfo and the history behind it. Additionally, a lot of reading up on bash documentation.

Progress today: https://github.com/davidnuzik/cowsaywut/commit/06d93d1e80bd7f2cfdd346973d1ac8180babe53e
It took me a while to get all this done correctly but I got it all sorted. I also spent a lot of time today in bash documentation.

### 3/25/21
- Time permitting, I want to try to rewrite this, whether it's just the basics or the whole thing, in python or go in a new branch.

I got distracted and started playing with K3s and RKE2. I was able to read up some on first steps with go and created https://github.com/davidnuzik/cowsaywut/commit/1c37eb8a1962f1f3b8e57d77887d4417b9f353ba but much work needs to be done.

I think I'll put this on pause and spend the half day I'm available tomorrow focusing on k3s/rke2 or possibly Rancher. I'm moving to a QA role and this would be time well spent.

### 3/26/21
- I spent the majority of my day playing with K3s and RKE2. It was time well spent as I haven't touched it in a while.