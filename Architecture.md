For the development of the web application, we chose a **client-server architecture**. A **multi-page application (MPA)** is used to make the website easier to scale.

We used **REST** principles for web application. It is an architectural style for providing standards between computer systems on the web, making it easier for systems to communicate with each other. The client and server exchange messages through the **HTTP request** and **response** protocol. Various formats such as JSON, HTML, XLT, Python, PHP and plain text are supported for information transfer.

The web application is developed in the **Java** programming language, which is object-oriented. That's why we follow the **SOLID** principles. Also we used the **Spring Framework**. Is an application framework and inversion of control container for the Java platform. **JavaScript** are used for the frontend part. 

The database management system (DBMS) - **PostgreSQL** used for data management. It is a highly reliable, stable, scalable and secure system that's why we chose it for our project.

**Message queues** are based on Azure queues, to convey integration events.

**Sms sender** is third party tool that notify clients and is triggered by messages in queue.


> ![archi](https://user-images.githubusercontent.com/95054000/202446259-f6685c69-adfa-4380-acbf-80dc388a475c.png)
