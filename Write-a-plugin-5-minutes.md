Plugins are additions to the smarthome.py code that enable additional functions. Plugins are written in Python. To add a plugin you need the plugin code itself and an additional entry in the plugin.conf file. Let us look at the configuration file first.

#Plugin description

##The plugin configuration file
The file plugin.conf is normally located in the directory /usr/smarthome/etc. It tells smarthome.py which plugins to load and where to find them. The following box is a typical entry for your new plugin in that file.

    [myplugin]
        class_name = Myplugin
        class_path = plugins.myplugin
        Parameter1 = 42
