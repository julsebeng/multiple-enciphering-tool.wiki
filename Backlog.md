Each meeting we will decide on which user stories to work on, and what tasks must be done to accomplish them. The general format ought to be as follows:

>User story

| Tasks | Completed? |
|-------|------------|
| task 1| Y          |
| task 2| N          |


***
#CLI
>As a user, I can use the CLI to encipher a message on disk using a chosen cipher sequence.

| Tasks | Completed? |
|-------|------------|
| Tie CLI to library | Y          |
| Make test cipher sequence | Y          |
| Correctly read in a disk file, and correctly output to disk | Y          |  

-

>As a user, I can explicitly change the location of the library file.

| Tasks | Completed? |
|-------|------------|
| If library doesn't exist, handle that | N          |
| CLI must properly default to a location, OS-independently | N          |
| Encode/decode should work exactly the same as with the default library location | N          |

-
#Android

####As a user, I can load text files and encipher and decipher messages.

| Tasks | Completed? |
|---|---|
| Implement file system access functionality | N |
| Incorporate enciphering library | N |
| Implement cipher activity | Y |

####As a user, I can send and receive enciphered messages from other users.

| Tasks | Completed? |
|---|---|
| Implement encipher/decipher activities | Y |
| Implement cipher activity | Y |
| Incorporate enciphering library | N |
| TBD, email? chat? | N |

####As a user, I can decipher messages sent to me.

| Tasks | Completed? |
|---|---|
| Core chat system in place | Y |
| Incorporate enciphering library | N |
| Implement file system access functionality | N |

####As a user, I can arrange my own cipher sequences to use with my messages.

| Tasks | Completed? |
|---|---|
| Implement cipher activity | Partly, still need to output to .cyph file |

####As a user, I can exchange my cipher sequences with other people, or use theirs.

| Tasks | Completed? |
|---|---|
| Implement cipher activity | Same as above |

####As a user, I can send a receive messages.
| Tasks | Completed? |
|---|---|
| Text can be pulled from a TextView | Y |
| Messages can be sent from the device | Y |
| Messages can be received from the server | Y |
| Messages from the server can be displayed on the device | Y |


####As a user, I can create a new Labyrinthine account.
| Tasks | Completed? |
|-------|------------|
| Create login Activity | Y          |
| If user doesn't exist, prompt to create a new account| N          |
| When a new account is created, that user should be logged in automatically | N |

####As a user, I can log in to my Labyrinthine account.

| Tasks | Completed? |
|-------|------------|
| Create login Activity| Y          |
| Attempt to log user in when the app starts | N          |
| tell the user they've entered incorrect credentials   | N |

####As a user, I can have multiple chats running at once.

| Tasks | Completed? |
|-------|------------|
| Create Navigation Drawer with an embedded ListView to hold chats | N          |
| Run a query to populate chats a user is in | N          |
| When the user clicks a chat, close the drawer and load different messages | N |