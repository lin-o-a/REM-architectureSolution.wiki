# User story
<p>The client wants to account for buildings and building groups' information incl. landlords and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>
<p>Comment 1: if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.</p>
<p>Comment 2: in property management, a building is called an object, thus in a system should be this term.</p>
<p>Comment 3: property manager has a right to see all tenants' rent payments, but tenants have not.</p>
<p>Comment 4: facility service we do not account for now, but considering for the future.</p>

# Functional Requirements
**_Let`s extract requirements from the User story_**
<ol>
  <li>To have an ability to account of objects, landlords, tenants</li>
  <li>To have an ability to account of object issues(e.g. repairings, improvements)</li>
  <li>To have an ability to account (including calculations) of object payments</li>
</ol>

# Package diagram
<p><b>Comment 0. </b>Package = System = C# Solution.</p>
<p><b>Comment 1. </b>This is a diagram of REM and related systems:</p>
<ol>
  <li>Core Management</li>
  <li>Code Quality Acceleration Management</li>
</ol>
<p><b>Comment 2. </b>How REM system is connected with the requirements:</p>
<ol>
  <li>Account management involves an account of buildings, landlords and tenants</li>
  <li>Maintenance management involves building(s) repairing, modernization and related activities as issue management</li>
  <li>Transaction management involves building(s) payment calculation and documentation</li>
</ol>
<p><b>Comment 3. </b>Sub-systems of the system are independent and do not communicate with each other.</p>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/PackageDiagram.png">

# Process list
**_Let`extract processes from requirements:_**
<ul>
  <li>to account buildings/landlords/tenants</li>
  <li>to repair/modernize something in buildings</li>
  <li>to account payments.</li>
</ul>

# Process details
**_Let`s delineate "to repair/modernize something in buildings" process details._**
<p>Do it by surveying our client and/or analyst:</p>
<table>
  <tr>
   <th>Question</th>
   <th>Answer</th>
  </tr>
  <tr>
   <td>What to repair?</td>
   <td>Heating system or broken floor</td>
  </tr>
  <tr>
   <td>Where to repair?</td>
   <td>In apartment(s), common room(s), whole building(s)</td>
  </tr>
  <tr>
   <td>How to repair?</td>
   <td>Not important, because it`s doing by a utility service</td>
  </tr>
  <tr>
   <td>What to find a utility service?</td>
   <td>A client(an owner of REM system) has a list of utility services with whom have active contracts. Call send message to them</td>
  </tr>
  <tr>
   <td>What to tell them?</td>
   <td>Describe an issue(what, where, what do you need to repair. Ask about implementation deadline and cost)</td>
  </tr>
  <tr>
   <td>If we agreed the issue, then what to information about agreement and the talk to save?</td>
   <td>There is a need to document an act of repair(what, who, for what cost, when...)</td>
  </tr>
  <tr>
   <td>When a utility service repairs something do we need to document repair progress?</td>
   <td>Yes, document when and for what period repairing was in progress, suspend, review states</td>
  </tr>
  <tr>
   <td>How to know that repair is done?</td>
   <td>A utility service calls, sends a message with result proof documents(textual and/or image and/or sound files) via email</td>
  </tr>
  <tr>
   <td>To document the call, to attach the documents to the issue?</td>
   <td>Yes and document that repair is done and will be reviewed</td>
  </tr>
  <tr>
   <td>How to review the result?</td>
   <td>By yourself or by assistant or by inspection of the result proofs</td>
  </tr>
  <tr>
   <td>If the review was successful, then to document that the repair was done successfully?</td>
   <td>Yes and add e-signature to the result document</td>
  </tr>
</table>

# Entity-Relationship diagram
**_Let`s extract valuable things from the survey. These things need potentially will be accounted for in a database_**
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/Entities.png">

**_Entity-Relationship diagram:_**
<p><b>Comment 0. </b>This is also called a database conceptual model</p>
<p><b>Comment 1. </b>It is made by using David Hay practices</p>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ERDiagram.png">

# Control flow
**_Let`s describe "to repair/modernize something in buildings" process steps(viz. process flow):_**
<p><b>Comment:<b> to describe the steps are used the survey, property management books/articles</p>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ActivityDiagram.png">

# Technical preferences
<ol><li>.NET 5, C#, Java, NodeJs, React</li></ol>

# Mechanism descriptions
**_Let's do class descriptions_**
## Class
### Description
### State diagram
### Unit test

## Class diagram based on class descriptions
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ClassDiagram.png">

## Sequence diagram based on activity+state+sequence+class diagrams
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ClassDiagram.png">
Java code
``
C#
``
