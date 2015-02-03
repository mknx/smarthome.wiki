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

##The file plugins/myplugin/__init__.py:
The next thing you need is the plugin itself. The main code is in the file …/plugins/myplugin/__init__.py. All plugins have the same structure. There are several functions that need to exist which are called by smarthome.py at certain events. For ease of use you can find a skeleton at …/plugnis/skeleton. 
In addition you need to write your own functions for the plugin. Normally those functions are executed by the sharthome.py scheduler. You can program the scheduler to call your functions at specified times or cycles. See chapter “The Scheduler” for more information.

    #!/usr/bin/env python3

    import logging
    from datetime import datetime, timedelta

    logger = logging.getLogger('')

    class Myplugin():

    def __init__(self, smarthome, Paraeter1= False):
    logger.info('Init MyPlugin')
	self._sh=smarthome
	…

    def run(self):
        self.alive = True

    def stop(self):
        self.alive = False

    def parse_item(self, item):
        if 'my_parameter' in item.conf:
            value = item.conf['my_parameter']
            return self.update_item
        else:
            return None

    def parse_logic(self, logic):
        if 'xxx' in logic.conf:
            # self.function(logic['name'])
            pass

    def update_item(self, item, caller=None, source=None, dest=None):
	…

    def bla(self):
        logger.info("bla")

First you import certain things you need and get acess to the logger. The logger allows you to log output of your plugin into the smarthome.log file. Then you start you class. The classname has to match the classname parameter in the plugin.conf file. Afterwards you define the required functions.