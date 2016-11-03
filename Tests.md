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

***
##Android App UI Tests
* Description: The android app should open to a page with two button choices
* Given: An android mobile device with Labyrinthine loaded onto it
* When: The user opens the app
* Then: The app will display a page with two button choices: Encrypt message and Decrypt message

************************************************************

* Description: The encryption page should offer a place to type a message and a button to pick cyphers
* Given: The user is working with an open Labyrinthine open to its home screen
* When: The user selects the Encrypt message button
* Then:  The user will be taken to new page with a text box to type a message and a button underneath
reading “Pick Cyphers”

************************************************************

* Description: The decryption page should offer a place to input a message and a button to pick cyphers
* Given: The user is working with an open Labyrinthine open to its home screen
* When: The user selects the Decrypt message button
* Then: The user will be taken to a new page with a text box to type a message and a button underneath reading “Pick Cyphers”

************************************************************

* Description: There should be a page after selecting encrypt or decrypt that gives the user the option of typing a message or entering a text file
* Given: The user is on the home page of Labyrinthine
* When: The user selects either “Encrypt” or “Decrypt” buttons 
* Then: A new page will appear offering the user a choice of either entering the message in a text box manually or by entering a text file to be encrypted/decrypted

*************************************************************

* Description: The pick cyphers page should be after the encrypt and decrypt pages and should change the orientation of the app
* Given: The Labyrinthine app is open and a message has either been typed into the text box or a text file has been loaded into the app either on the Encryption or Decryption page
* When: The user selects the “Pick Cyphers” button
* Then: A new page should appear. The page should turn the device to landscape mode. The page should be split down the middle with the left panel having a list of cyphers to choose from and the right have a list of cyphers chosen and the order chosen

************************************************************

* Description: As the user selects cyphers to use, a list of the chosen cyphers should appear. If a cypher from chosen cyphers list is selected, it should be removed
* Given: The Labyrinthine app is open and has a message already loaded into it. The user is on the Pick Cyphers page
* When: The user selects a cypher from the Cypher List (left side)
* Then: The Chosen Cyphers (right side) should be appended with the selected cypher
* When: The user selects a cypher from the Chosen Cyphers (right side)
* Then: The selected cypher from the Chosen Cyphers (right side) should be removed from the list

************************************************************

* Description: After the user has selected all the cyphers he/she wishes to use, the finish button will take the user to the output page with their encrypted or decrypted message
* Given: The Labyrinthine app is open to the Pick Cyphers page and has a message and a Chosen Cypher list loaded into it
* When: The user selects the “finish” button located on the left side of the screen
* Then: The user will be taken to the output page where the encrypted or decrypted message will be displayed.

***
##Cipher Tests

* Description: A cipher should encrypt or decrypt text 
* Given: English ascii text in a file
* When: The cipher is called upon (to encrypt or decrypt)
* Then: It should be reversable, without issue, regardless of how many times the process is repeated.

************************************************************

* Description: A cipher should encrypt numbers and letters of varying cases
* Given: Ascii text consisting of letters and numbers in any order

* When: The cipher is called upon
* Then: The decryption should preserve case and formatting

************************************************************
* Description: The Rot 13 cipher should be function the same as the Rot N cipher where N=13
* Given: The same text file
* When: Both are called upon
* Then: Output should look the same, encrypted or decrypted

************************************************************
