# A6 Security Misconfiguration

## Default accounts

The default accounts and their passwords are still active and unchanged, some of them being "admin@email.es" with password "admin" and "test@email.es" with password "test". This can lead to such accounts being brute-force-entered very easily, so they should be removed once the application is finished.


***

## Mass Assignment

Mass Assignment is a vulnerability in which an active login pattern in a web application is abused to modify data elements that should not normally be allowed to be accessed by the user, such as password, permissions granted or administrator status. In this application, the vulnerability is in the login screen. When registering, a request will be sent with all user attributes, including the role.

```Javascript
await axios.post("http://localhost:5000/user", {
                password: this.password,
                name: this.name,
                surname: this.surname,
                role: 'user',
                email: this.email
              });
```

An attacker could see the traffic of such a request and repeat the request by changing the role to administrator. As a workaround, in this case, this assignment could be done on the server side. 


***

## HttpOnly flag

To prevent XSS attacks via JavaScript, a method was devised to protect cookies from this type of theft: a flag that tells the web browser that the cookie can only be accessed via HTTP: the HttpOnly flag. The use of the HttpOnly flag when generating a cookie helps mitigate the risk of the client-side script accessing the protected cookie, if the browser supports it. In our case we do not have it enabled:

```Javascript
var sessionMiddleware = session({
    secret: 'secret key',
    resave: true,
    saveUninitialized: true,
    cookie: {secure: false, httpOnly: false }
  });
```

To fix this, the value of this flag must be set to true in the middleware used:

```Javascript
var sessionMiddleware = session({
    secret: 'secret key',
    resave: true,
    saveUninitialized: true,
    cookie: {secure: false, httpOnly: true }
  });
```