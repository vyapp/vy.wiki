### The javascript autocomplete plugin

It is needed to have nodejs and tern package installed, if node is installed it's enough to run:

    npm -g install tern

In order to enable javascript autompletion it is needed to add the following lines of code
in your ~/.vy/vyrc file.

~~~python
# Initializes the tern daemon and installs javascript 
# autocomplete plugin. Notice 'tern' should stand for your tern plugin path.
# It means where your tern script is in.

import vyapp.plugins.javascript_completion
from vyapp.plugins.javascript_completion import Tern, javascript_tools
tern = Tern('tern')

# Turns the command active_javascript_completion available, such a command
# permits to have javascript autocompletion in files with no javascript extension.

javascript_tools(tern)
autoload(vyapp.plugins.javascript_completion, tern)
~~~

For autocompletion, just press:

    <Control-period>

In javascript files.

