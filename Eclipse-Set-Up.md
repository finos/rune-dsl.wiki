Clone rosetta-dsl...

1. Close all IDEs. Eclispe, IntelliJ - the lot!
4. run mvn clean install 
5. While running the mvn commands - check your Eclipse version, I use 2020-12
6. Start the eclipse on rosetta-dsl, and import project.
7. Refresh all files
8. Open preferences > go to Target Platform > check com.regnosys.rosetta.target /com.regnosys.rosetta.target/com.regnosys.rosetta.target.target > hit Apply > Wait for background tasks to finish > hit Reload... > hit Apply and Close
9. Wait about 5 mins
10. If the process of applying the target platform fails, start eclipse again > Preferences > Target Platform > com.regnosys.rosetta.target > Edit... > and this should download/reload all the plugins.
11. The runtime should now be building without and error!
12. Open the Run Config and make sure the clear option is checked.
13. Select the appropriate Execution Environment
14. Start the runtime
15. Import the CDM project - wait for it to build.