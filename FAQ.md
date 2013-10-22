### I'm receiving a `404` when accessing the my services
* Check that you have started the `eclipsesource.jaxrs.publisher` bundle.

### I'm using the EclipseLink MOXy/Gson `@Provider` but serialization does not work 
* Check that the responsible provider bundle e.g. `com.eclipsesource.jaxrs.provider.moxy` is active.

### I would like to execute a local build, how?
You have two options:
* Install the [Eclipse Maven Tooling](http://www.eclipse.org/m2e/) and run the launch config [JAX-RS Connector Build.launch](https://github.com/hstaudacher/osgi-jax-rs-connector/blob/master/build/com.eclipsesource.jaxrs.build/JAX-RS%20Connector%20Build.launch).
* Step into `build/com.eclipsesource.jaxrs.build/` folder and execute `mvn clean verify`