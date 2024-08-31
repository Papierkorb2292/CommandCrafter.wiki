## Installation

### Mod

The mod is available to download on [Modrinth](https://modrinth.com/project/commandcrafter), [CurseForge](https://www.curseforge.com/minecraft/mc-mods/commandcrafter) and as a [Github Release](https://github.com/Papierkorb2292/CommandCrafter/releases/latest).

Alternatively, you can build it yourself by cloning this repository and running `./gradlew build` in the root directory. The built mod will appear in `build/libs`.

If you didn't download the mod through a launcher, you'll have to put the mod `.jar` file in the `mods` directory of your Minecraft instance.

### VSCode Extension

The VSCode extension is available on the [VSCode marketplace](https://marketplace.visualstudio.com/items?itemName=Papierkorb2292.commandcrafter) or as a [Github Release](https://github.com/Papierkorb2292/CommandCrafter/releases/latest).

Alternatively, you can also build it yourself by running `npm install`, `npm install -g @vscode/vsce` and `vsce package` in the `editor_extensions/vscode/commandcrafter` directory, which will generate a `.vsix` file that can be used to install the extension in your editor.

## First Steps

### Language Server

Once CommandCrafter is installed, the easiest way to use the language server is to first start Minecraft and then start VSCode and open your datapack folder, which will let VSCode automatically connect to your Minecraft instance. Alterantively, if you started VSCode first, you can open the "Minecraft Console" view yourself, which provides a button for manually starting the language client. Otherwise, the view will open automatically once Minecraft is connected.

Note that the Language Server service is currently only provided by the Minecraft Client, not the Server. Thus, if you want to connect to it, the VSCode extension needs to connect to your client.

You should now have the Minecraft log in the "Minecraft Console" view, as well as an input field for running commands. Here, you can also view the log of connected servers, if they have CommandCrafter installed, by selecting the "server" channel. More importantly, you should also have syntax highlighting, error highlighting, auto completions, hover providers and definition providers for functions in your editor, all coming from the running Minecraft. Additionally, the langauge server also provides auto completions and error higlighting for JSON resources. Depending on the theme you are using, highlighting might not work or might require additional settings, in case the theme doesn't support semantic tokens by default. Regarding auto completions, it is also important to remember that VSCode might now always requests completions, but you can still get some by pressing `Ctrl + Space`.

### Debugger

Note that, like with the Language Server service, the debugger is also currently only provided by the Minecraft Client, not the Server. Thus, if you want to connect to it, the VSCode extension needs to connect to your client.

To use the debugger, you can let VSCode generate a `launch.json` file, which should contain a default run configuration that, upon starting the debugger by pressing `F5`, will connect to Minecraft and enable debugging all functions that are run in Minecraft. Addtionally, it is possible to add the "Minecraft: Debug Function" run configuration, which will let you run a certain function upon starting the debugger and only debug within this function invocation.

Breakpoints within functions and function tags will now be resolved once Minecraft connected to a server that also has the mod installed. Once a breakpoint is hit, you will be able to step through the execution while monitoring the function's context.

The way debugging functions works, is that you can step over commands as expected, but when a command consists of multiple sections (like `execute at @a if block ~ ~ ~ water run function my_function`), you can also use the "step in" action to go through the sections. Here, the order in which Minecraft executes the sections will be preserved, which means that after a step in into for example `if block ~ ~ ~ water` happened, you can use "Step over" to go through all the players for which this section is run before moving on to the next section by running "step in" once again, which will move back to the context of the first player (who passed the condition). When the last section is either the `function` command or `execute if function` command, you can also use "Step in" to step into the function call.

For more "Step in" options, there is the "Step in targets" action (`Ctrl + F11`), which can give you multiple options for where you want to step next. In the case of CommandCrafter, those options will include stepping into the start of the next segment (like the normal "Step in" action), stepping into the next segment but following the current context (for example, when you have stepped to a certain player in the `if block ~ ~ ~ water` section, this lets you directly go to the same player in the `run function` section instead of going back to the first player), and stepping into a call that is invoked by the section (like stepping into a function called by `execute if function`).

If you pause within a function that contains macros, the debugging will happen in a new file that contains the commands of the function with the macros filled in. Additionally, the breakpoints from the original function file will be mirrored in the new file.

As of now, you can not view scoreboards or storages in VSCode while debugging, but this feature is planned for the future. Until then, you can use the mod [MultiScoreboard](https://github.com/Papierkorb2292/MultiScoreboard) instead, which allows you to view multiple scoreboards and nbt data on the sidebar, even while the debugger is paused.

### Parser

Last but not least, CommandCrafter expands on the mcfunction parser, which can still parse vanilla functions, but also lets you configure the language to make developing datapacks easier, which is done by starting a line in your function with the `@language` directive that lets you select and configure the language that is used for parsing the function. Currently, CommandCrafter only offers the `vanilla` language with the following configuration options:
- `@language vanilla` - the vanilla parser
- `@language vanilla(easyNewLine)` - this lets you write commands that span multiple lines without writing a `\` at the end of each line, by simply indenting the lines that continue the command
- `@language vanilla(inlineResources)` - this lets you specify functions and tags that are only used in one place directly where they are used (for example inline functions with curly braces: `execute if function { return 1 }` and inline tags with parentheses: `kill @a[type=(minecraft:marker, minecraft:armor_stand)]`)
- `@language vanilla(improved)` - the short form of `@language vanila(easyNewLine, inlineResources)`, a combination of the two options

The specified language is then used to parse the file until the next `@language` directive is encountered.

You can transpile those new parser features using the `/datapack build <datapack>` command, which will output the final vanilla datapack as a zip file under `saves/<your world>/builtDatapacks/`