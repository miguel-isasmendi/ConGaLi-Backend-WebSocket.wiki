ConGaLi has an architecture which consists of the following sub-systems:

![architecture] [conceptual-architecture]
Actually the architecture is in the mist of changes to go from a monolithic backend server to a microservices architecture, change that it's explained in detail on the technical documentation.

In the rest of this page we explain our rationale for this architecture, map out the specific technical components and finally flag up the strengths and limitations of this architecture.

## Rationale for architecture

ConGaLi's distinctive architecture has been informed by a set of key design principles:

1. **Good scalability** - ConGaLi should be able to scale.
2. **Separation of concerns** - event handling and data storage retrieval and change should be at least two separate systems, only loosely-coupled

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

For more information on these limitations, please see the [[Technical FAQ|Developer-FAQ]].
