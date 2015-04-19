# Shortcuts
CTRL + p -> 
* search for a file
* (:18) go to  a line 
* (@dosomething) go to a definition (class, method, function)

## Multiple selections
* CTRL + d -> select multiple instances of current word (keep clicking ctrl+d)
* CTRL + k, CTRL + d -> to skip current selection, move to next instance
* CTRL + Shift + P -> Open command pallete (Tools -> Command pallete)
* CTRL + Shift + D -> copy line down (similar to ctrl + alt + down in eclipse)
* CTRL + tilde : View -> Show console
* CTRL + click : create multiple cursors at multiple places (then you can start typing in multiple places)
* SHIFT + F11 -> Distraction free (full screen)
* CTRL + K, CTRL + B (in order) -> to toggle side bar
* CTRL + / -> comment code
* CTRL + SHIFT + UP/DOWN -> Move current line
* CTRL + SHIFT + K -> delete current line

## Selections
* CTRL + D Select multiple occurrences of a word 
* CTRL + L Select current line
* CTRL + SHIFT + J Select similar indented lines
* CTRL + SHIFT + A Select everything within current HTML Tag

[Tips and tricks](https://blog.generalassemb.ly/sublime-text-3-tips-tricks-shortcuts/)

# Plugins

##JSHint

* First install jshint using `sudo npm install -g jshint`
* Install JSHint Gutter using Package Control.
* Shortcut : `CTRL + SHIFT + J`
* For node related files to avoid false positives (eg : require not defined), use the below code in the beginning of the file  
`/*jslint node: true */`  
`"use strict";`  

##Emmet
Install from Package Control, then CTRL + Shift + P, Install package -> emmet
div#container>ul->li.homework-special*3 then type tab

[Emmet Cheat Sheet](http://docs.emmet.io/cheat-sheet/)

##Pretty JSON
CTRL + Shift + P -> Install package -> pretty json
Usage = CTRL + ALT + J

##HTML-CSS-JS Prettify
Usage = Right click -> HTML-CSS-JS Prettify -> Prettify code