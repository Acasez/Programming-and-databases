---
aliases:
  - AES
---
AES (2001) is a encryption standard for [[Symmetric Key|symmetric key]]s. AES replaces earlier DES and Triple DES.
It uses 128 bit blocks, 128, 192, 256 bit size

![[Pasted image 20261126095720.png]]

Examples include:
▪ Electronic Codebook (ECB): Identical plaintext blocks produce identical ciphertext blocks
▪ Cipher Block Chaining (CBC): Each plaintext block is XORed with the previous ciphertext block
▪ Propagating CBC (PCBC): Changes propagate through later blocks. Rarely used.
▪ Cipher Feedback (CFB): Uses previous ciphertext to generate data for encryption
▪ Output Feedback (OFB): Generates a keystream independent of the plaintext
▪ Counter (CTR): Encrypts counter values to create a parallelizable keystream
▪ Galois/Counter Mode (GCM): combines counter-mode encryption with authentication to provide both confidentiality and data integrity.