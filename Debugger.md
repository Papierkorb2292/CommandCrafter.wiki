The debugger lets you step through functions and function tags while keeping track of the command context.

By default, the debugger is only offered by the Minecraft client, but a serverside debugger connection can be enabled in the [config](Config). However, connecting directly to the server is *not* necessary to debug on dedicated servers, because the client will communicate with the server as well. The functionality of the debugger is unaffected.

## Starting the debugger

To start the debugger, you need to create a launch configuration and start it by pressing F5. If a launch configuration doesn't exist yet, you can press F5 and select the `CommandCrafter-Minecraft Debug` option to automatically generate a launch configuration. The default launch configuration will connect to Minecraft and let you debug all the functions that Minecraft executes. There's also the option to run and debug only one function instead of all the functions run by Minecraft. To do so, type "Function" in the `launch.json` file and select the `Minecraft: Debug Function` autocompletion. This will let you input a function id that will be executed and debugged when the launch configuration is started.

The launch configuration also provides the following settings:
- `"suspendServer"`: When set to `true`, the whole server will wait for the debugger to finish. This might cause issues in multiplayer, but it also lets you debug functions without having to worry about other functions running at the same time. When set to `false` the server continues ticking while the debugger is paused. (Defaults to `true`)
- `"stopOnEntry"`: When set to `true`, a `Minecraft: Debug Function` configuration will pause at the first command that is run by the function. When set to `false`, the debugger will wait until it encounters a breakpoint. (Defaults to `false`)

## Stepping through functions

Once the debugger has paused, you can use the "Step Over", "Step Into" and "Step Out" buttons to go through the rest of the execution. Those buttons have the following purpose:
- "Step Over": When the debugger paused at the start of a command, "Step Over" will simply run this command and pause at the next one. When the debugger is paused at a subcommand with multiple contexts, then "Step Over" can be used to go through the different contexts that this subcommand is executed with. For example when a function contains the command `execute as @a run say HI!` and the debugger is paused on `say Hi!`, "Step Over" allows you to step through all the players for which the `say` command is executed.
- "Step Into": This allows you to step into functions or function tags run by `function` or `execute if function` commands. Additionally, it allows you to step into the next subcommand for commands like `execute`. For example when a function contains the command `execute as @a run say HI!` and the debugger is paused on `as @a`, you can use "Step Into" to pause at the first `say Hi!` invocation. However, if the function contains the command `execute as @a if block ~ ~ ~ water run say HI!` and the debugger is paused on one of the `if block` invocations, then simply clicking "Step Into" will also always pause on the first `say HI!` invocation, no matter which player the `if block` was paused on. If you want to pause on the same player as the current invocation, you can press `Ctrl + F11` and select `Next section: follow context`.
- "Step Out": When the debugger paused at the start of a command, "Step Out" alllows you to exit a function by running all remaining entries in that file and pausing once the previous stackframe continues. When the debugger didn't pause at the beginning of a command but somewhere inside the command, "Step Out" allows you to exit that command, which means it will pause at the beginning of the next command.

When debugging commands with multiple subcommands like `execute`, it is important to know that Minecraft runs these commands breadth-first. This means that when a command like `execute as @a if block ~ ~ ~ water run say HI!` is run, Minecraft will first run `if block` for all players before moving on to running `say HI!` for all players that passed the check. The debugger can only pause in the same order, so once you have paused at `say HI!` for one player it is not possible to go back to `if block` for another player, because all of the `if block` invocations are already done.

## Variables

Whenever the debugger is paused in a function or function tag, it shows you the current command context as a variable. This context includes the position/rotation of the command, the dimension of the command and the `@s` entity. The debugger also lets you edit each of those values.
Addtionally, when inside a function tag or when a command returned a result, the debugger lets you access and edit the `result` and `success` values.

If you want more info, the debugger also lets you to hover over the following command arguments to evaluate them: predicates, selectors, nbt paths, slot ranges, positions, rotations, scores, `execute if|unless` (except for `execute if|unless function`). You can also paste any of these arguments (like `@p SelectedItem.id` or `~ ~ ~ container.*`) into the debug console to see the result, even if the debugger is not paused. Furthermore, the debug console allows you to run any command by prefixing it with `/`.

You can also see and edit any scoreboards or storages through the [[Scoreboard-Storage-Viewer]], even while the debugger is paused.

## Macros

When the debugger pauses inside a function with macros, it will open a new file that contains all the commands of the functions with the inserted macro values. All the breakpoints from the original file will be copied into the new file, but you can also add or remove more breakpoints in the new file. Additionally, the debugger will show all of the macro arguments as variables in VSCode, but the macros can't be modified.

## Command Output

When stepping over commands, the commmand output written by those commands can be viewed in VSCode's debug console.