Document any bugs here, no matter how mundane.

*Errors from before 10/13/2016*
* ~~Changed name field of Cipher from "protected static" to "protected", which had all Cipher classes sharing the same variable~~
* Inserting capital letters into SubstitutionCipher encoding and decoding hashtables had key and values backwards.
* ~~There are uncaught exceptions inside of the CipherSequence class.~~