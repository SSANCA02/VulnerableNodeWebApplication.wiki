# A1 Injection

SQL injection is a method of injecting intrusive code to perform operations on a database.

We can perform a SQL injection on the login screen. This attack is done by writing certain sentences in the email input of the form so that, when it is sent, it concatenates with our request to our database, modifying it. In the following code snippet we can see the vulnerable code.

```Javascript
router.post('/login', function(req, res, next) { `
    var email = req.body.email; 
    var password = req.body.password;
    const query="SELECT * FROM user WHERE email = '" + req.body.email + " ' AND password = '" + req.body.password + "'";
        connection.query(query , (err, rows ) =>{
            if(err) throw err
            // if user not found
            if (rows.length <= 0) {
               res.send(401);
            }
            else { // if user found
                req.session.userId = rows[0].iduser;
                req.session.role = rows[0].role;
                console.log('User logged.');
                res.send(rows);
            }            
        })
});
```

Some of the sentences that, by entering them in the email field of the login screen are the following.

`' or 1=1 --`

`' or '1=1' -- `

`' or '1'='1' -- `

`' or 1=1-- `

`' or 'a'='a' --`

`?' or 1=1 --`

`' or 'unusual' = 'unusual' --`

`' or 'something' = 'some'+'thing' --`

`1' or 1=1 --`

`1' or '1=1' --`

`1' or '1'='1' --`

`1' or '1=1' --`

`a' or 1=1; --`

`' or name is not NULL --`

`' or email is not NULL --`

`' or password is not NULL --`

`x' or name like 'test' --` `// Sentence taking advantage of the existence of an account in the name of test`.

To fix this, use question mark in our database request code. Also sanitise the user input before sending it to the SQL query, for example by using validator-js. Applying these rules leaves us with:

```Javascript
 router.post('/login', function(req, res, next) {
    var email = req.body.email;
    var password = req.body.password;
    //validate email and password, we can validate password with isWhitelisted
    if(!validator.isEmpty(email) && !validator.isEmpty(password) && validator.isEmail(email) && !validator.isWhitelisted(password, "#'<>!")){
        var email = req.body.email.normalizeEmail(); //normalizamos email
        var password = req.body.password;
        connection.query('SELECT * FROM user WHERE email = ? AND password = ?', [email, password], function(err, rows){
                if(err) throw err
                // if user not found
                if (rows.length <= 0) {
                    res.send(401);
                }
                else { // if user found
                    req.session.userId = rows[0].iduser;
                    req.session.role = rows[0].role;
                    console.log('Usuario logeado.');
                    res.send(rows);
                }            
            })
    } else{
        res.status(404).send('Invalid email or password.');
    }
});
```

Therefore to avoid this kind of dangerous attacks in NodeJS we can follow the following solutions:

* Do not concatenate strings in the SQL request. 
* Use prepared statements with question marks. The advantage of using the question mark is that it will match the data comparison only to a particular column. Even if the input is modified, the modified input value will be matched against only one column, which will not expose the data. 
* Sanitise the user input. If possible both on the client side and on the server side, as the received data cannot be considered reliable. 
* Client-side data validation allows, for example, to warn the user that the email field he/she has just filled in does not contain a valid email address. It also warns if fields are missing or if invalid characters are being used. 
* You should also validate the data on the server side, for example using validator-js, without ever trusting the data passed from the client, as an attacker can alter the network request.
