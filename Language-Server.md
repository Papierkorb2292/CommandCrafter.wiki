## Connecting to the Language Server

When you open a datapack in VSCode after Minecraft has started, the extension will automatically connect to the language server (assuming the configured port is correct). If you want to manually start and stop the connection, you can also use the start/stop button in the "Minecraft Console" view. To open the "Minecraft Console" view, go to "View" > "Open View..." and select "Minecraft Console".

By default, the language server is only offered by the Minecraft client, but a serverside language server connection can be enabled in the [config](Config). However, connecting directly to the server is *not* necessary to get info from the server (like completions based on loaded datapacks and the serverside log), because the client will communicate with the server as well.

## Features

The following features are provided through the language server in VSCode:
- Syntax highlighting for functions (Not all themes support semantic tokens by default, so additional configuration might be needed)
- Auto completions for functions and JSON files (VSCode can automatically show completions when you're typing. If you want to manually request completions without typing, you can do so by pressing `Ctrl + Space`)
- Error detection for functions and JSON files
- "Go to definition" for ids referencing other datapack files
- Showing the documentation comment of a function when the mouse hovers over its id (the documentation comment of a function is a comment right at the beginning of the file) 
- Viewing the clientside and serverside Minecraft log (In the "Minecraft Console" view). Use the `Channel` dropdown to switch between the clientside and serverside log (CommandCrafter needs to be installed on the server)
- Executing commands from VSCode (In the "Minecraft Console" view)