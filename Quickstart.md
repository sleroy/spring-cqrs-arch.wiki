# Quickstart

## Bootstrap project

*NEW* : I am maintaining a small bootstrap project using Spring Boot to illustrate a generic configuration.

The project is there : https://github.com/sleroy/spring-cqrs-arch-bootstrap

## Step by step instructions

To use the framework : 

* Add the library to your classpath using maven or gradle.

If you are not declaring Guava in your own project : 

```
<dependency>
	<groupId>com.byoskill.spring.cqrs</groupId>
	<artifactId>spring-cqrs-module</artifactId>
	<version>${lib.cqrs.version}</version>
</dependency>
```

Otherwise exclude the bundled version to use your own :

```
<dependency>
	<groupId>com.byoskill.spring.cqrs</groupId>
	<artifactId>spring-cqrs-module</artifactId>
	<version>${lib.cqrs.version}</version>
	<exclusions>
		<exclusion>
			<groupId>com.google.guava</groupId>
			<artifactId>guava</artifactId>
		</exclusion>
	</exclusions>
</dependency>
```

### Configuration using Spring BOOT

* If you are using Spring boot, add the following code to your application :

```
@EnableCqrsModule
```

It will provide a default configuration. 

Each configuration class can be overloaded to change the CQRS module behaviour : 

```
   Class<?>[] customConfiguration() default { ImportDefaultCqrsConfiguration.class, ImportGuavaAsyncEventBusConfiguration.class,
	    ImportCommandServiceScanningConfiguration.class };
```


This code is declaring the default configuration for CQRS :

* `DefaultCqrsConfiguration` : here you can overload the settings as the log level, enabling the profiling etc
* `GuavaAsyncEventBusConfiguration` : the module requires an EventBus. The default implementation is using Guava Event Bus.
* `CqrsInjectionConfiguration` : we are not using component scanning. The module is loaded with this Configuration bean.
* `CommandServicePostProcessor` : this bean post process will add automatically all beans defining the `CommandServiceSpec` interface;

### Configuration for non-spring Java applications

TBD

***
[www.byoskill.com](www.byoskill.com)

[Blog : www.sylvainleroy.com](www.sylvainleroy.com)
