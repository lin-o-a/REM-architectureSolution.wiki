# Functional Requirements
**_Let`s extract requirements from the User story_**
<ol>
  <li>To have an ability to account of objects, landlords, tenants</li>
  <li>To have an ability to account of object issues(e.g. repairings, improvements)</li>
  <li>To have an ability to account (including calculations) of object payments</li>
</ol>

# Component diagram
<ol>
  <li>Account management involves an account of buildings, landlords and tenants</li>
  <li>Maintenance management involves building(s) repairing, modernization and related activities as issue management</li>
  <li>Transaction management involves building(s) payment calculation and documentation</li>
</ol>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ComponentDiagram.png">

# Component layers
**_Show components` groups boundaries, data and control flows_**
<ol>This is a blackboard software system architecture style
  <li>Logic => (Domain & Technical) & Core</li>
  <li>Middleware => Database Frameworks, Cloud storage</li>
  <li>Data</li>
</ol>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/ComponentLayerDiagram.png">

# Process list
**_Let`extract processes from requirements:_**
<p>to account buildings/landlords/tenants, to repair/modernize something in buildings, to account payments.</p>

# Process details
**_Let`s delineate "to repair/modernize something in buildings" process details._**
<p>Do it by surveying our client and/or analyst:</p>
<table>
  <tr>
   <th>Question</th>
   <th>Answer</th>
  </tr>
  <tr>
   <td></td>
   <td></td>
  </tr>
</table>

# Entity-Relationship diagram
**_Let`s extract valuable things from the survey. These things need potentially will be accounted for in a database_**
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagrams/Entities.png">

**_Entity-Relationship diagram:_**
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
