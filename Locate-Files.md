The Fsniff Plugin uses the unix command **locate** to quickly open files.

### Locate/open file in current AreaVi

Consider you need to edit a file whose path is:

** /home/tau/projects/escs.python-code/escs.py **

The fsniff plugin implements the **locate** functionality 
in an enhanced way.

This keycommand works in GLOBAL mode, press:

~~~
<Alt-minus>
~~~

Then type the string below:

~~~
escs pyt .py
~~~

The fsniff plugin will guess the path based on your pattern and 
it will show up on the statusbar. 

When the matched path is the desirable one it is enough to hit:

Try creating a structure similar to that and typing
patterns, it will help you to better understand this
feature.

~~~
<Return>
~~~

For canceling it is enough to hit:

~~~
<Escape>
~~~

### Locate/open file in other tab

Suppose you need to edit the file in a new tab:

**/etc/resolv.conf**

You could just find the file then open it as usually. But
there is a quicker way, you press:

~~~
<Control-equal>
~~~

In global mode then type the pattern:

~~~
et olv conf
~~~

That should be enough for fsniff completing
your desired path, if it fails just try:

~~~
etc solv.conf
~~~

You'll prolly will end up with the correct path.
Once you hit:

~~~
<Return>
~~~

The file will be opened in a new tab.


