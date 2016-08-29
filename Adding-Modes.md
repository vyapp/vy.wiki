It possible to create as many modes as one needs. Functions are tied to Tkinter events 
that are tied to physical events like key presses.These events are tied to classes that are vy modes.

Consider the creation of a plugin that implements a mode named MAIL that implements 
keycommands for reading and sending mail from vy.

The source code for the plugin's install method would look like:

**~/.vy/mail.py**

~~~python
def install(area):
    area.add_mode('MAIL', opt=True)
    area.install(('ALPHA', '<Key-p>', 
    lambda event: event.widget.chmode('MAIL')), 
    ('MAIL', '<Control-s>', send),
    ('MAIL', '<Control-r>', read), ....)
~~~

So, whenever the user pressed:

    <Key-p>

in ALPHA mode it would switch the AreaVi instance to MAIL mode. 

The opt parameter means whether the mode should be equivalent to the INSERT mode, 
it is, when a given key that maps to a printable character is pressed then it is echoed on the AreaVi instance.

It would be enough to add the following lines in your `vyrc` file for loading the plugin.

~~~python
import mail
autoload(mail)
~~~




