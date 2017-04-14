### Java Installation
**JRE (want to run Java programs, but not develop them)**
* http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html
* jre-8u121-windows-x64.exe

**JDK (if you want to develop applications for Java)**
* http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* jdk-8u121-windows-x64.exe

### System Variables
Control Panel\System and Security\System > Advanced system settings > Environment variables

| Var | Value |
| ------------- | ------------- |
| JAVA_HOME | C:\Program Files\Java\jdk1.8.0_121 |
| Path | %JAVA_HOME%\bin |

### Check Result
> java -version
