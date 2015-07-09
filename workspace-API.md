# Workspace API
## Register events
Bukkit event registration system is not suitable for scripting.
Workspace API allows you to register listeners anywhere and easy:
```groovy
def blockListener = workspace.listen { BlockBreakEvent event ->
   // - listener code here -
}
```
or so:
```groovy
def blockListener = workspace.listen(BlockBreakEvent) { event ->
   // - listener code here -
}
```
When you specify an event handler, you can reference to method:
```groovy
void onBlockBreak(BlockBreakEvent event) {
   // - event handler here -
}
def blockListener = workspace.listen( this.&onBlockBreak )
```
You can register events with parameters priority:EventPriority and ignoreCancelled:boolean.
This parameters is optional.
```groovy
workspace.listen (EventPriority.LOWEST, true) { PlayerInteractEvent event ->
   // - listener code here -
}
workspace.listen (PlayerInteractEvent, EventPriority.LOWEST, true) { event ->
   // - listener code here -
}
```
You can stop the listener in any time:
```groovy
blockListener.stop() // true on success
```
and check listener state:
```groovy
blockListener.stopped // true if listener is stopped
```
## Register timers
Workspace can schedule a tasks better than BukkitScheduler. In fact, it just adds syntactic sugar.
```groovy
def timer = workspace.timeout(500) {
    // elapsed 500 ticks
}
def timer2 = workspace.timeout(500, false) {
    // elapsed 500 ticks, run asynchronously
}
```
run repeating task:
```groovy
def interval = workspace.interval(100) {
    // run every 100 ticks
}
def interval2 = workspace.interval(100, 50) {
    // run every 10 ticks, first delay is 50 ticks
}
def interval3 = workspace.interval(100, 50, false) {
    // run ... asynchronously
}
```
timers stops automatically after execution.
stop repeating task or forcibly stop timer:
```groovy
timer.stop() // true on success
timer.stopped // check state
interval.stop()
interval.stopped
```
You can use iteration variable in intervals:
```groovy
def interval = workspace.interval(100) { int i ->
    // each loop iteration i nincreaced by 1. Starting value is 0.
}
```
Or someone interesting:
```groovy
workspace.interval(100) { int i, def interval -> // pass this interval into closure
    // do sonething with i
    if (i >= 5) interval.stop()
}
```
## Execute task when workspace is stopped
You can hook into the process of stopping the workspace:
```groovy
def hook = workspace.stopHook {
    println "OH NO! Workspace is stopped"
}
```
this code will be executed when workspace is stopped:
* by commands /workspace stop, /workspace remove, /workspace reload
* on disable plugin
* on shutdown server
If you no longer need this path, you can stop it:
```groovy
hook.stopped // check state
hook.stop() // stop it
```
## Commands
Workspace can dynamically register command executors
```groovy
// set name, description, usage and aliases
commandTest = workspace.command("Test","First test command","Usage: /test",[]) {
    CommandSender sender, List<String> arguments ->
    sender.sendMessage "This is a 1st test command. Enjoy! Arguments: $arguments"
    return true
}
commandTest2 = workspace.command(
    name: "Test2", // required
    description: "Second test command", // optional
    usage: "Usage: /test2 ...args", // optional
    aliases: ["t2"], // optional
    handler: /* required */ { CommandSender sender, List<String> arguments, String command ->
        if (!arguments) return false;
        sender.sendMessage "This is a 2nd test command. Arguments: $arguments"
        return true;
    } 
)
```
Remove created commands:
```groovy
commandTest.stop()
```
## Grouping events, hooks, commands and timers
Workspace allows you to create a generator which can work with listeners, timers and hooks too, as workspace:
```groovy
def generator = workspace.generator()
generator.interval(100) { /* do something */ }
generator.listen(PlayerChatEvent) { /* do something */ }
```
It's great that you can stop all tasks created by generator:
```groovy
generator.stop()
```
generator stops automatically when workspace is stopped.
You can create a generators chain of any length.