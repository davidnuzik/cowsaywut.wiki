## Plans

- Iterate on my existing bash script and make some improvements
- Learn more bash and get more comfortable with it (read documentation, guides, watch videos as I go)
- Potentially create a new branch and recreate this in python (time permitting, I may get lost in improvements in bash)

## Log

### 3/22/21
- Iterate on my existing bash script and make some improvements

I want to add a check to my bash script to ensure they necessary packages exist and are invokeable on the command line. Probably use `which` for this and determine result either from exit code or parsing output text or something else. Bonus: Make it a function and check each package, report back which packages were not detected.

I want to add a check for the term to be in at least 256 color mode (needed for lolcat), if not then warn the user perhaps prompt with a y/n to proceed if is not in at least 256 color mode.