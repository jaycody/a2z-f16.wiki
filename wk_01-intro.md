# wk_01-intro

## requirements
- github wiki for notes
- github pages to publish excersises

### setup github pages
see shiffman's [gh-pages tutorial][1]  
#### steps
1. setup repo
2. add 'gh-pages' branch to repo
3. set default branch to gh-pages
  - repo --> Settings --> Branches 
4. delete master branch
  - repo --> branches --> master --> trash
5. url = username.github.io/reponame


### git commands with gh-pages
1. switch from master branch  
```git checkout gh-pages```  
2. cloning a gh-pages repo  
```
git clone git@....
git status
git add . -A
git commit -m "commit message"
git push origin gh-pages
```




[1]:https://www.youtube.com/watch?v=8HPYsDTk17A