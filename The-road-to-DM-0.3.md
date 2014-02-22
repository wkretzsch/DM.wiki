## The Problems

We love DM and use it frequently at work.  However, we have run into a few limitations of DM that we feel need to be fixed.

1. Complex Command lines don't work well with SGE mode

    If you specify a command line with that has a pipe, as we frequently do, then the only workaround is to use the `jobArray` commands to package the commands in a text file.  However, the `jobArray` commands provide extra overhead and are not as simple to use as `addRule`.  More importantly, they do not offer a good way of debugging code in `dryRun` or normal running mode, as only a cryptic call to a temporary file is produced at makefile run time.  Furthermore, `jobArray` commands rely on commands not containing any new lines.  Obviously a silly assumption.  We think we can fix all of this in one go.

2. The DM interface is not strict enough

    Perl has come a long way since Kiran first wrote DM.  In the mean-time Moose has established itself as a stable standard for object oriented programming in Perl.  We believe that moving the code to Moose will allow us to be stricter in our input parameter requirements and reduce code length, which ultimately should increase maintainability of the DM code. 

3. DM only works on one machine if no SGE environment is available

    SGE is great.  A lot of smart people have spent a lot of time making it and its competitors really good a running jobs on many servers.  The last thing we want to do is reinvent the wheel and bake our own home-grown job scheduler into DM.  That being said, what if you have access to a hand full of servers, but don't have root access and no access to a real job scheduler to distribute your jobs across all these servers?  Is there perhaps a quick and dirty way to bake some simple logic into a submission script for running jobs on a list of hosts via ssh so that you can still run on multiple servers even when you don't have a job scheduler available to you?  We think this is possible and should be easy to combine with a script to solve problem 1. above.

## The Solutions

To solve these problems we have decided to take DM forward in four important ways.

1. Add more automated tests
  * Add tests to test the DM interface
  * Add tests to make sure DM runs commands as expected.
2. Move SGE and "multihost" (see point 3.) modes to a system that deals with complex command lines gracefully
  * Write all commands to a single temporary perl script (referred to as `TEMP.pl` further down) at `DM->execute()` time
  * Instead of a command, write `TEMP.pl <unique job number>` to makefile
  * When `TEMP.pl` is run, `TEMP.pl` shall echo the command it is running, block and return the command's exit status when the command finishes
  * If DM is run in `dryRun` mode, run DM in "localhost" `dryRun` mode instead to facilitate debugging of command lines
3. Add a "multihost" mode to allow running of jobs on multiple hosts without the requirement for an SGE environment
4. Move DM to a Moose-based system
  * Reduce the number of interface options
  * Move away from the batch job overrides that allow any input to allow only specific options and throw errors if unallowed options are specified
  * Allow both unnamed and named argument lists for `addRule` and `jobArray` commands

I am forking three branches from the master branch to address these poinst:
* `testing` will be where we add anything to do with point 1.
* `wrapCommand` will be where we implement point 2.
* `moose` will be where we address point 4.

Once development on the `wrapCommand` branch is complete, we will merge it with `master` and fork a new branch called `multihost` to implement point 4.
