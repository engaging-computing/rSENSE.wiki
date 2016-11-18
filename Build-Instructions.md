Last Updated: May 1, 2015

<hr>

## I. Reviewing Pull Requests
Please see the [Wiki page](https://github.com/isenseDev/rSENSE/wiki/Reviewing-Pull-Requests) for reviewing pull requests for more details.

## II. Push to dev
1) ssh into dev.
```
$ ssh rsense@rsense-dev.cs.uml.edu
```

2) cd into the rSENSE repo.
```
$ cd rSENSE
```

3) Check for any files that have not yet been committed. Check with Jim or Jeremy on these files. Also verify you are on the master branch.
```
$ git status
```
You may need to checkout files depending on the situation. Always checkout the schema.

```
$ git checkout file_name
```

4) Pull the latest version of master.
(NOTE: This single command should run bundle install, do any migrations, compile assets, and restart apache, but I watch the command run to verify this all actually happens. If you need to manually run any commands, please see the deploy.rb file in the directory directly above rSENSE. It contains all the commands you need for this stage.)
```
$ git pull origin master
```
5) Run deploy script
```
$ ./deploy.rb
```
6) Logout of dev.
```
$ logout
```

## III. Testing
Everyone in the lab is a tester. The testing evaluation forms are as follows:<br>
1) [Basic tests](https://docs.google.com/document/d/1CqEivc1gl3Y9er-lw01lz5nky8wNFORurM5BzRpE-oU/edit?usp=sharing) are a standard set of procedures repeated every release<br>
2) [Specific tests](http://rsense-dev.cs.uml.edu/testing) encompass all new changes made to the website since the last release

##IV. Post-testing
Go through testing results and make judgments on what to do next.
- Possibly create new bugs.
- Make any necessary fixes.
- Note when an issue failed testing. Determine whether this failed issue will hold back the release if it cannot be fixed on the spot. Also, remove the "In-Testing" tag from this issue.
- Close all issues marked “In-Testing” and passed testing.

## V. Push to live
1) Create a new release on GitHub [here](https://github.com/isenseDev/rSENSE/releases). (NOTE: Do not complete this step until you are actually ready to release.)<br><br>
2) Click Draft a new release.<br><br>
3) Enter Tag version, Release title, and a description.<br><br>
4) Click Publish release when finished.<br><br>
5) ssh into live.
```
$ ssh rsense@rsense.cs.uml.edu
```
6) cd into the rSENSE repo.
```
$ cd rSENSE
```
7) Check for any files that have not yet been committed. Check with Jim or Jeremy on these files. Also verify you are on the master branch.
```
$ git status
```
You may need to check these files out. Always checkout the schema.
```
$ git checkout file_name
```

8) Checkout the last release. v#.# is the version number of the LAST release.
```
$ git fetch origin
$ git checkout v#.#
```

9) Go back one directory. (This is where the release script lives.)
```
$ cd ..
```

10) Release! Important: v#.# is the version number of THIS release.
```
$ ./deploy.rb v#.#
```

11) Poke fun at live to make sure stuff works.

<hr>

#### Dev
[rsense-dev.cs.uml.edu](http://rsense-dev.cs.uml.edu/)

#### Live
[isenseproject.org](http://isenseproject.org/)