### Search forward for ( ) { } [ ] : .

I use this keycommand to spare time when looking for typos in programming files 
or jumping quickly through blocks of code in java/c.

Switch to NORMAL mode then press:

    <Key-P>

It will put the cursor on the next occurrence of one of the:

    () {} [] : .

### Search backward for ( ) { } [ ] : .

This keycommand is used more than its friend, i use it whenever i'm finishing to write
some statement then i notice i made a typo in the middle of the line.

Switch to NORMAL mode then press:

    <Key-O>

That would put the cursor on the previous occurrence of the symbols.


### Select text between pairs () {} []

I used this keycommand a lot when i was playing with scheme. It selects
the text between matching pairs of the symbols below:

    () {} []

Place the cursor on one of the symbols above, considering it is a matching pair, then 
press:

    <Key-slash>

### Highlight pairs of () [] {}

Vy will highlight pairs of () [] {} whenever the cursor is placed on
one of these chars.


### Comment a block of code

There is a keycommand in ALPHA mode to comment a block of code based on the
extension of the file being edited. It will add inline comments to the selected region
of text when the keycommand below is pressed in ALPHA mode:

    <Key-e>

I use this keycommand with the keycommand to select lines in NORMAL mode.

### Uncomment a block of code

Once a block of code is commented you can uncomment it by selectiong the lines then pressing the
keycommand below in ALPHA mode:

    <Key-r>


