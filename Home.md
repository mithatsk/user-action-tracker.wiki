User Actions Tracker

The goal of this repository is to develop a tracking layer for a project and log detailed information. Then, we will develop a bot that can replicate user actions using the logged information. 

We created a sample project called “account management” to implement our user action tracker, which basically performs actions on the `Account` array via methods defined within `AccountService.java`. In order to inject user action tracking routines with minimal changes to the codebase.

## Architecture

![ASEArchitecture drawio](https://user-images.githubusercontent.com/29355355/168487112-0ac559b7-4330-4865-8759-9afc9693fab9.png)


## Bot Implementation

We created a class responsible for replicating user action sequences by invoking methods in the logs. Please check out the [documentation](https://github.com/mithatsk/user-action-tracker/wiki/ASEBot-Implementation) for more detailed information regarding `ASEBot.java`.

## Tracking Layer Implementation

We do this with an aspect-oriented approach using AspectJ. We used the AOP approach with the `LoggingAspect.java` class. We created our own logger `ASELogger.java` to log the user actions. Then, we saved the logs into a local file and stored them in the path that we defined in the logger class.

Below is the entry point for the pointcut and a very brief explanation of what the advice class does.

Pointcut:
@Pointcut(value="execution(* com.aprilhorizon.accountmanagement.AccountService.*(..) )")
The pointcut of our logger is the execution around AccountService, which includes the operations regarding accounts.

Advice:
The advice we implement outputs class names, method names, the response of methods, type names, execution duration, execution time, and parameters.

Please check out [technical document](https://github.com/mithatsk/user-action-tracker/wiki/User-Actions-Tracking-Layer) for more detailed information and insight regarding the tracking layer
