# Authenticated encryption

The sessions messages must be encrypted, authenticated and protected against replay attacks. To this aim, we decided to use authenticated encryption with **AES-GCM-128**.

Before encryption, a message has a recursive structure:
`|OPCODE|CONENT1_LENGTH|CONTENT1|CONTENT2_LENGTH|CONTENT2|...`

