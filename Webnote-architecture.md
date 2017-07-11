The webnote package contains a number of classes to analyse a
filesystem directory, identify pages and ther paired directories and
metadata files.



Implimentation in Python
------------------------

There are four classes:

1.  The superclass `Webnote` provides the
    `reference_figures()` method, which searches the text for the figure
    reference code and replaces it with HTML code.

2.  The 'Directory' class, subclasses `Webnote`. This scans a given
    directory, providing for lists of files by type, and giving access
    to the `reference_figures()` method from the parent class.

3.  The `Page` class, which provides all the methods associated with
    displaying a page, including computing parent and sibling pages,
    next and previous, and linking to other files in the paired
    folder.

4.  The `Metadata` class, which provides all computations associated
    with metadata, including finding and reading metadata files, and
    outputting metadata in HTML and other formats.


