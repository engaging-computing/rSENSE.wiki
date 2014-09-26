Last Updated: September 24, 2013

<hr>

## I. Merging Pull Requests
### Reviewing Pull Requests

#### Getting a patch reviewed and landed is a three step process.

A pull request should be created (or refreshed) and assigned (on GitHub) to someone with the appropriate knowledge base to review the code *properly.* The reviewer selection process is left to the patch creator’s discretion, but there are guidelines listed below.
The reviewer should use the GitHub UI to leave any notes or suggestions on the pull request. It is generally recommended that the reviewer checks out the reviewee’s branch to test it manually.  This can be done by adding the reviewee’s repository as a remote and simply checking out the pull request branch (further details below).

	If the reviewer deems the patch unready to be pulled, he/she should assign the patch back to the reviewee and the process returns to step one.

	If the patch is ready to be pulled, it should be labeled ‘Reviewed’ and assigned to the release manager.

The release manager will merge in the patch, label the corresponding issue ‘In-Testing,’ and add a note for testers regarding how to test the change.

#### Choosing a Reviewer

Generally, patches can be categorized as one of three kinds:

Framework/Backend (rails)
Visualization (coffee script)
User Interface (html, erb, and scss)

Reviewers by category:
**Jim**, Jeremy, Anthony
**Jeremy**, Jake, Jim
**Kate**, Anthony, Jake

For significant patches, please select the name in bold. Otherwise, feel free to select another person in the listed category. Please **never** review your own patch.

#### Checking Out a Reviewee’s patch

To set up a remote for the other person, substitute ‘username’ with the reviewee’s GitHub username and use the following:
```
$ git remote add username https://github.com/username/rSENSE.git
```
To checkout the reviewee’s branch, substitute ‘username’ with the reviewee’s GitHub username and ‘branchname’ with the name of the branch you are reviewing and use the following:
```
$ git fetch username
$ git checkout username/branchname
````

## II. Push to dev
1) ssh into dev.
```
$ ssh rsense@rsense-dev.cs.uml.edu
```

2) cd into the rSENSE repo.
```
$ cd rSENSE
```

3) Check for any files that have not yet been committed. Check with Jim or Jeremy on these files.
```
$ git status
```
You may need to check these files out.
```
$ git checkout file_name
```

4) Pull the latest version of master.
```
$ git pull origin master
```

5) Logout of dev.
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
1) Create a new release on GitHub [here](https://github.com/isenseDev/rSENSE/releases).<br><br>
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
7) Check for any files that have not yet been committed. Check with Jim or Jeremy on these files.
```
$ git status
```
You may need to check these files out.
```
$ git checkout file_name
```

8) Checkout the last release. v#.# is the version number of the last release.
```
$ git checkout v#.#
```

9) Go back one directory. (This is where the release script lives.)
```
$ cd ..
```

10) Release! v#.# is the version number of this release.
```
$ ./deploy.rb v#.#
```

11) Poke fun at live to make sure stuff works.

<hr>

#### Dev
[rsense-dev.cs.uml.edu](http://rsense-dev.cs.uml.edu/)

#### Live
[isenseproject.org](http://isenseproject.org/)