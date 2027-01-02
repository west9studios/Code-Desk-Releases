![West 9 Studios — Code Desk](Screenshots/header.png)

# Code Desk

**Lightweight Code Editing.** Code Desk is a free, fast code editor for the Mac from West 9 Studios. Open a folder, edit in tabs, run your PHP site on your own Mac, work with a database in one file, check your code for mistakes, and ask an AI about it without leaving the window.

[**Download Code Desk 1.1.8**](https://github.com/west9studios/Code-Desk-Releases/releases/latest) · macOS 13 or later · 5.2 MB · Free, no account or licence key

![Code Desk with a project open and the AI panel beside the editor](Screenshots/code-desk.png)

## Edit

- **Colours for your code:** PHP, HTML, CSS, JavaScript, JSON, XML (RSS, Atom, SVG), C++, Swift, shell scripts and Markdown, with script and style sections inside HTML and PHP pages coloured as their own language.
- **Tabs and a folder list:** open a whole folder and look through its files with single clicks in one preview tab; double-click the ones you want to keep. Make, rename or move files to the Trash from the list. Unsaved files show a dot.
- **Typing help:** automatic indenting, brackets, quotes and HTML or XML tags that close themselves, and autocomplete from the language and your own file, which you can turn off with one tick.
- **Tidy Code and Comment Out:** lay messy code out properly in one step: crowded lines split, blocks opened out, spacing and indents evened up, even in pages squeezed onto one line. It changes only spacing, never the code itself, and never adds a gap to your page. And comment lines out or back in with the right marks for the language you are in.
- **Line numbers and folding:** click a line number to select the line, and an arrow offers to fold its block away.
- **Bracket and tag matching**, ignoring brackets inside strings and comments.
- **Find and replace** with match case, whole word and regular expressions; **Find in Files** across the open folder, with a ticked preview before replacing.
- **Compare and merge:** two files, or a file and the clipboard, side by side with every difference highlighted down to the changed words. Click an arrow to copy a change across.
- **Always up to date with the disk:** if another app changes a file you have open, Code Desk reloads it, or lets you compare and choose if you were editing it. Saving never quietly replaces a newer file.

## Check

- **Check for mistakes:** JSON, XML, JavaScript, HTML, CSS, PHP, Swift, C++ and shell scripts are checked every time you save. Problems are underlined, marked beside the line numbers and listed in a panel you can click through. A PHP or HTML page is checked as everything it holds: the tags, every style block and every script.
- **Project Health:** finds what has gone out of date in a project: old jQuery and Bootstrap, PHP that newer PHP no longer runs, removed jQuery calls, Internet Explorer leftovers and broken links. It fixes what is safe to fix with a copy of each file kept first, guides you through the rest, offers **Undo Fixes**, and makes a report confirming the project is up to date and working.

## Build and run

- **Run Site:** serve a PHP or HTML project as a working website on your Mac, with a preview window that reloads each time you save and a log of every page and error. Only your Mac can reach it, and it always stops when Code Desk closes.
- **PHP, your way:** Code Desk builds PHP on your Mac from php.net's official source (checked against its published fingerprint), or uses a PHP you already have. It lives in one folder you can remove at any time.
- **Sites over https:** one switch serves your site at an https address with a certificate that works only on your Mac, removed in one step.
- **Databases without a server:** each project can keep its data in one SQLite file. See and edit tables and rows, copy and delete rows, change a table's design and run any SQL, in a panel below, beside or apart from your code. Import `.sql` (including MySQL and phpMyAdmin exports, translated for you) and `.csv` files, and export as SQL for MySQL when you publish.
- **New Project and templates:** start from a plain starter (web page, PHP site, PHP + SQLite web app, Swift package, C++ program, VST3 plug-in or empty folder), or turn any folder into your own template and make every new project from it.

## Ask an AI

The **AI panel** puts Claude, ChatGPT, Grok, DeepSeek, Gemini or Copilot beside your code, using your own account, so Code Desk costs you nothing extra. Nothing leaves your project unless you send it: send a selection, a file, a Project Health finding or the Check problems in one click, and put an answer back with **Insert at Cursor**. It docks beside the editor or opens in a window of its own.

## Made to be trusted

- **Private by design:** no accounts, no analytics, no tracking, and no third-party code. Your files stay where they are. The only connections Code Desk makes are the update check, and the PHP downloads if you ask for them. The full notice is in the app under **Licence & Privacy**.
- **Check your Mac and check the app:** **Help > Run Full Self-Test** tells you whether your Mac is ready (disk space, developer tools, PHP, a free port, the internet), and **Help > Check Calibration** shows that Code Desk's own editor, search, databases, templates and sites are working correctly, with a tick, warning or cross for every line.
- **Clean to remove:** **Code Desk > Uninstall Code Desk** removes the app and everything it set up, after showing you the list. Your projects are never touched.
- **Every colour yours to change**, dark by default like the other West 9 Studios apps, with Light and Match the Mac options.
- **Help Center** with every feature explained, a Keyboard page and Terms, and **Software Update** built in.
- **Native on every Mac:** runs on Apple silicon and Intel Macs.

## Install

1. Download the DMG from the [latest release](https://github.com/west9studios/Code-Desk-Releases/releases/latest).
2. Open it and drag **Code Desk** into **Applications**.
3. Open the app. If macOS blocks the first launch, open **System Settings > Privacy & Security** and choose **Open Anyway**.

Once installed, Code Desk checks for new versions when it starts. Choose **Update & Relaunch** when the orange notice appears and the app updates itself. Each release also publishes a `.sha256` file if you want to verify your download.

Building PHP on your Mac uses Apple's free command line tools; Code Desk tells you if they are missing and how to add them. You do not need Xcode.

Version 1.1.8 was released on 2 January 2027. DMG SHA-256: `05132fe38b77e0de21f3f5f502ca3f50177c8c73ff75dfb78a0b21c698a1dd1b`

## More from West 9 Studios

### Apps

- [Studio Lab](https://github.com/west9studios/Studio-Lab-Releases): batch process samples, mix and arrange music, finalise DJ mixes.
- [Mix Reference](https://github.com/west9studios/Mix-Reference-Releases): compare your mix with a reference track.
- [Sample Analyzer](https://github.com/west9studios/Sample-Analyzer-Releases): analyse sample libraries and song stems.
- [Mac Utility](https://github.com/west9studios/Mac-Utility-Releases): audio workstation maintenance: disk space, plugins, startup items and sample-library tidying.
- [Screen Audio](https://github.com/west9studios/Screen-Audio-Releases): capture your screen and your Mac's sound from the menu bar.
- [Film Deck](https://github.com/west9studios/Film-Deck-Releases): edit video on your Mac.
- [Film Player](https://github.com/west9studios/Film-Player-Releases): watch your films in almost any format, right where they are.
- [Code Desk](https://github.com/west9studios/Code-Desk-Releases): lightweight code-editing for your Mac.
- [Wire Desk](https://github.com/west9studios/Wire-Desk-Releases): draw screens as wireframes that people and AIs can build from.
- [Wax Lyrical](https://github.com/west9studios/Wax-Lyrical-Releases): write songs with rhymes, syllables and ideas beside you.

### VST3 plugins

- [SL Groove Accomplice](https://github.com/west9studios/SL-Groove-Accomplice-Releases): patterns, chords and melodies for any instrument, in time with your song.
- [SL Instrument](https://github.com/west9studios/SL-Instrument-Releases): play your own SFZ instruments and SoundFonts where they are, and build new ones.
- [SL Print](https://github.com/west9studios/SL-Print-Releases): reverse, mirror, whip and fold back the notes of any VST3 instrument.
- [SL One Shot](https://github.com/west9studios/SL-One-Shot-Releases): play one-shots from your own folders, and single hits straight out of loops.
- [SL MIDI Pro](https://github.com/west9studios/SL-MIDI-Pro-Releases): preview MIDI files in place, take them apart, extract their voices, and rebuild them into new files.

## Licence

CODE DESK — LICENCE AND PRIVACY

Last updated December 2026, for Code Desk 1.0.

Code Desk is free to use, for personal and commercial work. It is proprietary software: it remains the property of West 9 Studios, and all rights not given here are reserved. © 2026 Darren Campbell. All rights reserved. It is not open-source software and is not released under the GPL, the LGPL or any other open-source licence.

You may not copy, sell, rent, redistribute, modify or reverse-engineer Code Desk, or claim it as your own, without written permission from West 9 Studios. No licence key, account or payment is needed to use it.

The files you open and write are yours. You are responsible for having the right to use and change them.

Code Desk is provided “as is”, without any warranty, express or implied. West 9 Studios is not responsible for loss or damage arising from its use. Keep copies of work that matters.

THIRD-PARTY SOFTWARE

Code Desk contains no third-party or open-source code. It is built only on the system software that comes with macOS.

PRIVACY

Code Desk does not collect, store or send any personal information, and it contains no advertising, analytics or tracking. It uses only the files and folders you choose, where they are. Nothing about your files leaves your Mac.

On your Mac, Code Desk remembers your settings (such as the font size, indenting, appearance and colours), the window's size and place, the list of files and folders you opened recently, and where you made your last new project. Your templates are kept in your own Library. None of this leaves your Mac.

WHAT CODE DESK CHANGES ON YOUR MAC

Code Desk changes your Mac only in the ways listed here. It saves a file only when you choose Save or Save As, and only to the place you choose; if you choose a name that already exists, the file there is replaced, after the save window has asked you.

From the folder list, and only when you ask, it makes new empty files and folders, renames the file or folder you choose, and moves the item you choose to the Trash after asking (nothing is deleted outright, so it can be put back from the Trash). Replace in Files changes the files you tick, after asking: files that are open change in the editor and are saved only when you save them; files that are not open are changed and saved straight away. New Project makes a new folder, with the name and in the place you choose, holding the starting point you picked; it never replaces a folder that is already there. It marks as executable only the files the starting point lists. Save Folder as Template copies the items you tick into your own Library (Library ▸ Application Support ▸ Code Desk ▸ Templates); the folder you saved from is not changed. Export saves a template as one file where you choose; Import adds a template file to that same templates folder. Moving a template to the Trash asks first. Templates never run programs or commands. The Database menu makes a new database file only where you choose, never replacing one; Import changes only the database you choose, and only after making a safety copy of it, in a folder beside it, if it already holds data (the newest ten copies are kept, older ones removed); Export writes new files where you choose and never changes the database. Installing an update replaces Code Desk itself, only when you choose to install it.

NETWORK CONNECTIONS

Code Desk makes two kinds of connection. The first is the update check: when the app starts, and when you choose Software Update…, it asks GitHub (github.com) whether a newer version exists, and it downloads the update and its checksum from GitHub if you choose to install it. The app checks the download against the checksum before installing it. Like any web request, this lets GitHub see your network address; GitHub’s own privacy policy applies to that. West 9 Studios receives nothing from these checks. GitHub counts how many times each release is downloaded; those counts contain no information about who downloaded it.

The second happens only if you open Site ▸ PHP…: Code Desk asks php.net which PHP versions there are and, on Apple silicon Macs, asks static-php.dev (and its lookup service, staticphp.sh) for ready-made PHP programs. When you choose Build or Download, it fetches that one file together with its published checksum, which it checks before using it. Like any web request, this lets those sites see your network address; their own privacy policies apply. PHP is installed only in Code Desk's folder in your Library, and Remove takes it away. The sites you run with Run Site are served to this Mac only (127.0.0.1): no other computer can reach them.

PHP itself is © The PHP Group, under the PHP License. PHP built on your Mac comes from php.net's own source; the ready-made PHP programs are built by the StaticPHP (static-php-cli) project. Code Desk doesn't include PHP: it fetches it only when you ask.

Buttons that open a web page, such as the other West 9 Studios products and the links in Hearing Health & Charities (including Donate and Learn More), open that page in your web browser. Code Desk itself makes no connection for them, and each website has its own privacy policy.

This is a plain-language notice, not legal advice. It does not replace any rights or obligations that may apply under the law where you live.

Contact: west9studios@gmail.com
