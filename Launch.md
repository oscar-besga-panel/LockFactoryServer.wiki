### Launch 

#### Start

To launch the server you can use the shadow/fat jar  which has all the libraries included

`java -jar LockFactoryServer-all.jar`

or use the main class `org.obapanel.lockfactoryserver.server.LockFactoryServerMain` to lauch

`java -cp LockFactoryServer-all.jar org.obapanel.lockfactoryserver.server.LockFactoryServerMain` 

Only one argument is needed if any, the configuration file path
If none is given, the program will search for a `lockConfigurationServer.properties` file in the working directory
or use the default properties

For example

`java -jar LockFactoryServer-all.jar ~/.local/servers/lockConfigurationServer.properties`


This will launch the server, that will be active until
* stopped by console ( with ^C for example) 
* or by the management service 
* or by the OS (kill, shutdown, etc)

#### Shutdown

When stopped the server will make (or at least try) a gracefull shutdowm, closing connections and services.

