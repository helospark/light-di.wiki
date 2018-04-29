# Register beans

## Stereotype annotations

LightDI heavily builds on classpath scanning.
One way to register beans is to have stereotype annotation annotated beans under the package which is classpath scanned.
The 3 annotation used: @Service, @Component and @Configuration.

Using them is as simple as putting it on the type:

    package com.helospark.test;
    
    @Service
    public class MyClass {
        
    }

Then you can get it by:

    LightDiContext context = LightDi.initContextByPackage("com.helospark.test");
    context.getBean(MyClass.class);

You can do the same with @Component and @Configuration as well. The differences between these are mostly semantical.

## @Bean annotation

You can register by the bean annotation. You can have beans in Configuration classes, like:

    @Configuration
    public class ContextConfiguration {
       @Bean
       public MyClass myClass() {
           return new MyClass();
       }
    }

This is useful if you cannot modify MyClass to include stereotype annotation, or you do not want to component scan that package which contains it.

## Manually

If you have an instance, you can manually register at as well:

    context.registerSingleton(instance);

Usually it is not recommended, to manually put the beans together.