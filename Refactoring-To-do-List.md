_Here is a space to list what files are mostly done/not actively being worked on that you feel could use some refactoring_

* Make lb_app use CipherSequenceLibrary methods to access files in the cipher sequence library.
* Move good cipher sequence library access code into the CipherSequenceLibrary class.
* Break up the main functions of lb_app into shorter helper functions.
* Translate ad-hoc-tests CipherSequenceTest and CipherSequenceLibraryTest into proper JUnit test suites.

* Make sure all classes use try with resources clauses when opening files
* Make sure every Cipher has a well formed copy constructor, clone method (that returns Object), and equals methods.
* Make all catch clauses expect specific exceptions, rather than just Exception.
* Make all classes that use or store file paths use the Path class instead of strings.

* Give the cipher package and all non Cipher classes easier names.