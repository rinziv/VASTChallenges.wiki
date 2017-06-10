To access the data from the browser we need a public middleware to provide an interface to data. We implement a simple RESTful interface with [Express.js](http://expressjs.com/) library. The data will be stored within an instance of SQLite database.

The final version of the server is available on the [GitHub](https://github.com/rinziv/VA2017/tree/master/express_rest) of the VA2017 course.

### Initialize Web Application
Let's create a new folder 
```
> mkdir express_rest
> cd express_rest
> npm init
```

Let' install required libraries. The `sqlite3` library is needed if we choose that DBMS system
```
>npm install express --save
>npm install sqlite3 --save
```

### Create server handler
```Javascript
// create a connector to access the database
var sqlite3 = require('sqlite3').verbose();
var db = new sqlite3.Database('vast2015_mc1.db');

// initialize express 
var express = require('express');
var restapi = express();


// define a simple entry point to retrieve all users
restapi.get('/users', function(req, res){
	db.all("SELECT distinct id FROM movs", function(err, rows){
		res.json(rows);
	})
})


// get all points of a specified user
restapi.get('/user/:id', function(req, res){
	var id = req.params.id;
	if(id){
		db.all("SELECT * from movs where id = ?", id,function(err,rows){
			res.json(rows);
		})
	}
})

// start listening 
restapi.listen(3000);
console.log("Listening on port 3000...");
```

We can run the server with the command `node server.js`. The server will be listening to the port 3000 of `localhost`. 
We can test if everthing is working by checking the following links from the browser:
```
http://localhost:3000/users
http://localhost:3000/user/2081811
```