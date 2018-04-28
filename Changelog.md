# Changelog
* 0.7.0 : New configuration system fully compatible with SpringBoot using the annotation @EnableCqrsModule

* 0.6.2 : Second Refactoring adding a grace period of 30 seconds before brute-force closing.

* 0.6.1 : Refactoring to fix a long closing issue with CQRS Command Executor

* 0.6.0 : 

- Added Throttling on Commands if necessary using @Throttle annotation
- Added its own ThreadPoolExecutor
- Refactored the Command execution to use less promises (and avoid thread exhaustion on java 8)

* 0.5.0 : Fixing important bugs
  
* 0.4.2 : Fixing bug.

* 0.4.1 : Now the Object validator is compatible with Spring custom validators.

* 0.4.0 : Added a new method to dispatch all commands

* 0.3.1 : Fixed exception message for constraint violations.

* 0.3.0 : Rewrote the engine to be completely asynchronous using CompletableFuture.

* 0.2.4 :

- Upgrade of the Gate to specify the expected return type.

* 0.2.3 :

- Added unit tests for spring gate promises
- Better logging with onFailure (added stacktraces)  

* 0.2.2 :

- Bug fix with dependency scanning
- Better exception management for constraint violations

***
[www.byoskill.com](www.byoskill.com)
[www.sylvainleroy.com](Blog sylvainleroy.com)