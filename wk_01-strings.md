### my notes for wk_01-strings

## DOM Manipulation
[my gung-fu for this exercise][3]
### create HTML elements in p5.js

#### create common HTML elements
`createCanvas()`  
`createP()`  
`createDiv()`  
`createButton()`  
`createImg()`  

#### use `createElement()` for all other elements
`createElement('<HTML tag>', '<content>');`  
example  

`createElement('h1', 'created by createElement');`  

### manipulate DOM elements
The create functions make objects that hold all the information about that element and allow you to execute functions on that object. Example: Call the following functions on HTML objects.  
`position()` - applies absolute positioning to an element   
`html()`  - change the CONTENT of an element

### Handling DOM Events with Callbacks

### Interact with DOM with sliders, buttons and text inputs

### Other events and inputs  
[7.6 shiffman vid][4]
`mouseOver()`  
`mouseOut()`  
`changed()`
`input()`


-----------------
## Misc
`clear()` when called in draw instead of `background()` makes the canvas transparent

### Git: create a new remote branch
1. create the new branch locally
`git checkout -b <branch-name>`  
`git checkout -b devTest`

2. Push to create the new branch on the remote server.  Use the '-u' option to set the upstream branch such that a subsequent pull will pull this new branch  
`git push -u <remote-name> <local-branch-name>`
`git push -u origin devTest`

3. Teammates reach the branch with:
`git fetch`  
`git checkout origin/devTest`

4. Having used '-u' to specifiy upstream, I can continue to work on my branch with 
`git push`

5. Teammates can push to my branch by pusing explicitly
`git push origin HEAD:refs/heads/my_branch`

6. or teammates can track my branch to avoid all the extra arguments to push
`git checkout --track -b my_branch origin/my_branch` 
`git commit`  
`git push`  

7. simplified in git2.0 by configuring git with 
`git config --global push.default current`  
`git push -u` will now track remote branches on same name (w/o adding the extra options)  

8. To pull and update ALL remote branchs  
`git remote update`

9. To list all branches
`git branch`







-----------------------
## tech setup & workflow
- **github wiki** for notes
- **gh-pages** to publish exercises 
- node.js
- **http-server** node package
     - runs a local webserver to serve the local dev files  
     
```
# install globally
     $ sudo npm install http-server -g

# start webserver inside root of project directory
     $ http-server
# the package returns a url of localhost + default port (127.0.0.1:8080). copy paste to browser

# to change the default port, or to create multiple servers, each server on a different port:
     $ http-server -p8099
     $ http-server -p8100
```
- A note about a dynamic root using http-server 
  - start http-server in jaycody/ to give local dev server the same root position as the live gh-pages server jaylab.io/ . Otherwise the root folders will be offset by the depth in which http-server is running inside of a gh-pages based project.  I *could* run http-server deep inside a project, serving up a particular exercise, for example, but the paths to root (and the p5 libraries) from the project's index. would be incorrect, resulting in a 404)
- LiveReload
  - to auto update upon change.  works in conjunction with http-server 
- Atom packages
     - **atom-beautify** for autoindenting code and such (use atom keymapping to set this to CMD+t)
     - **atom-live-server** (either this or http-server)
- p5.js


### setup github pages  
(see shiffman's [gh-pages tutorial][1])  
1. setup repo
2. add 'gh-pages' branch to repo
3. set default branch to gh-pages
  - repo --> Settings --> Branches 
4. delete master branch
  - repo --> branches --> master --> trash
5. url = username.github.io/reponame

#### can gh-pages retain symlinks? 

#### git commands with gh-pages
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

-----------

## [assignment from shiffmnan's a2z repo](https://github.com/shiffman/A2Z-F16/wiki/Week-1-Homework)
1. Add something that inspires you to [this page of references](https://github.com/shiffman/A2Z-F16/wiki/References).
2. Read / watch
  * [Darius Kazemi Eyeo Talk](https://vimeo.com/176981293)
  * [Lynn Cherny Eyeo Talk](https://vimeo.com/178239200)
  * Virtual Muse excerpt (sent via e-mail)
3. Find a source text and manually perform one of the mashup techniques below (or one of your own invention.)  Create a webpage with the results using some combination of HTML, CSS, and/or JavaScript. Host the page on github pages (or your own server). There is no need for programming for this assignment, it's just about getting set up in an environment and starting to think about creative ways to play with text.  However, you may choose to include animated or interactive elements if you like.  Think about creative ways for the page to be "self-documenting", i.e. instructions for the text mashup, references, etc.
   * "Cut-ups"
      * [Cut-up Method](http://www.writing.upenn.edu/~afilreis/88v/burroughs-cutup.html) from  Leroi Jones, ed., The Moderns: An Anthology of New Writing in America (NY: Corinth Books, 1963).
      * [Cut-up machine](http://www.languageisavirus.com/cutupmachine.html#.VfHCY51Viko)
   * "Erasures"
      * [Erasure Poetry](https://en.wikipedia.org/wiki/Erasure_(artform))
      * [Make an online Erasure](http://erasures.wavepoetry.com/erasures.php?sourceid=23)
   * "N+7" or "V+__"
      * [N+7 technique](http://www.languageisavirus.com/articles/articles.php?subaction=showcomments&id=1161978000#.VfHDT51Viko)
      * [N+7 machine](http://www.spoonbill.org/n+7/)
   * Jackson Mac Low and the Diastic Technique
      * Excerpt from Virtual Muse: Experiments In Computer Poetry pgs. 95-96
      * [Science, Technology, and Poetry: Some Thoughts on Jackson Mac Low](http://research.amnh.org/users/mordecai/papers/jml_fest.html)
      * [Online Diastic generator](http://www.eddeaddad.net/eDiastic/)


### Check out these examples from the ITP class
* Name -- [link name](link url), any comments or other links
* Joakim -- [KeyCode](https://quach90.github.io/A2Z-Week1/)
* Becca -- [Finnegans Wake-ify](http://rebecca-ricks.com/blog/Finnegans-wakeify/index.html)
* Isabel -- [Text Mixage](http://isabel-donlon.com/a2z/week1/) 
* Ruta -- [Vertext](https://rutaitp.github.io/week1/)
* Ondina -- [Walt Whitman] (https://ondinafrate.github.io/Walt-Whitman-Poem/)
* Chelsea -- [Weight of Words] (https://chelseapfohl.github.io/weightofwords/weightofwords/)
* Daniel -- [The Language ReCreation Machine](http://danielsilber-baker.com/pinegrowHW_week1/)
* Chino -- [add-subtract](https://chjno.github.io/a2z/add-subtract/)
* Jared -- [Shuffling Poems](http://www.gemuse.org/2016/09/09/a-machine-for-shuffling-poems/)
* Jessica -- [Color Substitution](https://jessipedia.github.io/color_substitution/)
* Leslie -- 
* Marcela -- [ Synonyms & Uppercase letters](http://itp.marcelanowak.com/synonyms-uppercase/)
* Nikita -- [Trini Language Mashup](http://nikitahuggins.com/Projects/A-Z/trini_mashup/)
* Ravyn -- N+7 (https://ravynwhitley.github.io/a2zweek1hw/)
* rebecca l -- [Permutation Nation!] (http://oldobjectsnewideas.com/_a2Z/_hw1/)
* Serena -- [Poetry Exchange] (https://serenaparr.github.io/PoetryProgramming/)
* Viniyata -- [Soundstories](http://itp.viniyatapany.com/programming-a2z/paz-week1/)
* Ying -- [Clean Your Vocabulary Wall!] (http://heying.info/Vocabulary_Wall/)



[1]:https://www.youtube.com/watch?v=8HPYsDTk17A
[2]:https://youtu.be/uNQSVU0IKec?list=PLRqwX-V7Uu6YrbSJBg32eTzUU50E2B8Ch
[3]:http://jaylab.io/a2z-f16/wk_01-dom/01-create_html/
[4]:https://www.youtube.com/watch?v=HsDVz2_Qgow&list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX&index=6