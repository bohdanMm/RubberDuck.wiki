The server side consist of modules divided by the functions. The system will have the following main modules:

**Web** -  is a module for user interaction with the system. It also provides protection against negative cases such as verification. Another important function of this module is to send requests to the server side and process the responses sent by the server and present them in a user-friendly form.

**Facade** - is a module that provides a server-side interface. This module consists of endpoints that can be called by the Web module. Endpoints are divided by the logic. The result of calling endpoints are DTO objects.

**Service** is a business logic module. All business processes such as calculations, saving objects to the database, retrieving an object or a list of objects from the database are in this module. The result of executing the methods in this module is a DTO.

**Data transfer object (DTO)** are objects that are returned as a result of the execution of endpoints and are accepted as parameters in methods of the Facade module. We use this technique to facilitate communication between API and server without potentially exposing sensitive information.

**Entity** is a module that consists of objects that are used to represent Java classes in database objects. One object from the Entity module represents one table in the database.

**Repository** is a module for working with the database. The main tasks of this module are receiving data from the database, saving, updating and deleting objects.

![modules](https://user-images.githubusercontent.com/95054000/202456445-66e43ee2-5b83-48e2-a628-eac26b634672.png)
