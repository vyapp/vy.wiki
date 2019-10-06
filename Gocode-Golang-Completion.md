Golang autocompletion plugin using gocode engine.

![gohints-screenshot-0](gohints-screenshot-0.jpg)

### Install

The gohints plugin uses https://github.com/nsf/gocode
You need to install the gocode package.

After gocode is installed just install gohints with:

~~~
pip install gohints
~~~

Then open your ~/.vy/vyrc file and place the code below in the extra plugins section.

~~~python
from vyapp.plugins.gohints import GolangCompletion
# GolangCompletion.PATH ='~/.go/bin/gocode'
autocall(GolangCompletion)
~~~

The attribute PATH is the gocode executable. Supposing your go projects stay in ~/.go/ then
the gocode would stay in ~/.go/bin/.

After that just open some go file and press:

~~~
<Control-Key-period>
~~~

In INSERT mode for getting hints, The event above happens when you keep control key held and press the period key.



