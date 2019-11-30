This plugin is useful to quickly jump to lines that contain a given set of specific words.

Consider the file below:

~~~
This is a file that contains some words.
It should work as an example for this plugin usage. Since it is a good file that has some words.
This is another line of this file that contains words.
~~~

When pressing:

~~~
<Key-M>
~~~

In NORMAL mode it would prompt you to insert a string. Consider the string below being inserted:

~~~
word file
~~~

Whenever you press:

~~~
<Alt-p>
~~~

or 

~~~
<Alt-o>
~~~

It would move the cursor through the lines containing all of those words regardless of the order in which
the appear. That is useful when searching stuff in docs etc.

**Note:** When you press:

~~~
<Return>
~~~

It highlighes the first match.