# Create first module
Do you want to make your first module?

## Setup
Go into your InteliJ Proyekt
Select File > Project Structure
Go on Libraries
Go on the + and then Java
Select the Lcraft API File
Select your projekt to add it on
You can select multimodules with CLR
The press "OK"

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