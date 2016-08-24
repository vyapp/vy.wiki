### Word completion

In INSERT mode it is useful to have completion of words. The word completion
searches for all possible combinations in all the opened files.

Write down a word that you know to appear in one of the opened files by vy, place
the cursor at the end of such a word then press the keycommand below in INSERT mode:

    <Control-q>

If you keep pressing it other possible combinations will appear.

***

### Copy the opened file path to the clipboard

Consider opening a file with:

~~~
vy /tmp/tmpfile
~~~

Then switch the focus to the AreaVi instance that maps to the file above and in NORMAL mode, press:

    <Key-u>

It will appear on the statusbar a msg saying the file path was copied to the clipboard.
Try pasting it somewhere.

