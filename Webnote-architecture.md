The webnote package contains a number of classes to analyse a
filesystem directory, identify pages and their paired directories and
metadata files.



Implementation in Python
------------------------

There are four classes:

1.  The super-class `Webnote` provides the
    `reference_figures()` method, which searches the text for the figure
    reference code and replaces it with HTML code.

2.  The `Directory` class, sub-classes `Webnote`. This scans a given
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

The classes are intended to be used to index directories contain files
arranged according to the simple syntax, and to produce produce HTML
encoded content from text and image files.

The two main use cases are indexing a directory, and displaying a page.


### Indexing a directory

    webnote.directory.Directory(dirpath)

The creates a Directory object which offers lists of pages and other
files within the directory `dirpath`. Most of these lists will be
returned as tuples containing an HTML link and a string:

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


### Displaying a page

Create a page object with a document root directory, and an address to
the page within that docroot:

    p = webnote.page.Page(docroot, address)

The content can be rendered as a string of HTML code:

    p.content()

A (link, text) tuple linking to the page's parent:

    p.parent()

Lists of (link, text) tuples indexing the page's children and
siblings:

    p.children()
    p.siblings()

Breadcrumbs: a list of links up through the hierarchy to the document root:

    p.breadcrumbs()

Metadata can be displayed as a table, or a set of HTML `<meta>` tags:

    p.metadata.table()
    p.metadata.metatag()

Or metadata can be returned as a list of key, value pairs:

    p.metadata.list()


### Addressing: the prefix

Webnote takes files, and converts them into HTML code.  The location
of a resource within a filesystem is not the same as the URL for that
object. We need a way of telling webnote how to form the URLs it
returns.

For example, you may have an archive called "notebook", in your home
directory at `/home/malcolm/notebook`. You want the url to be
something different, like `[hostname]/notebook`. You can set this when
you call a `Page` object by supplying the `prefix` argument:

    p = webnote.page.Page(docroot, address, prefix='/notebook')

Alternatively, the prefix can be given when you call any link or list
of links:

    p.children(prefix='/notebook')
    
This will alter the link part of any (link, text) tuple, prepending
the prefix. 

The prefix argument works on directory objects, too.

Listing a directory, adding prefix on instantiation:

    w = webnote.directory.Directory(dirpath, prefix='url/prefix/path')

Listing a directory, adding prefix on the siblings list:

    w = webnote.directory.Directory(dirpath)
    sibs = w.siblings(prefix='url/prefix/path')

You can override a prefix set on instantiation by setting it on the
method call.
    

The Webnote classes
------------------

The four classes in the webnote package are explained in greater
detail in this section.


### Class `Webnote`

Provides the `reference figures` method, which replaces a coded
reference in the text with a block of HTML code to render the image
inline.

The `Directory` and `Page` classes are subclassed from this, so they
each inherit the `reference_figures` method.

Given a source text containing references to image files in
the simple syntax format of:

    [[image.jpg Anything following the first space is a caption.]]

And the name of a directory in which to find the image files,
return a copy of the text with figure/caption references
converted to a valid HTML div string, and a list of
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


### Class `Directory`

This builds a model of the directory space, determining which files
constitute pages under the simple syntax. It provides a set of lists;
of the pages in a directory, of the metadata files, of the various
associated files.

    import webnote.directory
    d = directory.Directory(dirpath)

Instantiation creates a model, stored as `Directory.model`. This is a
dictionary, containing lists of files found within the directory. The
lists sort pages from metadata files, from images which can be
displayed inline, from document files and other types of file.

The lists kept in the models are usually accessed by calling methods
on the directory object. The first thing is a list of pages:

    d.get_pages()
    ['page1.txt', 'page2.md', 'page3.html']

Just a list of the filenames of all files with suffixes listed in
`settings.SUFFIX['page']`.



### Class `Page`

Provides methods associated with rendering a pages object. Generates
lists of sibling pages, and child pages. Identifies metadata and
figures for a given page. Provides links to previous and next pages in
a sibling sequence.

Instantiate a `Page` object with a document root and an address. If
you leave the address off, the docroot index page will be sought. This
is a page called `index.[suffix]` in the docroot directory.

The class contains methods to help construct the page display
HTML. These include the mechanisim to identify image files referenced
in the body of the text using the figures syntax, and those images
found in the paired directory which have not been referenced.


### Class `Metadata`

Provides metadata services for a `Page` object. Finds associated
metadata files. Reads and writes metadata formatted strings
(metastring). Provides HTML output for standard lists of Dublin Core
metadata. Translates between various metadata encodings and formats
(eg, HTML META <--> metastring.

This class is usually accessed from a `Page` object.