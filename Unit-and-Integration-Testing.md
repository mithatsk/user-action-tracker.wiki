We have used Postman to test the functionality of below Methods related to the account management project

![image](https://user-images.githubusercontent.com/91467842/170896371-9d9892ca-54c0-42ca-bb95-f787283491a3.png)

We have carried the testing through the JUnit version 5 .This includes:

1. AccountControllerTests.java: we have considered the end to end test cases senerios in it  which can be condsidered as Integeration test. for eg 
checking the account balance after deposite for that we have used Mockmvc
![image](https://user-images.githubusercontent.com/91467842/170898206-5987916d-596e-4261-aa0e-ed262b1eb081.png)

MockMvc provides support for Spring MVC testing. It encapsulates all web application beans and makes them available for testing


2. AccountServiceTests.java : Here we have considered the application logic (Not the API logic) for eg:

![image](https://user-images.githubusercontent.com/91467842/170898530-446f3b30-2dc7-4bba-9c82-cf27bcab281e.png)

Asserts that two objects are equal. If they are not, an AssertionError is thrown with the given message. If expected and actual are null , they are considered equal.
