The webnote package contains a number of classes to analyse a
filesystem directory, identify pages and ther paired directories and
metadata files.



Implimentation in Python
------------------------

There are four classes:

1.  The superclass `Webnote` provides the
    `reference_figures()` method, which searches the text for the figure
    reference code and replaces it with HTML code.

2.  The `Directory` class, subclasses `Webnote`. This scans a given
    directory, providing for lists of files by type, and giving access
    to the `reference_figures()` method from the parent class.

3.  The `Page` class, which provides all the methods associated with
    displaying a page, including computing parent and sibling pages,
    next and previous, and linking to other files in the paired
    folder.

4.  The `Metadata` class, which provides all computations associated
    with metadata, including finding and reading metadata files, and
    outputting metadata in HTML and other formats.


Usage
-----

The classes are intended to be used to produce HTML encoded content
from text and image files. The first use case is indexing a directory
for simple syntax pages.

    webnote.directory.Directory(dirpath)

The creates a Directory object which offers lists of pages and other
files within the directry `dirpath`. Most of these lists will be
returned as tuples containing an html link and a string:

    [
        ('page1.txt', 'Page 1'),
        ('page2.md', 'Page 2'),
        ('page3.html', 'Page 3'),
    ]

This permits the simple construction of HTML anchors (in Django
template language):
  
    <ol>
    {% for sib in page.siblings %}
        <li><a href='{{ sib.0 }}'>{{ sib.1 }}</a></li>
    {% endfor %}
    </ol>





Addressing: the prefix
----------------------

Webnote takes files, and converts them into html code.  The location
of a resource within a filesystem is not the same as the url for that
object. We need a way of telling webnote how to form the urls it
returns.

We do this by supplying a prefix. It can be set when the directory or
page object is created, or when the list of urls is called.


Superclass `Webnote`
--------------------

Provides the `reference figures` methodm which replaces a coded
reference in the text with a block of HTL code to render the image in
line.


This is the super class, which is the basis of the `Directory` and
`Page` classes.

The central purpose of this class it to provide the
`(reference_figures)` method, which translates figure references
within the text into HTML code.

Given a source text containing references to image files in
the simple syntax format of:

    [[image.jpg Anything following the first space is a caption.]]

And the name of a directory in which to find the image files,
return a copy of the text with figure/caption references
converted to a valid html div string, and a list of
unreferenced figures. The HTML structure looks like:

    <div class='figure'>
        <img src='prefix/image.jpg' alt='image.jpg' />
        <p class='caption'>Anything following the first space
        is a caption.</p>
    </div>

The prefix is prepended to the <img src> attribute to complete
a working link.

Optionally, the figures can be supplied as a list of filenames
-- as found in the webnote parsed directory
structure['figures']. Supplying this list will suppress
calling the parse_directory method.

An alternative syntax is:

    [[L:image.jpg Caption after first space...]]
    [[R:image.jpg Caption after first space...]]

Making L/R: the first two characters will cause the output to
change to:

    <div class='figure-left'> or
    <div class='figure-right'>


Class `Directory`
------------------


This builds a model of the directory space, determining which files
constitute pages under the simple syntax. It provides a set of lists;
of the pages in a directory, of the metadata files, of the various
associated files.

    import webnote.directory
    d = directory.Directory(dirpath)

Instantiation creates a model, stored as `Directory.model`. This is a dictionary

The first thing is a list of pages:

    d.get_pages()
    ['page1.txt', 'page2.md', 'page3.html']

Just a list of the filenames of all files with suffixes listed in
`settings.SUFFIX['page']`.



Class `Page`
------------

Provides methods associated with rendering a pages object. Generates
lists of sibling pages, and child pages. Identifies metadata and
figures for a given page. Provides links to previous and next pages in
a silbling sequence.


Class `Metadata`
---------------

Provides metadata services for a `Page` object. Finds associated
metadata files. Reads and writes metadata formatted strings
(metastring). Provides HTML output for standard lists of Dublin Core
metadata. Translates between various metadata encodings and formats
(eg, HTML META <--> metastring.

This class is usually accessed from a `Page` object.