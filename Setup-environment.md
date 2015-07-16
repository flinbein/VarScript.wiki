# Setup environment
1. Download and install **JDK**:  
http://www.oracle.com/technetwork/java/javase/downloads/index.html
  
1. Download and install **IntelliJ IDEA**:  
https://www.jetbrains.com/idea/
  
1. Download **Groovy SDK**  
http://www.groovy-lang.org/download.html
  
1. Launch **IntelliJ IDEA** and create new project.  
  
1. Select "Groovy project"  
Project SDK: your JDK  
Groovy library: downloaded groovy library  
[image]  
Then click [Next].
  
1. Set project location to `plugins/VarScript/` in your server  
Then click [Finish].
  
1. Go to "Project Structure" (Ctrl+Alt+Shift+S) -> Modules -> Sources  
and mark **autorun** and **scripts** as Sources, all other folders as Excluded  
[Image]
  
1. Go to "Project Structure" (Ctrl+Alt+Shift+S) -> Libraries  
click "New Project Library" (+) -> Java and select your server jar file.  
click "New Project Library" (+) -> Java and select VarScript.jar.  
[Image]  
In the same way, add other libraries, which will be used in the project.  
Then click [OK].
  
1. Everything is ready!  
Use IntelliJ IDEA to create scripts and classes.  
  