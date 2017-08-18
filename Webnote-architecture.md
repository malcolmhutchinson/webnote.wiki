The webnote package contains a number of classes to analyse a
filesystem directory, to identify page files as defined by the simple
syntax, and find their paired directories and metadata files.



Implementation in Python
------------------------

There are four classes:

1.  The super-class `Webnote` provides the
    `reference_figures()` method, which searches the text for the figure
    reference code and replaces it with HTML code.

2.  The `Directory` class, sub-classes `Webnote`. This scans a given
    directory, providing for lists of files by type, and giving access
    to the `reference_figures()` method from the parent class.

3.  The `Page` class, also sub-classes `Webnote`. It provides all the
    methods associated with displaying a page, including computing
    parent and sibling pages, next and previous, and linking to other
    files in the paired folder.

4.  The `Metadata` class, does not subclass `Webnote`, and is commonly
    created from a `Page` object without direct command by the
    application programmer. This class provides all computations
    associated with metadata, including finding and reading metadata
    files, and outputting metadata in HTML and other formats.


Usage
-----

The classes are intended to be used to index directories containing files
arranged according to the simple syntax, and to produce HTML
encoded content from text and image files.

The two main use cases are: indexing a directory; and displaying a
page. The `reference_figures()` method can also be called with a source
string without needing a `Page` object. This is explained in the
section on using the `reference_figures()` method.


### Indexing a directory

Create a `Directory` object with a path through the filesystem, and a
base url. An optional sort flag defaults to `True`:

    webnote.directory.Directory(dirpath, baseurl, sort=True)

The creates a `Directory` object which offers lists of pages and other
files within the directory `dirpath`. Most of these lists will be
returned as tuples containing an HTML link and a string:

    [
        ('baseurl/page1.txt', 'Page 1'),
        ('baseurl/page2.md', 'Page 2'),
        ('baseurl/page3.html', 'Page 3'),
    ]

This permits the simple construction of HTML anchors (e.g. in Django
template language):
  
    <ol>
    {% for sib in page.siblings %}
        <li><a href='{{ sib.0 }}'>{{ sib.1 }}</a></li>
    {% endfor %}
    </ol>

The `Directory` object also identifies other files by type, and can
list these, too. File types are identified by filename suffix, and are
described in `webnote.settings.SUFFIX`.

### Displaying a page

Create a page object with a document root directory, a base url and
an address to the page within that docroot:

    p = webnote.page.Page(docroot, baseurl, address)

The `address` string is appended to either `docroot` or `baseurl` to
form file paths and url identifiers. So it can find a source file at
`docroot/address`, and the url can be formed as `baseurl/address`.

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

Metadata can be output as a list of (key, value) tuples representing
the Dublin core elements in the metafile:

    p.metadata.dublincore()

Or as individual field values:

    p.metadata.title()
    p.metadata.author()
    p.metadata.contributors()
    ...




### Addressing: the `baseurl` argument

Webnote takes files, and converts them into HTML code.  The location
of a resource within a filesystem is not the same as the URL for that
object. We need a way of telling webnote how to form the URLs it
returns.

For example, you may have an archive called "notebook", in your home
directory at `/home/malcolm/notebook`. You want the url to be
something different, like `[hostname]/notebook`. You can set this when
you call a `Page` object by supplying the `baseurl` argument:

    p = webnote.page.Page(docroot='/home/malcolm/notebook', baseurl='/notebook', address='page1')

Alternatively, the `baseurl` can be given when you call any link or list
of links:

    p.children(baseurl='/notebook')
    
This will overide the link part of any (link, text) tuple, replacing
any existing string value of `baseurl`. 

The `baseurl` argument works on `Directory` objects, too.

Creating a `Directory` object, adding `baseurl` on instantiation:

    w = webnote.directory.Directory(dirpath, baseurl='url/baseurl/path')

Listing the pages in a directory, adding `baseurl` on calling the method:

    d = webnote.directory.Directory(dirpath, baseurl='/original/url')
    sibs = d.pages(baseurl='/replaced/url')

This will override the value for `baseurl` given on instantiation, and
return links containing `/replaced/url`.




### Using `reference_figures()`

The `reference_figures()` method on the `Webnote` class can be passed
a string containing markdown-formatted text, and a list of image files

    w = webnote.webnote.Webnote()
    (text, unref_figs) = w.reference_figures(source, baseurl, figures=None)

This method is usually called internally by a `Page` object, when the
methods `content()` or `unref_figs()` are used. 


In this usage, the `source_text` is a string containing references to
image files in the simple syntax of:

    [[image.jpg Anything following the first space is a caption.]]

A `Directory` object representing the place where figure files are
stored can be passed, or a list of figure filenames. In either case,
the function returns a string containing the source, with figure
references replaced with HTML code, abnd a list of filenames which
were not found in the the source text. These are the unreferenced
figures.


### Page text from another source

The `recerence_figures()` method requires a source text containing
reference to image files, and a list of image files to choose from. It
returns a copy if the source with any figure references replaced with
HTML code including an `<img src='' alt='' />` tag pointing to a
file. It als needs a `baseurl` to form the `src` attribute properly.

Calling `reference_figures()` from a `Page` object supplies these
things from attributes in the `Page`, including the source text read
from a file. But suppose you want to process a text which you get from
a database record, or some other source?

Call `reference_figures()` on a `Directory` object given your
directory of image objects, and supply the source text as an argument:

    imagedir = "/path/to/directory/with/image/files"
    baseurl = "/some/url/string"
    source = "Whatever your source text is."
    
    d = webnote.directory.Directory(imagedir, baseurl)
    (text, unref_figs) = d.reference_figures(source, baseurl) 



The Webnote classes
------------------

The four classes in the webnote package are explained in greater
detail in this section.


### Class `Webnote`

Provides the `reference_figures` method, which replaces a coded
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
        <img src='baseurl/image.jpg' alt='image.jpg' />
        <p class='caption'>Anything following the first space
        is a caption.</p>
    </div>

An alternative syntax is:

    [[L:image.jpg Caption after first space...]]
    [[R:image.jpg Caption after first space...]]

Making L/R: the first two characters will cause the output to
change to:

    <div class='figure-left'> or
    <div class='figure-right'>

The `baseurl` string is prepended to the `<img src>` attribute to complete
a working link.



### Class `Directory`

This builds a model of the directory space, determining which files
constitute pages under the simple syntax. It provides a set of lists;
of the pages in a directory, of the metadata files, of the various
associated files.

    import webnote.directory
    d = directory.Directory(dirpath)

Instantiation creates a model of the directory contents, stored as
`Directory.model`. This is a dictionary, containing lists of files
found within the directory, categorised by type. The lists sort pages
from metadata files, from images which can be displayed inline, from
document files and other types of file.

Document types are determined by the filename suffix, and are
described in the dictionary `settings.SUFFIX`.

The lists kept in the models are usually accessed by calling methods
on the directory object. The first thing is a list of pages:

    d.pages()
    [
        ('page1.txt', 'Page 1'),
        ('page2.md', 'Page 2'),
        ('page3.html, 'Page 3'),
    ]

Returns a list of (link, text) tuples which can be used in
constructing HTML `<A>` tags.


### Class `Page`

Provides methods associated with rendering a pages object. Generates
lists of sibling pages, and child pages. Identifies metadata and
figures for a given page. Provides links to previous and next pages in
a sibling sequence.

Instantiate a `Page` object with a document root, a base url and an
address. These three attributes comprise the path to the page file,
and the means by which a URL to it can be constructed.

    import webnote
    page = webnote.page.Page(docroot, baseurl, address)

The path to a page file will be `docroot + address`, and the URL
should be `baseurl + address`. The method `os.path.join()` is used to
join them together.

If you leave the address off, the docroot index page will be
sought. This is a page called `index.[suffix]` in the docroot
directory, where `[suffix]` is a member of the keys of the
`settings.SUFFIX['page']` list.

The class contains methods to help construct the page display
HTML. These include the mechanisim to identify image files referenced
in the body of the text using the figures syntax, and those images
found in the paired directory which have not been referenced.




### Class `Metadata`

Provides metadata services for a `Page` object. Finds associated
metadata files. Reads and writes metadata formatted strings
(metastring). Provides output for standard lists of Dublin Core
metadata. Translates between various metadata encodings and formats
(eg, HTML META <--> metafile format).

This class is usually accessed from a `Page` object. Each page will
create a `Metadata` object with it's initm so it is seldom necessary
to create a `Metadata` object from applicaiton code. If necessary, it
can be instantiated with a full path name to a page file. It doesn't
need the docroot, or the URL root, because any metafile associated
with that page should be findable relative to it's location.

The `Metadata` object first searches for metafiles, by taking the
basename of the page file, appending `.meta`, then looking in the
following locations:

-   The parent directory. That is, the same directory as the page
    file.
-   A directory called `meta` in the parent directory.
-   The child directory.

When it finds one, it stops looking.

The `Metadata` object will read and analyse the metafile, and populate
the `Metadata.metarecord` structure. This is a model of the lines in
the metafile expressed as a list of (key, vlaue) tuples, preserving
comments, duplicate metadata elements and the order of elements.

Dublin core metadata elements can be returned as a list of (link,
text) tuples to be used in HTML markup:

    Page.metadata.dublincore()

Or as individual values:

    Page.metadata.author()
    Page.metadata.contributors()
    Page.metadata.description()
    Page.metadata.doctype()
    Page.metadata.fileformat()
    Page.metadata.language()
    Page.metadata.location()
    Page.metadata.pubdate()
    Page.metadata.publisher()
    Page.metadata.rights()
    Page.metadata.rights_markup() # Return HTML code with expanded licenses.
    Page.metadata.source()
    Page.metadata.subject()
    Page.metadata.title()

These methods will concatenate duplicated records using a semicolon
`;` as separator.

The `rights()` method does a little more than concatenate duplicate
elements. It replaces code text in the field with a string of HTML
code expanding vaues like `cc-by` into a link and text for the
Creative Commons license. Codes expanding licenses for the `dc.rights`
field are described in `settings.LICENSES`.