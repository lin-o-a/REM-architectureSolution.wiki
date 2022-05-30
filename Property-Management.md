Please, for an architecture solution check https://docs.google.com/document/d/15Y0n3NBqntdErlllyNTVIGYxpsPf1b4lv9WhWq_R5Xk/edit?usp=sharing
Because the current solution is in the designing process.

Brief description.
This is an architecture solution for a property management system(PM system) that a client wants to get.

# User story
<p>The client wants to account for buildings and building groups' information; their landlords and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>
<p>Comment 1: if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.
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
**_Let's extract processes subjects from the User story. Subject - is a person or external system who takes part in a process. I've get the list based on a talk with the analyst and the client_**
<ol>
<li>Landlord.</li>
<li>Property manager (e.g. uses PM system to account objects and their information).</li>
<li>Facility manager (e.g. does a request to repair something or review the repair results).</li>
<li>Tenant.</li>
<li>System administrator (e.g. adds users to PM system and manage their rights to use system processes).</li>
</ol>

# Use-case diagram
**_Let`s mix processes with actors and reflect them in a diagram._**
<p><strong>Comment</strong>. Some processes were added during the diagram conducting and reading domain articles/books.</p>
<p><strong>Comment<strong>. A landlord actor is absent in the diagram because for now will not use PM system, but only get rent payment from the Bank system directly.</p>

![](https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/UseCaseDiagramPMSystem.png)

<p>Considering that 2 use-cases were omitted for the sake of simplicity:</p>
<ol>
<li>User Login/Logout. Potential PM system users as property manager, facility manager, tenants, utility services will be registered in a system by system administrator. Registered users will log in to the system.</li>
<li>Check Access Rights. PM system will check a user rights before give an ability to access each use-case, except  use-cases</li>
</ol>

# Scenarios
**_Let`s describe what is going on in use-cases_***
## Scenario 1. Use-case "Process Object Issue"
<ol>
<li><b>Primary Actor</b>: facility manager initiates the use-case processing</li>
<li>**Stakeholders and Interests***: facility manager wants to do an object<li>
<li>**Precondition**:<li>
<li>**Minimal guarantee**:<li>
<li>**Success guarantee**:<li>
<li>**Main success scenario**:<li>
</ol>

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