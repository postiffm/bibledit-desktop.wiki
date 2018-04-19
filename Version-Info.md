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

# 4.3
26 August 2011

Menu entry for inserting a footnote, and one for inserting a cross reference.Clearer colour, hot pink, for showing the differences between texts.Menu Preferences / User interface has setting to start the program maximized.Online help is extracted from the Wiki through its API, and menus are created.Source was included for the GoBible java modules.The USFM documentation was removed since its license was unclear.bibledit-rdwrt can read from or write to Bible data; syntax: bibledit-gtk -r|-w project book chapter|0 fileNameBibledit Windows Outpost was removed, since Bibledit-Paratext takes over this functionality. 