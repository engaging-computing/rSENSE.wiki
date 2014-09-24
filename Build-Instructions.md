Last Updated: September 24, 2013

<hr>

## I. Merging Pull Requests
More details coming soon.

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

4) Pull the latest version of master.
```
$ git pull origin master
```

5) Logout of dev.
```
$ logout
```

## III. Testing
Everyone in the lab is a tester. The testing evaluation forms are as following:<br>
1) [Basic Tests](https://docs.google.com/document/d/1CqEivc1gl3Y9er-lw01lz5nky8wNFORurM5BzRpE-oU/edit?usp=sharing) are a standard set of procedures<br>
2) [Specific Tests](http://rsense-dev.cs.uml.edu/testing) encompass all new changes made the website since the last release

##IV. Post-testing
Go through testing results and make judgments on what to do next:
- Possibly create new bugs or fix things.
- Note when an issue failed testing. Determine whether this failed issue will hold back the release if it cannot be fixed.
- Close all issues that have been marked “In-Testing” and passed testing.

## V. Push to live
<ol>
<li>While still logged into rsense@rsense-dev.cs.uml.edu, run git describe --tags (to view tags)</li>
<li>git tag v4.1 (to add new tag name)</li>
<li>git push tag v4.1 (new tag for release)</li>
<li>git push tags --tags</li>
<li>logout</li>
<li>ssh rsense@rsense.cs.uml.edu</li>
<li>cd rSENSE</li>
<li>git status</li>
<li>git checkout <uncommitted files></li>
<li>Run git pull --tags
<li>git checkout v.4.0 (last release tag)</li>
<li>cd ..</li>
<li>Run ./deploy.rb v4.1 (current release tag)</li>
<li>Poke fun at live to make sure stuff actually works.</li>
</ol><br>

<hr>

<b>Removing a bag tag that’s been pushed</b><br>
git tag -d v# removes bad tag<br>
git status<br>
git diff FILENAME<br>
git checkout FILENAME<br>

(FILENAME=name of the file that’s causing problems; this happens a lot with Android)<br>

<hr>

<b>Dev</b><br>
rsense-dev.cs.uml.edu

<b>Live</b><br>
rsense.cs.uml.edu which redirects to
isenseproject.org