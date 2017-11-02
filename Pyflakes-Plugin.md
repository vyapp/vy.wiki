Vy has a plugin that integrates with pyflakes for doing
code checkings. In order to use the plugin it is necessary to have pyflakes
installed.

~~~
pip install pyflakes
~~~

Once pyflakes is installed then it is necessary to uncomment
the following lines in your ~/.vy/vyrc file.

~~~
# Python syntax checker through pyflakes.
from vyapp.plugins import python_checker
# The path to pyflakes executable.
python_checker.PythonChecker.PATH = 'pyflakes'
autoload(vyapp.plugins.python_checker)

~~~

Open some python code that has some flaws like not used imports etc
then switch to **PYTHON** mode with:

~~~
<Key-exclam>
~~~

Then press:

~~~
<Key-h>
~~~

It will open a small windows with the issues that were reported by
pyflakes. Use the keys below to scroll up/down/left/right:

** Up **

~~~
<Key-k>
~~~


** Down **

~~~
<Key-j>
~~~

** Scroll left **

~~~
<Key-h>
~~~

** Scroll right **

~~~
<Key-l>
~~~


** Close options **

~~~
<Escape>
~~~


** Select option **

~~~
<Return>
~~~

It is possible to run the pyflakes by using the following
python function:

Press:

~~~
<Alt-semicolon>
~~~

Then:

~~~python
py_errors()
~~~



