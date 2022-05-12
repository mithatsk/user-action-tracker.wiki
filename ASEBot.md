# Bot that replicates user actions

Our goal is to create a bot that can replicate user action sequences by using the information stored by the tracking layer.

Our first step is to read the logged information and cast it to java object instance. We can cast the string into an array of LoggedMethod instances as below.


```java
String actions = "[" + logger.read() + "]";
LoggedMethod[] loggedMethods = asObject(actions, LoggedMethod[].class);
```

Next step is to loop through each instance within the `loggedMethods` array. `replicateActions` will look like this:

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

Above code contains a pseudo code for some of the cases. We come across several issues with above approach:

1. For larger projects, this approach will require us to write too many hard coded cases.
2. We have to update the implementation each time main code changes. If new methods are added, we have to add ne if cases.
3. This is prone to error! If method names change this would throw a build time error. But there is a worse case. If argument order changes experience a run-time error. Let's say argument orders have changed for `createAccount` method, this would not throw any error during build time since they are both type of String but would not work during run-time.
For example, if deposit method's second argument type changes from Double to Int, we will need to update our implementation for the bot.


This approach is not feasible because, it is not sustainable for projects that receives frequent updates. It is prone to both build time and runtime error. 

In order to achieve maintainabilty and scalability, we need to do three things inside the invoke method:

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

2. Construct parameter types for each argument to be passed in the method invocation. For instance, an argument type of Int should be passed as an Int type when we pass the argument value. Parameter types are needed for intializing the method object that we will call for invoking.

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


In the above code we are using the stream function on arguments array list and mapping the result to parameter types and arguments respectively.

3. Construct the argument value with the corresponding parameter type.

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

We can define the toObject method to initialize the property with given class type and string value.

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

But we can further improve this by using `PropertyEditor` instead of a long list of if cases that is only bound to the ones that we define in the method definition. The final method definition for creating arguments should look like below:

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




## How to Test

We added an endpoint to simply create an instance of `ASEBot` and run the logged actions.

```java
@PostMapping("/bot/replicateActions")
@ResponseStatus(HttpStatus.OK)
public void replicateActions() throws Exception {
    ASEBot bot = new ASEBot();
    bot.replicateActions();
}
```

First step to test is calling endpoints of the main project that we have previously created.

1. Create an account:

```bash
curl --location --request POST 'http://localhost:8080/account/new' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountName": "saving account"
}'
```


2. Deposit some amount using the account number returned from the previous request's response:

```bash
curl --location --request PUT 'http://localhost:8080/account/deposit' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "63a8f359-e161-422f-bb89-6e639200840a",
    "amount": 54.0
}'
```

3. Widthraw some amount from the created account.

```bash
curl --location --request PUT 'http://localhost:8080/account/withdraw' \
--header 'Content-Type: application/json' \
--data-raw '{
    "accountNumber": "63a8f359-e161-422f-bb89-6e639200840a",
    "amount": 1220.0
}'
```

4. List the accounts

```bash
curl --location --request GET 'http://localhost:8080/account/list'
```

You can call other methods available on the API with the curl commands or via the Postman collection that we have shared in the readme file.

Now, if we check the `logs/actions.log' file the actions we have taken should be listed.

```logs
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"createAccount","response":{"content":{"accountNumber":"63a8f359-e161-422f-bb89-6e639200840a","accountName":"saving account","balance":0.0},"typeName":"com.aprilhorizon.accountmanagement.Account"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"12-05-2022 19:12:39","arguments":[{"parameter":"accountName","argument":"saving account","typeName":"java.lang.String"},{"parameter":"accountNumber","argument":"63a8f359-e161-422f-bb89-6e639200840a","typeName":"java.lang.String"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"deposit","response":null,"executionDuration":"1","executionDurationUnit":"millis","executionDateTime":"12-05-2022 19:13:34","arguments":[{"parameter":"accountNumber","argument":"63a8f359-e161-422f-bb89-6e639200840a","typeName":"java.lang.String"},{"parameter":"amount","argument":"54.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"withdraw","response":null,"executionDuration":"1","executionDurationUnit":"millis","executionDateTime":"12-05-2022 19:14:29","arguments":[{"parameter":"accountNumber","argument":"63a8f359-e161-422f-bb89-6e639200840a","typeName":"java.lang.String"},{"parameter":"amount","argument":"1220.0","typeName":"java.lang.Double"}]},
{"className":"class com.aprilhorizon.accountmanagement.AccountService","methodName":"getAccounts","response":{"content":[{"accountNumber":"ca782003-6365-4da6-8cd4-877ad79eed86","accountName":"saving account","balance":0.0},{"accountNumber":"63a8f359-e161-422f-bb89-6e639200840a","accountName":"saving account","balance":54.0}],"typeName":"java.util.ArrayList"},"executionDuration":"0","executionDurationUnit":"millis","executionDateTime":"12-05-2022 19:19:38","arguments":[]}
```


Finally, we will call the endpoint for our bot.

```bash
curl --location --request POST 'http://localhost:8080/bot/replicateActions' \
--data-raw ''
```

The actions are taken in the account service class in a sequence of logged actions.

<img width="1439" alt="Screen Shot 2022-05-12 at 20 20 15" src="https://user-images.githubusercontent.com/29355355/168142641-9db31445-5cc8-4b22-85c9-664a19242944.png">



