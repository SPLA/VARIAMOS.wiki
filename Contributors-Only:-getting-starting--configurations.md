# Required instalations

**Gradle Build Tool**  
Current version 4.1    
Gradle is the build tool that **VariaMos** uses for doing compilation and integration tasks. 
"Gradle was designed for multi-project builds which can grow to be quite large, and supports incremental builds by intelligently determining which parts of the build tree are up-to-date, so that any task dependent upon those parts will not need to be re-executed" (Source: Gradle web site)  
Download url: <https://gradle.org/install/>

**SWIProlog 7.2.3**  
SWI-Prolog offers a comprehensive free Prolog environment.   
Download url: 
* (64 bits) http://www.swi-prolog.org/download/stable/bin/swipl-w64-723.exe
* (32 bits) http://www.swi-prolog.org/download/stable/bin/swipl-w32-723.exe

**Java JDK 1.7 or 1.8**  
The JDK is a development environment for building applications, applets, and components using the Java programming language.
**Note: Be careful,  your JAVA version must be the same that your SWIProlog version: 64 bits for SWI Prolog 64 bits, or 32 bits for SWI Prolog 32 bits**


**Eclipse IDE for Java Developers**  
Recomended version: _ECLIPSE Oxygen_. This version includes a Git client and Gradle integration. Both tools are used through the project   
Download url: <https://eclipse.org/downloads//>

**GIT**  
Git is a free and open source distributed version control system.  
Download url: <https://git-scm.com/downloads//>  
**Note: Only for Windows users, be sure you also install the Gitbash during your installation**


# System configuration
Configure the following system variables:  
_CLASSPATH_=.;C:\Program Files\swipl\lib\jpl.jar;C:\Program Files\swipl\lib\    
_Path_=C:\Program Files\swipl\lib\jpl.jar;C:\Program Files\swipl\bin;%Path%  
Restart Windows

# IDE Configuration
**JavaDoc comments**
Configure eclipse to add automatically the author each time a new class is created.
![](https://drive.google.com/file/d/0B7ipRItbGF9VTzc3SEtMVm9ablk/view?usp=sharing)

**Eclipse configuration
-From Eclipse marketplace** 
Install the _Minimalist Gradle Editor_ from the Eclipse Marketplace.   
This plugin helps us to see Gradle files with colors and spaces for easy edition.

**Activate autoformat for code**
Open the Preferences (Window menu).  
Search for: Save actions and activate the following options:  
* Perform the selected actions on save
* Format source code (all lines)
* Organize imports
* Additional actions