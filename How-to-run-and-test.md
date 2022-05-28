## Run the main project

Navigate to the backend directory

```shell
cd account-management
```

Install dependencies.

```shell
mvn install
```

Run the project with IntelliJ or the below command

```shell
mvn spring-boot:run
```

Download account-management.postman_collection.json then import it to Postman. This represents a collection of http requests in json which can be imported into Postman.

First, call the create (account/new) then call other methods using the returned accountNumber value.

Finally, call the `bot/replicateActions` endpoint to trigger the bot.

[Link to download Postman](https://www.postman.com/downloads/)

Another option is to run our iOS application which provides a user interface for interacting with our main codebase. Unfortunately, distributing the app is not currently possible since it requires a provision (dev account) and this app is just for demo purposes.

##### Requirements
* XCode and MacOS are required to run the project. 

Navigate to the AccountManagementUI folder from the root directory

```shell
cd AccountManagementUI
```

Open the project with XCode and click the run button.

<img width="898" alt="ios-project-run" src="https://user-images.githubusercontent.com/29355355/170832175-e7a59f4e-4fc1-4fb3-8f77-18ad4b72b687.png">


## Demo

You can play the video on YouTube by clicking the below image.

[![Watch the video](https://user-images.githubusercontent.com/29355355/170830650-3c9b828b-e3b1-479c-be74-dd6ce95d510f.png)](https://www.youtube.com/watch?v=ney9LG-r8FA)