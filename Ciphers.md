When you're creating a cipher, please describe it here.

***

####Dummy
Performs no action.  Used for testing and serves as example implementation for Ciphers.

***

####Rot13
The classic Caesar cipher, maps a letter in the roman alphabet to one 13 away, a->n, b->m. Notable in that decode and encode are the same operation.

***

####RotN
Generalization of Rot13, but allows for any integer value instead of 13.  Note: Any positive integer value is permitted, anything more than 26 is equivalent to that N mod 26.

***

####Substitution
The classic newspaper puzzle, one letter is mapped to another is a seemingly random pattern, ex. a->g, b->z, c->k, etc.  Current implementation operates on alphabetic characters only, preserves capitalization (upper and lower case have same mapping rules) and simply echos all other input.

***

####XOR
A simple XOR cipher that is a type of additive cypher. A string of text can by encrypted by applying the bitwise XOR operator to every character using that given key. To decrypt the output, merely reapplying the XOR function with the key will remove the cipher.

***

####Vigenère
Using a 26x26 alphabetic table with (A,A) at the top left and (Z,Z) at bottom right. Take a keyword and repeat it until it is the same length as the message to encrypt. Columns correspond to the original message, rows to the key. The letter identified by the intersection becomes the encrypted version. To decrypt, take keyword and compare to the cipher text, reverse engineering the message.

***

####Transposition
Plaintext characters shifted according to some pattern to form cipher sequence. Example: in a "railfence" cipher, letters of the plaintext are written alternating between rows and the rows are then read sequentially to give the cipher.