Welcome to the campus-service wiki!

# Campus-service
Campus-service is a repository of set of applications/services developed by engineering students

This is day wise break up of tutorial and tasks to be followed by students
## Day 1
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

1. Get latest code from github
```
git pull --rebase
```

2. Add your changes to local git
```
git add <filename>
```
or to add all local changes to git use
```
git add *
```

3. Commit these changes to local git using meaningful information message
```
git commit -m "Meaningful commit message"
```

4. Send committed changes to github site
```
git push origin master
```

More information available on [git guide](http://rogerdudler.github.io/git-guide/)