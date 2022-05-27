Please, for an architecture solution check https://docs.google.com/document/d/15Y0n3NBqntdErlllyNTVIGYxpsPf1b4lv9WhWq_R5Xk/edit?usp=sharing

Because the current solution is in the designing process.

# Concept
**_Get it from my analyst_**
<p>The client wants <strong>to document</strong> buildings and building groups. A building or building group is called an object. Such an object can be <strong>repaired</strong>. There is a need <strong>to document</strong> the act of repairing and its stages. Also should be <strong>collected</strong> utility services(who/what/when repair/installed/improved in object infrastructure). The objects are <strong>owned</strong> by landlords. In such objects <strong>live, work</strong> tenants who <strong>pay</strong> rent. The property managers <strong>care</strong> about in-time object owner billing and also <strong>account</strong> repairing acts, commissioning, and payment of utility services. Also, there is a need <strong>to find</strong> object repairing acts. Everything should be documented.</p>

# Functional Requirements
**_After a talk with a client/an analyst => describe in a unified and structured way what abilities a system needs to provide:_**
<ol>
<li>To have the ability to account object information</li>
<li>To have the ability to account object landlord information.</li>
<li>To have the ability to account object tenant information.</li>
<li>To have the ability to account object maintenance information.</li>
<li>To have the ability to account object rent process information.</li>
<li>To have the ability to search through all objects and related data.</li>
</ol>
<details>
<summary>Comments:</summary>
<ol>
<li>the verbs "to document, to collect, to care" were substituted with a verb in a unified form "to account" and also, the verb "to find" - with "to search", because we need to limit a task of finding smth to a search (was checked in Cambridge dictionary).</li> <li>About the forth requirement. There is a need to account for information about the utility services commissioning and payment processes. These processes according to the domain are parts of an object repairing process and thus are encapsulated in a repairing information account requirement.</li> <li>About the sixth requirement. It was revealed that the client wants to search through all object information rather than only repairing acts because it will speed up the acts of collecting and management</li></ol>
</details>

# Use-case diagram
**_Let`s extract domain processes from functional requirements, find each process subjects(e.g. users), and represent processes with their subjects: (1 use-case is 1 process)_**
<details open>
<summary>
Use-case diagram</summary>
![UseCaseDiagram](https://user-images.githubusercontent.com/102804581/170714344-4f6af231-0bf2-4370-8e30-0432172deef4.png)
</details>
<details>
<summary>Use-case scenarios(click to show or hide)</summary>
1. 
</details>

# Domain processes steps and data
**_Let`s describe each domain process details(remember 1 use-case is 1 process)_**
## Use-case NAME
### Activity diagram
### Functional test kit
### Component diagram
### Entity-Relationship diagram

# Final component diagram
<ul>Component implementation priorities</ul>

# Technical solution
**_ _**
## Component name
### Sequence diagram
**_ _**
### State diagram
### Class diagram
### Unit test kit
### Code blueprint