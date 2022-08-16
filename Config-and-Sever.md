### Configuration

The configuration is done via a properties file, it's path passed as argument to the server.  
Or with default properties.  

The class `LockFactoryConfReader` will read
1. the argument path 
2. if not file found, the file `lockConfigurationServer.properties` in the working directory
3. if not, default values will be used.

The class `LockFactoryConfiguration` will store the properties and give the components the values, the ones for the file or the default ones.

### Server

When the `LockFactoryConfiguration` class is ready, the server will start

This is the class `LockFactoryServer`that will create services and connections, in accordance with the configuration, and bind ones with the others.

### Use server in other applications

It's simple: you must generate a `LockFactoryConfiguration`, maybe with a `Properties`; and create a new `LockFactoryServer`
When you want to start the service, call `LockFactoryServer.start()`
And when you want to stop it, call `LockFactoryServer.stop()`

This can be used into another program, a Vertx app, a WebServer, a OGSi container....







