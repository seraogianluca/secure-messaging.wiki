The session key establishment is performed using **Ephemeral Diffie-Hellman**: 
* As public parameters p and g, we used the standard OpenSSL parameters (`Crypto.cpp:404`).
* Both in authentication and in request to talk, each party generates his(er) public DH key, then sends it to the other. 
* The shared secret is computed independently by each party, and its hash is used as the session key. We used the **SHA-256** hash functions (`Symbols.h`).
* The session key is stored as long as the session is active.