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

The two main use cases are:

1.  Indexing a directory;
2.  displaying a page.

The `reference_figures()` method can also be called with a source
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

This form is common in webnote classes, and is called the (link, text)
tuple. 

The `Directory` object also identifies other files by type, and can
list these, too. File types are identified by filename suffix, and are
described in `webnote.settings.SUFFIX`.


### Displaying a page

Create a page object with a document root directory, a base url and
an address to the page within that docroot. So, for a markdown file at
`/your/archive/page1.md`, which you wish to address with the url
`/archive/page1`, you would do this:

    docroot = "/your/archive"
    baseurl = "/archive"
    address = "page1"

    p = webnote.page.Page(docroot, baseurl, address)

Notice that you leave the file suffix off the address.

The `address` string is appended to either `docroot` or `baseurl` to
form file paths and url identifiers. So it can find a source file at
`/your/archive/page1[some page suffix]`, and the url can be formed as
`/archive/page1`.

The `Page` object will search the contents of the directory at
`docroot + address` for files with a suffix in the
`settings.SUFFIX['page']` list. As soon as it finds one, it stops
looking, so the order of things in that settings variable is
important. 

The content can be rendered as a string of HTML code:

    p.content()

A (link, text) tuple linking to the page's parent:

    p.parent()

Lists of (link, text) tuples indexing the page's children and
siblings:

    p.children()
    p.siblings()

Breadcrumbs: a list of (link, text) tuples up through the hierarchy to
the document root:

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

    p = webnote.page.Page(docroot='/home/malcolm/notebook',
                          baseurl='/notebook', address='page1')

Alternatively, the `baseurl` can be given when you call any link or list
of links:

    p.children(baseurl='/notebook')
    
This will overide the link part of any (link, text) tuple, replacing
any existing string value of `baseurl`. 

The `baseurl` argument works on `Directory` objects, too.

Creating a `Directory` object, adding `baseurl` on instantiation:

    w = webnote.directory.Directory(
        dirpath='path/to/dir, baseurl='/url/baseurl')

Listing the pages in a directory, adding `baseurl` on calling the method:

    d = webnote.directory.Directory(dirpath, baseurl='/original/url')
    pages = d.pages(baseurl='/replaced/url')

This will override the value for `baseurl` given on instantiation, and
return links containing `/replaced/url`.




### Using `reference_figures()`

The `reference_figures()` method on the `Webnote` class can be passed
a string containing markdown-formatted text, and a list of image files:


    source = "Some long text containing figure references..."
    baseurl = "/base/url"
    figures = ['figure1.jpg', 'figure2.png', 'figure3.svg']
    
    w = webnote.webnote.Webnote()
    (text, unref_figs) = w.reference_figures(source, baseurl, figures)

The method will search the `source` string for instances of figure insert
codes:

    [[filename.jpg Everything after the space is a caption.]]

It is the job of the `reference_figures()` method to locate these
codes and replace them with this:

    <div class='figure'>

        <img src='/base/url/filename.jpg' alt='filename.jpg' />

        <p class='caption'>Everything after the space is a caption.</p>

    </div>

The method returns a tuple; `(text, unref_figs)`, with the first
entity being a string containing the source processed for image codes,
and the second, a list of the image files which have not been
referenced in the source.

This method is usually called internally by a `Page` object, when the
methods `content()` or `unref_figs()` are used. This usage supplies
the content of the page file as `source`, and the list of figures from
it's paired directory.

The `reference figures()` method can be called from a `Directory`
object too. In this case, the source string must be supplied, and the
list of figures comes from the `Directory` object.

    dirpath = "/path/to/directory"
    baseurl = "/base/url"

    d = webnote.directory.Directory(dirpath, baseurl)

    source = "Some long text containing figure references..."
    (text, unref_figs) = d.reference_figures(source)

This method enables the referencing of figures found as files in a
directory, while the source text comes from somewhere else (e.g. a
database record).





The Webnote classes
------------------

The four classes in the webnote package are explained in greater
detail in this section.


### Class `Webnote`

Provides the `reference_figures()` method, which replaces a coded
reference in the text with a block of HTML code to render the image
inline.

The `Directory` and `Page` classes are subclassed from this, so they
each inherit the `reference_figures` method.

Impliments the simple syntax image insert code, whereby a filename and
caption are specified between double square brackets:

    [[image.jpg Anything following the first space is a caption.]]

An alternative syntax is:

    [[L:image.jpg Caption after first space...]]
    [[R:image.jpg Caption after first space...]]

Making 'L' or 'R' with a colon ':' the first two characters will cause
the output to change to:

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
`Directory.model`. This is a Python dictionary, containing lists of
files found within the directory, categorised by type. The lists sort
pages from metadata files, from images which can be displayed inline,
from document files and other types of file.

Document types are determined by the filename suffix, and are
described in `webnote.settings.SUFFIX`.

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

Lists of other file types can also be called:

    d.all_files()
    d.datafiles()
    d.documents()
    d.figures()
    d.hiddenfiles()
    d.hiresimages()
    d.htmlfiles()
    d.metafiles()
    d.tempfiles()
    d.textiles()
    
    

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
`;` as separator. Lines in the metafile like this:

    DC.contributor:  Smith, I.
    DC.contributor;  Jones, P.

Would be rendered as:

    Smith, I.; Jones, P.

The `rights()` method does a little more than concatenate duplicate
elements. It replaces code text in the field with a string of HTML
code expanding vaues like `cc-by` into a link and text for the
Creative Commons license. Codes expanding licenses for the `dc.rights`
field are described in `settings.LICENSES`.

This is a dictionary, with keys pointing to (link, text) tuples which
enable the writer to use codes in the `DC.rights` field which can be
expanded out to HTML links. The Creative Commons licenses are supplied
as examples:

    LICENSES = {
        'cc-by': (
            'http://creativecommons.org/licenses/by/4.0/',
            'Creative Commons Attribution 4.0'
        ),
        ...
    }

A value of "cc-by" in the rights field can then be displayed as the
license name with a link to the CC website.