> This HowTo was written by @thilker. Please contact him if you have any questions.

1. Get the security bundle from here: http://maven-repository.com/artifact/com.eclipsesource.jaxrs/provider-security.
1. Install the bundle (Depends on your IDE, Server, OS, etc. how to do it)
1. Create a new class implementing the interfaces “AuthenticationHandler” and “AuthorizationHandler“
1. Annotate the new class with “org.springframework.stereotype.Service”. Make sure to set the base package to be scanned in your Spring-Config    
    ```
    <context:component-scan base-package="your.base.package" />
    ```
1. Annotate your REST-Service as descripted here https://github.com/hstaudacher/osgi-jax-rs-connector/wiki/security.  
    ```
    @RolesAllowed( "secure" )
    ```
1. Some additional packages have to be declared in the manifest. For example `javax.ws.rs.container` and `javax.annotation.security`. At least you will see what is missing when you start the app.
1. Declare the Springbean (the Handler) as OSGi-Services in your Spring-OSGi-Config:  
    ```
    <osgi:service ref="securityHandler" interface="com.eclipsesource.jaxrs.provider.security.AuthenticationHandler" />

    <osgi:service ref="securityHandler" interface="com.eclipsesource.jaxrs.provider.security.AuthorizationHandler" />
    ```
Keep in mind, that the “ref”-name is the name of the bean. My class’s name is “SecurityHandler”, so the “@Service”-annotation causes the bean name to be “securityHandler”.
1. Start the application.
1. Test the REST-service but keep in mind to set a HTTP-Header with the attribute you have choosen in `public Principal authenticate(ContainerRequestContext requestContext)` for the user. Normally it is “user”.
1. For being able to set HTTP-Headers I would recommend “GraphicalHttpClient (OSX)”. But there are many more (fiddler, etc.).