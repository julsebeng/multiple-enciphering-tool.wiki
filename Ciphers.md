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
The classic newspaper puzzle, one letter is mapped to another is a seemingly random pattern, ex. a->g, b->z, c->k, etc.  Current implementation operates on alpha-numeric characters, preserves capitalization (upper and lower case have same mapping rules) and simply echos all other input.  You must provide the key which is a string that is a permutation of abc...wxyz0123456789, where each index of the key maps to the letter in the same index of the aforementioned string.

***

####Book
A text file (in utf-8 encoding) is given as the key, and a string of comma separated numbers is produced that represent the page, line, and column that the desired letter is first found on.  Here we treat a page as consisting of 100, 80 character long lines.  Example hello -> 1,8,34,2,4,18,1,12,2,1,12,2,3,9,18

***

####Four-Square
Four 5x5 squares are generated and arranged into a 2x2 grid.  Two keys are given to populate squares along one diagonal, and the other two squares (along the other diagonal) are filled with the cleartext alphabet.  For every pair of characters in the input one is located in the first cleartext square, and the second is found in the other.  The locations of the two characters in those squares represents two edges of a bounding box, of which the other two edges (which are located in the cipher key squares) form the other two edges, and are the output for those two letters.