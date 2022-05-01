User Actions Tracker

The goal of this repository is to develop a tracking layer for a project and logging detailed information. Then, we will develop a bot that can replicate user actions using the logged information. 

We chose a project “account management” to implement our user action tracker, which manage the bank account of individuals. In order to inject user action tracking routines with minimal changes to the existing codebase, we used AOP method. We created our own logger ASELogger to log the user actions. Then, we saved the logs into json file and stored it in which defined in the application.properties.

##
Tracking Layer

We do this with an aspect-oriented approach using AspectJ. Below are the fundamental part of AOP in our implementation:

Pointcut:
@Pointcut(value="execution(* com.aprilhorizon.accountmanagement.AccountService.*(..) )")
The pointcut of our logger is the execution around AccountService, which includes the operations regarding accounts.

Advice:
The advice we implement is a logger that output class names, method names,response of methods, type names, execution duration, execution time and parameters to json file.
##

The next focus of our project is to parse the json file and replicate the actions by creating a bot. 

