Below is a list of all the good packages for general programming and development

# [Inc-Dec-Values](https://github.com/rmaksim/Sublime-Text-2-Inc-Dec-Value)

By [rmaksim](https://github.com/rmaksim/) - **Install through Package Control**

Increase / decrease of numbers (integer and fractional), dates, hex color values, opposite relations or cycled enumerations on the configured value and a bonus - string actions (upper, lower, capitalize).

### Useful keybindings for numbers:
`alt+up/down` increases/decreases the one character to the left on +1/-1

`super+up/down` increases/decreases the one character to the left on +10/-10

`super+alt+ctrl+up/down` increases/decreases the one character to the left on +100/-100

### Useful keybindings for strings:
`alt+up/down` Capitalise

`super+up/down` UPPERCASE

`alt+down` or `super+down` lowercase

### Useful keybindings for opposite relations or cycled enumerations:
`super+alt+up/down` Changes the value under the cursor ("true" or "false") to the opposite

`super+alt+ctrl+up/down` Enumerate/cycle through the examples in the sublime-settings file (Example are days of the week, month names & CSS style properties - very handy)

***

# [Move Text](https://github.com/colinta/SublimeMoveText)
By [Colin Thomas-Arnold](http://colinta.com/) - **Install through Package Control**

Select text and drag it around, or setup a text tunnel to move code from one location to another.

### Useful keybindings
(these need to be added to `Users/Default (OSX).sublime-settings`:
`super+ctrl+left` Move text left
`super+ctrl+right` Move text right

### Add the following to your User/Default (OSX).sublime-keymap file
```json
// Move Text
{ "keys": ["super+ctrl+left"], "command": "move_text_left" },
{ "keys": ["super+ctrl+right"], "command": "move_text_right" }
```

***

# [Auto Semi-colon](https://github.com/LewisW/SublimeAutoSemiColon)
By [Lewis Wright](http://allwrightythen.com/) - **Install through Package Control**

Automatically moves a semi-colon to the outside of the last bracket when pressed inside. This is great when used in LESS mixins or javascript functions. Its a small but very useful package.

***

# [Alignment](http://wbond.net/sublime_packages/alignment)
By [Will Bond](http://wbond.net/) - **Install through Package Control**

Dead-simple alignment of multi-line selections and multiple selections.

### Keybinding
`ctrl+alt+a` on Windows and Linux, or `cmd+ctrl+a` on OS X.

***

# [EditorConfig](http://editorconfig.org/)
**Install through Package Control**

EditorConfig helps developers define and maintain consistent coding styles between different editors and IDEs. The EditorConfig project consists of a file format for defining coding styles and a collection of text editor plugins that enable editors to read the file format and adhere to defined styles. EditorConfig files are easily readibly and they work nicely with version control systems.

***

# [Gist](https://github.com/condemil/Gist)
By [Dmitry Budaev](https://github.com/condemil/) - **Install through Package Control**

Create new Gists from selected text & print existing Gists from Github.com. [Nettuts+ Sexy Code Snippet Management With Gists](http://net.tutsplus.com/tutorials/tools-and-tips/sexy-code-snippet-management-with-gists/).


#### Installation options
If you're using OS X and have a keychain entry for github.com, no configuration is needed. Otherwise, copy the `Gist.sublime-settings` file from Packages/Gist to Packages/User sub-directory and edit:

`"username": ""` You need to enter your GitHub username here

`"password": ""` You need to enter your GitHub password here

`"https_proxy": http://user:pass@proxy:port` You can enter https proxy here. Format: "http://user:pass@proxy:port"

***

# [All Autocomplete](https://github.com/alienhard/SublimeAllAutocomplete)
By [Adrian Lienhard](https://github.com/alienhard/) - **Install through Package Control**

Extend Sublime Text 2 autocompletion to find matches in all open files of the current window 

***

# [MoveTab](https://github.com/SublimeText/MoveTab)
By [Frédéric Massart](https://github.com/FMCorz) - **Install through Package Control**

Plugin for to move tabs around.

***

### Suggestions, amendments or improvements
If you think that I have missed an important package, made a mistake, or another packages has superseeded one on this list, I would love to know. Please create a [new issue](https://github.com/mrmartineau/SublimeTextSetup/issues/new) with a link to the new package.