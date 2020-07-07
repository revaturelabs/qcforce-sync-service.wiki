# Overview of how JUnit tests were developed for the Sync Service and 100% test/code coverage was achieved
* The Sync Service is currently utilizing JUnit 5.
* We tested our controllers by employing integration testing and utilizing **WebTestClient** in order to make sure our endpoints were functional.
* When testing service methods and repositories, use **Mockito** to mock the service classes and repository interfaces and thus verify whether the service methods and repository methods return the correct objects.




