The fstmt plugin can be used to look up pattern occurrences in
programming projects. It is very useful for finding where functions are
defined or used. 

The fstmt plugin uses silver search to look up the patterns, it is necessary to have
silver search installed. Once silver search is installed it is necessary to uncomment
the following lines in your vyrc file:

~~~
# Find where patterns occurs from a git repository
# or a folder.
# from vyapp.plugins import fstmt
# Your silver search path.
# fstmt.Fstmt.PATH = 'ag'
# autoload(fstmt)

~~~

Then you're ready to use the fstmt plugin. Open some programming project
file then place your cursor over a given function name then press:

~~~
<Key-bar>
~~~

It will use silver search to find all occurrences of the function name in your git/hg/svn project.
If the function name is made up of valid word chars it will work smoothly. The
other possibility it is selecting the function name then pressing the same
keystroke. If there is selected text then fstmt will use as pattern
the selected region of text.

The fstmt plugin will find your project root directory by trying to look for
a .git/.svn/.hg folder. 

This key perform case sensitive search whose pattern is either
the word under the cursor or the selected's text region.

~~~
<Control-bar>
~~~

You can scroll up/down the window options by
pressing the usual j/h/k/l keys :)

In order to jump to a given occurrence you can just press
your return key. You can as well close the window option
by pressing your esc key.

For opening the previous found occurrences without
performing a new search, just press:

~~~
<Key-bsilver searchslash>
~~~

