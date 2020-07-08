# Troubleshooting

## Program cannot be started

**When trying to start Warteschlangensimulator I get the message "Program could not be executed. Maybe there is no Java environment."**

Warteschlangensimulator is a Java program and therefore needs an Java environment to run. The Windows version of Warteschlangensimulator comes with a small exe wrapper which will search for Java and then run the simulator using the found Java version. If the wrapper cannot find any Java version it will show the message above.

If you have installed a Java environment from [AdoptOpenJDK](https://adoptopenjdk.net/) or from [Oracle](https://www.oracle.com/de/java/technologies/javase-downloads.html) Warteschlangensimulator should be able to find Java. If you have done some custom installation or you are using some other Java distributions you may have to give the wrapper some hint. It will look for Java at this locations in this order:

1. In the folder ".\jdk".
2. In the folder ".\jre".
3. In the folder specified via the "JAVA_HOME" environment variable.
4. In the Oracle JDK folder specified in the registry.
5. In the Oracle JRE folder specified in the registry.
6. In "C:\Program Files\AdoptOpenJDK" and its subfolders.
7. In "C:\Program Files\Java" and its subfolders.
8. In "C:\Program Files\Amazon Corretto" and its subfolders.
9. In "C:\Program Files" and its subfolders.
10. It will assume "javaw.exe" is in the current folder or on the search path and will try to start the simulator by the command "javaw.exe -jar simulator.jar".