* Better CMAKE build system (Installation etc.)
* Font writing
* Language file writing
* Dynamically growing list (sd_list or something). We could replace annoying pointer hassles with this. Or maybe this should go to a separate library, which could later include other nice containers, eg. string, ringbuffer, etc.
* Better strings ? Maybe not necessary ? Would be nice, though.
* Should the encoders and decoders take an already created image, instead of creating it internally ? And should they return int value for error/success ? Kinda like the sd_af_load etc. function etc.
* Other api improvements ?
* Another Valgrind run, just in case.
* Unit tests ?
* Palette importer
* Maybe sometime in the future, if necessary: RANDOM.DAT reader & .CHR reader.