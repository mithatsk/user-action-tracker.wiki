User Actions Tracker

The goal of this repository is to develop a tracking layer for a project and log detailed information. Then, we will develop a bot that can replicate user actions using the logged information. 

We chose a project “account management” to implement our user action tracker, which manages the bank account of individuals. In order to inject user action tracking routines with minimal changes to the existing codebase, we used the AOP approach. We created our own logger ASELogger to log the user actions. Then, we saved the logs into a local file and stored them in the path that we defined in the logger class.

Finally, we have created a class responsible for replicating user action sequences by invoking methods in the logs. Please check out the [documentation](https://github.com/mithatsk/user-action-tracker/wiki/ASEBot-Implementation) for more detailed information regarding ASEBot.

##
Tracking Layer

We do this with an aspect-oriented approach using AspectJ. Below is the fundamental part of AOP in our implementation:

Pointcut:
@Pointcut(value="execution(* com.aprilhorizon.accountmanagement.AccountService.*(..) )")
The pointcut of our logger is the execution around AccountService, which includes the operations regarding accounts.

Advice:
The advice we implement outputs class names, method names, the response of methods, type names, execution duration, execution time, and parameters.
##

Please check out [technical document](https://github.com/mithatsk/user-action-tracker/wiki/User-Actions-Tracking-Layer) for more detailed information and insight regarding the tracking layer

The next focus of our project is to parse the JSON file and replicate the actions by creating a bot. 
