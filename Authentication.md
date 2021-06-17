## Server and client authentication

The messages are exchanged between two clients through the server, which acts as an intermediary. When the application starts, the server must authenticate using a certificate released by a trusted certification authority. Thanks to this certificate, the client can obtain the server's public key and be sure that the server is what we expect it to be. Once the server is authenticated, the client sends to it the credentials to perform the login. The username is in the clear, but the password is hashed and encrypted with the server public key. Passwords are in a file on the server: the usernames are in the clear, and the passwords are hashed. The messages contain nonces to avoid replay attacks.

![authentication](resources/authentication.png "Authentication")

### Message format

 ```
 // Message M1
---------------
|0|username|nc|
---------------

// Message M2
-------------------------------
|IV|encrypted_key|cert_s|nc|ns|
-------------------------------

// Message M3
-------------------------------
|IV|encrypted_key|H(H(psw),ns)|
-------------------------------
```
