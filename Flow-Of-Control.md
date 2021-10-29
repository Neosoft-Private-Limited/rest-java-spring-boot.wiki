The **Flow of Control** begins at the **controller**, moves through the **use case**, and then winds up executing the **presenter**.

The flow of control can be understood by following diagram, 

![flow of control1](https://user-images.githubusercontent.com/62031673/139426701-cec39662-04ab-4a82-8410-5f99e0630b97.jpg)

### User Registration Flow of Control

* A request is received by the AccountResource controller then the registerAccount action is invoked.

* The flow of control begins at the controller, moves through the use case, and then winds up executing the presenter(In _Clean Architecture_ terms, the _WebUI_ would be the _presentation layer_).

* Then the _Use Case(Application-specific business rules)_ needs to call the _presenter_ by using a great design pattern, **Mediator**. It has two great benefits that fit really well with the Clean Architecture:

   1. Objects delegate their interaction to a mediator object instead of interacting with each other directly.
   1. It should be possible to change the interaction between a set of objects independently.


* The registerAccount use case asks the repositories about the AccoutResource. It will call UserServicePort interface.

* Then UserServicePort call the registerUser() method which will be implemented in UserService class.

* Then userPersistencePort will call findOneByLogin() method it will be check the emailId is already exists or not.

* If emailId exists then it will throw EmailAlreadyUsedException exception.

* If not then it call save() method which is declared in UserPersistencePort interface and implemented in UserJPAAdapter class.

* Then it will call UserRepositoy which extends JpaRepository to save the data in database.


