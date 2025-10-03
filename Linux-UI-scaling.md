# Linux UI scaling

Warteschlangensimulator can scale the UI corresponding to the operating system display scaling. Under Windows Warteschlangensimulator will use the system settings directly. If you are using Linux, you need to setup the UI scaling yourself. Additionally fractional scaling (i.e. values like 125%, 150% etc.) is not available under Linux. You can only do a 2x (=200%) scaling. If you are starting the `Simulator.jar` directly, you have to put these two parameters after `java` and before the `-jar` parameter:

     -Dsun.java2d.uiScale.enabled=true -Dsun.java2d.uiScale=2.0

If you are using the `Simulator.sh` you will needed to edit the file and add the two parameters there. The complete command should look like something like this:

     java -Dsun.java2d.uiScale.enabled=true -Dsun.java2d.uiScale=2.0 -jar Simulator.jar