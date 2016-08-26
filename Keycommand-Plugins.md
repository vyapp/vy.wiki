Keycommand plugins are those that implement functions that are called when key events happen.

Every keycommand plugin has an install function that is called with an AreaVi instance whenever it is created.
The arguments passed to the function autoload will be passed to the install method defined inside the plugin module.

Create a file named show_hello in your ~/.vy folder, write the following piece of code in it:

~~~python
def install(area, name):
    # The AreaVi insert method inserts text in a given index.
    area.insert('1.0', name)
~~~

Open your ~/.vy/vyrc file then add the following piece of code:

~~~python
import show_hello
autoload(show_hello, 'YOU NAME HERE')
~~~

Save the file then run vy. You will notice your name inserted in an AreaVi instance whenever one is
created. Try opening some vertical panes and tabs to test what happens.

