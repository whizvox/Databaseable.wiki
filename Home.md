### What is this?

Databaseable is more a personal project, but essentially, it's a database creator, manager, writer, and reader. Your databases can exist entirely in memory and in files. This was written with several goals in mind:

* Fast I/O (reading/writing) speeds
* Low RAM usage when reading and writing
* Modular codec support
* Ability to quickly learn and use

### The Codec System

One of the main goals for Databaseable was to create a very small barrier between encoding and writing and reading and decoding. I decided to use my own custom `ByteWriter` and `ByteReader` classes which provide lower-level support for reading from `InputStream`s and writing to `OutputStream`s, since Java NIO's `ByteBuffer` does not provide what I need. 

The goal of the codec system is to avoid creating any new objects if necessary, even when working with strings. I decided to use a super-simple encoding method for strings, which I call `str8` and `str16` (possibly renamed to `str` and `str2` in the future). `str8` simply treats the characters as bytes and writes those directly. `str16` writes the individual chars (hence _16_, as in 16-bit). This makes for very quick reading and writing, as other encoding options, like `UTF8`, do some fancy magic with the bits and is harder overall to easily decode.

### Testing

**CPU Timing**

As of right now, I actually can't find anything other the read and write methods in the `InputStream` and `OutputStream` classes taking any measurable amount of time to execute. This means that the read and writing speeds of databases are based mostly (like 99%) on the read and write speeds of your disk and operating system.

For a solid comparison, though, I'll use my system. I'm using the `whizvox.databaseable.test.Demo` class for this.

* Operating System: Windows 10
* Disk: 1 TB HDD
* RAM: 16 GB
* CPU: 8-Core AMD FX6300 @ 3.6 GHz

[Memory testing coming soon]

### Future Goals

* [High Priority] Implement a query system, like SQL's, with remote connection (possibly with Netty 5)
* [Low Priority] Port to other languages (i.e. Python, C++)