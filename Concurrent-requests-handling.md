# Overview
There was used Java and Spring framework to implement our web application, and it provides us with instruments for concurrent requests handling. It is possible to make up to 200 concurrent requests. To handle multiple requests to database where used pessimistic locking.
# Concurrent requests
The Java heap is a globally shared memory accessible to all the running threads within an application. When the Spring container creates a bean with the singleton scope, the bean is stored in the heap. This way, all the concurrent threads are able to point to the same bean instance.
The stack memory is responsible for storing the states of the local variables used inside methods during thread execution. This way, Java makes sure that threads executing in parallel do not overwrite each other's variables.
The other important point is that all beans are stateless. That is why, they do not depend on how many threads are using them. 
# Pessimistic Locking
Java and Spring provides instruments to handle multiple requests to logic, but to handle data base multiple requests where used pessimistic locking. It uses database mechanisms for reserving more granular exclusive access to the data.

<img width="365" alt="image" src="https://user-images.githubusercontent.com/37384001/202508665-d5f90ade-9366-4850-979a-f40d2f2e8f07.png">

Example of using pessimistic locking into code. There were used tow types of locking:
* PESSIMISTIC_READ allows us to obtain a shared lock and prevent the data from being updated or deleted.
* PESSIMISTIC_WRITE allows us to obtain an exclusive lock and prevent the data from being read, updated or deleted.