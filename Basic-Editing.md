# Basic I/O

### Opening files

There is a way to open a file dialog window to pick a file. For such switch to NORMAL
by pressing:

    <Escape>

Then press:

    <Control-d>

It will open a file dialog window in which you can select a file to be edited.

### Saving file changes

There is a handy keycommand to save file changes. Open an existing file, switch to INSERT
mode by pressing:

    <Key-i>

Insert some lines. Switch to NORMAL mode by pressing:

    <Escape>

Then press:

    <Control-s>

In case of failure or success a msg would appear on the statusbar.

# Blank line insertion

There are other ways of switching to INSERT mode, these are handy sometimes.

### Insert a blank line up

This command works in NORMAL mode, it inserts a blank line above the cursor position
then puts vy in INSERT mode. 

Put the cursor over a non blank line then press:

    <Key-n>


### Insert a blank line down

As the keycommand to insert a blank line up, this one works in NORMAL mode. 
Put the cursor over a line then press:

    <Key-m>

It will insert a blank line below the cursor line then put vy in INSERT mode.

# Basic Selection

### Toggle line selection

Sometimes one is interested to copy just the line which the cursor is on. This keycommand
selects the line.

Switch to NORMAL mode then put the cursor over a line then press:

    <Key-f>

If you press the same keystroke then the line will be unselected.

### Select a word

It is possible to select a word when the cursor is on by pressing:


    <Key-bracketleft>

That is '['. This is very handy sometimes.





