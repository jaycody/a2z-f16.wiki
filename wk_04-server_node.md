## webserver with node.js and Express

#### node
- Node.js is a JavaScript framework for writing server-side applications.
- In its simplest form it allows you to trigger small JavaScript programs from the command line without any browser involved.
  - For example, assuming node is installed if you write a JavaScript program in a file called hello.js:
`console.log('Node works!');`
  - And then execute it from terminal
>
```
$ node hello.js
Node works!
```

#### create package.json with npm init
- it’s generally good practice to include a **package.json** file with each node project.
- **package.json** stores metadata about your project like author, license, as well as any dependencies on other node packages.
- either manually create the file, OR
- OR run the npm init command
  - `npm init` will prompt you with a series of questions.

```
# creates package.json`
$ npm init    
```

#### create node_modules
```
#will install all modules listed as dependencies in package.json.
npm install
```
## Express.js
'a fast, unopinionated minimulist, web framework for node.js'    
[http://expressjs.com/](http://expressjs.com/)  
#### install Express.js
`npm install express --save`  


##### what is Express.js?
Express includes hooks for the usual things you want to do with a web server:
- serving static files
- hosting files and
- getting query input from a user.
- Once it’s installed, the way to access code from a node package is through the `require()` function.  
> `var express = require('express');`

- With a reference to express, you can then create an express “app”:  
>`var app = express();`

- The `app` is now a variable that holds an express instance, and allows for the implementation of Express functionality on that instance.
- For example:

###### listen to connections on a certain port:
- The callback is triggered when the
>`var server = app.listen(3000);`

###### serve static files:
- For example, if you have a p5.js sketch (with an index.html file) and you place it in a folder called public, you can say:  
>`app.use(express.static('public'));`

`node server.js`  

#### restart the server with nodemon server.js
- forget about `control + c`
- use `nodemon -g` to restart the node server every time I update the code, so that I don't have to hit control+Z everytime.
>`sudo npm install nodemon -g  # globally`

- now use
`nodemon server.js`
- to restart at anytime from nodemon, use:  
`rs`
______________

#### Cannot GET /
