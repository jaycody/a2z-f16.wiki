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


## ROUTES with Express
#### Request-Response Protocol
##### GET request includes CALLBACK
Callback triggered when the route is accessed  
```
app.get('/someroute', sayHello);

function sayHello(request, reponse){
  response.send('Say Hello');
}
```

#### request.params PROPERTY
Use `params` to access search terms in the url, those that follow ':'
```
app.get('/someroute/:entername', sayHello);

function sayHello(request, reponse){
  var data = request.params;
  var name = data.entername;
  response.send('Say Hello to ' + name);
}
```

#### request.query PROPERTY
`var name = request.query.variableFoo`  
Use `query` to access data associated with a user's `request`  
`http://server.com/someroute?name=Jason`  
The value of `name` can be accessed via `query` property of `request`  

```
// given http://server.com/someroute?name=Jason

app.get('/someroute', sayHello);

function sayHello(request, response){
  var name = request.query.name;
  response.send("Hello " + name);
}
```

### URL query string vs REST API
##### REST
> Representational_state_transfer)   

- Instead of a query string `../someroute?name=Jason`, the API pulls out command and parameters forom the route itself.
- 'variables' are notated by a ':' in the URL
- variables are accessed via the `params` property  
`app.get('/hello/:name/:age', sayHello)`  

#### RESTful routes with parameters


#### Sentiment Analysis API
_________________

## node's File System module (fs)
### load and read a file with fs.readFileSync
```
var fs = require('fs');
var data = fs.readFileSync('words.json');
var words = JSON.parse(data);
console.log(words);  // reads the raw data (looks like hex '<Buffer 7b 0a 20 20....')
```
#### fs.readFileSync
Synchronous read from a file means nothing else will happen until this finishes. Nothing will happen simultaneously.  No callback loops will be initiated.  Compare to `fs.readFile`
#### JSON.parse(data)
This reads the raw data which would otherwise look like hexadecimal or something like `<Buffer 7b 0a 20 20....`
