Vy implements vyirc that is an irc client plugin. It is such an amazing plugin that permits easily to connect
to an irc network. It is possible to connect to more than one network, channels turn into tabs, irc servers turn into tabs as well.

### Connect to an irc network

Vyirc implements the following class constructor that is defined below:

~~~python
IrcMode(addr='irc.freenode.org', port=6667, user='vy vy vy :vyirc', nick='vyirc', 
             irccmd='PRIVMSG nickserv :identify nick_password', channels=['#vy'])
~~~

In order to connect to an irc network, switch to NORMAL mode then press:

    <Key-semicolon>

to instantiate the class described above. It would open a tab with an irc connectinon tied to it, the new tab will be in IRC mode.

If there is someone using your nick, it will be needed to send the command below to the IRC server:

~~~
NICK new_nick
~~~

For such, switch to the IRC connection tab then press:

    <Control-e> 

In IRC mode.

***

### Switch to IRC mode

After having executed the function IrcMode and opening an irc connection then it is possible
to put the areavi instance tied to the connection in IRC mode by switching the focus to that
areavi instance then switching to GAMMA mode and pressing:

    <Key-i>

When the areavi instance is in IRC mode then it is possible to use keycommands to send IRC commands
by pressing:

    <Control-e>

***

### Send IRC commands

Vy implements a keycommand to send raw irc commands to the irc server. It shows an inputbox where to type irc commands.
Switch to an irc connection tab or an irc channel tab then press:

    <Control-e> 

In IRC mode. 

***

### Identify nick

In order to identify nick once having opened an irc connection, just switch to IRC mode by pressing:

    <Control-e>

Then type:

~~~
PRIVMSG nickserv :IDENTIFY nick_password
~~~

Some irc networks uses the command below:

~~~
NickServ identify nick_password
~~~

***

### Join a channel

Press:

    <Control-e> 

In IRC mode then type:

~~~
JOIN #channel
~~~

***

### Part from a channel

Just switch to IRC mode, press:

    <Control-e>

Then type:

~~~
PART #channel
~~~

***

### Change nick

In IRC mode, press:

    <Control-e>

Then type:

~~~
NICK new_nick
~~~

### Query an user

Switch to one of the IRC network tabs then press:

    <Control-c> 

in IRC mode to type the nick of the user. 
It will create a new tab whose title is the user's nick.

***

### Send messages to channels and users

In IRC mode, press:

    <Key-i>

It will show up an input box field where to insert messages to send to users or channels.
Insert the message then press:

    <Return>

In order to give back focus to the AreaVi instance just press:

    <Escape>


### Create shortcut functions for IRC networks

It is possible to create shortcut functions to connect to IRC networks by importing the IrcMode class
from your vyrc file then defining a new function that instantiates the IrcMode class with defined arguments.
The scheme is better described below.

**The vyrc file**

~~~python
# The vy irc mode.
from vyapp.plugins.vyirc import IrcMode

# Here, the network connections can be defined. 
def irc_freenode(addr='irc.freenode.org', port=6667, user='vy vy vy :vyirc', nick='vyirc', 
             irccmd='PRIVMSG nickserv :identify nick_password', channels=['#vy']):
    IrcMode(addr, port, user, nick, irccmd, channels)

def irc_arcamens(addr='irc.arcamens.com', port=6667, user='vy vy vy :vyirc', nick='vyirc', 
             irccmd='PRIVMSG nickserv :identify nick_password', channels=['#arcamens']):
    IrcMode(addr, port, user, nick, irccmd, channels)
~~~

After adding the piece of code above in your vyrc file then it is possible to instantiate new IRC connections
to irc.freenode.org by executing the function irc_freenode either from:
    
    <Control-e>

or

    <Key-semicolon>

