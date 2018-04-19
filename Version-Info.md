# Post 4.8

Requires the php interpreter. If a chapter, already loaded in Bibledit, has been updated through collaboration, upon save, Bibledit will merge the editor with the updated data in file.If git cannot resolve a conflict during send/receive, then Bibledit will do it with grapheme granularity.The option for setting whether to take the version from the repository or the local version in case of conflicts during collaboration has been removed as no longer in use.Sets the name and email address for collaboration, as newer versions of git requires this to be set manually.Reference exchange works with a secure website with a self-signed certificate. 

# 4.8 

20 June 2013.

* GtkHtml has been phased out in favor of WebKit/GTK+.
* Inserting standard texts into the project notes editor was removed.
* Leaner toolbar for the project notes editor.
* Support for accessing git repositories through the https protocol, as used on github.com and others.
* The Restore Assistant was fixed. It gives better feedback: The restore will take effect after restarting Bibledit-Gtk.
* When creating a new project while a non-editable Bible was focused, the new project is now editable.
* The progress dialog more realistically indicates the progress while adding book templates to the project.
* When adding a Bible book to the project, the first one added will be focused in the text editor.
* When deleting a book from the project, the first one of the remaining books will be focused in the text editor.
* The check for sentence structure was removed because it crashes without reason.
* Double Strong's references in the Related verses window have been split into two entries.

# 4.7

30 March 2013

Modifications to allow for a win32 build.

Edited the keyterm check so verses without renderings are highlighted.

Fixed: The floating windows cannot be re-sized anymore on the newest Gnome.

When importing the Aleppo Codex .zip file it also looks for the zip file in ~/Downloads.

Fixed: Importing the Aleppo Codex from Mechon-Mamre left out the last verse of each chapter.Importing text from BibleWorks with a byte order mark has been fixed.

There's a progress bar when importing USFM files.

Added progress bar during removal of books from project.

Added the option to compare another project to the OT and NT parallel passage checks. The user can choose to have a second project displayed beneath the one they are checking in the Parallel Passage check dialog. 

# 4.6 
31 March 2012

Fixed: Including individual glib headers no longer supported as of glib 2.32. 

# 4.5

19 December 2011

* The floating windows do not move off the screen, beyond the left or the right side.
* The floating windows do not resize to a size larger than the screen, and do not resize to a value smaller than 100 by 100 pixels.
* No longer includes the GoBibleCreator, but uses the gobiblecreator that is on the Linux system, if it finds one.
* No longer hides the styles pane in the font selection dialog, allowing for selection of more fonts of a family.
* Optionally repeats sending and receiving Bible data each five minutes.When sending and receiving Bible data, and there is a merge conflict, Bibledit-Gtk will run git mergetool.
* No longer needs and checks for program ping.
* Compiler warnings on set but unused variables were attended to.
* bibledit-git accepts command line options for whether to use 'ours' or 'theirs' when there is a merge conflict. 

# 4.4

17 October 2011

* The GoBibleCreator was dropped because it was not free according to the Debian FTPMasters
* Online help update
* Removal of EeePC installer because it was outdated.

# 4.3
26 August 2011

Menu entry for inserting a footnote, and one for inserting a cross reference.Clearer colour, hot pink, for showing the differences between texts.Menu Preferences / User interface has setting to start the program maximized.Online help is extracted from the Wiki through its API, and menus are created.Source was included for the GoBible java modules.The USFM documentation was removed since its license was unclear.bibledit-rdwrt can read from or write to Bible data; syntax: bibledit-gtk -r|-w project book chapter|0 fileNameBibledit Windows Outpost was removed, since Bibledit-Paratext takes over this functionality. 

# 4.2

28 February 2011

* Firefox3 was added to the known browsers
* Can connect to empty remote repository
* Support for DESTDIR in Makefile.
* amHonours a username when sharing focus
* Fixed: When the editor is non-editable, and one does backspace, it still erases unexpectedly
* Fixed: When Bibledit-Gtk requests the reference from Bibledit-Web, if another user changes the reference, it takes the wrong reference
* GoBible Creator updated to 2.4.0
* Indonesian language updated
* README / INSTALL cleanupFile / Close menu item was added
* Fonts can be set for the notes window, the references window, and the entries in the search and replace dialogs 

# 4.1

30 August 2010

* It is easier to delete a row of project notes since the remaining notes redisplay immediately.

* Accessing the references history also goes through Ctrl-G.

* Spelling checker in the USFM view.

* Imports Bibles from the Online Bible.

* Requires a local web server such as Apache.

* Requires libsoup.

* Runs again on the Mac.

* Reference exchange with Xiphos and BibleTime goes through the local web server.

* The one snapshots database per project was split into databases for each chapter. Note that the one-time automatic conversion will take a good while to complete.

* On shutdown, maintenance on the git repositories and the sqlite databases and other things may be done, depending on the usage of these items.

* Collaboration through git now runs through external programs, greatly enhancing the responsiveness of Bibledit.

* The show project notes dialog shows how many notes would be displayed if the current selection would be applied. 

# 4.0

12 December 2009

* After export to OpenDocument, if any markers were unformatted, the user gets notified of that.

* The --debug argument can be passed on the command line to allow debugging in gdb.

* The relevant files of the GoBibleCreator were included with the Bibledit package.

* All the windows can be resized and can float freely within the Bibledit frame.

* Chmsee is no longer needed because the USFM documentation is now available in .htm files.

* A couple of bugs was fixed. Hopefully yours too!

* When a note was created or edited, and this note would normally not have displayed, it will display on that single occasion. This avoids a situation that a user creates or edits a note, then saves it, then it disappears.

* Next-generation Bible text editor replaces the current one. Expect perfect undo and redo operations, and other goodies. 

# 1.9

8 August 2006.

* Improvements in the user interface.

* Improvements in the USFM import routines.

* A bug was fixed in the marker validation check.

* The text storage and retrieval engine was upgraded for higher speed.

* A bug was fixed in the Bible notes processing when a note contained unmarked text.

* When exporting to BibleWorks, which does not handle combined verses, Bibledit converts combined verses to simple ones.

* Bibledit Windows Outpost version 1.6 prevents BibleWorks from copying its verses to the clipboard when scrolling with Bibledit.

* The project notes database was upgraded.

* Internal changes were made to reduce the memory usage.

* Every Bible in the Parallel Bible will be printed using its own preferred font.

* Imports Hebrew text with vowels and cantillation marks from http://www.mechon-mamre.org.

* Can cut visually ordered Hebrew text into shorter lines for better printouts.

* The font size can be set in several printouts, like the parallel Bible, references, changes.

* Text that would go in a new paragraph, according to the stylesheet, now is written in that new paragraph, in the parallel Bible.

* A Word Inventory was added.

* A bug was solved that cut off the last digit of a verse number, in case the verse did not have text. This occurred in printing a project and export to Sword.

* Bug fix: Keeping an arrow key pressed down in the text area for a longer time caused the navigation system to be mixed up.

* The line height can be set for the printouts.

* A bug in the synchronization of BART with Bibledit was solved, if the navigation keys were kept pressed down and repeated.

* Bug fix: New text added to the very end of a Bible note was not saved.

* When Bibledit starts, and another instance of Bibledit is already running, it will give a message, and refuse to run.

* The available styles are now divided into 20 categories.

* Improved inserting of the styles w, wg and wh.

* Shows a maximum of 30 styles in the Recently Used category.

* Project notes are now sorted not only on the first reference, but on any additional ones as well.

* Project notes allow for references that span the chapter boundary.

* When Bibledit stores a line of text, any line that does not start with a backslash is joined to the previous one, in agreement with the USFM standard.

* Runs on x86_64 operating systems.

* The index was removed, because the new text retrieval engine is so fast that the index is not needed anymore, and the indexer was slow anyway.

* Can limit searches to the the currently opened chapter.

* The speed of advanced searching was drastically improved.

* Faster highlighting of searchwords in case of a basic search. Noticeable in very long verses.

* Searching in areas only highlights results in those areas, no longer results outside them. 

# 1.8

7 July 2006

* Improved scripting.

* Packages for Bibledit are available for Debian. Thanks, Daniel.

* Bibledit Windows Outpost 1.5 starts hidden for a neater user experience.

* USFM files are stored in databases internally for a faster user experience.

* Bibledit underwent a major internal restructuring to allow for future growth.

* Improvements in collaboration: synchronizes data in two directions, handles offline files.

* Requires Gtk+ 2.6 or higher.

* Removes Windows Notepad's signatures when importing text files.

* Bibledit's general configuration is accessible through the commandline.

* Bibledit's project configuration is accessible through the commandline too. 

# 1.4

21 February 2006

* Minor bugfixes and improvements.

* Properly deals with wrong verse sequences like 4-3.

* Allows projectnames using special characters, like e.g. tamÃ©.

* Properly reads the chapter number after to \c marker.

* Fixed: The first couple of help pages weren't accessible.

* Project Notes Editor got more spacious and displays more and better information.

* Prints footnotes.

* Faster shutdown as database optimizations are now done in the background.

* Prints crossreferences.

* Efficient dialogs for inserting footnotes, endnotes and crossreferences.

* Fixed: Bibledit blocked while printing with obsolete stylesheets.

* Better handling of situations with many important USFMs on one line. 