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
<p>The client wants to account for buildings and building groups' information incl. landlords and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>
<p>Comment 1: if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.</p>
<p>Comment 2: in property management, a building is called an object, thus in a system should be this term.</p>
<p>Comment 3: property manager has a right to see all tenants' rent payments, but tenants have not.</p>
<p>Comment 4: facility service we do not account for now, but considering for the future.</p>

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
<li>Property manager (e.g. does an account of object).</li>
<li>Facility manager (e.g. does a request to repair/improve something or review the repair/improvement results).</li>
<li>Tenant.</li>
<li>Bank system (e.g. shares rent payment information)</li>
<li>Utility service staff (e.g. repair or improve an object or object group)</li>
<li>System administrator (e.g. adds users to PM system and manage their rights to use system processes).</li>
</ol>

# Domain processes + actors viz. Use-case diagram.
**_Let`s mix processes with actors and reflect them in a diagram._**
<p><b>Comment 1</b>. Some processes were added during the diagram conducting and reading domain articles/books.</p>
<p><b>Comment 2</b>. A landlord actor is absent in the diagram i.e. because does not want to use PM system, but only gets rent payment from the Bank system directly.</p>

![Use-case diagram](https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/PMsystemUseCaseDiagram.png)

<p>Considering that 2 use-cases were omitted for the sake of simplicity:</p>
<ol>
<li>User Login/Logout. Potential PM system users as property manager, facility manager, tenants, utility services will be registered in a system by system administrator. Registered users will log in to the system.</li>
<li>Check Access Rights. PM system will check a user rights before give an ability to access each use-case, except  use-cases</li>
</ol>

# Use-case details(actions) viz. Scenarios
**_Let`s describe in a textual form what is going on in use-cases_**
## Scenario 1. UC-5 "Process Object Issue"
<p><b>Primary Actor</b>: facility manager initiates the processing of repairing or improvement issue</p>
<p><b>Precondition</b>: logged in property or facility manager has registered an issue about object(s) or object group repair or infrastructure improvement(UC-4). Logged in facility manager opens new repair/improvement issue, clicks "Process" button. PM system gives an access to utility service application list.</p>
<p><b>Main success scenario</b>:</p>
  <ol>
     <li>Facility manager adds issue information considering BR-1, BR-2, BR-3, BR-4 and including repair/improvement application(s).</li>
     <li>Facility manager saves updated issue.</li>
     <li>Facility manager sends application(s) request(s) to utility services.</li>
     <li>PM system changes the request(s) and issue statuses to "In process".</li>
     <li>PM system notifies the tenant about issue status change.</li>
     <li>Utility service staff sends a response with an agreement to repair or improve and object or object group.</li>
     <li>Utility service staff after repair/improvement is done, changes the request status to "In review".</li>
     <li>PM system sends a notification about request status change to the facility manager.</li>
     <li>Facility manager reviews repair/improvement, if it`s OK, then changes the request and issue statuses to "Done".</li>
     <li>PM system sends notifications to property manager and the tenant that the request was done.</li>
     <li>If property manager and tenant have confirmed that request was done successfully, then property manager changes the request status to "Close". 
     </li>
  </ol>
  <p>Main scenario variations:</p>
  <ul>
    <li>2a. Facility manager does not save an issue, because e.g. Internet connection was interrupted or PM system was closed
      <ul>
        <li>2a1. PM system saves automatically the issue as a draft.</li>
      </ul>
    </li>
    <li>2b. Facility manager (instead saving) cancelling changes to an issue
      <ul>
        <li>2b1. PM system closes an issue.</li>
        <li>2b2. PM system opens a request list page.</li>
      </ul>
    </li>
    <li>3a. Facility manager does not send issue requests to utility services.
      <ul>
        <li>3a1. PM system saves automatically the issue as a draft.</li>
        <li>3a2. PM system closes an issue draft.</li>
        <li>3a3. PM system opens a request list page.</li>
      </ul>
    </li>
    <li>6a. Utility service staff sends a response with a cancellation and notifies that they do not provide repair/improvement services that described in the application.
      <ul>
        <li>6a1. Facility manager changes utility service in the application to another one, then returns to step 4.</li>
      </ul>
    </li>
    <li>6b. Utility service does not responds.
      <ul>
        <li>6b1. Facility manager changes utility service in the application to another one, then return to step 4.</li>
      </ul>
    </li>

  </ul>

<table>
  <tr>
    <th>Business Rule</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>BR-1</td>
    <td>Issue consists of fields(creation date, deadlines, object/object group address, description), attachment list, task list(consists of Id, description, implementer(utility service), deadline, request status)</td>
  </tr>
  <tr>
    <td>BR-2. Attachment list</td>
    <td>Consists of 3 categories: WORD type documents(doc., xlsx), images(photos of repaired/improved things), sounds(e.g. voice notes).
  </tr>
  <tr>
    <td>BR-3. Object/Object group address</td>
    <td>Consists of object/object group city, street, number, apartment number(if needed). Format e.g. City, Street Number, apt. apartment number i.e. "Kyiv, Stritenska, 4, apt. 17".
  </tr>
  <tr>
    <td>BR-4. Deadlines</td>
    <td>Deadline start date can be equal to a request creation date or later date. Deadline end date can be equal to start date or to later or be undefiend.  
  </tr>
</table>

# Logical connections of use-case actions viz. Scenarios details
## UC-5 "Process Object Issue"
### UI concept
**_Let`s visualize a scenario in UI concept_**

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/UIConcept.jpg" width="63%" height="43%">

### Activity diagram
**_Let`s reflect textual scenario with its business rules in the activity diagram_**

### Entity-Relationship diagram
**_Let`s extract from the activity diagram tangible and intangible entities that have values for PM system stakeholders(incl. actors)_**


### Scenario functional test kit
(Black-box and white-box tests)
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

# Component diagram
**_Let`s categorize domain processes in a tree view_**
**_Let`s factorize and decompose processes into components_**

# Technical solution
**_ _**
## Component name
### Sequence diagram
**_ _**
### State diagram
### Class diagram
### Code blueprint