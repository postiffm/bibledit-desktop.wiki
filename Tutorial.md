# Project
## Creating a new project

To create a new project, choose Menu / File / Project / New. The Project Properties dialog opens.

Type the name of the project, optionally make settings and add some books, and click OK.

## Adding books to the project

Adding books to the project can be done in two ways:

1. Add templates for the books through menu File - Project - Properties. The templates contain some markers, chapter and verse numbers, and in some cases a bit of example text.

2. Add existing books by importing them into the project.

## Deleting books from the project

In menu File - Project - Properties, books can be removed.

## Opening a project

In the editor, just press Ctrl+O, or do it through menu File - Project - Open, and you'll be presented with a list of projects that can be opened. Click the project that you wish to open, or otherwise type the first few characters of the name of that project, and then press Enter.

## Closing a project

A project can be closed with Ctrl+W, or via the menu, File - Project - Close.

## Copying a project

A project can be copied in its entirety to a new name. See menu File - Project - Copy to. This new name will then be an exactly copy of it and can from now on be dealt with as all other projects.

## Deleting a project

Through menu File - Project - Delete a project can be deleted. The project that is currently open is not shown in the list of projects that can be deleted. Non-editable projects are not shown either.

## How to print a project?

Printing a project goes via menu File - Print, then to select "Project".

In that dialog you've the option to include or exclude certain books, and to set which portion of any book will be printed. Remove the tick to exclude it. Focus it, and then press the appropriate button to select the portion to be printed.

Once printed it will open in a pdf viewer, and you can print the whole project or part of it from there.

See also Printing.

## How to compare a project?

A whole project can be compared to another one. Any differences are highlighted.

Words that have been added are printed in bold. Words removed will appear stroked out.

If only the changes are printed, then the references, that have a change, will be loaded in the Reference Area for easy review.

## How to print parallel versions?

See the File menu, then menu Print, then Parallel Bible.

The so called "Parallel Bible" contains parallel versions for only one book, and is intended for producing worksheets for use during translations sessions. The members of the team each get a pile of sheets with all relevant versions printed in parallel on it, verse by verse. Without these sheets each member might have a lot of Bibles strewn about him on the desk, but with these sheets things get more compact. And there will still be Bibles enough on the desk, as many Bibles are not available in electronic format, and hence cannot be printed on the worksheets.

Commentaries can also be printed on the worksheets, provided they are available as projects in Bibledit.

The Parallel Bible will be printed with the currently opened project at the top, and it will print the book that is currently opened. Therefore, to change the first project on the sheets, just open another project, and for changing the book to be printed, just go to another book.

To add another project to your Parallel Bible, press the "Add project" button and select the project to be printed. Added projects can be removed with the Remove button.

Normally all parallel verses are kept together on one page for greater readability. Depending on the number of Bibles printed in parallel, this may leave a lot of whitespace at the bottom of the page. To save paper you can uncheck the option in the dialog, so that the parallel verses no longer are kept together and the paper is filled with text to the bottom.

You can set which portion of the text to print. There are two controls that influence this.

The "Change" button for the portion. This selects which portion to print.

The "Include verses 0" checkbox, whether to include the verses 0 from any of the chapters. Verse 0 is anything before verse 1.

At the end press button Ok to get the Bible in .pdf format.

## How to modify the chapters in a book of the project?

Add a new chapter to a book by inserting the "c" USFM marker, or by choosing Insert - Chapter.

To remove a chapter from a book, choose Edit - Chapter number. In the dialog that comes up, choose "Delete the chapter" and press OK. The chapter that is currently visible will be deleted.

To change the number of a chapter, choose Edit - Chapter number. In the dialog that comes up, choose a new chapter number from the list or enter it manually, and then press OK.

## How to make backups of a project?

See Backup.

## How to view the changes made in a project?

See Changes. 

# Bible notes
## Introduction
A Bible note is a note that goes in the Biblical text. It can be a footnote, or a cross reference, or an endnote.

## Inserting

Bible notes can be inserted manually by applying an appropriate note style. For example, if the "f Footnote" style is applied, then a window comes up allowing insertion of this footnote. The same applies to endnotes and crossreferences.

## Editing

Bible notes are marked by a asterisk or character in the editor. Its text is visible at the bottom of it.

The asterisk corresponds to no caller (-), the characters to automatic callers or a given caller in the text.

Removing a note works as you would remove any text.

Notes can be cut and paste in a text (which is only useful in the same verse, if a verse-reference (\fr or \xo) is included.

While editing a note, pressing Page Up takes you back to the main body of text, to the place where the footnote starts.

## Printing

If a project is printed, it will show the footnotes, endnotes, and crossreferences. Printing a list of references does not.

## Placement

Footnotes and crossreferences normally appear at the bottom of the page, inside the column they belong to.

Endnotes normally are printed at the end of all other text. This can be changed in the stylesheet. Edit the style for \fe to change that. The other options are to print them at the end of each book, or upon encountering a certain marker in the text.

Placing endnotes upon encountering a certain marker is the most flexible option. It allows endnotes to be placed exactly where you want them. If this option is switched on, it normally places them where marker \zendnotes is found in the text. You can insert the \zendnotes anywhere, and notes collected thus far will be dumped there. The \zendnotes marker can be repeated as often as you wish. The \zendnotes marker needs to be typed by hand because it is not in the stylesheet.

## Caller

A Bible note has a caller. The style of the caller can be set in the markers, see USFM under marker \f. For crossreferences set it under marker \x.

A "+" prints a caller with automatic numbering, a "-" prints no caller at all, and any other character prints that character as a caller.

The automatic numbering can be influenced in the stylesheet, under marker f for footnotes and under marker x for crossreferences. The numbering 1, 2, 3 ... should be clear, and the numbering a, b, c ... follows the alphabet, and after reaching the z it starts all over again. A user defined numbering sequence can be given too. When for example Â§â€ * is given there, the numbering goes like Â§, â€ , *, Â§, â€ , *, and so forth. Any sequence of characters can be used.

Optionally the automatic numbering can be restarted every chapter or book.

The automatic numbering of endnotes is restarted whenever the notes are printed, either at the end of the book, the end of everything, or upon encountering a certain marker. See the style \fe to set this.

## Paragraph

For a footnote, the \ft style has a full paragraph setting in the stylesheet. Here you can set how the normal footnote paragraph is going to look. For a crossreference, set the style under marker \xt.

For a new paragraph in the footnote, the style can be set under the \fp marker. 

# Bibledit for Windows Tutorial

Most of this tutorial applies to Linux but some things may be slightly different

Lesson 1  - Open, Close, and Help

To start using Bibledit: Click Start->All Programs->Bibledit->Bibledit

You will see the Bibledit Menu window open up

To get help using Bibledit: Click Help->Contents

The help webpage will open: Click the Tasks or the Tools link

Bibledit help has 2 main sections Tasks and Tools

The Tasks section discusses general Bibledit tasks that a user will typically want to do. 

The Tools section describes each Bibedit menu item.

For example, if I click Tasks and then Import then the help page shows a variety of topics about importing texts and where to get some standard Bible to import. If I click Tools and then Import then the help page shows a description of the Import text dialog that appears when you choose the File->Project->Import menu item.

To close Bibledit click the X in the upper right corner of the Menu window

Lesson 2 - New Project, templates, navigation and goto

Open Bibledit.

Click File->Project->New: This will open the New Project Dialog

Choose Books:

Click OK: This will create the new project

The book of Matthew will open in a window below the menu window.

To go to a different chapter, choose the chapter number from the Menu window.

The fastest way to jump to a new reference in a different book is to use the Goto command.
Press CTRL+G: You will see the Goto reference dialog box.

Practice typing in verses and jumping to a new verse and typing some more.

To close a project simply close the text window.  A project is automatically saved as you work on it.

To open a project click File->Project->Open and choose the project you want to open

Printing

To print a project in Bibledit click File->Print

Lesson 3 - Editing (styles) /searching/footnotes

Styles are used to format text in Bibledit.

To open the styles window in Bibledit click File->Styles->Open

Select the text that you want the style to be applied to and then double click the style name

To add a footnote place the cursor at the end of the word to be footnoted and double click the footnote style

Click ok

Type the note after the footnote number

To delete a footnote, delete the footnote number from the Bible text.

To search go to Edit->Find or CTRL+F

Type in the term you want to search for.

The references window will open with a list of references where that word occurs.  Double click the reference to jump to that verse.

Lesson 4 Multi views/project notes/import

To open a second project, go to File->Project open and choose another project to open

When 2 projects are open they both move to the same reference.

.A project note is a note about the current passage.  These can be reviewed later for checking

To create a project note press CTRL+N

The project notes window will open.

 

Type the note, choose a category and click ok

To review all the project notes click View->Project notes

Choose the option: â€œany verseâ€,

Click OK

Lesson 5 checking/verse/keyterm/Export/Quotation marks

To check if the chapter and verse numbers are correct click Check->Chapters and Verses.  A list of missing references will show in the references window

Keyterm check

To check keyterms click Check->Key terms.  This will show the keyterms window

Select a keyterm

Double click the correct word in the red verses

Export for back translation

File->Project->Export->Unified Standard Format markers

Click your username in the left column, choose My Documents->Adapt It Unicode Work->Export. Then click Open

Quotation marks

Use < and > for single opening and closing quotes and << and >> for double opening and closing quotes. Bibledit will automatically replace these symbols with curved quotation marks when the text is printed or exported.