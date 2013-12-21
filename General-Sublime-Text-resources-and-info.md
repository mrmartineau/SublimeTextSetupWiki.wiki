* [Official website](http://sublimetext.com/)
* [Official forum](http://sublimetext.com/forum)
* [Official blog](http://www.sublimetext.com/blog/)

### Downloads
* [Sublime Text 2 download](http://www.sublimetext.com/2)
* [Sublime Text 3 dev download](http://www.sublimetext.com/3dev)

### Plugins/Packages
* [Package Control registry](http://wbond.net/sublime_packages/community)
* [Sublime Text 3 Compatible Packages](https://github.com/wbond/sublime_package_control/wiki/Sublime-Text-3-Compatible-Packages)

### Tutorials/workflow
* [Perfect Workflow in Sublime Text](http://net.tutsplus.com/articles/news/perfect-workflow-in-sublime-text-free-course/) by Jeffrey Way for Nettuts

### Sublime Command line tool
Sublime comes with a command line tool, `subl`, to work with files on the command line. This can be used to open files and projects in Sublime Text, as well working as an `EDITOR` for unix tools, such as git and subversion.

#### Setup
The first task is to make a symlink to `subl`. Assuming you've placed Sublime Text in the Applications folder, and that you have a `~/bin` directory in your path, you can run:
* Sublime Text 2 [(info)](http://www.sublimetext.com/docs/2/osx_command_line.html): `ln -s "/Applications/Sublime Text 2.app/Contents/SharedSupport/bin/subl" ~/bin/subl`
* Sublime Text 3 [(info)](http://www.sublimetext.com/docs/3/osx_command_line.html): `ln -s "/Applications/Sublime Text.app/Contents/SharedSupport/bin/subl" ~/bin/subl`

#### Usage
Typical usage would be to open a folder from the command line, for example `cd` into your project directory, then run `subl ./`