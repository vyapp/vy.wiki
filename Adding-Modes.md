It possible to create as many modes as one needs. Functions are tied to Tkinter events 
that are tied to physical events like key presses.These events are tied to classes that are vy modes.

Consider the creation of a mode named 'MAIL' that implements tools for reading and setting mail from vy.
One Would create a file named **mail.py** and place it in **~/.vy/mail.py** it is together with the **vyrc** file.

**mail.py**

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

in ALPHA mode it would switch the AreaVi instance to MAIL mode. The opt parameter means
whether the mode should be equivalent to the INSERT mode, it is, when a given key that maps to a printable
character is pressed then it is echoed on the AreaVi instance.

After that, it would be enough to add the following lines in your **vyrc** file.

~~~python
import mail
autoload(mail)
~~~
