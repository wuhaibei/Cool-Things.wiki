# Cool Things 1: Hook up session with NODE.JS

Express makes session management much easier, Let's take a look!

Our Target is to use sessions to keep track of users as they explore through your site. (it is a key to any responsive web application.) 

The standard way is to do this in express:

    var express = require('express');

    var app = express();

// Since sessions use cookies to keep track users we need both the cookie parser and the session framework. 
// It is important to note that the cookie parser is used before the session, this order is required for sessions to work

    app.use(express.cookieParser());

// Provide a secret to the session initializer
// Which provides a little more security for our session data

    app.use(express.session({secret: 'fin_let_me_in'}));

##Cool, you can access the session from the req now

    app.get('/', function(req, res){

    // req.session can retrieve the session data now

    });

Only one major issue with our session: All of the user sessions are lost whenever we restart our app, which presents a problem with our updating process. One of the best ways is to use an external store for the session data. More specifically, for example, we can store the session in the mysql database. This way the session data is completely separate from our application.

##To set up mysql with Express sessions, we need an extra module. 

    var express = require('express');  
                 
    var MySQLStore = require('connect-mysql')(express);
    
    var options =  { 

        config: {

            user: 'dbuser', 

            password: 'dbpassword', 

            database: 'db'    
        
        },

        table: 'sessions', // the name of the database table that should be used for storing sessions. Defaults to 'sessions'

        secret: 'blah', // key that will be used to encrypt session data. 

        algorithm: 'aes-256-ctr' // the algorithm that should be used to encrypt session data

    }; 

    var app = express(); 

    app.use(express.cookieParser()); 

    app.use(
    
        express.session({secret: 'fin_let_me_in',
 
        store: new MySQLStore(options) // this tell express - save session record in the session table
    
    })); 

Here we go, we just need a little setup to get session rolling, is that cool?