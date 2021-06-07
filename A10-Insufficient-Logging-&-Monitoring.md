# A10 Insufficient Logging & Monitoring

Insufficient logging and monitoring is the basis of almost all major security incidents. This can occur when auditable events, such as logins, logon failures, and high-value transactions are not logged. 
In our application we have used Winstonjscite to log logins, logouts, new user registrations and password modifications. This is not sufficient because, if a brute force login attack were to occur, there is no record of when and how many times it could have occurred and with which credentials. 

It is therefore recommended that login and access control errors in particular be monitored. It is important to set up alerts for suspicious behaviour as mentioned above and to have a response plan, such as banning a certain IP after N authentication attempts or similar.