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

# 4.4

17 October 2011

* The GoBibleCreator was dropped because it was not free according to the Debian FTPMasters
* Online help update
* Removal of EeePC installer because it was outdated.

# 4.3
26 August 2011

Menu entry for inserting a footnote, and one for inserting a cross reference.Clearer colour, hot pink, for showing the differences between texts.Menu Preferences / User interface has setting to start the program maximized.Online help is extracted from the Wiki through its API, and menus are created.Source was included for the GoBible java modules.The USFM documentation was removed since its license was unclear.bibledit-rdwrt can read from or write to Bible data; syntax: bibledit-gtk -r|-w project book chapter|0 fileNameBibledit Windows Outpost was removed, since Bibledit-Paratext takes over this functionality. 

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