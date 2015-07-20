# Syntax
See [groovy syntax](http://www.groovy-lang.org/syntax.html)

## Default import
Groovy has [default imports](http://www.groovy-lang.org/structure.html#_default_imports):
```
java.lang.*
java.util.*
java.io.*
java.net.*
groovy.lang.*
groovy.util.*
java.math.BigInteger
java.math.BigDecimal
```
In addition, VarScript has default imports, defined in [config file](config-file):
```
org.bukkit.*
org.bukkit.block.*
org.bukkit.command.*
org.bukkit.entity.*
org.bukkit.event.[*Event]
org.bukkit.inventory.*
org.bukkit.map.*
org.bukkit.projectiles.*
org.bukkit.scoreboard.*
org.bukkit.util.Vector
org.bukkit.util.BlockVector
org.bukkit.event.EventPriority
org.bukkit.util.EulerAngle
org.bukkit.material.MaterialData
```
All imports of `net.minecraft.server.*` and `org.bukit.craftbukkit.*` will be fixed for your bukkit version