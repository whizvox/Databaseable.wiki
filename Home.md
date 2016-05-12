### What is this?

Databaseable is more a personal project, but essentially, it's a database creator, manager, writer, and reader. Your databases can exist entirely in memory and in files. This was written with several goals in mind:

* Fast I/O (reading/writing) speeds
* Low RAM usage when reading and writing
* Modular codec support
* Ability to quickly learn and use

### The Codec System

One of the main goals for Databaseable was to create a very small barrier between encoding and writing and reading and decoding. I decided to use my own custom `ByteWriter` and `ByteReader` classes which provide lower-level support for reading from `InputStream`s and writing to `OutputStream`s, since Java NIO's `ByteBuffer` does not provide what I need. 

The goal of the codec system is to avoid creating any new objects if necessary, even when working with strings. I decided to use a super-simple encoding method for strings, which I call `str8` and `str16` (possibly renamed to `str` and `string` in the future). `str8` simply treats the characters as bytes and writes those directly. `str16` writes the individual chars (hence _16_, as in 16-bit). This makes for very quick reading and writing, as other encoding options, like `UTF8`, do some fancy magic with the bits and is harder (not really) overall to easily decode.

### Future Goals

* [High Priority] Optimize query processing, add more functionality to commands and arguments
* [Medium Priority] Have the query system controllable via remote connection (using Netty 5)
* [Low Priority] Optimize read and write speeds with JNI (native code)
* [Low Priority] Port to other languages (i.e. Python, C++)