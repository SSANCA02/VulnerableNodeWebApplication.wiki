# A3 Sensitive Data Exposure

## Unencrypted communications (HTTP/HTTPS)

Our application uses HTTP as its protocol, which is an insecure protocol and is susceptible to man-in-the-middle and eavesdropping attacks. The HTTPS protocol, on the other hand, uses SSL/TLS and prevents other users from intercepting the information transferred between the client and the web server.

As it is an application running on a local server, we can use https-localhost, in order to be able to use the HTTPS protocol using a local trust certificate.

However, SSL has now been found to be vulnerable, and its successor TLS should be used, with the most up-to-date version possible.


***

## Transmission of data in clear text

Data is transmitted in clear text over HTTP, so the information should be encrypted, especially sensitive content such as passwords. For this we have several options that are easy to implement, such as bycript or crypto, both of which are viable for working with NodeJS. An example has been proposed with crypto, in which we create the encrypt and decrypt functions, and that we can use to protect our passwords, storing them in the database also encrypted.


```Javascript
import crypto from 'crypto';

const algorithm = 'aes-256-ctr';
const secret = crypto.randomBytes(32);
const iv = crypto.randomBytes(16);

const encrypt = (text) => {
    const cipher = crypto.createCipheriv(algorithm, secret, iv);
    const encrypted = Buffer.concat([cipher.update(text), cipher.final()]);
    return {
        iv: iv.toString('hex'),
        encryptedData: encrypted.toString('hex')
    };
};

const decrypt = (hash) => {
    const decipher = crypto.createDecipheriv(algorithm, secretKey, Buffer.from(hash.iv, 'hex'));
    const decrpyted = Buffer.concat([decipher.update(Buffer.from(hash.encryptedData, 'hex')), decipher.final()]);
    return decrpyted.toString();
};
```


***

##  Sending complete data


The GET request at http://localhost:5000/users sends the complete user object to the frontend, including the password, which is potentially dangerous. 

```Javascript

// Get All users
export const getUsers = (result) => {
    db.query("SELECT * FROM user", (err, results) => {             
        if(err) {
            console.log(err);
            result(err, null);
        } else {
            result(null, results);
        }
    });   
}
```

Even if the password is not sent, it is essential that only the necessary information is sent rather than the whole object.


```Javascript
// Get All users
export const getUsers = (result) => {
    db.query("SELECT name, surname, email, role FROM user", (err, results) => {             
        if(err) {
            console.log(err);
            result(err, null);
        } else {
            result(null, results);
        }
    });   
}
```