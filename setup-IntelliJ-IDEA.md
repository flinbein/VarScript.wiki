# Setup IntelliJ IDEA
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
![Groovy project](http://linkme.ufanet.ru/images/f8fdfaddd91928f58802f3c04ce4c8c4.png)  
Then click [Next].
  
1. Set project location to `plugins/VarScript/` in your server  
Then click [Finish].
  
1. Go to "Project Structure" (Ctrl+Alt+Shift+S) -> Modules -> Sources  
and mark **autorun** and **scripts** as Sources, all other folders as Excluded  
![Project sructure](http://linkme.ufanet.ru/images/e23827d386a5a2bd1c80e868a183bb94.png)
  
1. Go to "Project Structure" (Ctrl+Alt+Shift+S) -> Libraries  
click "New Project Library" (+) -> Java and select your server jar file.  
click "New Project Library" (+) -> Java and select VarScript.jar.  
![Project libraries](http://linkme.ufanet.ru/images/d111a4ecdc58fe16216b574520dc74ed.png)  
In the same way, add other libraries, which will be used in the project.  
Then click [OK].
  
1. Everything is ready!  
Use IntelliJ IDEA to create scripts and classes.  
  
How to define varscript [variables](variabled) in IDEA:

1. type the name of variable and press [Alt+Enter]  
![dynamic property](http://linkme.ufanet.ru/images/fbbbda0eaafe69378ccf47a1a64a8700.png)
  
1. click to "Add dynamic property"  
  
1. setup property  
Class: java.lang.Object  
Property type: type of variable  
![property type](http://linkme.ufanet.ru/images/44f9a50f240cb721068544e3a4935788.png)  