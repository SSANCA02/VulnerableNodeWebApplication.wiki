# A5 Broken Access Control

##  Vertical access control 

For each page within the application it is necessary to check the user's identity again. In this application, for example, this is done by means of cookies to know the role of the user, to show the typical error to the developers of using cookies wrongly.

Vertical privilege escalation is possible if the user-controlled key is actually a cookie indicating administrator status, which allows the attacker to gain administrative access.

Therefore the user will only need to access his cookies and switch from the "user" role to the "admin" role.



***

## Display of private publications by URL

A common mistake when developing an application is to use the identifier of the elements in the URL without checking that some elements can be seen if we modify the number of that identifier.

The same thing happens in our application, where following a normal behaviour without altering the URL everything is fine, but if someone enters the main page, selects one of the public posts and notices that there is a number in the URL, they could alter that number to end up discovering other people's private posts.

![View Priate Posts](https://imagizer.imageshack.com/img923/4945/CLSIJA.png)

Although the consequences of not doing so are quite serious, it is solved by checking the authorisation with middleware:


```Javascript
//Check if the post is public and if it is private see if it is an lss one
//postings of the authenticated user
var checkingprivatepost = function(req, res, next) {
    if (post.status == "0")
      return next();
    else if(req.post.user_id == req.session.userId)
        return next();
    else
      return res.sendStatus(401);
  };
```

***

##  Unauthorised User and Message Access

Although the application sends an error if the user is not registered when he wants to go to the path "/messages" or "/createpost", a registered user with the user role could only have access to "/createpost". Although it does not appear as an option in the menu, by modifying the URL it is possible to go to the path "/messages" or /"users".

This happens because in the middleware we have to authorise access to these paths, we are only checking that the user is logged in, that is, that he/she has a session identifier.

```Javascript
// Authentication and Authorization Middleware
var auth = function(req, res, next) {
    if (req.session.userId)
      return next();
    else
      return res.sendStatus(401);
  };
```

For paths that can only be requested as administrator, such as "/messages" or "/users", another path would have to be built to verify that the role is admin.

```Javascript
// Authentication and Authorization Middleware
var auth = function(req, res, next) {
    if (req.session.role == 'admin')
      return next();
    else
      return res.sendStatus(401);
  };
```