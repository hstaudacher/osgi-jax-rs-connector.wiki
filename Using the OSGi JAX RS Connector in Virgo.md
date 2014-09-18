> This HowTo was written by @thilker. Please contact him if you have any questions.

## Setting up the Virgo Server
1. Make sure your System runs Java 1.7 (java –version)
2. Download and install the last version of Virgo. (https://www.eclipse.org/virgo/download/). I’m using the Jetty-Version here. Not sure if the other version are working out of the box together with the Connector.
3. Start the server to check if everything works. (e.g. under OSX: “bin/startup.sh”). Check also the admin console (“localhost:8080/admin”, User: admin PW: springsource) 
4. Check on the start page, that Virgo runs under Java 1.7.
5. Stop the server (bin/shutdown.sh).
6. Increase the Virgo Java capability to 1.7. by editing the file “configuration/java6-server” from

    ```
    (…)
    org.osgi.framework.executionenvironment = \
     OSGi/Minimum-1.0,\
     OSGi/Minimum-1.1,\
     J2SE-1.2,\
     J2SE-1.3,\
     J2SE-1.4,\
     J2SE-1.5,\
     JavaSE-1.6
    osgi.java.profile.name = Virgo-Java6
    ```

    to

    ```
    (…)
    org.osgi.framework.executionenvironment = \
     OSGi/Minimum-1.0,\
     OSGi/Minimum-1.1,\
     J2SE-1.2,\
     J2SE-1.3,\
     J2SE-1.4,\
     J2SE-1.5,\
     JavaSE-1.6,\
     JavaSE-1.7
    osgi.java.profile.name = Virgo-Java6
    ```

7. Change the HTTP-Service Port by editing the file “configuration/config.ini” from

    ```
    org.osgi.service.http.port=8080
    ```

    to

    ```
    org.osgi.service.http.port=<The port you want to use> (e.g. 9090)
    ```

    This is necessary, because the admin console uses 8080.

8. Create a new directory in “repository” (e.g. rest). We will store the bundles which are needed for REST here. Copy the required bundles into the new directory:

    ```
    // Stuff you definitely need:
    com.eclipsesource.jaxrs.jersey-all_2.10.1.SR1.jar
    com.eclipsesource.jaxrs.publisher_4.1.0.201407131319.jar
    org.eclipse.equinox.http.jetty_3.0.100.v20130327-1442.jar
    org.eclipse.equinox.http.servlet_1.1.400.v20130418-1354.jar

    // Used to render Json response
    com.eclipsesource.jaxrs.provider.gson_2.0.0.201409011249.jar
    gson2.2.4.jar 
    ```

9. Configure the new directory as repository directory by editing the file “configuration/org.eclipse.virgo.repository.properties” from  

    ```
    ext.type=external
    ext.searchPattern=repository/ext/{artifact}

    usr.type=watched
    usr.watchDirectory=repository/usr

    chain=ext,usr
    ```

    to

    ```
    ext.type=external
    ext.searchPattern=repository/ext/{artifact}

    rest.type=external
    rest.searchPattern=repository/rest/{artifact}

    usr.type=watched
    usr.watchDirectory=repository/usr

    chain=ext,rest,usr
    ```

## Setting up your Application
1. Create a plan like:  
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <plan name="qapp.plan" version="1.0.0" scoped="false" atomic="false" xmlns="http://www.eclipse.org/virgo/schema/plan" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    	xsi:schemaLocation="
    		        http://www.eclipse.org/virgo/schema/plan
    		        http://www.eclipse.org/virgo/schema/plan/eclipse-virgo-plan.xsd">

    	<artifact type="bundle" name="org.eclipse.equinox.http.servlet" version="1.1.400" />
    	<artifact type="bundle" name="org.eclipse.equinox.http.jetty" version="3.0.100" />

    	<artifact type="bundle" name="com.springsource.org.apache.kahadb" version="5.3.0" />
    	<artifact type="bundle" name="com.springsource.org.apache.activemq" version="5.3.0" />
    	<artifact type="bundle" name="com.eclipsesource.jaxrs.jersey-all" version="2.10.1" />
    	<artifact type="bundle" name="com.google.gson" version="2.2.4" />
    	<artifact type="bundle" name="com.eclipsesource.jaxrs.publisher" version="4.1.0" />
    	<artifact type="bundle" name="com.eclipsesource.jaxrs.provider.gson" version="2.0.0" />
    	<artifact type="bundle" name="com.imilia.jms.api" version="1.0.0" />

    	<artifact type="bundle" name="javax.jms" version="1.1.0" />
    	<artifact type="bundle" name="org.springframework.jms" version="3.1.0" />
    	<artifact type="bundle" name="org.springframework.transaction" version="3.1.0" />

    	<artifact type="bundle" name="com.imilia.jms.impl" version="1.0.0" />
    	<artifact type="bundle" name="com.imilia.qapp.rest.impl" version="1.0.0" />

    </plan>
    ```

    And save it e.g. under „my.plan“ (The suffix is important. Also you don’t need all the stuff in the plan. This is only an example taken from my project).
2. Create your application (How to create OSGi bundles or Equinox plugins is not covered in this HowTo). An example: If you want to receive a REST-request and generate a JSON response you can do it like this:  

    ```
    @Service
    @Path("/adressservice")
    public class RestService {

    	@GET
    	@Path("addressid/{id}")
    	@Produces(MediaType.APPLICATION_JSON)
    	public Object getAddress(@PathParam("id") String id) {
	
    	Adress a = getAdress(id);
	
    	return a;
      ...
    ```

3. Register your Service as OSGi service. There are many ways to do it. Here is mine (The Spring way). Put the following into your Spring-Config (META-INF/spring/module-context.xml):    

    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
    	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    	xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context-3.0.xsd"
    	xmlns:context="http://www.springframework.org/schema/context" xmlns:p="http://www.springframework.org/schema/p">


    	<context:component-scan base-package="your.base.package" />

    </beans>
    ```

    Annotate your service class with “org.springframework.stereotype.Service” like I did in the example (@Service). Now the class will be registered as Springbean.

4. Register the Springbean as OSGi-Service. Put the following into your Spring-OSGi-Config (META-INF/spring/osgi-context.xml):    

    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
    	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
    		http://www.springframework.org/schema/osgi http://www.springframework.org/schema/osgi/spring-osgi.xsd"
    	xmlns:osgi="http://www.springframework.org/schema/osgi">


    	<osgi:service ref="restService"
    		interface="your.service.class.InterfaceOrClassname" />

    </beans>
    ```

    Now the Springbean with name “restService” is registered as OSGi-Service and the connector bundle is able to access it.

5. Copy your Application bundles into „repository/usr“ (e.g. „my.new.app_1.0.0.jar“ or in my case „com.imilia.*“).
6. Start the server
7. Deploy the plan (my.plan) via admin console or by simply dropping it into the “pickup”-directory.
8. Check if there are errors.
9. Try the URL of your app via browser or “curl”. In the example it would be the “localhost:9090/services/adressservice/adressid/4711”
