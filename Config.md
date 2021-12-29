## Config
The Config is a class, that can create config files. There are three constructures:
```
public Config(String startPath, String path, String filename)
public Config(String path, String filename)
public Config(String filename)
```
The first constructor is the most important. It can create configurations in any folder in the server folder. The second  and third construct is for the configurations used by the API for configuration. If you search a Config for your Module use the [ModuleConfig](https://github.com/Lcraft-Developers/Lcraft-APIs/wiki/Config#ModuleConfig)

## ModuleConfig
The ModuleConfig is a [Config](https://github.com/Lcraft-Developers/Lcraft-APIs/wiki/Config#Config) that differs only with the composition. The only new thing about ModuleConfig is that you can specify your module and the config is created in the module folder.