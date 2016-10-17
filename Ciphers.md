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