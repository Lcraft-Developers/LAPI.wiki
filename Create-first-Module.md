## Setup
Go into your InteliJ Proyekt <br>
Select File > Project Structure <br>
Go on Libraries <br>
Go on the + and then Java <br>
Select the Lcraft API File <br>
Select your projekt to add it on <br>
You can select multimodules with CLR <br>
The press "OK" <br>

## module.yml
Please follow 1 to 1 this order of the objects
```
name: 'My TestModule'
description: This is my TestModule
version: '1.0'
spigot-main: de.lcraft.test.Module
bungee-main: de.lcraft.test.Module
author: Lcraft
authors:
  - LPD
  - LetsPlayNik
  - Lcraft
required-modules: 'Lcraft-API, Lcraft Permissions API, Lcraft Languages API'
```
The Name is the name of your module.
In the description you can describe your plugin.
Under Version you can set a version that you can vary as you please.
For Bukkit plug-ins and Bungeecord plug-ins, you can set two different main modules. These must be different because the complete module system is divided into several areas/systems and the BungeeCord system is completely different from the Spigot system.
You can set author and authors, in the end it is an ArrayList that counts both together. This way you can also symbolise, for example, main programmers and helpers.
At the required-modules you can name all Modules you use. You have to have these required modules, but you can also add others.

## Module class
We will explain how to create a class, but not how to create classes and import methods. So you need a little experience in this area because it is basic Java and programming knowledge.

### Spigot
![Spigot](https://i.ibb.co/5BYJ8gp/spigottest.png)
That is a spigot module, you extend the class of "de.lcraft.api.minecraft.spigot.manager.Module", then you have to import the onEnable() and onDisable() Methods. You can get the CommandManager with [getCommandManager();](https://github.com/Lcraft-Developers/Lcraft-APIs/wiki/ModuleManager#modulecommandmanager) and the [ListenerManager](https://github.com/Lcraft-Developers/Lcraft-APIs/wiki/ModuleManager#modulelistenermanager) with getListenerManager().

### BungeeCord
![BungeeCord](https://i.ibb.co/FWbcJRJ/bungeetest.png)
That is a bungeecord module, you extend the class of "de.lcraft.api.minecraft.bungee.manager.Module", then you have to import the onEnable() and onDisable() Methods. You can get the CommandManager with [getCommandManager();](https://github.com/Lcraft-Developers/Lcraft-APIs/wiki/ModuleManager#modulecommandmanager) and the [ListenerManager](https://github.com/Lcraft-Developers/Lcraft-APIs/wiki/ModuleManager#modulelistenermanager) with getListenerManager()