##  Cookie manipualtion

For each page within the application it is necessary to check the user's identity again. In this application, for example, this is done by means of cookies to know the role of the user, to show the typical error to the developers of using cookies wrongly.

Vertical privilege escalation is possible if the user-controlled key is actually a cookie indicating administrator status, which allows the attacker to gain administrative access.

Therefore the user will only need to access his cookies and switch from the "user" role to the "admin" role. 

It is desirable to use other types of data to perform these functionalities or to implement integrity checks in order to detect unauthorised modifications.