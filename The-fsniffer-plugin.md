Quickly open files in vy by using locate command.


### Install

The plugin relies on locate command to work properly. 

It is installed by default in most distros. Check if you have it:

~~~
locate
~~~

Then uncomment the code in your ~/.vy/vyrc file in the Extra plugins section.

~~~
# A wrap around unix locate command.
# from vyapp.plugins import fsniffer
# autoload(fsniffer)
~~~

### Usage

The plugin implements two new keystrokes in Global mode, it means the keystrokes
will work regardless of the current mode the AreaVi is in.

Suppose you have a file whose path is:

~~~
/etc/resolv.conf
~~~

For opening that file by using fsniffer plugin you would just press:

~~~
<Alt-minus>
~~~

It will be shown an input area then try typing:

~~~
et solv 
~~~

You would notice a possible match being shown on the statusbar. In case the path
matches your desired file just press:

~~~
<Return>
~~~

You would have the file contents loaded in your current AreaVi instance.

When the match attempt fails then you can just retype your pattern
and it will be updated automatically.

Try pressing:

~~~
<Alt-equal>
~~~

Then type:

~~~
et sol con f
~~~

It would open the file in a new tab.


