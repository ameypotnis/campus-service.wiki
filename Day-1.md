# Git version control systems basics

### Git installation
1. Install git on your machine [download git](https://git-scm.com/downloads)
2. Open cmd/terminal and execute following commands
```
cd c:\
git clone https://github.com/ameypotnis/campus-service.git
```

This should create 'campus-service' directory and get latest campus-service application/services github code in it. 

### Common git commands
Basic git commands to be executed in c:\campus-service dir (in command prompt) for daily work

* Get latest code from github
```
git pull --rebase
```
* Add your changes to local git
```
git add <filename>
```
or to add all local changes to git use
```
git add *
```
* Commit these changes to local git using meaningful information message
```
git commit -m "Meaningful commit message"
```
* Send committed changes to github site
```
git push origin master
```

More information available on [git guide](http://rogerdudler.github.io/git-guide/)