Please, for an architecture solution check https://docs.google.com/document/d/15Y0n3NBqntdErlllyNTVIGYxpsPf1b4lv9WhWq_R5Xk/edit?usp=sharing
Because the current solution is in the designing process.

Brief description.
This is an architecture solution for a property management system(PM system) that a client wants to get.

# List of abbreviations
<ul>
<li>Use-case - "UC" with its cardinal number after the hyphen. E.g. UC-1.</li>
<li>Business Rule - "BR" with its cardinal number after the hyphen. E.g. BR-1.</li>
</ul>

# User story
<p>The client wants to account for buildings and building groups' information, their landlords, and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>
<p>Comment 1: if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.</p>
<p>Comment 2: in property management, a building is called an object, thus in a system should be this term.</p>
<p>Comment 3: property manager has a right to see all tenants' rent payments, but tenants have not.</p>

# Domain processes
**_Let`s extract processes from the User story_**
<ol>
<li>Account of objects, landlords, tenants</li>
<li>Account of object issues(e.g. repairings, improvements)</li>
<li>Account (including calculations) of object payments</li>
</ol>

# Domain actors
**_Let's extract processes subjects from the User story. Subject - is a person or external system who takes part in a process. I've get the list based on a talk with the analyst and the client_**
<ol>
<li>Landlord.</li>
<li>Property manager (e.g. uses PM system to account objects and their information).</li>
<li>Facility manager (e.g. does a request to repair something or review the repair results).</li>
<li>Tenant.</li>
<li>Bank system (e.g. shares rent payment information)</li>
<li> Utility service staff (e.g. repair or improve an object or object group)</li>
<li>System administrator (e.g. adds users to PM system and manage their rights to use system processes).</li>
</ol>

# Domain processes and actors viz. Use-case diagram.
**_Let`s mix processes with actors and reflect them in a diagram._**
<p><b>Comment 1</b>. Some processes were added during the diagram conducting and reading domain articles/books.</p>
<p><b>Comment 2</b>. A landlord actor is absent in the diagram i.e. because does not want to use PM system, but only gets rent payment from the Bank system directly.</p>

![Use-case diagram](https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/PMsystemUseCaseDiagram.png)

<p>Considering that 2 use-cases were omitted for the sake of simplicity:</p>
<ol>
<li>User Login/Logout. Potential PM system users as property manager, facility manager, tenants, utility services will be registered in a system by system administrator. Registered users will log in to the system.</li>
<li>Check Access Rights. PM system will check a user rights before give an ability to access each use-case, except  use-cases</li>
</ol>

# Domain process details viz. Scenarios.
**_Let`s describe in a textual form what is going on in use-cases_**
## Scenario 1. UC-5 "Process Object Issue"
<ol>
<li><b>Primary Actor</b>: facility manager initiates the processing of repairing or improvement issue</li>
<li><b>Precondition</b>: property or facility manager has registered a request on an object(s) or object group about its repair or infrastructure improvement(use-case №4). Facility manager open new repair/improvement request, click "Process" button. PM system give access to new fields.</li>
<li><b>Main success scenario</b>:
  <ol>
   <li>Facility manager edits description; adds applications and fill them considering BR-1, BR-2, BR-3; save the request.</li>
   <li>PM system changes the request status to "In process"</li>
   <li>Utility service staff sends a response with an agreement to repair or improve and object or object group</li>
   <li>Utility service staff after repair/improvement is done, changes the request status to "In review"</li>
   <li>PM system sends a notification about request status change to the facility manager</li>
   <li>Facility manager reviews repair/improvement, if it`s OK, then changes the request status to "Done".</li>
   <li>PM system sends notifications to property manager and the tenant that the request was done.</li>
   <li>If property manager and tenant have confirmed that request was done successfully, then property manager changes the request status to "Close". 
   </li>
  </ol>
</li>
<li> Main success scenario variations:
 1a. Submitted data is incomplete:
 1a1. Insurance company requests missing information
 1a2. Claimant supplies missing information</li>
</ol>

<table>
  <tr>
    <th>Business Rule</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>BR-1. Deadline fields.</td>
    <td>Deadline start date can start from day of a request creation or later. Deadline end date can end in start date or later or be undefiend.</td>
  </tr>
<tr>
    <td>BR-1. Application fields.</td>
    <td>Each application consists of 4 fields: description of what utility service staff is asked to repair/improve; work deadline Date type period; utility service chosen from a list; work request state(new/is processing by utility service/done/closed)</td>
  </tr>
</table>

# Domain process steps in details.
## UC-5 "Process Object Issue"
### UI concept
**_Let`s visualize a scenario with its business rules in UI concept_**
### Activity diagram
**_Let`s reflect textual and visualized scenario with its business rules in activity diagram_**
### Entity-Relationship diagram
### Functional test kit
**_Let`s reflect activity and entity-relationship diagrams in functional tests_**
<table>
  <tr>
    <th>Test Name</th>
    <th>Step Name(is an action name)</th>
    <th>Possible Input</th>
    <th>Expected Output</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</table>
### Component diagram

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