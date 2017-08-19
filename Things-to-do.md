This is a movable list of main jobs which need to get done. It's a
very inefficient project management tool.

In no particular order:

1.  Interface to create a new page.

1.  Lists of `Page` objects for siblings and children.

1.  List of `Page` objects from a `Directory`.



Handling image collections
--------------------------

This is a major project, requiring a class to handle image files, and
mods to the Directory class to handle lists of them. It may also
require a class to handle collections of image files, like a
specialised version of the `Directory`. Maybe something called
`Gallery`.

I'm thinking specifically of handling collections of photos from
digital cameras.

It should be able to extract EXIF data from image files, and handle
metafiles for an image in a similar way a `Page` object does.

I will have to write the simple syntax rules for handling collections
of image files. 

### Thumbnail and view copies

For dealing with photos, we keep the full-sized version, and create
copies at 1024 px and maybe 512px as well. These will live in
predictable directories, and be used for thumbnail and inline display.
