# Workspace
Workspace is a storage of variables, event listeners and timers. All scripts on a server running within the workspace environment.

When a player runs script, it uses the workspace that is associated with his name. Workspace stores all variables created by player.
You can change your workspace by command `/workspace set <name>`. Example:  
`/workspace set ws1` _- switch to ws1_  
`/> a = 1` _- set variable a = 1_  
`/workspace set ws2` _- switch to ws2_  
`/> println a` _- Error! a is not defined_  
`/> a = 2` _- set variable a = 2_  
`/> println a` _- prints 2_  
`/workspace set ws1` _- switch back to ws1_  
`/> println a` _- prints 1_  
If two players want to use shared variables, they want to switch to the same workspace.

All registered triggers (timers and events) are stored in workspace. When workspace is stopped, removed or reloaded, all triggers will also be stopped  
`/> interval(20) {println "spam!"}` _- start interval_  
`/workspace stop` _- stop workspace and all intervals_  

When workspace are created:
* on server startup, if exists autorun file associated with its name.
* when you using command `/>` at first time.
* when calling `global.getOrCreateWorkspace(...)`.
* by command `/workspace create <name>` or `/workspace reload <name>`.

When workspace are created, it tries to find file plugins/VarScript/autorun/\<name\>.groovy. If file exists, it will be executed first.

[API](workspace-API)