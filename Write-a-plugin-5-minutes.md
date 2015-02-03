Plugins are additions to the smarthome.py code that enable additional functions. Plugins are written in Python. To add a plugin you need the plugin code itself and an additional entry in the plugin.conf file. Let us look at the configuration file first.

#Plugin description

##The plugin configuration file
The file plugin.conf is normally located in the directory /usr/smarthome/etc. It tells smarthome.py which plugins to load and where to find them. The following box is a typical entry for your new plugin in that file.

    [myplugin]
        class_name = Myplugin
        class_path = plugins.myplugin
        Parameter1 = 42

Let's look at the parameters:

    [myplugin]
This is the name you give to the plugin. You can choose whatever you like. 

    class_name
The Parameter class_name is of course the class name you give to the new python class in the plugin. It has to match the class name in your python code as described in the following section.

    class_path
The class_path parameter tells smarthome.py where to find the python code of the plugin. The example in the box means that your code is in the file /usr/smarthome/plugins/myplugin/__init__.py

    Parameter1
You can add several parameters to the init file that are passed to your plugin during initialization. You can use them to set it up in a proper way.
