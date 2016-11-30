Document any bugs here, no matter how mundane.

*Errors from before 10/13/2016*
* ~~Changed name field of Cipher from "protected static" to "protected", which had all Cipher classes sharing the same variable~~
* ~~Inserting capital letters into SubstitutionCipher encoding and decoding hashtables had key and values backwards.~~
* ~~There are uncaught exceptions inside of the CipherSequence class.~~

*10/17/2016*
* ~~Broke Cipher.toString() during cleanup and refactoring, arguments wouldn't print after Cipher names~~
* ~~Fixed BookCipher encoding algorithm, and decode algorithm seems to work, but has issues with file and in/output encoding consistency~~  INCORRECT, actually fixed on 11/6/16
* ~~Fixed bugs in CipherSequence and Cipher tests, mainly use of == for comparing strings instead of str.equals(str2), and misconceptions on Arrays.toString(arr) output format [item1, item2], not [item1 item2]~~
* ~~Rot13 and RotN work fine independently (see CipherTest), but fail to decrypt properly when in a CipherSequence (see CipherSequenceTest).~~  Resulted from an error found on 10/18/2016



*10/18/16*
* ~~Input redirection isn't working properly with `lb_app`, it's throwing exception "Error: could not obtain console for standard I/O".~~
* ~~Off by one error in decrypt loop in CipherSequence, making last first cipher fail to run.  Undetected before due to use of DummyCipher in tests~~
* ~~Bug in `lb_app.java` where specified output file was not being written to.~~
* ~~CLI might want to append a newline when outputting to standard out.~~
* Warnings when using the 0-parameter constructor in `CipherSequence` need to be redirected to stderr so it doesn't affect output to stdout.

*~10/27/16*
* ~~Broke all code depending on Cipher classes in the core library, fixed by adding "cipher." to instantiating string.~~

*~11/3/16*
* ~~Fixed a few incorrect tests that were using == to compare strings.~~

*11/6/16*
* ~~BookCipher triple generation broken, later fixed but still generated incorrect output.  Now appears 100% functional (thank you Joseph)~~

*11/7/16*
* Message refresh in Android app constantly pulls focus to the newest item in the message list (makes it impossible to scroll up very far).

*11/29/16*
* ~~Messages no longer refreshing automatically.~~
* Messages from the chat creator are not deciphered to the partner.