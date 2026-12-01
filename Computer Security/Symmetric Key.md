---
aliases:
  - symmetric key
---
Symmetric key (also secret key) [[Cryptography|cryptography]] is the one of the two main methods of [[Encryption|encryption]]. 

Three types of substitution cyphers
monoalphabetic -> replace each letter using one fixed mapping
transposition --> rearrange the positions of the letters
polyalphabetic -> uses multiple patterns


| Name           | Works by                                    | Letter Frequency visible |
| -------------- | ------------------------------------------- | ------------------------ |
| monoalphabetic | replace each letter using one fixed mapping | Yes                      |
| transposition  | rearrange the positions of the letters      | Yes                      |
| polyalphabetic | uses multiple patterns                      | Partly (patterns)        |
Frequency analysis can be used to study cyphers and figure out. Common letters, bigrams and trigrams. 

DES (Data Encryption Standard, 1977) old encryption standard, broken, not used anymore
Triple DES, was better, but is now also considered insecure
AES ([[Advanced Encryption Standard]], 2001) is now used. (128 bit blocks, 128, 192, 256 bit size)


Symmetric key crypto -Sender and receiver has the same key
	- Data Encryption Standard (DES), encryption standard. 56-bit key, 64 bit block, skip every 8th bit in key
		- Obsolete, Not safe now, can easily be brute forced. 
	- 3DES, applies three times, bit better, still can be brute forced.
	- Advanced Encryption Standard (AES), new standard. 128 bit blocks.
		- Brute forcing takes much longer
	- Requires both sender and receiver know shared key, how do to that securely?
		- Diffie-Hellman key exchange. Two parties share key over an insecure channel