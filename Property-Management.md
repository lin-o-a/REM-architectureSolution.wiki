Please, for an architecture solution check https://docs.google.com/document/d/15Y0n3NBqntdErlllyNTVIGYxpsPf1b4lv9WhWq_R5Xk/edit?usp=sharing
Because the current solution is in the designing process.

Brief description.
This is an architecture solution for a property management system(PM system) that a client wants to get.

# User story
<p>The client wants to account for buildings and building groups' information; their landlords and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).
Comment 1: if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.
Comment 2: In property management, a building is called an object, thus in a system should be this term.
Comment 3: property manager has a right to see all tenants' rent payments, but tenants have not.
</p>

# Domain processes
**_Let`s extract processes from the User story_**
<ol>
<li>Account of objects, landlords, tenants</li>
<li>Account of object issues(e.g. repairings, improvements)</li>
<li>Account (including calculations) of object payments</li>
</ol>

# Domain processes actors
**_Let`s extract processes subjects from the User story. Subject - is a person or external system who takes part in a process. I`ve get the list based on a talk with the analyst and the client_**
<ol>
<li>Property manager (e.g. uses PM system to account objects and their information).</li>
<li>Facility manager (e.g. does a request to repair something or review the repair results).</li>
<li>Tenant.</li>
<li>System administrator (e.g. adds users to PM system and manage their rights to use system processes).</li>
</ol>

# Use-case diagram
**_Let`s mix processes with actors and reflect them in a diagram_**


# Use-case diagram
**_Let`s extract domain processes from functional requirements, find each process subjects(e.g. users), and represent processes with their subjects: (1 use-case is 1 process)_**
![](https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/UseCaseDiagram.png)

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