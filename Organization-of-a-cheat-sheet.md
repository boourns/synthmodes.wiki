The SynthModes iOS app does a much better job of displaying the hierarchy of a cheat sheet than the web site:

(insert image of SynthModes app on cheat sheet index)

The hierarchy and contents of each cheat sheet is defined by a "module.xml" file for each module, which can be found in the module directory under `data/` in the github repository.  The iOS reads the module.xml to render the cheat sheet index, and the website builder reads the module.xml file to build the HTML file for each cheat sheet.

### Sections

A module's cheat sheet is broken up into sections.  Each section contains one or more pages.

One or more sections can be marked as being a "mode list".  This is an indication to the app that each page in the section represents one mode that the module may be in at a given time.  The app uses this in the "generate a patch" mode, where it picks randomly one mode from every module the user has, as a source of inspiration.  It can otherwise be ignored.

The first section of every cheat sheet should be an "General" section.  Inside the "General" section there should be an Info page, which briefly describes the purpose of the module, with links to the module on the manufacturer's website and a direct link to the module's manual.  This page may also contain additional credits including who wrote the cheat sheet and a link to their website.  The remainder of the "General" section can be used for pages that describe overall module functionality like navigation, how to change state, global configuration.

Most cheat sheets then have a section called "Modes", with one page for each main functionality mode the module can be in.

### Pages

Each page is an HTML file.  For most cheat sheets, the page is hand-written.  Typically, when writing a cheat sheet, it's easiest to build one structure that can then be re-used for each mode, just swapping in new labels for the knobs and jacks.

The header of the HTML file is the same on all cheat sheets.  It just sets up the page to be the right zoom, enable dark mode support.  You can copy and paste this HTML header.  You can add links to other CSS files here if necessary.

Cheat sheet share a common CSS file for some basic layout and drawing tools.  I will be the first to admit, when I first wrote Synth Modes I did not know a whole lot about good practices with CSS, and so the CSS in this file is very basic and relies too much on tables and margins instead of a more modern approach like flexbox.  Despite that, it does the job it needs to do so please try to follow conventions when adding modules.

Cheat sheet can have their own CSS files in their module directory that they load in their HTML, for things that will probably not get re-used (for example colours or shapes particular to this module or manufacturer).

Please do not use javascript in the cheat sheet pages.  At all.

### Mode icons

Some cheat sheets have nice icons on their mode list to help users quickly identify what state their module is in.  These are made by hand, or by console scripting imagemagick commands.  Feel free to ask for help in a github issue or pull request before spending hours building these by hand, usually we can automate the task - especially when theres more than a few icons to build!
