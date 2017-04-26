ConGaLi has an architecture which consists of the following sub-systems:

![architecture] [conceptual-architecture]

Actually the architecture is in the midst of changes to go from a monolithic to a microservices architecture, change that it's explained in detail on the technical documentation.


Papertrail DataDog CircleCI


In the rest of this page we explain our rationale for this architecture, map out the specific technical components and finally flag up the strengths and limitations of this architecture.

## Rationale for architecture

ConGaLi's distinctive architecture has been informed by a set of key design principles:

1. **Good scalability** - ConGaLi should be able to scale.
2. **Separation of concerns** - event handling and data storage retrieval and change should be at least two separate systems, only loosely-coupled
3. Correctness / Robustness – e.g. does it behave correctly if a client’s connection is unstable for a few seconds? Can we easily build and deploy?
4. Performance / Scalability – both in client side and server side
5. Code Style / Terseness / Proper use of latest technologies

## Technical strengths

The ConGaLi approach has several technical advantages over more
conventional game approaches. In no particular order, these
advantages are:

* **Scalable** - .
* **Integrable with other data sources** - .
* **Clean separation of gaming interaction and data storage an analysis** - .
* **Easy to modify and extend** - .

## Technical limitations

The current ConGaLi architecture has some specific limitations to consider:

* **Issue** - .
* **Other Issue** - .

Weight	Category	Description

Medium	Architecture	How clean is the separation between the front-end and the back-end? Are choices of libraries, databases, tools etc. appropriate for the chosen application?

High	Communication	Does the README clearly and concisely explain the problem, solution, and areas for review? Are choices, remaining TODOs, and technical tradeoffs explored and explained? Was there clear communication and expectation setting with us during the process?

High	Code Quality	Is the code simple, easy to understand/extend, reuseable and maintainable? Would it pass a code review? Are there any code smells or other red flags? Is the coding style consistent with the language’s guidelines? Is it consistent throughout the codebase? Is there good logging? Is it easy to debug?

V. High	Functionality	Does the application do what was asked? If there is anything missing, does the README explain why it is missing? You will gain extra points if you go above and beyond in implementing additional helpful features. Think carefully about the intended user.

Low	Security	Are there any obvious vulnerability?

Medium	Testing Skills	How thorough are the automated tests? Will they be difficult to change if the requirements of the application were to change? Are there some unit and some integration tests? We’re not looking for full coverage (given time constraints) but trying to get a feel for your testing skills.

Low	UX	Is the web interface understandable and pleasing to use? Is the API intuitive?
We will assign a grade to each category:

V. Low	Scalability	Will technical choices scale well? If not, is there a discussion of those choices in the README?
V. Low	Production-readiness	Does the code include monitoring? Proper error handling? Is it deployable as is?



For more information on these limitations, please see the [[Technical FAQ|Developer-FAQ]].
