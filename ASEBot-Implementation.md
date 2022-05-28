# Bot that replicates user actions

Our goal is to create a bot that can replicate user action sequences by using the information stored by the tracking layer. We want to track and replicate AccountService.java class from our main code (project).

Our first step is to read the logged information and cast it to a java object instance. We can cast the string into an array of LoggedMethod instances as below.


```java
String actions = "[" + logger.read() + "]";
LoggedMethod[] loggedMethods = asObject(actions, LoggedMethod[].class);
```

The next step is to loop through each instance within the `loggedMethods` array. `replicateActions` will look like this:

```java
public void replicateActions() throws Exception {
    String actions = "[" + logger.read() + "]";
    LoggedMethod[] loggedMethods = asObject(actions, LoggedMethod[].class);

    for(LoggedMethod loggedMethod : loggedMethods) {
        invokeMethod(loggedMethod);
    }
}
```

We can call the invokeMethod method that we are going to define, for each logged action. We could map each method and call the functions as below but that would have couple of drawbacks:

```java
if (methodName == "createAccount") {
    accountService.createAccount(loggedMethod.getArguments().get(0).argument, loggedMethod.getArguments().get(1).argument)
} else if (methodName == "getAccounts") {
    accountService.getAccounts(loggedMethod.getArguments().get(0).argument)
} else if (methodName == "deposit") {
    accountService.deposit(loggedMethod.getArguments().get(0).argument, Double.parseDouble(loggedMethod.getArguments().get(1).argument))
}
```

The above code contains a pseudo-code for some of the cases. We come across several issues with the above approach:

1. For larger projects, this approach will require us to write too many hard-coded cases.
2. We have to update the implementation each time the main code changes. If new methods are added, we will have to add additional if cases.
3. This is prone to error! If method names change this would throw a build time error. But there is a worse case. If argument order changes experience a run-time error. Let's say argument orders have changed for `createAccount` method, this would not throw any error during build time since they are both types of String but would not work during run-time.
For example, if the deposit method's second argument type changes from Double to Int, we will need to update our implementation for the bot.


This approach is not feasible because it is not sustainable for projects that receive frequent updates. It is prone to both build time and runtime errors. 

In order to achieve this separation of logic, we have used an approach called reflection in java. Reflection gives us information regarding the class that the object corresponds to and allows us to invoke available methods at runtime.

We have used the following methods from the reflection API to get the class name, construct the instance and invoke the methods.

We need to do three things inside the invoke method:

1. Initialize the instance responsible for executing the logged actions.

```java
public Constructor<T> getDeclaredConstructor(Class<?>... parameterTypes)
        throws NoSuchMethodException, SecurityException
```

We can benefit from reflection for creating the instance by calling the `getDeclaredConstructor` method of `Class`

```java
private Object constructInstance(LoggedMethod loggedMethod) throws Exception {
    String fullClassName = loggedMethod.getClassName();
    String className = fullClassName.substring(fullClassName.lastIndexOf(' ') + 1);
    Class aClass = Class.forName(className);
    Object instance = aClass.getDeclaredConstructor().newInstance();
    return instance;
}
```

2. Construct parameter types for each argument to be passed in the method invocation. For instance, an argument type of Int should be passed as an Int type when we pass the argument value. Parameter types are needed for initializing the method object that we will call for invoking.

```java
private Class<?>[] constructParameterTypes(ArrayList<LoggedArgument> arguments) {
    List<Class> parameterTypeNames = arguments.stream().map(
            argument -> {
                try {
                    return Class.forName(argument.getTypeName());
                } catch (ClassNotFoundException e) {
                    e.printStackTrace();
                    return null;
                }
            }
        ).collect(Collectors.toList());
        Class<?>[] parameterTypes = parameterTypeNames.toArray(new Class<?>[parameterTypeNames.size()]);
    return parameterTypes;
}
```


In the above code, we are using the stream function on the arguments array list and mapping the result to parameter types and arguments respectively.

Construct the argument value with the corresponding parameter type.

```java
private Object[] constructArgs(ArrayList<LoggedArgument> arguments) {
    List<Object> argumentList = arguments.stream().map(
            argument -> {
                try {
                    Class classType = Class.forName(argument.getTypeName());
                    return toObject(classType, argument.getArgument());
                } catch (ClassNotFoundException e) {
                    e.printStackTrace();
                    return null;
                }
            }
    ).collect(Collectors.toList());
    Object[] args = argumentList.toArray(new Object[argumentList.size()]);
    return args;
}
```

We can define the toObject method to initialize the property with the given class type and string value.

```java
public static Object toObject(Class clazz, String value) {
    if (Boolean.class == clazz) return Boolean.parseBoolean(value);
    if (Byte.class == clazz) return Byte.parseByte(value);
    if (Short.class == clazz) return Short.parseShort(value);
    if (Integer.class == clazz) return Integer.parseInt(value);
    if (Long.class == clazz) return Long.parseLong(value);
    if (Float.class == clazz) return Float.parseFloat(value);
    if (Double.class == clazz) return Double.parseDouble(value);
    return value;
}
```

But we can further improve this by using `PropertyEditor` instead of a long list of if cases that is only bound to the ones that we define in the method definition. The final method definition for creating arguments should look like this:

```java
private Object[] constructArgs(ArrayList<LoggedArgument> arguments) {
    List<Object> argumentList = arguments.stream().map(
            argument -> {
                try {
                    Class classType = Class.forName(argument.getTypeName());
                    PropertyEditor editor = PropertyEditorManager.findEditor(classType);
                    editor.setAsText(argument.getArgument());
                    return editor.getValue();
                } catch (ClassNotFoundException e) {
                    e.printStackTrace();
                    return null;
                }
            }
    ).collect(Collectors.toList());
    Object[] args = argumentList.toArray(new Object[argumentList.size()]);
    return args;
}
```

3. Invoke the method on the constructed instance with the arguments we have initialized.

Finally, invoke the method on the instance object we have with the arguments.

```java
private void invokeMethod(LoggedMethod loggedMethod) throws Exception {
   if (this.accountService == null) {
      this.accountService = (AccountService) constructInstance(loggedMethod);
   }

   ArrayList<LoggedArgument> arguments = loggedMethod.getArguments();
   Class<?>[] parameterTypes = constructParameterTypes(arguments);
   Method method = accountService.getClass().getDeclaredMethod(loggedMethod.getMethodName(), parameterTypes);

   Object[] args = constructArgs(arguments);
   method.invoke(accountService, args);
}
```

Since we have used reflection as our fundamental solution in this implementation, we will not have to update the bot's code if the main codebase gets an update that might have caused an error otherwise. Such as changes in the order of parameters, or method&parameter name changes.


## How to Test (Deprecated)

**Please refer to the [How to run and test](https://github.com/mithatsk/user-action-tracker/wiki/How-to-run-and-test) page for the updated guide.**

Make HTTP requests to the API endpoints defined in the main code (AccountController which invokes AccountService methods that we want to track and replicate). These actions will be logged in the actions.logs file.

Call the `replicateActions` on the BotController to trigger our ASEBot.java

We added an endpoint to simply create an instance of `ASEBot` and run the logged actions.

```java
@PostMapping("/bot/replicateActions")
@ResponseStatus(HttpStatus.OK)
public void replicateActions() throws Exception {
    ASEBot bot = new ASEBot();
    bot.replicateActions();
}
```

The first step to test is calling the endpoints of the main project that we have previously created. You can call the endpoints in your preferred order. We have provided a sample below:

1. Create an account:

```bash
curl --location --request POST 'http://localhost:8080/account/new' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountName": "saving account"
}'
```

2. Check the created account with the account number.

```bash
curl --location --request GET 'http://localhost:8080/account' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2"
}'
``` 

3. Deposit some amount using the account number returned from the previous request's response:

```bash
curl --location --request PUT 'http://localhost:8080/account/deposit' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2",
    "amount": 54.0
}'
```

4. Widthraw some amount from the created account. This should not deduct the amount from the balance since balance is insufficient.

```bash
curl --location --request PUT 'http://localhost:8080/account/withdraw' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2",
    "amount": 1220.0
}'
```

5. Deposit more into the account.

```bash
curl --location --request PUT 'http://localhost:8080/account/deposit' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2",
    "amount": 2000.0
}'
```

6. Change name of the account.

```bash
curl --location --request PUT 'http://localhost:8080/account/changeName' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2",
    "newName": "debit account"
}'
````

7. Get name of the account.

```bash
curl --location --request GET 'http://localhost:8080/account/name' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2"
}'
```

8. Create another new account.

```bash
curl --location --request POST 'http://localhost:8080/account/new' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountName": "saving account"
}'
```

9. Withdraw again from the first account

```bash
curl --location --request PUT 'http://localhost:8080/account/withdraw' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "1a343799-bcee-4dbb-a627-b8545d73e1b2",
    "amount": 1054.0
}'
```

10. Create a new account.

```bash
curl --location --request POST 'http://localhost:8080/account/new' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountName": "saving account"
}'
```

11. Deposit to newest account.

```bash
curl --location --request PUT 'http://localhost:8080/account/deposit' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "f9f275ef-a359-448d-a4ed-e4bb8be524ea",
    "amount": 2000.0
}'
```

12. List the accounts

```bash
curl --location --request GET 'http://localhost:8080/account/list'
```

You can call other methods available on the API with the curl commands or via the Postman collection that we have shared in the readme file.

Now, if we check the `logs/actions.log' file the actions we have taken should be listed.

```logs
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"1a343799-bcee-4dbb-a627-b8545d73e1b2","accountName":"saving account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"70","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:27:08","arguments":[{"parameter":"accountName","argument":"saving account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"getAccount","response":{"content":{"accountNumber":"1a343799-bcee-4dbb-a627-b8545d73e1b2","accountName":"saving account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"2","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:27:24","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"deposit","response":null,"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:28:08","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"},{"parameter":"amount","argument":"54.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"withdraw","response":null,"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:28:27","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"},{"parameter":"amount","argument":"1220.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"deposit","response":null,"executionDuration":"1","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:29:10","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"},{"parameter":"amount","argument":"2000.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"changeName","response":null,"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:29:32","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"},{"parameter":"newName","argument":"debit account","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"getAccountName","response":{"content":"debit account","typeName":"java.lang.String"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:30:11","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"c2b3ad6d-9e29-49d2-8621-2de284410caf","accountName":"saving account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:30:59","arguments":[{"parameter":"accountName","argument":"saving account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"c2b3ad6d-9e29-49d2-8621-2de284410caf","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"withdraw","response":null,"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:31:17","arguments":[{"parameter":"accountNumber","argument":"1a343799-bcee-4dbb-a627-b8545d73e1b2","typeName":"java.lang.String"},{"parameter":"amount","argument":"1054.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"f9f275ef-a359-448d-a4ed-e4bb8be524ea","accountName":"saving account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:31:29","arguments":[{"parameter":"accountName","argument":"saving account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"f9f275ef-a359-448d-a4ed-e4bb8be524ea","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"deposit","response":null,"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:31:51","arguments":[{"parameter":"accountNumber","argument":"f9f275ef-a359-448d-a4ed-e4bb8be524ea","typeName":"java.lang.String"},{"parameter":"amount","argument":"2000.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"getAccounts","response":{"content":[{"accountNumber":"1a343799-bcee-4dbb-a627-b8545d73e1b2","accountName":"debit account","balance":1000.0},{"accountNumber":"c2b3ad6d-9e29-49d2-8621-2de284410caf","accountName":"saving account","balance":0.0},{"accountNumber":"f9f275ef-a359-448d-a4ed-e4bb8be524ea","accountName":"saving account","balance":2000.0}],"typeName":"java.util.ArrayList"},"executionDuration":"1","executionDurationUnit":"millis","executionDateTime":"15-05-2022 13:32:10","arguments":[]}
```


Finally, we will call the endpoint for our bot.

```bash
curl --location --request POST 'http://localhost:8080/bot/replicateActions' \
--data-raw ''
```

The methods in the AccountService are invoked in correspondence to logged user actions by the ASEBot.

<img width="1440" alt="asebot-replication" src="https://user-images.githubusercontent.com/29355355/168471202-c13145e6-fb4f-42eb-a96a-b13f14a6af18.png">

These print statements are shown in the console because in the AccountService class each method prints a statement about what they do when they are triggered. This means that our bot is successfully replicating user action sequences.
