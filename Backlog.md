Each meeting we will decide on which user stories to work on, and what tasks must be done to accomplish them. The general format ought to be as follows:

>User story

| Tasks | Completed? |
|-------|------------|
| task 1| Y          |
| task 2| N          |


***
>As a user, I can use the CLI to encipher a message on disk using a chosen cipher sequence.

| Tasks | Completed? |
|-------|------------|
| Tie CLI to library | N          |
| Make test cipher sequence | N          |
| Correctly read in a disk file, and correctly output to disk | N          |  

-

>As a user, I can explicitly change the location of the library file.

| Tasks | Completed? |
|-------|------------|
| If library doesn't exist, handle that | N          |
| CLI must properly default to a location, OS-independently | N          |
| Encode/decode should work exactly the same as with the default library location | N          |