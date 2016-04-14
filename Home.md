### What is this?

Databaseable is more a personal project, but essentially, it's a database creator, manager, writer, and reader. Your databases can exist entirely in memory and in files. This was written with several goals in mind:

* Fast I/O (reading/writing) speeds
* Low RAM usage when reading and writing
* Modular codec support
* Ability to quickly learn and use

### The Codec System

One of the main goals for Databaseable was to create a very small barrier between encoding and writing and reading and decoding. I decided to use Java NIO's ByteBuffers to do this, since they allow for easy writing and reading on both the end user's side and the core library's side, making for nice, clean code.

The standard save format saves and reads all primitive numbers directly from bytes. With proper configuration of a database, the end user will have little to do with this other than specifying the data types of each column. With other more complex objects, such as lists and arrays, we have to do something different. Here's how a list is stored on disc:

`[int][byte...]` 

### Future Goals

* [High Priority] Implement a query system, like SQL with remote connection (possibly with Netty 5)
* [Low Priority] Port to other languages (i.e. Python, C++)