Labyrinthine CLI will be implemented as 2 thin clients to library procedures with the following behaviors, and matching the following examples. The Java interpreter must be invoked with `java` for the code to execute. 
***
Example 1, use the cipher sequence stored in red.cyph (in local directory) to encode standard input and print to standard output (which are both redirected)

    java lb-app -f red.cyph encode < input.txt > out.txt

Example 2, use the cipher sequence stored in blue.cyph, a file in the cipher sequence library directory, to decode text stored in file input.txt (loaded explicitly) and print to standard output.

    java lb-app -F blue.cyph -i input.txt dec


##lb-app specification of basic options

    lb-app enc(ode) | dec(ode)
           -i <input_file>
           -o <output_file>
           -f <cyph_file_path>
           -F <cyph_file_name> // extension optional?
           -L <cypth_library_path> // override default library directory
       
       only one of -f or -F is allowed, encode and decode can be shortened to enc or dec respectively

    lb-admin --install <cyph_file_path>  // copy .cyph file from the path into the currently used Library
             --get <cyph_file_name>  // copy .cyph file from the currently used Library into the current directory
             --remove <cyph_file_name> // delete the .cyph file from the current Library directory