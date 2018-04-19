# USFM Versions

Bibledit-Desktop supports USFM 2.3, with plans to move soon to later editions.

* [USFM and ParaTExt 8](http://markups.paratext.org/)
* [USFM 3.0](http://ubs-icap.org/chm/usfm/3.0/)
* [USFM 2.5](http://ubs-icap.org/chm/usfm/2.5/)
* [USFM 2.4](http://ubs-icap.org/chm/usfm/2.4/)
* [USFM 2.3](http://ubs-icap.org/chm/usfm/2.3/)
* [USFM 2.2 to 2.4](http://paratext.org/about/usfm)

# Texts in USFM Format

Some standard texts have been provided by the community. These Bibles can be imported into Bibledit-Desktop. 

UBS Greek Text. Comment: This server is in Jakarta, and extremely slow if you are not on that side of the globe. For use in Bibledit, I would recommend using the wonderful SIL Gentium font for the text display font.

Word English Bible. Comment: World English Bible in USFM form.

King James Bible. Comment: KJV in USFM form. Link at bottom of the left frame.

Shortcuts to the above two, and other ones:

http://eBible.org/asv/asvsf.zip

http://eBible.org/hnv/hnvsf.zip

http://eBible.org/kjv/kjvsf.zip

http://eBible.org/web/websf.zip

http://ebible.org/pdg/tokpisinsf.zip 

# Elastics
In the example below we wish to print a cover with the word "Bible" in the middle.

To do that, the following code is put in the book "Other Material":
```
\zelastic
\mt Bible
\zelastic
```
The picture below shows how the page looks like and how the elastics have been used to achieve the vertical outline of the word "Bible".

elastic

The first "\zelastic" line connects the first elastic to the top of the page. The other side of this elastic is connected to the sign "Bible". Then from this sign, another elastic goes to the bottom of the page. These two elastics will then be stretched, and thus pull the word "Bible" to the middle of the page.

This it how it basically works. More elastics can be added, e.g. if another elastic would be added below the last, the result would be that the word "Bible" would move up.

Consider the following code:
```
\zelastic
\mt Bible
\zelastic
\mt3 Bible Society
```
This puts "Bible Society" at the bottom of the page, and "Bible" in the middle, using two elastics. This shows another property of elastics: whenever elastics are used on a page, the whole page is filled, either with text, as in this example, or with white space.

Note. Elastics works in layouts with one column. A feature request for support in two-column layouts can be submitted, if this is needed. 