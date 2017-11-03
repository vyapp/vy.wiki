The fstmt plugin can be used to look up pattern occurrences in
programming projects. It is very useful for finding where functions are
defined or used. 

The fstmt plugin uses ack to look up the patterns, it is necessary to have
ack installed. Once ack is installed it is necessary to uncomment
the following lines in your vyrc file:

~~~
# Find where patterns occurs from a git repository
# or a folder.
# from vyapp.plugins import fstmt
# Your ack path.
# fstmt.Fstmt.PATH = 'ack'
# autoload(fstmt)

~~~

Then you're ready to use the fstmt plugin. Open some programming project
file then place your cursor over a given function name then press:

~~~
<Key-bar>
~~~

It will use ack to find all occurrences of the function name in your git/hg/svn project.
If the function name is made up of valid word chars it will work smoothly. The
other possibility it is selecting the function name then pressing the same
keystroke.

The fstmt plugin will find your project root directory by trying to look for
a .git/.svn/.hg folder. In case you need to set up a specific path for ack performing
its search then you can press:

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
<Key-backslash>
~~~
