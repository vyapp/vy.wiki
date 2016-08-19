      * [Basic movements](#basic-movements)
      * [Opening files](#opening-files)
      * [Saving file changes](#saving-file-changes)
      * [Save as dialog window](#save-as-dialog-window)
      * [Open a file from command line](#open-a-file-from-command-line)
      * [Move cursor to the beginning of the line](#move-cursor-to-the-beginning-of-the-line)
      * [Move cursor to the end of the line](#move-cursor-to-the-end-of-the-line)
      * [Move cursor to the beginning of the file](#move-cursor-to-the-beginning-of-the-file)
      * [Move cursor to the end of the file](#move-cursor-to-the-end-of-the-file)
      * [Move forward one word](#move-forward-one-word)
      * [Move backward one word](#move-backward-one-word)
      * [Search forward for ( ) \{ \} [ ] : \.](#search-forward-for--------)
      * [Search backward for ( ) \{ \} [ ] : \.](#search-backward-for--------)
      * [Scroll one line up](#scroll-one-line-up)
      * [Scroll one line down](#scroll-one-line-down)
      * [Scroll one page up](#scroll-one-page-up)
      * [Scroll one page down](#scroll-one-page-down)
      * [Insert a blank line up](#insert-a-blank-line-up)
      * [Insert a blank line down](#insert-a-blank-line-down)
      * [Toggle line selection](#toggle-line-selection)
      * [Select a word](#select-a-word)
      * [Select text between pairs () \{\} []](#select-text-between-pairs---)
      * [Drop a range selection mark](#drop-a-range-selection-mark)
      * [Add/remove range selection one line up](#addremove-range-selection-one-line-up)
      * [Add/remove range selection one line down](#addremove-range-selection-one-line-down)
      * [Add/remove range selection one char left](#addremove-range-selection-one-char-left)
      * [Add/remove range selection one char right](#addremove-range-selection-one-char-right)
      * [Drop a block selection mark](#drop-a-block-selection-mark)
      * [Add/remove block selection one line up](#addremove-block-selection-one-line-up)
      * [Add/remove block selection one line down](#addremove-block-selection-one-line-down)
      * [Add/remove block selection one char left](#addremove-block-selection-one-char-left)
      * [Add/remove block selection one char right](#addremove-block-selection-one-char-right)
      * [Paste text one line up](#paste-text-one-line-up)
      * [Paste text one line down](#paste-text-one-line-down)
      * [Paste text in the cursor position](#paste-text-in-the-cursor-position)
      * [Copy selected text](#copy-selected-text)
      * [Delete selected text](#delete-selected-text)
      * [Delete a char](#delete-a-char)
      * [Delete a line](#delete-a-line)
      * [Delete a word](#delete-a-word)
      * [Highlight pairs of () [] \{\}](#highlight-pairs-of---)
      * [Shade a line](#shade-a-line)
      * [Jump to the previous shaded line](#jump-to-the-previous-shaded-line)
      * [Jump to the next shaded line](#jump-to-the-next-shaded-line)
      * [Undo](#undo)
      * [Redo](#redo)
      * [Jump to a given Line\.Col position](#jump-to-a-given-linecol-position)



### Basic movements

You can save a lot of time by using some keycommands. These are the basic keycommands to learn.
Run vy, it will be in NORMAL mode. 

Press the keycommand below to switch to INSERT mode:

    <Key-i> 

Insert some text in the AreaVi then switch back to NORMAL mode by pressing:

    <Escape>

Now that you have got some text then you can play with the keycommands below.

Move the cursor left by pressing:
    
    <Key-h>

Move the cursor right by pressing:

    <Key-l>


Move the cursor up by pressing:

    <Key-k>

Moving the cursor down by pressing:

    <Key-j>

***

### Opening files

There is a way to open a file dialog window to pick a file. For such switch to NORMAL
by pressing:

    <Escape>

Then press:

    <Control-d>

It will open a file dialog window in which you can select a file to be edited.

***

### Saving file changes

There is a handy keycommand to save file changes. Open a file, switch to INSERT
mode by pressing:

    <Key-i>

Insert some lines. Switch to NORMAL mode by pressing:

    <Escape>

Then press:

    <Control-s>

In case of failure or success a msg would appear on the statusbar.

***

### Save as dialog window

It is possible to save a file with a new name by opening a save as dialog window.
Switch to NORMAL mode then press:

    <Shift-s>

### Open a file from command line

Pass the filenames to vy as arguments on the command line:

    vy file1 file2 file3 file4 ...

It would open four tabs.

***

### Move cursor to the beginning of the line

Suppose you are editing the end a line then you decide you need to edit the beginning of the line.
You could spend some time by moving it character by character but that doesn't sound cool. 

Switch to NORMAL mode then press:

    <Key-p>

***

### Move cursor to the end of the line

Suppose now you are editing the end of the line then you decide to edit the beginning of the line. 

Switch to NORMAL mode then press:

    <Key-o>

***

### Move cursor to the beginning of the file

This keycommand spares a lot of time. Imagine as painful it would be moving the cursor
character by character until the beginning of a big file when you were editting the end of it.

Switch to NORMAL mode then press:

    <Key-1>

It will make the cursor jump to the beginning of the file.

***

### Move cursor to the end of the file

As there is a keycommand to move the cursor to the beginning of a file there should exist one
to move the cursor to the end of a file as well. For such, switch to NORMAL mode then press:

    <Key-2>

***

### Move forward one word

You can save a lot of time by using this keycommand correctly. Sometimes it is faster
to move the cursor foward some words than using other means. Switch to NORMAL mode
then press:

    <Key-bracketright>

That will place the cursor on the first char of the next word.

***

### Move backward one word

Suppose you have finished writting a phrase then you notice that one of the previous words of the
phrase has a typo. What do you do? Well, you switch to NORMAL mode then press:

    <Key-braceright>

It will place the cursor on the first char of the previous word.
    
***

### Search forward for ( ) { } [ ] : .

I use this keycommand to spare time when looking for typos in programming files 
or jumping quickly through blocks of code in java/c.

Switch to NORMAL mode then press:

    <Key-P>

It will put the cursor on the next occurrence of one of the:

    () {} [] : .

***

### Search backward for ( ) { } [ ] : .

This keycommand is used more than its friend, i use it whenever i'm finishing to write
some statement then i notice i made a typo in the middle of the line.

Switch to NORMAL mode then press:

    <Key-O>

That would put the cursor on the previous occurrence of the symbols.

***

### Scroll one line up

The keycommand to scroll one line up is implemented in NORMAL mode. Open a file with
some pages then press:

    <Key-w>

It will scroll one line up. The cursor wouldn't change its position as long it remains
visible.

***

### Scroll one line down

This keycommand is implemented in NORMAL mode as the one to scroll one line up.
Open a file with a considerable number of pages then press:

    <Key-s>

The cursor would remain at its position as long it stays visible.    

***

### Scroll one page up

This keycommand works in NORMAL mode, open a file with some pages then press the keycommand below
to make the cursor jump to the end of the file:

    <Key-2>

Then press:

    <Key-Q>

in NORMAL mode.

***

### Scroll one page down

In NORMAL mode, open some big file then try pressing:

    <Key-A>

in NORMAL mode.

***

### Insert a blank line up

This command works in NORMAL mode, it inserts a blank line above the cursor position
then puts vy in INSERT mode. 

Put the cursor over a non blank line then press:

    <Key-n>

***

### Insert a blank line down

As the keycommand to insert a blank line up, this one works in NORMAL mode. 
Put the cursor over a line then press:

    <Key-m>

It will insert a blank line below the cursor line then put vy in INSERT mode.

***

### Toggle line selection

Sometimes one is interested to copy just the line which the cursor is on. This keycommand
selects the line.

Switch to NORMAL mode then put the cursor over a line then press:

    <Key-f>

If you press the same keystroke then the line will be unselected.

***

### Select a word

It is possible to select a word when the cursor is on by pressing:


    <Key-bracketleft>

That is '['. This is very handy sometimes.

***

### Select text between pairs () {} []

I used this keycommand a lot when i was playing with scheme. It selects
the text between matching pairs of the symbols below:

    () {} []

Place the cursor on one of the symbols above, considering it is a matching pair, then 
press:

    <Key-slash>

***

### Drop a range selection mark

A range selection mark is a mark in the text to be used to add selection up/down/right/left.
In order to drop a range selection mark, switch to NORMAL mode then press:

    <Control-v>

It will appear a msg on the statusbar saying that mark selection was dropped at the cursor
position. The keycommands to add selection up/down/left/right use this mark as a reference.

***

### Add/remove range selection one line up

Once a range selection mark was dropped, press the below keycommand in NORMAL mode:

    <Control-k>

It will select/unselect one line up from the range selection mark position.

***

### Add/remove range selection one line down

There is a keycommand to add/remove range selection one line down, such a keycommand works in NORMAL mode as well.
Drop a selection range mark then press:

    <Control-j>

That will add/remove range selection one line down from the range selection mark position.

***

### Add/remove range selection one char left

The keycommand below add/remove selection from the range selection mark:

    <Control-h>

***

### Add/remove range selection one char right

The keycommand below add/remove selection from the range selection mark position:

    <Control-l>

***

### Drop a block selection mark

Block selection works with a mark as range selection does. In order to drop a block selection
mark, switch to NORMAL mode then press:

    <Control-V>

It will appear a msg on the statusbar saying that a block selection mark was dropped at the cursor position.

***

### Add/remove block selection one line up

Once a block selection mark was dropped, press the keycommand below in NORMAL mode to add/remove block selection one line up:

    <Control-K>

***

### Add/remove block selection one line down

Switch to NORMAL mode then press:

    <Control-J>

You need to have first dropped a block selection mark.

***

### Add/remove block selection one char left

This command works as well in NORMAL mode, supposing you have dropped a block selection mark.

Press:

    <Control-H>
***

### Add/remove block selection one char right

Make sure you have dropped a block selection mark then press:

    <Control-L>

### Paste text one line up

In order to better understand how to paste text one line up, place the cursor at a given line
then select it by pressing the keycommand below in NORMAL mode:

    <Key-f>

Then copy the line with.

    <Key-y>

Place the cursor one line down from where to paste the text then press:

    <Key-e>

That will paste the copied text at the beginning of the line above the cursor.

***

### Paste text one line down

Switch to NORMAL mode, place the cursor in the middle of a line then press:

    <Control-P>

The above keycommand will select a range of the line from the cursor position 
to the end of the line.

Then copy the selected text by pressing:

    <Key-y>

Now that there is text in the clipboard, press:

    <Key-r>

It will paste the selected range of the line at the beginning of the next line.

***

### Paste text in the cursor position

Switch to NORMAL mode, place the cursor in the middle of a line then press the below command 
to copy a range of text from the cursor position to the end of line:

    <Control-o>

Press the keycommand below to copy the selected text to the clipboard:

    <Key-y>

Then move the cursor to a given position then press:

    <Key-t>

It will paste the copied text in the cursor position.
