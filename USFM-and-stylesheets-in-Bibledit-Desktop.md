I produced these notes while debugging a problem with the \ili marker that would not work properly in Bibledit-Desktop. Evidently not all usfm is supported by Bibledit-Desktop if it is not in a certain stylesheet.

The following files are relevant:

1. User directory ~/.bibledit/stylesheets/Standard.xml2 - this has no \ili in it.
2. Source directory templates/stylesheet.xml - this has no \ili in it. It is the same as above, Standard.xml2. This file is copied to the package data dir, e.g. /usr/share/bibledit-desktop on Linux, to ~/.bibledit/stylesheets/Standard.xml2 by Bibledit in stylesheetutiles.cpp:stylesheet_create_new().
3. Source directory templates/usfm.xml - this has \ili.
4. Source directory usfm/usfm.sty - this has \ili, ili1, ili2 (version 2.208 updated Apr 21, 2009 Jeff Klassen)
5. Source directory BiblesInternational/BI_usfm_005.sty (derived from 2.503, version 23 Apr 2018). Very similar to above, but over 100 diffs.

The \ili marker does not have an endmarker like \rq \rq* and many others.

