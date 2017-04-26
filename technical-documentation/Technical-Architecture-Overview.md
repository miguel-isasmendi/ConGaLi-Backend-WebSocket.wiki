ConGaLi has an architecture which consists of the following sub-systems:

![architecture] [conceptual-architecture]

Actually the architecture is in the midst of changes to go from a monolithic to a microservices architecture, change that it's explained in detail on the technical documentation.

In the rest of this page we explain our rationale for this architecture, map out the specific technical components and finally flag up the strengths and limitations of this architecture.

## Rationale

ConGaLi's distinctive architecture has been informed by a set of key design principles:

### Architecture

First and foremost, this implementation is agnostic regarding the separation with the clients, ensuring a clean separation and avoiding any opinionated issue that may arose.

The choice of the technology support was directed with main purposes such as rapid response, as-close-as-possible realtime response to the client, and lightweight footprint services. Also, the need to have a prototype as fast as possible, without debarring the team of any possibility of pursuing the aforementioned goals.

The first technologies selected for that purpose are:
* [Socket.io]
* [Node.js]

### Communication

Does the README clearly and concisely explain the problem, solution, and areas for review?
Are choices, remaining TODOs, and technical tradeoffs explored and explained?
Was there clear communication and expectation setting with us during the process?

### Code Quality


Is the code simple, easy to understand/extend, reusable and maintainable?
Would it pass a code review?
Are there any code smells or other red flags?
Is the coding style consistent with the language’s guidelines?
Is it consistent throughout the codebase?
Is there good logging?
Is it easy to debug?

### Functionality

Does the application do what was asked?
If there is anything missing, does the README explain why it is missing?
Helpful features

### Security

Are there any obvious vulnerability?

### Testing Skills

How thorough are the automated tests?
Will they be difficult to change if the requirements of the application were to change?
Are there some unit and some integration tests?

### Scalability

Will technical choices scale well?
If not, is there a discussion of those choices in the README?

### Production-readiness

Does the code include monitoring?
Proper error handling?
Is it deployable as is?

### Correctness / Robustness

e.g. does it behave correctly if a client’s connection is unstable for a few seconds?
Can we easily build and deploy?

## Technical aspects

### Strengths

The ConGaLi approach has several technical advantages over more conventional game approaches. In no particular order, these advantages are:

* **Scalable** - .
* **Integrable with other data sources** - .
* **Clean separation of gaming interaction and data storage an analysis** - .
* **Easy to modify and extend** - .

### Limitations

The current ConGaLi architecture has some specific limitations to consider:

* **Issue** - .
* **Other Issue** - .

For more information on these limitations, please see the [[Technical FAQ|Developer-FAQ]].

[Papertrail]: 
[DataDog]: 
[CircleCI]: 
[MongoDB]: 
[Cassandra]: 
[JWT/JWS]: 
[Docker]: 
[Node.js]: 
[Restify]: 
[Socket.io]: 