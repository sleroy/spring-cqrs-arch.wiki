To use the framework : 

* Add the library to your classpath using maven or gradle.
* If you are using Spring boot, add the following code to your application :

```
@ContextConfiguration(classes = { 
DefaultCqrsConfiguration.class,
GuavaAsyncEventBusConfiguration.class,
CqrsInjectionConfiguration.class,
CommandServicePostProcessor.class })
``̀`
This code is declaring the default configuration for CQRS :

* `DefaultCqrsConfiguration` : here you can overload the settings as the log level, enabling the profiling etc
* `GuavaAsyncEventBusConfiguration` : the module requires an EventBus. The default implementation is using Guava Event Bus.
* `CqrsInjectionConfiguration` : we are not using component scanning. The module is loaded with this Configuration bean.
* `CommandServicePostProcessor` : this bean post process will add automatically all beans defining the `CommandServiceSpec` interface;

***
[www.byoskill.com](www.byoskill.com)

[Blog : www.sylvainleroy.com](www.sylvainleroy.com)
