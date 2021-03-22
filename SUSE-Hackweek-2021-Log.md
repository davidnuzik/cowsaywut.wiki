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

- Time permitting: I want to add a check for the term to be in at least 256 color mode (needed for lolcat), if not then warn the user perhaps prompt with a y/n to proceed if is not in at least 256 color mode.