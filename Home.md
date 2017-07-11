A simple syntax for organising text files for transmission by a webserver 

The webnote project provides software to implement a simple syntax of text and image files within a filesystem such that the files can be served in a webserver and linked together. The syntax is inspired by Dave Gruber's markdown systax for creating readable text files which can be easily marked into HTML code. I have defined the syntax in the README for his project.

This repository contains Python classes for analysing directory structures for readable files, inline images and metadata. It also included a Django project as a test implementation. The code files for these two components are separated within the rot directory into `webnote/` and `djsrv/` respectively.

