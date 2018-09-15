I produced these notes while debugging a problem with the \ili marker that would not work properly in Bibledit-Desktop. Evidently not all usfm is supported by Bibledit-Desktop if it is not in a certain stylesheet.

The following files are relevant:

1. User directory ~/.bibledit/stylesheets/Standard.xml2 - this has no \ili in it.
2. Source directory templates/stylesheet.xml - this has no \ili in it. It is the same as above, Standard.xml2.
3. Source directory templates/usfm.xml - this has \ili.
4. Source directory usfm/usfm.sty - this has \ili, ili1, ili2 (version 2.208 updated Apr 21, 2009 Jeff Klassen)


This marker does not have an "endmarker" like \rq \rq* and many others.

