## Installation

1. Download the latest release from the [releases page](https://github.com/DAndrewBox/GM-EzConsole/releases). **(Be sure you are downloading the correct version for your GameMaker version. Check the compatible versions in the [home page](https://github.com/DAndrewBox/GM-EzConsole/wiki).)**

2. (A) Import the contents into your project just draggin the `GM-EzConsole-[version].yymps` file into it.

3. (B) You can also import it into your project using the top toolbar on Tools > Import Local Package > Select the `GM-EzConsole-[version].yymps` file.

4. A window should appear asking you to select the resources you want to import.

5. Select the `GML-EzConsole` folder, press `Add All`, and then click `Import`.

<p style="text-align: center;">
  <img src="https://i.imgur.com/MvnB1mG.png" width="75%"/>
<p>

6. You can now use the extension in your project!

---

## Setting up on a new project

To setup the extension on a new project, you shouldn't need to do anything special.

Just import the extension and you should be good to go. :)

---

## Setting up on an existing project

**IMPORTANT NOTE:** If you already installed this extension before and have custom commands callbacks or functions on the `ezConsole_custom_commands` script,
**you should not import the `ezConsole_custom_commands` on step 1**.

If you want to set up the extension on an existing project, you can do so by following these steps:

1. Import the extension into your project. (See [Installation](#installation))
2. Make sure you have the `GM-EzConsole` folder in your project.
3. Make sure you have the `__EzConsole__` object in your `EzConsole\Objects` folder.
4. Make sure you have the `GM-EzConsole` folder, and the following files: `default_commands.json`, `default-dark.skin` and `default-light.skin` files
   in your `Included Files` folder (or try to find it on your `datafiles` project folder).
5. Place the `__EzConsole__` object in the first room of your project (or create it from code after the `Room Start` event).
6. Run your project and press `F1` to open the console.
7. If you can see the console window, you're good to go.
