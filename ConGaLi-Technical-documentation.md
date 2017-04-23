[**HOME**](Home) » **CONGALI TECHNICAL DOCUMENTATION**

This documentation is intended for readers with technical background on IT, although it should be relatively approachable for a non technical eventual reader, but no promises made on keeping on that way :)

The technical documentation reflects the ConGaLi architecture, with his layers:

Having into account that this is a architectural setup that will change in the future, the actual implementation of this server is separated into the following layers that will be explained below:

![architecture][technical-architecture]

## 1. Handlers

The handlers layer is responsible of handle all the web socket requests from the client and evaluate if the data received have the structure and the data expected from him. so these are it's responsibilities:

* Configure sockets to be able to interact with the server every time it's required to expand or decrease the permissions for that socket
* Checking user session and permissions to access the operation that has been received.
* To keep the relation between the socket and the user, and provide mechanisms to ensure socket identity.
* To rate limit operations on user identity and access time basis
* To provide mechanisms to re join a game due to server tear down or to client network connection failures.

The main and relevant handlers are:
* ConnectionHandler
* ConwaysGameHandler
* GeneralCommunicationHandler
* UserSessionConnectionHandler

## 2. Domain

This part is intended to be partly displaced to a separated REST backend implementation that will be the responsible of the domain logic provided as managers of the behavior of each one of the actions required. This will allow an very particular and interesting horizontal growth.

Some of this objects have the responsibility to throw exceptions upon expected miss behaviors that are assumed to be handled in the Handlers layer to be finally sent, if the case merits, to the client.

### 2.1. Business Logic Managers

There are two kinds of logic managers that would resemble each one to a different kind of rest service:
* General Logic Managers
    * GeneralCommunicationHandler
* Specific Logic Managers
    * ConwaysGameBusinessLogicManager
    * UserBusinessLogicManager

They differ in the fact that the Specific Logic Managers intention is to work on events that affects heavily on the domain objects stored and the game logic, which is not the case for the General Logic Managers.

Business Logic Managers have the responsibility to take into account the following criteria:

* Propagate or generate their own AppException instances.
* Validate general expected argument criteria
* provides a semantically clear interface to support the operations required for

### 2.2. Model

The domain objects are the representation of the core objects whose interaction leads the ulterior motif of the system. The granularity of the domain, and the degree of the cohesion they have needs to be addressed and responsibilities has to be delegated even through different microservices. This decision has to take into account that the whole purpose of this system is to be as close as a real-time application could be given the average infrastructure it has.

Such analysis is undergoing at the moment of writing.

Given that constraints, the actual models are:

* CellsGrid
* CellsTemplateDefinition
* ContextUnawareCell
* ConwaysGame
* TemplateGroup
* User

## 4. Storage

The storage layer may be the less solid implementation in the system right now. This is given the time constraints for building this application. Nevertheless, the debate on how should the persistence of the data be handled is insipient. The choices will be clearly associated to the selected architecture and division of the responsibilities on different microservices.

At the moment of writing, the StorageDAO stores Models in data structures on memory. Implementation that's more flexible to the current development process, but needs to be improved on the  mid term, at most.

[technical-architecture]: url
