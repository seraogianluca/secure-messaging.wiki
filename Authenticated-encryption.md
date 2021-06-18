# Authenticated encryption

The sessions messages must be encrypted, authenticated and protected against replay attacks. To this aim, we decided to use authenticated encryption with **AES-GCM-128**.

After encryption, each message has the following structure:
```
|IV|COUNTER|CIPHERTEXT|TAG|
```
The initialization vector is 12 bytes long, and it is randomly generated before each encryption. The counter is initialized to zero when a session starts, and it is incremented by one at each message encrypted. Both IV and counter are only authenticated (associated data). The counter is used to prove the freshness of the message. A message is fresh if the counter received is equal to the actual counter + 1. 