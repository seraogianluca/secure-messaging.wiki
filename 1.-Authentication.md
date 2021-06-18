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
------------------------------------------
|0|cert|g^b mod b|ns|<0|g^b mod b|nc>
------------------------------------------

// Message M3
------------------------------------------
|0|g^a mod b|<0|g^a mod b| ns>
------------------------------------------

// Message M4
---------------------------------
|0|IV|encrypted_key|user list...|
---------------------------------

```

## Client-Server session key establishment

Once the client and server are authenticated, they establish a session key. The ephemeral Diffie-Hellman protocol is used to guarantee the perfect forward secrecy. First, the parameters "p" and "g" are generated. Then, the client generates the parameter "a", computes the public key and sends it to the server. The server generates the parameter "b", computes its public key and derives the shared secret. Later, it sends its public key to the client that, in turn, derives the secret. The messages are encrypted with the respective public key. In the end, they share a session key.

![key establishment](resources/ke_cl_ser.png "Client-Server Key Establishment")

### Message format

 ```
// Message M1
-------------------------
|IV|encrypted_key|PKa_DH|
-------------------------

// Message M2
-------------------------
|IV|encrypted_key|PKb_DH|
-------------------------
```

