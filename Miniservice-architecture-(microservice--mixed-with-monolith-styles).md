# How am I doing software products? Ideal architecture.

_I used to do precise architecture solutions with code skeletons and description of functions and/or tests._
_Use TDD approach._

Earlier I worked in the monolithic paradigm, then SOA microservices, but come to SOA miniservices - that is a balanced approach to architecture - the mix of both.

It looks like this:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/miniservices.png"/>

**Traits.**
Zero-trust principle of microservices helps to support loose coupling.
The absence of the zero-trust principle in miniservices helps to support a “stable intermediate form” of the microservices and develop them it naturally, substitute/remove microservices on-demand and deploy to a customer as a whole unit of functionality, rather than scattered sometimes unrelated pieces of a process.
The hierarchy of microservices and miniservices is easier to comprehend because of clear and natural relationships.
A shared database anti-pattern for microservice is a GOOD pattern for miniservice because helps to implement a holistic unit of functionality without effort.
The event Sourcing pattern of microservices helps to exchange miniservices states without direct cooperation thus without high coupling.
API Gateway to provide e.g. protection from SQL injections.

Monolithic approach:
It is inflexible because for a developer it is faster to do a highly coupled code instead devising system structure and applying natural system evolving rules(and not always here is an architect who can help). Coupled code is hard to comprehend. If the software is hard to comprehend, then it takes fewer efforts to duplicate instead of separate. When software is separated into services, then it is easy to modify, remove, move for reuse in other software and/or migrate to another platform.

It looks like this one:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/monolithic.png"/>

**Conclusions.**
Hard to comprehend, often easier to do high coupled components and classes with low cohesion.

Microservices are insecure, use time on messaging instead of fast direct “talk” between services on-demand(look at “Enterprise integration pattern” of Hohpe), impossible to comprehend because they break a natural system hierarchy rules(look at “General system theory” of Herbert) and is a reason of code duplication. 
Essential: microservices add redundant complexity.

`E.g. we need a service that produces a report(microservice 1) about chemical researches scattered(microservice 2) around related rewarded this year universities(microservice 3) => consequence of applying microservice architecture: every time we need to reuse this functionality we need to remember about this 3 microservices existence, relations, then be able to find them and call them all and this is in the beginning. Time goes and microservices grow and their number too, we forget about their relations and it becomes harder to comprehend them.`

The last one looks like this:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/microservices.png"/>

**Conclusions.**
Citation: “
* Problem with operational complexity.
Because each service is deployed independently, coordinating operations across a path of services is often difficult. Additionally, multiple services may be involved in fulfilling a request, so root cause analysis can be impossible with traditional monitoring tools. 
* Limited Environmental Control.
* Security Threats.
* Communication.
Independent microservices are standalone applications that have to communicate with each other. If the infrastructure layers that facilitate resource sharing across services are poorly configured, the result is a suboptimal application with a slow response time. 
* Open Source and Third-Party Code Vulnerabilities.”
For a whole description, please visit https://www.kiuwan.com/overcoming-microservices-architecture-risks/

**Miniservice architecture reasoning**
We can hold stable intermediate form of the system to be able to comprehend its structure and describe it to the next teams who wants to finish the software system we do
Miniservice consists of microservices i.e. miniservice is like a proxy class(look at “Object-oriented analysis and design” Grady Booch) that coordinate communication of some passive objects(microservices)This is a SOA architecture that increases a system's transactions reliability.
We can hold the relative primitives size of microservice and miniservice to cope with domain complexity - we decide what size it has considering responsibility and its sub-responsibilities.
Microservices (to exchange data in their miniservice) use reliable messaging via the REST protocol.
Each miniservice or microservie can be made by trusty and checked by time design/integration/etc. Patterns.
Easier to deploy and host
