---
aliases:
  - hash
  - hashes
  - one way hash
  - hash function
  - hashing
---
Hash functions are an essential building block in [[Cryptography|cryptography]]. They convert arbitrary-sized data into fixed-sized data called a digest. In a secure hash, it is practically impossible for two different entries to produce the same digest; if attackers can find two inputs with the same output, it causes [[Hash Collision|hash collisions]] that compromise security.

Hashing is commonly used to store sensitive data, like passwords, securely. When you log in, the password you enter is run through the same hash function. If the resulting digest matches the stored digest, you are authenticated without the site ever storing your actual password.


![[Pasted image 20261124091157.png]]

![[Pasted image 20261124091120.png]]