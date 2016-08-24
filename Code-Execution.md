### Execute Inline Python

Before dropping python commands to vy it is needed to set where the output should be printed. For such you need
to use a keycommand. Place the cursor in the AreaVi instance that you want to drop the output of the python commands
at the line.row then press:

    <Tab> 

in NORMAL mode. It will show on the status bar that the output was redirected to that position.

After redirecting the output, you're done, just press:

    <Alt-semicolon>

in Global mode. It will appear an input text widget where you can drop python commands to vy 
whose output will be dropped at the AreaVi instance position that you have set as output target.

Try inserting the following python code:

~~~python
    print 'Hello from vy'
~~~

After you press enter, the AreaVi instance from where you issued the event in Global mode will regain 
the focus and the output from the command will be dropped at the position that you have set
as target output.

Try now typing other commands like:

~~~python
for ind in xrange(10):
    print ind
~~~

Switch to INSERT mode by pressing:

    <Key-i>

or 'i' in NORMAL mode, insert some blank lines then
switch back to NORMAL mode by pressing:

    <Escape>

Then try picking up a different position where to drop python code output by pressing:

    <Tab>

in NORMAL mode.

You will notice that it is possible to set different places where to drop python code output.
It is particularly useful in some situations.

When dealing with vim, one drops vim commands to vim, when dealing with vy one inserts
python functions. You can define your own python functions inside plugins to perform 
all kind of different tasks.

Vy offers a consistent plugin interface with a powerful scheme to affect the state of the editor
through python code.

### Set output targets

The default sys.stdout object is replaced by a new class that redirects the output of python code
to AreaVi instances. It is possible to make output of python code be dropped over multiple AreaVi
instances by switching the focus to the AreaVi instance then pressing

    <Tab>

in NORMAL mode. Once an output target is added then a message at the statusbar
will show the row and col at where python code output will be dropped.

### Remove output targets

When it is no more needed to have output of python code dropped over a given AreaVi instance then
switch the focus to the AreaVi instance and press:

    <Control-w>

in NORMAL mode.


### Restore the sys.stdout object

When it is needed to have the sys.stdout object restored to its default value, just switch
to NORMAL mode then press:

    <Control-Tab>

### Delete text that was dropped at an AreaVi instance fom sys.stdout

Switch the focus to the AreaVi instance that the text was dropped from sys.stdout
then press in NORMAL mode:

    <Control-W>

***

### Set an AreaVi instance as target for commands

Some of vy plugins expose some functions/commands that work on the concept of an AreaVi target. Some functions operate on
AreaVi instances, an example is the CPPaste() function that posts code onto codepad.org. Code that is executed
using the key command below in NORMAL mode it has the last AreaVi instance that had focus as target:


    <Key-semicolon>


But code that is executed from selected regions of text can have a different AreaVi instance as target to operate on.
In order to set an AreaVi instance as target, press:

    <Control-Alt-semicolon>

The msg 'Target set!' would appear on the status bar. Once the target is set then it is possible
to execute python functions from selected regions of text that operate on the AreaVi instance that was set
as target. 

Try setting a command target then executing CPPaste() from other AreaVi instance with the following command
in NORMAL mode after having selected the text 'CPPaste()':

    <Key-semicolon>

### Execute selected regions of python code

Select a region of text that corresponds to python code then switch to NORMAL mode and press:

    <Key-semicolon>

Make sure you have set an output target in case of the code producing some output. In
order to set an output target, switch to the areavi instance that will be the output target
then switch to NORMAL mode and press:

    <Tab>


### The scope of plugin functions

It is possible to expose python functions to be executed through vy. These functions can perform all kind of
tasks like posting code onto codepad or capitalizing selected text. These functions are implemented in modules
that expose up in.

~~~python
vyapp.plugins.ENV
~~~

When code is executed through the key commands below then it is executed in the dictionary shown above:

    <Alt-semicolon>

or in NORMAL:

    <Key-semicolon>


