# Broken Authentication

## Insecure Session Secret

In the following code snippet belonging to backend/index.js, the creation of the session secret key is performed. It is insecure as it allows brute force attacks or automated attacks.

```Javascript
...
var sessionMiddleware = session({
    secret: 'secret key',
    resave: true,
  });
...
app.use(sessionMiddleware);
...
```

The session secret is more secure if it is created randomly. This can be solved by using keys with unique, long and secure random generations, e.g. using crypto-random-string. 

```Javascript
import cryptoRandomString from 'crypto-random-string';
...
var sessionMiddleware = session({
    secret: cryptoRandomString({length: 30}),
    resave: true,
  });
...
app.use(sessionMiddleware);
...
```

***

## Insecure Passwords

Allowing weak or well-known default passwords, such as "password1" or "admin/admin". This happens in the panel frontend/register.vue when a user registers. There is no validation when a user registers about password security, only whether or not the email is already registered.

```Javascript
...
if (isEmailUsed()){
    this.error = `Email is already in use`;   
} else {
    this.register()
}
...
```

This can also be helped by the aforementioned validator-js library, with a validator called "isStrongPassword" that checks if a password is secure and allows the use of custom requirements, both client-side and server-side.

```Javascript
if (isEmailUsed()){
    this.error = `Email is already in use`;   
}else if(this.isPasswordOk()){
    this.error = `Password must be at least 12 digits long and contain both letters and numbers.`;
} else {
    this.register()
}
...
this.isPasswordOk()(){
    return isStrongPassword(this.password, [minLength: 12, minNumbers: 1] );
}
```

Likewise, validation of the strength of the password must be maintained when the user decides to change it in his/her profile.

***

## User Enumeration

Username Enumeration consists of checking the existence of user accounts in the web application. Most commonly, this problem occurs in login forms, where an error similar to "the password is not correct" is returned, indicating that the first parameter, e.g. the username, was correct. Knowledge of this first part can be used to perform a brute force attack. In our application it is placed in the registration screen as can be seen in, as it warns you if an email is already in use.

![Register ](https://imagizer.imageshack.com/img923/3482/J2JQrf.png)

And also on the login screen when you enter a correct email address even if the password is not correct.

![Login](https://imagizer.imageshack.com/img922/9982/jWi3Ew.png)

As a solution, a common message should be set for both cases, e.g. "Bad credentials". As an additional tip, a mechanism should be implemented that temporarily blocks the user's IP address after N authentication attempts.