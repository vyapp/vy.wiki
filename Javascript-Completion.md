### The javascript autocomplete plugin

It is needed to have nodejs and tern package installed, if node is installed it's enough to run:

    npm -g install tern

In order to enable javascript autompletion it is needed to add the following lines of code
in your ~/.vy/vyrc file. Just uncomment the lines below.

Notice the class attributes PATH and PORT correspond to where tern is installed and to the port
that you want the tern servver to run on.

~~~python
from vyapp.plugins import javascript_completion
javascript_completion.JavascriptCompletion.PATH = 'tern'
javascript_completion.JavascriptCompletion.PORT = 1234
autoload(vyapp.plugins.javascript_completion)
~~~

For autocompletion, just press:

    <Control-period>

In javascript files.


