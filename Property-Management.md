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

# Requirements
**_Let`s extract requirements from the User story_**
<ol>
  <li>To have an ability to account of objects, landlords, tenants</li>
  <li>To have an ability to account of object issues(e.g. repairings, improvements)</li>
  <li>To have an ability to account (including calculations) of object payments</li>
</ol>

# Domain processes
**_Let`s describe processes that fulfill requirements._**

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/RequirementProcesses.png" width="50%" height="70%">

# Process actors
**_Let's extract processes subjects from the User story._**
<p>Comment 1. Subject - is a person or external system who takes part in a process.</p>
<p>Comment 2. I've created the list based on a talk with the analyst and the client</p>
<ol>
<li>Landlord.</li>
<li>Property manager (e.g. does an account of object).</li>
<li>Facility manager (e.g. does a request to repair/improve something or review the repair/improvement results).</li>
<li>Tenant.</li>
<li>Bank system (e.g. shares rent payment information).</li>
<li>Utility service staff (e.g. repair or improve an object or object group).</li>
<li>System administrator (e.g. adds users to PM system and manage their rights to use system processes).</li>
</ol>

# Domain processes + actors viz. Use-case diagram
**_Let's combine processes with actors and reflect the combination in a diagram._**
<p>Comment 1. Some processes were added during the diagram conducting and reading domain articles/books.</p>
<p>Comment 2. A landlord actor is absent in the diagram i.e. because does not want to use PM system, but only gets rent payment from the Bank system directly.</p>

![Use-case diagram](https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/UsecaseDiagram.png)

<p>Considering that 2 use-cases were omitted for the sake of simplicity:</p>
<ol>
<li>User Login/Logout. Potential PM system users as property manager, facility manager, tenants, utility services will be registered in a system by system administrator. Registered users will log in to the system.</li>
<li>Check Access Rights. PM system check a user rights before give an ability to access almost each use-case.</li>
</ol>

# Use-cases details viz. Scenarios
**_Let`s describe in a textual form what is going on in use-cases._**
<p>Comment 1. Connection between use-case and scenario:</p>

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/UsecaseScenario2.png" width="45%" height="30%"/>

<p>Comment 2. Main scenario can have another variations, rather then documented here. It depends on customer requirements.</p>

## Scenario 1. UC-5 "Process Object Issue"
<p><b>Primary Actor</b>: facility manager initiates the processing of repairing or improvement issue</p>
<p><b>Precondition</b>: logged in property or facility manager has registered an issue about object(s)/object group repair/infrastructure improvement(UC-4). Logged in facility manager opens new repair/improvement issue and change its status to "Processing". PM system shows utility service application list.</p>
<p><b>Main success scenario</b>:</p>
  <ol>
     <li>Facility manager adds issue information considering BR-1, BR-2, BR-3, BR-4 and including repair/improvement task(s).</li>
     <li>Facility manager sends a request with task application to a utility service staff.</li>
     <li>Utility service staff sends a positive response with an agreement to do the task(and take it to work).</li>
     <li>Utility service staff after repair/improvement is done attaches documents with results descriptions.</li>
     <li>Utility service notifies the facility manager that task is done before deadline day.</li>
     <li>Facility manager makes a review of results.</li>
     <li>Facility manager if results are OK, then close the task.</li>
     <li>Facility manager if there are no need to add other task to the issue, then closes the issue.</li>
     <li>PM system notifies the initiator(tenant or property manager) of the issue that issue is done and closed.</li>
  </ol>
  <p>Main scenario variations:</p>
  <ul>
    <li>2a. Facility manager sends the request, but it does not reach the utility service, because e.g. Internet connection was interrupted or PM system unexpectedly has closed.
      <ul>
        <li>2a1. PM system notifies Facility manager that the request wasn`t send</li>
        <li>2a1. PM system sends the request again when an Internet connection is recovered.</li>
      </ul>
    </li>
    <li>3a. Utility service staff sends a negative response on tasks doing
      <ul>
        <li>3a1. Facility manager changes utility service to another one.</li>
        <li>3a2. Facility manager repeats step 2, but with changed utility service</li>
      </ul>
    </li>
    <li>5a. Utility service staff does not notify the facility manager.
      <ul>
        <li>5a1. Facility manager sends a request about work progress.</li>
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

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/UIConcept.jpg" width="50%" height="35%">

### Activity diagram
**_Let`s decompose scenario "Process Object Issue" steps and represent them in the activity diagram_**
<p>Activity diagram has information about step(activity) sub-steps(actions) and step description of why it was executed or what conditions PM system has before the execution.</p>
<p>Comment. Remember about preconditions described in the scenario. Before Process object issue execution the facility manager opens an issue and changes it`s status to "Processing".</p>

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ProcessObjectIssueActivityDiagram.png">

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ProcessTaskActivityDiagram.png">

### Entity-Relationship diagram
**_Let`s extract from the activity diagram tangible and intangible entities that have values for PM system stakeholders(incl. actors)_**
<p>What (un)tangible things (i.e. entities that will be future database table templates) are used in PM system?</p>
<ol>
  <li>Object with information about its name, description, address... To object related (in)directly other entities</li>
  <li>Landlord of the object</li>
  <li>Tenant of the object</li>
  <li>Apartment that will be owned by a landlord and occupied by a tenant</li>
  <li>Agreement about apartment renting between a landlord and a tenant</li>
  <li>Payment information about renting, object repair or improvement, tenant debts</li>
  <li>Issue request about object tenant repair or improvement needs</li>
  <li>Issue about repair or improvement act that connected with payments. It can be a registered issue that was before requested by a tenant or newly created issue by a property/facility manager</li>
  <li>Task to a specific service in which will be reflected the progress of object repair or improvement process</li>
  <li>Utility service that will repair or improve objects</li>
</ol>
<p>Let`s reflect it in a diagram with relationships between the entities</p>
<p>Comment. Important entity as Address is added to a diagram with related City, Street entities, because addresses are used in different processes and needs no duplication considering database normalize forms I-III.</p>
<p>Other entities as Agreement type, etc. can be added dependent on a country or state rules. </p>

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ERDiagram.png">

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

# Component and sub-components list
**_Comment 1. Here will be described in details components that are essential to implement "Process object issue"._**
**_Comment 2. CRUD is a technical abbreviation to operations on data i.e. "create/read/update/delete" operations on data records from a store(e.g. database)._**
**_Comment 3. The components represent a logical division of domain processes. In a code solution they will be represented as folders. Sub-components will be represented as classes_**
<table>
  <tr>
    <th>Component Name</th>
    <th>Description</th>
    <th>Sub-components' Names</th>
  </tr>
  <tr>
    <td>ObjectManagement</td>
    <td>Object management</td>
    <td>ObjectRegistration</td>
  </tr>
  <tr>
    <td>PropertyOwnershipManagement</td>
    <td>Work with renting agreements</td>
    <td>AgreementRegistration</td>
  </tr>
  <tr>
    <td>PropertyFacilityManagement</td>
    <td>Object repair/improvement control/operation</td>
    <td>IssueController(Register(), Get(), Save(), Delete()), IssueRegistrationService, IssueTaskService(Add(), Save(), Delete())</td>
  </tr>
  <tr>
    <td>PaymentManagement</td>
    <td>object payments(renting/repair/modernization)</td>
    <td></td>
  </tr>
</table>
  
# Technical solution
**_Let`s translate activity diagram to code_**

### Sequence diagram
**_ _**
### State diagram
### Class diagram
### Code blueprint