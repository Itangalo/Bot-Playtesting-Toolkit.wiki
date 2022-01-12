The Bot Playtesting Toolkit (BPT) is built as scripts to run with [Google spreadsheets](https://sheets.google.com/). Any large amount of data used by your game, for example data for cards, player stats, and board/map layout, can be kept in spreadsheets. This is complemented by code, written in the coding environment that comes with Google spreadsheets. The Bot Playtesting Toolkit consists of a framework and number of pre-made tools to use. You complement this by writing a so-called _module_, that BPT calls when simulating games. You will have to write quite a bit of code, depending on how complex your game is, but you will also note that BPT saves you a lot of time and also helps you keep the code well structured.

## Getting started

If you want to try out BPT, these are good steps:

1. Make a copy of the BPT spreadsheet template. It includes all the scripts for BPT, as well as a few example modules. (Link not yet available!)
2. In the _extensions_ menu, click _apps script_ to open the coding environment. You will now see a lot of files in the left sidebar and some JavaScript code in the main window.
3. In the first file (already selected), click the _run_ button. This will run a simulation of the game _example1_, but more importantly it will open a dialogue where you can approve that the script reads from your Google spreadsheets. (This is required to be able to read from data from the spreadsheet, and there was no way of restricting access to only the current sheet. Sorry.)
4. Start experimenting. You will want to look in the examples files, as well as in the documentation here in the wiki.

If you like the Bot Playtesting Toolkit, and are used to working with version control, you will sooner or later want to install the Chrome extension [Google Apps Script GitHub Assistant](https://chrome.google.com/webstore/detail/google-apps-script-github/lfjcgcmkmjjlieihflfhjopckgpelofo). It allows working against a GitHub repository (such as this) in the Google apps script coding environment.

## Modules and the big picture

The Bot Playtesting Toolkit follows the overall flow described below when simulating games. The list also shows where and how some special functions are called in the _module_ where your code is stored.

