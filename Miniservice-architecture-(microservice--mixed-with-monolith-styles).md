# How am I doing software products?

## Miniservices 
Earlier I worked in the monolithic paradigm, then SOA microservices, but come to SOA miniservices - that is a balanced approach to architecture - the mix of both.

Miniservice system looks like this:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/miniservices.png"/>

**Traits.**
* Zero-trust principle of microservices helps to support loose coupling.
The absence of the zero-trust principle in miniservices helps to support a “stable intermediate form” of the microservices and develop them naturally, substitute/remove microservices on-demand and deploy to a customer as a whole unit of functionality, rather than scattered sometimes unrelated pieces of a process.
* The hierarchy of microservices and miniservices is comprehended faster because of clear and natural relationships.
A shared database that is an anti-pattern for microservices is a GOOD pattern for miniservice because helps to implement a holistic unit of functionality that can be used effectively as an independent(self-contained) service. Such independent service covers the whole customer requirement or its rational(considering domain) part that can be connected with other self-contained services to provide developers with a comprehensive WebAPI without redundant management of incomprehensible microservices.
* The event Sourcing pattern of microservices helps to exchange miniservices states without direct cooperation thus without high coupling.
API Gateway to provide e.g. protection from SQL injections.

## Monolithic approach:

<table>
  <tr>
    <th>Company</th>
    <th>Contact</th> 
    <th>Country</th>
  </tr>
  <tr>
    <td>Alfreds Futterkiste</td>
    <td>Maria Anders</td> 
    <td>Germany</td>
  </tr>
  <tr>
    <td>Centro comercial Moctezuma</td>
    <td>Francisco Chang</td> 
    <td>Mexico</td>
  </tr>
</table>

* is complex, because for a developer it is faster to do a highly coupled inflexible and unreadable code instead of its decomposing on proper abstractions(modules/component/classes/functions) according to the domain/technical knowledge and instead of applying to it natural system evolving rules(and not always here is an architect who can help)
* coupled code takes more time to be understood and comprehended. If code is hard to comprehend, then it is easier to add new code functionality to wrong component/class. Wrong placed functionality confuses developers with time because they forget why code was added there. Also it becomes not clear if this functionality can be moved to another component/class safely without failing other possibly connected components/classes. It means that because of wrong placed functionality the code begin to possess of such design smells as rigidity and fragility at least(look at Martin Fowler Agile book to find out about other possible smells). Almost every modification of these functionality complicates code. Hence it becomes impossible to introduce changes to the code because of its high unordered complexity and there are 2 expensive options for stakeholders: to reengineer code or to create new what means that resources as money and time were used in an unprofitable way 
* also monolithic approach is complex, because easier to do a code with low cohesion(what increases rigidity and viscosity design smells). Low cohesion means that classes consists of irrational functions(which describe domain processes) for example. It is hard to remember and understand with time why these functions are connected in one class, then developers begin to guess causes of their connections, usually it is possible to make different guesses, then every developer add new code that is underlying own guesses. 

Monolithic system looks like this one:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/monolithic.png"/>

**Conclusions about the monolithic approach**
* Cons: hard to comprehend, often easier to do high coupled components and classes with low cohesion.
* Pros: possess powerful kit of designing and programming methods. Can be used in more effective way if to separate system made using this approach on smaller parts. 

## Microservice approach:
* is hard to comprehend because microservice systems consist of too many parts in contrast to monolithic systems that consist of too small amount of parts
* is insecure, use time on messaging instead of fast direct “talk” between services on-demand(look at “Enterprise integration pattern” of Hohpe), impossible to comprehend because they break a natural system hierarchy rules(look at “General system theory” of Herbert) and is a reason of code duplication. 
Essential: the microservices add redundant complexity.

`E.g. we need a service that produces a report(microservice 1) about chemical researches scattered(microservice 2) around related rewarded this year universities(microservice 3) => consequence of applying microservice architecture: every time we need to reuse this functionality we need to remember about this 3 microservices existence, relations, then be able to find them and call them all and this is in the beginning. Time goes and microservices grow and their number too, we forget about their relations and it becomes harder to comprehend them.`

* has problem with operational complexity because each service is deployed independently, coordinating operations across a path of services is often difficult. Additionally, multiple services may be involved in fulfilling a request, so root cause analysis can be impossible with traditional monitoring tools
* has limited environmental control
* security threats.
Independent microservices are standalone applications that have to communicate with each other. If the infrastructure layers that facilitate resource sharing across services are poorly configured, the result is a suboptimal application with a slow response time. 
* open Source and Third-Party Code Vulnerabilities”
`For a whole description, please visit https://www.kiuwan.com/overcoming-microservices-architecture-risks/`

Microservice system looks like this:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/microservices.png"/>

**Conclusions about the microservice approach**
* Cons: in hard to comprehend and manage the same as monolithic. Has too low coupling instead balanced and the same with cohesion - it is low instead to be balanced.
* Pros: easily to deploy and share with microservice clients.

**Miniservices reasoning**
* It is possible to hold stable intermediate form of the system to comprehend its structure and describe to the next teams who wants to finish the software system we do.
* Miniservice consists of microservices i.e. miniservice is like a proxy class(look at “Object-oriented analysis and design” Grady Booch) that coordinate communication of some passive objects(microservices). This is a SOA architecture that increases a system's transactions reliability.
* We can hold the relative primitives size of microservice and miniservice to cope with domain complexity - we decide what size it has considering responsibility and its sub-responsibilities.
* Microservices (to exchange data in their miniservice) use reliable messaging via the REST protocol.
* Each miniservice or microservie can be made by trusty design/integration/etc. patterns.
* Easier to deploy and host
