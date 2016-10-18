Just a page to keep track of tests to run.

***
##CLI Tests
* Run on both Windows and Unix environments. 
   * Testing file permissions **might not work the same way on Windows** - make sure `canRead()` and `canWrite()` aren't always returning `true`.
   * Paths might behave differently on Windows.
* Make sure cipher library exists - if it's not present, should throw an error and gracefully exit.
* Mix and match the order of flags - the order _shouldn't_ matter.
* Case should not matter for any argument _except_ for flags.
* Test paths being passed in: valid, invalid, links, valid read/write permissions, relative/absolute, no input in
file, etc.
* Validate input given from stdin.
* Make sure the text given is encoded in a way that the chosen cipher can work on (i.e. a UTF-8 file given but an ASCII-only cipher chosen).
* Test with existing and nonexisting output files - if it doesn't exist the program should create it with proper permissions.
* Library tests - if the library file doesn't exist at all, should it be created automatically? Does the library exist?
* Test with relative paths.