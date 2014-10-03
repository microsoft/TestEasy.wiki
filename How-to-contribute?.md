How to contribute?
======

### Dev Workflow

When you are planning to contribute and add some feature or bug fix for TestEasy
- Clone latest master branch
- Create a local branch: 
  - Bug-XXXX for a bug, 
  - Feature-XXXX for a feature
- Implement your changes 
- Make sure that you added tests for your feature, run them and all existing tests and all of them passed
- Send a pull request (see How to send a pull request and check in your changes?)
- After following up with all feedback 
  - If you are a contributor in TestEasy project, follow steps in section _“How to send pull request and check in your changes?”_
  - If you are not contributor then ask some contributor to check in your change

### How to send pull request and checkin your changes?

- to commit the PR to the repo do not use the Big Green Button. Instead, do a typical push that you would use with Git (e.g. local pull, rebase, merge, push). 
- after following up with feedback combine (“squash”) all your commits into one commit
- push your branch to master branch

Here are sample commands that one would normally use for recommended workflow:
- Start your feature changes: 
  - Git checkout master
  - Git pull
  - Git checkout -b feature-xxx
- Submit a pull request:
  - Git commit -am ""
  - Git push origin feature-xxx: feature-xxx –u
- After there was some feedback =, do your fixes and submit another pull request:
  - Git commit -am feedback 1"
  - Git push origin feature-xxx
- Combine all commits into one:
  - Follow steps here: http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html
- Checkin final changes
  - Git checkout master
  - Git pull 
  - Git checkout feature-xxx
  - Git rebase master	   
  - Git checkout master
  - Git merge feature-xxx
  - Git push origin master
