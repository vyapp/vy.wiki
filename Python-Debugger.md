The pdb plugin is used to debug python applications. It is possible to set breakpoints and run code step by step.
The cursor follow the program flow and breakpoints turn into shaded lines. It follows the flow even through multiple packages/modules.

### Getting ready to debug a python application

In order to use pdb plugin it is needed to create areavi instances and setting them as output targets for the debugger process.
Consider the basic python application shown below.

Create the following dir:

~~~
mkdir mytest
cd mytest
~~~

Then put the two files below inside mytest folder:

~~~python
# alpha.py

def func_alpha(n):
    import beta
    return beta.func_beta(n)

func_alpha(10)
~~~

~~~python
# beta.py

def func_beta(m):
    m = m + 1
    return m

~~~

Open these two files in two tabs by pressing:

    <Alt-comma> 

in Global mode. Create a vertical/horizontal area for each one of the vy tabs that were created. For such, 
switch the focus to the tab that has alpha.py then press:

    <Alt-less> 

in Global mode, it will open a vertical areavi instance.  Switch the focus to that areavi instance then 
make it an output target by pressing: 

    <Alt-bracketleft>  

in Global mode. Switch the focus to the tab that has beta.py opened then press:

    <Alt-less> 

to create a vertical area to set output target on by pressing:

    <Alt-bracketleft> 

as it was done with the tab having alpha.py.

Once the output targets were set on the areavi instances it is possible now to read the debug output
on these areavi instances. Now it is possible to send debug commands to the process and watch the flow of the program.


### Switch to PYTHON mode

The PYTHON mode is implemented in NORMAL mode. Once having set output targets for the debug process, it is time to set vy
on PYTHON mode, for such, switch to PYTHON mode by pressing:

    <Key-exclam> 

In NORMAL mode then.

### Start a process

Once in PYTHON mode it is possible to start a python process through the debugger by pressing:

    <Key-1> 

in PYTHON mode. It is important to notice that using this key command there is no way to pass command line arguments. Once
the process was successful started then the debugger will output information about the program flow on
the output targets that were set.

### Start a process with command line arguments

It is possible to pass command line arguments to the python application by pressing:

    <Key-2> 

in PYTHON mode. The arguments are split using shlex module.

### Set a break point

The line over the cursor is set as a breakpoint if the keycommand:

    <Key-b> 

is issued in PYTHON mode. The line will be shaded then it is possible to run other keycommands like:

    <Key-c> 

That means 'continue'.

### Set a temporary break point

In order to set a temporary breakpoint, press:

    <Key-B> 

in PYTHON mode, the line cursor line will be shaded and when the debugger hits that breakpoint the line will be unshaded.

### Remove a breakpoint

In order to remove a breakpoint that was set it is enough to place the cursor over the line
then press: 

    <Control-c> 

in PYTHON mode. The line will be unshaded.

### Clear all break points

In PYTHON mode it is enough to press:

    <Control-C> 

then it will clear all breakpoints, all the lines will be unshaded.

### Run code step by step

The keycommand:

    <Key-s> 

in PYTHON mode is used to execute code step by step. It sends a '(s)tep' to the debugger.
it basically executes the current line, stop at the first possible occasion (either in a function that is called or on the next line in the current function).

### Stop at the next breakpoint

In order to stop at the next breakpoint, press:

    <Key-c> 

in PYTHON mode. It sends a '(c)ontinue' to the debugger process.

### Print a stack trace most recent frame at the bottom

Press the keycommand:

    <Key-w> 

in PYTHON mode. It will send a '(w)here' to the debugger process.

### Execute selected text in the current context

Sometimes it is interesting to execute some statements of the python program that is being debugged
in some contexts/scope, for such, select the statement text then press:

    <Key-e> 

in PYTHON mode. The statement text will be sent to the debugger process then will be executed.

### Evaluate selected text in the current context

Sometimes it is useful to evaluate some expressions that appear in the python program that is being debugged,
such expressions will be evaluated in the current scope of the debugger process. Select the expression text
then press:

    <Key-p> 

in PYTHON mode.

### Inject python code to be executed in the current context

It is very useful to change the state of variables or even redefinie functions in some scopes
when debugging an application, through this keycommand it is possible to inject python code
to be executed. For such, press:

    <Key-r> 

in PYTHON mode, it will appear an inputbox where to insert the statement text.

### Inject python code to be evaluated in the current context

In order to inject code to be evaluated in some contexts/scope, press:

    <Key-x> 

in PYTHON mode. It will open an inputbox where to type the expression text to be evaluated.

### Terminate the process

When the debugging process has finished it is possible to terminate the process by pressing:

    <Key-q> 

in PYTHON mode.


