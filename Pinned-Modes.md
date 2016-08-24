The NORMAL mode is the mode in which most editing keycommands are implemented, it is possible
to use the keycommand:

    <Escape>

when in NORMAL mode to get in another mode. It spares some keycommands when dealing with modes
that demand more than two keycommands to get in. 

Suppose that one needs to use a set of keycommands that is implemented in a mode X
whose keycommand to get in the mode X is implemented in the mode Y. Sometimes
it will be needed to use editing keycommands by switching to NORMAL mode, if it is
needed to switch back to mode X then the user will have to switch to Y then to X.
In order to spare keycommands in such a situation, it is possible to use
the keycommand:

    <Alt-Escape>

That works in GLOBAL mode, it i means regardless of the mode in which the AreaVi instance is in
then the keycommand handle will be executed. When the user is in mode X and press the keycommand above
then the current AreaVi instance mode will be yielded then whenever the user press:

    <Escape>

in NORMAL mode it will get the AreaVi instance in X mode. In order to get back
the standard behavior, just press:

    <Alt-Escape>

in NORMAL mode.


