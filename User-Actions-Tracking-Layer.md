# User Action Tracking Layer

Our goal is to inject a tracking layer for a web application on our repository without modifying the existing code base.

We could add `logger.info` method call inside each function of the app but that would not be sustainable or maintainable.

```java
public void withdraw(String accountNumber, double amount) {
    getAccount(accountNumber).withdraw(amount);
    logger.info("{accountNumber:" + accountNumber + "amount:" + amount + "}");
}
```

Instead, we want to create a tracking layer that is capable of tracking user actions without coupling with the business logic of our project to avoid a tangled codebase.

To store the data in a readable way, we stored the following fields. This model is to have a struct that we can use later on when we need to parse the information.

```java
public class LoggedMethod {
    private String className;
    private String methodName;
    private LoggedMethodResponse response;
    private String executionTime;
    private String executionTimeUnit;
    private ArrayList<LoggedArgument> arguments = new ArrayList<>();
}

public class LoggedArgument {
    private String parameter;
    private String argument;
    private String typeName;
}
```

This model above can be updated depending on our needs in the future.

We want to achieve tracking with aspect-oriented programming to seperate code from logging. We first defined our pointcut to define where we want to track. When the thread enters the method our pointcut will be triggered to capture the method and when another pointcut is reached, it exits the method.

```java
@Pointcut(value="execution(* com.aprilhorizon.accountmanagement.AccountService.*(..) )")
public void accountManagementPointcut() {}
```

Next, we declare the aspect for defining the actions that need to be taken for the given join point/s.

```java
@Around("accountManagementPointcut()")
public Object applicationLogger(ProceedingJoinPoint joinPoint) throws Throwable {
    LogResultTuple resultTuple = createMethodLog(joinPoint);
    LoggedMethod methodLog = resultTuple.getMethodLog();
    Object response = resultTuple.getResponse();

    log(methodLog);

    return response;
}
```

Inside `createMethodLog`, we gather and format the data that we can access via joinpoint. Class name, method name, execution time, and arguments are some of the information that we can access.

```java
private LogResultTuple<LoggedMethod, Object> createMethodLog(ProceedingJoinPoint joinPoint) throws Throwable {
        CodeSignature codeSignature = (CodeSignature) joinPoint.getSignature();
        MethodSignature methodSignature = (MethodSignature) joinPoint.getSignature();

        Method method = methodSignature.getMethod();
        String methodName = method.getName();
        String className = joinPoint.getTarget().getClass().toString();
        Object[] methodArgs = joinPoint.getArgs();
        String[] methodParams = codeSignature.getParameterNames();

        LoggedMethod methodLog = new LoggedMethod(className, methodName);
        methodLog.setArguments(mapArguments(methodParams, methodArgs));

        Instant start = Instant.now();
        Object responseObject = joinPoint.proceed();
        Instant end = Instant.now();
        String executionTime = String.format("%s", ChronoUnit.MILLIS.between(start, end));
        methodLog.setExecutionTime(executionTime);
        methodLog.setExecutionTimeUnit(ChronoUnit.MILLIS.name().toLowerCase());

        // Check if method has a response
        if (Objects.nonNull(responseObject)) {
            LoggedMethodResponse response = new LoggedMethodResponse(responseObject, responseObject.getClass().getName());
            methodLog.setResponse(response);
        }


        return new LogResultTuple<>(methodLog, responseObject);
}
```

`mapArguments` method parses and maps the argument name and values into an array list of `LoggedArgument`

```java
ArrayList<LoggedArgument> mapArguments(String[] params, Object[] args) {
        ArrayList<LoggedArgument> arguments = new ArrayList<>();
        // Check if number of parameters and arguments exists and equal to each other.
        if (Objects.nonNull(params) && Objects.nonNull(args) && params.length == args.length) {
            for (int index = 0; index < params.length; index++) {
                LoggedArgument argument = new LoggedArgument(params[index], args[index].toString(), args[index].getClass().getName());
                arguments.add(argument);
            }
        }
        return arguments;
}
```

Below is the data that we are logging when an account is created.

```json
{
   "className":"class com.aprilhorizon.accountmanagement.AccountService",
   "methodName":"createAccount",
   "response":{
      "content":{
         "accountNumber":"b73e98dc-b375-45c1-a271-95252e9e519d",
         "accountName":"account",
         "balance":0.0
      },
      "typeName":"com.aprilhorizon.accountmanagement.Account"
   },
   "executionDuration":"0",
   "executionDurationUnit":"millis",
   "executionDateTime":"28-04-2022 19:17:55",
   "arguments":[
      {
         "parameter":"accountName",
         "argument":"account",
         "typeName":"java.lang.String"
      },
      {
         "parameter":"accountNumber",
         "argument":"b73e98dc-b375-45c1-a271-95252e9e519d",
         "typeName":"java.lang.String"
      }
   ]
}
```

## Logger

Initially, we used the built-in java logger class for storing the information on the local device but other informations were being recorded during run time as well. 

```
2022-05-01 23:12:57.276  WARN 37343 --- [main] o.s.boot.StartupInfoLogger               : InetAddress.getLocalHost().getHostName() took 5003 milliseconds to respond. Please verify your network configuration (macOS machines may need to add entries to /etc/hosts).
2022-05-01 23:13:02.287  INFO 37343 --- [main] c.a.AccountManagementApplication         : Starting AccountManagementApplication using Java 1.8.0_322 on mithats-MacBook-Pro.local with PID 37343 (/Users/skaybax/Desktop/Projects/user-action-tracker/account-management/target/classes started by skaybax in /Users/skaybax/Desktop/Projects/user-action-tracker/account-management)
2022-05-01 23:13:02.288  INFO 37343 --- [main] c.a.AccountManagementApplication         : No active profile set, falling back to 1 default profile: "default"
2022-05-01 23:13:03.213  INFO 37343 --- [main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2022-05-01 23:13:03.224  INFO 37343 --- [main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2022-05-01 23:13:03.224  INFO 37343 --- [main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.60]
2022-05-01 23:13:03.324  INFO 37343 --- [main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2022-05-01 23:13:03.324  INFO 37343 --- [main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 993 ms
2022-05-01 23:13:03.625  WARN 37343 --- [main] ion$DefaultTemplateResolverConfiguration : Cannot find template location: classpath:/templates/ (please add some templates or check your Thymeleaf configuration)
2022-05-01 23:13:03.699  INFO 37343 --- [main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2022-05-01 23:13:03.709  INFO 37343 --- [main] c.a.AccountManagementApplication         : Started AccountManagementApplication in 21.858 seconds (JVM running for 27.639)

```

To fix this, we tested out a library that stores the logged information but it was overriding the default logger so, we decided to create a simple class that stores the information in a file using `FileWriter`

First, we define a file and directory location for storage

```java
private static final String FILE_PATH = "src/main/java/logs/actions.log";
```

Then, we check if the file and directory exist, otherwise create the file along with the missing directory.

```java
private void createLogFileIfNotExisting() {
    if (Files.notExists(path)) {
        File file = new File(FILE_PATH);
        file.getParentFile().mkdirs();
        try {
            file.createNewFile();
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

`info` method stores the log message by appending "," before the last logged line if the file is not empty in order to keep the logs json readable. When we want to convert the logged information to JSON array we will just need to add "[" "]" brackets at the start and end of the file respectively.

```java
public void info(String message) {
    try {
        File file = new File(FILE_PATH);
        FileWriter fileWriter = new FileWriter(FILE_PATH, true);
        String logMessage = (file.length() == 0) ? message : ("," + "\n" + message);
        fileWriter.write(logMessage);
        fileWriter.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

Finally, we define the `read` method that reads the file from beginning to end and converts the result to a string.

```java
public String read() {
    StringBuilder result = new StringBuilder();
    try {
        FileReader fileReader = new FileReader(FILE_PATH);
        int c;
        while((c = fileReader.read()) != -1)
            result.append((char)c);
        fileReader.close();
        return result.toString();
    } catch (Exception e) {
        e.printStackTrace();
    }

    return result.toString();
}
```

Each action captured in the account service is now stored in the actions.log file that we create upon initialization of the `ASELogger` class. The only information stored here is when we call `logger.info` method of our custom logger class. Now, we can replace the previous logger with our own logger class in our logging aspect.

```java
private ASELogger logger = new ASELogger();
```

Below is the content of the log file after calling methods in `AccountService` class

```
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"bc1e688f-ff9b-4401-93e9-047057cd6ae5","accountName":"account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"69","executionDurationUnit":"millis","executionDateTime":"28-04-2022 17:47:55","arguments":[{"parameter":"accountName","argument":"account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"bc1e688f-ff9b-4401-93e9-047057cd6ae5","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"16103d0e-ffe5-4591-971c-c43f4d88fd51","accountName":"account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"28-04-2022 17:47:58","arguments":[{"parameter":"accountName","argument":"account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"16103d0e-ffe5-4591-971c-c43f4d88fd51","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"e04bb7af-2219-4e68-850d-7fb95de44a63","accountName":"account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"28-04-2022 17:47:59","arguments":[{"parameter":"accountName","argument":"account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"e04bb7af-2219-4e68-850d-7fb95de44a63","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"getAccounts","response":{"content":[{"accountNumber":"bc1e688f-ff9b-4401-93e9-047057cd6ae5","accountName":"account","balance":0.0},{"accountNumber":"16103d0e-ffe5-4591-971c-c43f4d88fd51","accountName":"account","balance":0.0},{"accountNumber":"e04bb7af-2219-4e68-850d-7fb95de44a63","accountName":"account","balance":0.0}],"typeName":"java.util.ArrayList"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"28-04-2022 17:48:00","arguments":[]}
```

We added `*.log` in gitignore file to prevent conflicts since this file will be different for each individual working on the project.