# Lcraft APIs
Welcome to the Lcraft API Wiki! Here you can find out all the details, classes, functions and why this API with its module system might be useful for you. We want to help you optimise and develop your code for your Minecraft plugin. 
Such as:
- Your code structure
- Your order
- That you need less classes for the same result
We have programmed and set up a complete module system for Bungeecord and Bukkit plugins and are working all the time to make this even more optimised and easier.

## Config
The Config is a class, that can create config files. There are three constructures:
```
public Config(String startPath, String path, String filename)
public Config(String path, String filename)
public Config(String filename)
```
The first constructor is the most important. It can create configurations in any folder in the server folder. The second  and third construct is for the configurations used by the API for configuration. If you search a Config for your Module use the [ModuleConfig](Config#ModuleConfig)

You can get the normal YamlConfiguration with the Getter-Method cfg(). To save it you can use the save() Method. You can set and get ArrayLists with the Methods saveArrayList(ArrayList<Object> list, String root) and getArrayList(String root).

There is a getter( getOption(String path, Object start) ), that:
If the path dont exists
- It creates the path and set Object start to it
- It returns the Object start
When the path exists
- It gets you the value from the path

## ModuleConfig
The ModuleConfig is a [Config](Config#Config) that differs only with the composition. The only new thing about ModuleConfig is that you can specify your module and the config is created in the module folder.