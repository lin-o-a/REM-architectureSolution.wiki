# User story
<p>The client wants to account for buildings and building groups' information incl. landlords and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>
<details><summary>&#x1F4D8;Click to show/hide comments </summary>
<p>Comment 1: if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.</p>
<p>Comment 2: in property management, a building is called an object, thus in a system should be this term.</p>
<p>Comment 3: property manager has a right to see all tenants' rent payments, but tenants have not.</p>
<p>Comment 4: facility service we do not account for now, but considering for the future.</p>
</details>

# Functional Requirements
**_Let`s extract requirements from the User story_**
<ol>
  <li>To have an ability to account of objects, landlords, tenants</li>
  <li>To have an ability to account of object issues(e.g. repairings, improvements)</li>
  <li>To have an ability to account (including calculations) of object payments</li>
</ol>


# Process list
**_Let`extract processes from requirements:_**
<ul>
  <li>to account buildings/landlords/tenants</li>
  <li>to repair/modernize something in buildings</li>
  <li>to account payments.</li>
</ul>

# Package diagram
<details><summary>&#x1F4D8;Click to show/hide comments </summary>
<p><b>Comment 0. </b>Package = System = C# Solution.</p>
<p><b>Comment 1. </b>This is a diagram of REM and related systems:</p>
<ol>
  <li>Core Management</li>
  <li>Code Quality Acceleration Management</li>
</ol>
<p><b>Comment 2. </b>How REM system is connected with the requirement processes:</p>
<ol>
  <li>Account management involves an account of buildings, landlords and tenants</li>
  <li>Maintenance management involves building(s) repairing, modernization and related activities as issue management</li>
  <li>Transaction management involves building(s) payment calculation and documentation</li>
</ol>
<p><b>Comment 3. </b>Sub-systems of the system are independent and do not communicate with each other.</p>
</details>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/PackageDiagram.png">

# Process details survey
**_Let`s delineate "to repair/modernize something in buildings" process details._**
<p>Do it by surveying our client and/or analyst:</p>
<table>
  <tr>
   <th>Question</th>
   <th>Answer</th>
  </tr>
  <tr>
   <td>What to repair?</td>
   <td>&#x1F538; Heating system or broken floor</td>
  </tr>
  <tr>
   <td>Where to repair?</td>
   <td>&#x1F538; In apartment(s), common room(s), whole building(s)</td>
  </tr>
  <tr>
   <td>How to repair?</td>
   <td>Not important, because it`s doing by a &#x1F538; utility service</td>
  </tr>
  <tr>
   <td>What to find a utility service?</td>
   <td>A client(an owner of REM system) has a &#x1F538; list of utility services with whom have active &#x1F538; contracts. &#x1F538; Call send message to them</td>
  </tr>
  <tr>
   <td>What to tell them?</td>
   <td>Describe an &#x1F538; issue(what, where, what do you need to repair). Ask about implementation deadline and cost</td>
  </tr>
  <tr>
   <td>If we agreed the issue, then what information to save? An agreement or talk information?</td>
   <td>There is a need to document an &#x1F538; agreement about repair(what, who, for what cost, when...)</td>
  </tr>
  <tr>
   <td>When a utility service repairs something do we need to document repair &#x1F538; progress?</td>
   <td>Yes, document when and for what period repairing was in progress, suspend, review states</td>
  </tr>
  <tr>
   <td>How to know that repair is done?</td>
   <td>&#x1F538; A utility service calls, sends a message with result proof documents(textual and/or image and/or sound files) via email</td>
  </tr>
  <tr>
   <td>To document the call, &#x1F538; to attach the documents to the issue?</td>
   <td>Yes and document that repair is done and will be reviewed</td>
  </tr>
  <tr>
   <td>How to review the result?</td>
   <td>&#x1F538; By yourself or by assistant or by inspection of the result proofs</td>
  </tr>
  <tr>
   <td>If the review was successful, then to &#x1F538; document that the repair was done successfully?</td>
   <td>Yes and add &#x1F538; e-signature to the &#x1F538; result document</td>
  </tr>
</table>
<p><b>Comment. </b>By the symbol &#x1F538; is marked valuable things(i.e. entities) that potentially can be saved to a database</p>

# Entity-Relationship diagram
**_Let`s extract entities from the survey and represent in a diagram._**
<p><b>Comment 0. </b>The entities are valuable things marked by &#x1F538; symbol. These things potentially will be accounted for in a database</p>
<p><b>Comment 1. </b>Look to diagram from the right bottom corner to the left top corner</p>
<p><b>Comment 2. </b>The diagram is also called a database conceptual model of entities</p>
<p><b>Comment 3. </b>It is made based on the survey and by using David Hay practices</p>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ERDiagram.png">
<p>Database normalization. NF: </p>
<ul>
  <li>To satisy 1NF all nested values are extracted to tables e.g. tasks are extracted to a table Task instead writing tasks separated by commas to Issue table Issue</li>
  <li>Each entity record will have an id to satify 2NF</li>
  <li>3NF is satisfied e.g. Task table does not contain File table values to be without transitive dependency among task data and file data</li>
</ul>

# Process Steps
**_Let's number and name "to repair/modernize something in buildings" process steps that will be automated by REM system:_**
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ProcessSteps.jpg">

**_Let's categorize process steps:_**
<table>
  <tr>
    <th>Category</th>
    <th>Steps</th>
  </tr>
  <tr>
    <td>Work with issue</td>
    <td>(1) describe an issue; (2) add issue tasks; (6) document repair progress</td>
  </tr>
  <tr>
    <td>Work with task</td>
    <td>(2) add issue tasks; (3) find an implementer of the task; (4) document acts of communication about task; (5) save task communication results; (6) document repair task progress; (7) get and save result documents of repair task; (8) review task result documents (9) sign task result(and other) documents</td>
  </tr>
  <tr>
    <td>Work with documents</td>
    <td>(7) get and save result documents of repair task; (8) review task result documents (9) sign task result(and other) documents</td>
  </tr>
  <tr>
    <td>Work with notifications</td>
    <td>(7) send message to a manager about task progress or modernization or with result documents or with a clarification about task</td>
  </tr>
</table>

# Technical preferences
<ol><li>.NET 5, C#, Java, NodeJs, React</li></ol>

# Mechanism descriptions
## Let's sequentially transform "to repair/modernize something in buildings" process steps to code.
<p><b>First, let's transform categories to classes:</b></p>
<table>
  <tr>
    <th>Process Category</th>
    <th>Unified Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Work with issue</td>
    <td>IssueController</td>
    <td>Control issue state/behavior e.g. create/edit/delete issue; determine if issue is in process or suspended; get information about its tasks</td>
  </tr>
  <tr>
    <td>Work with task</td>
    <td>IssueTaskController</td>
    <td>Control task state/behavior e.g. create/edit/delete task; add task check point; change assigned to a utility service task</td>
  </tr>
  <tr>
    <td>Work with documents</td>
    <td>FileController</td>
    <td>Control work with files of different types(textual: docs, xml; visual: jpg, png; audio: mp3, wow, etc.) e.g. </td>
  </tr>
  <tr>
    <td>Work with notifications</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
</table>

<p><b>Second, let's transform steps to a class functions or classes:</b></p>
<p><b>Comment 0: </b>A step can be made up of several functions, then in Unified Name column will be written several names separated by "/" symbol e.g. step "(1) describe an issue", unified name "CreateIssue()/ChangeIssue".</p>
<p><b>Comment 1: </b>A step can be named differently in different classes in a form "FunctionName() in ClassName" e.g. step "(1) describe an issue", unified name "Create() in IssueController".</p>
<table>
  <tr>
    <th>Step Name</th>
    <th>Class or Function</th>
    <th>Unified Name</th>
    <th>Class Description</th>
  </tr>
  <tr>
    <td>(1) describe an issue</td>
    <td>F</td>
    <td>CreateIssue and ChangeIssue</td>
    <td>Control issue state/behavior e.g. create/edit/delete issue; determine if issue is in process or suspended; get information about its tasks</td>
  </tr>
  <tr>
    <td>(2) add issue tasks</td>
    <td>F</td>
    <td>CreateTask() or Create()</td>
    <td></td>
  </tr>
  <tr>
    <td>(3) find an implementer of the task</td>
    <td>F</td>
    <td>FileController</td>
    <td>Control work with files of different types(textual: docs, xml; visual: jpg, png; audio: mp3, wow, etc.) e.g. </td>
  </tr>
  <tr>
    <td>(4) document acts of communication about task</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
  <tr>
    <td>(5) save task communication results</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
  <tr>
    <td>(6) document repair task progress</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
  <tr>
    <td>(7) get and save result documents of repair task</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
  <tr>
    <td>(8) review task result documents</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
  <tr>
    <td>(9) sign task result(and other) documents</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
  <tr>
    <td>(10) send message</td>
    <td>F</td>
    <td>NotificationController(possibly will be changed later)</td>
    <td>Control work with notifications to issue or task e.g. send a notification to participants of a process</td>
  </tr>
</table>

<p><b>Third, let's unite transformed categories and steps to get a class structure:</b></p>
**_Class diagram_**

### Unit test

Java code
``
C#
``
