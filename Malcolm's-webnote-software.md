A simple syntax for organising text files for transmission by a
webserver

The webnote project provides software to implement a simple syntax of
text and image files within a filesystem such that the files can be
served in a webserver and linked together. The syntax is inspired by
Dave Gruber's markdown syntax for creating readable text files which
can be easily marked into HTML code. I have defined the syntax in the
wiki page [Simple syntax](https://github.com/malcolmhutchinson/webnote/wiki/The-simple-syntax).


Background
----------

For many years I have been in the habit of keeping copious notes in
text files. I organise these notes by subject in folders within a
filesystem.

I have often thought it would be great if I could view the files in a
nicely-presented web page, and have files in the same folder linked
together, so I could browse them easily. When I discovered Dave
Gruber's excellent markdown syntax for constructing text documents
which can be easily marked into HTML, I started thinking about ways
this idea could be extended from the content of files to large
collections of them.

Not knowing what name to give it, I started referring to it in my head
as the "simple syntax". I still haven't found a better name, so that
will have to do for now.


The project
-----------

The repository contains Python code to implement the simple syntax. It
provides classes to draw the page content in HTML, include figures and
other image files in the body of the text, and to provide `HTML <A>` tags
for traversing the filesystem.

There is also an implementation in Django using the classes in the
Webnote project to provide a sample machine which can index files in
user directories. This machine is intended to be accessed over the
localhost loop.


The code
--------

The two parts of the project are separated in the code repository. The
`webnote` directory contains the Python classes implementing the
simple syntax, while the `djsrv` directory contains the Django project
code to produce a working website using the webnote classes.

