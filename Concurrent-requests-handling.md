# Overview
There was used Java and Spring framework to implement our web application, and it provides us with instruments for concurrent requests handling. It is possible to make up to 200 concurrent requests.
# Concurrent requests
The Java heap is a globally shared memory accessible to all the running threads within an application. When the Spring container creates a bean with the singleton scope, the bean is stored in the heap. This way, all the concurrent threads are able to point to the same bean instance.
The stack memory is responsible for storing the states of the local variables used inside methods during thread execution. This way, Java makes sure that threads executing in parallel do not overwrite each other's variables.
The other important point is that all beans are stateless. That is why, they do not depend on how many threads are using them. 