# About
Here is a possible solution to an estate document management task.
The solution will be created by RUP lifecycle phases.

# Solution
## Inception phase.
In this phase, an analyst comes to me with a basic concept that was produced during talking with a client.
### Basic concept
The client wants a website where managers distributed across a country will gather information about buildings incl. invoice and other estate documents, and attach them to an activity. Activity will be like documentation of a building repair act. Also, the client wants to have the ability to search through activities and documents 

This concept I transform into a requirement list with clarification questions
### Requirements
1. To have the ability to create an activity => clarification: do users need to delete and update them? If yes, then who and why? What about rights on activity creation?
2. To have the ability to add and change documents of an activity => clarification: who has the rights to create/change a document? Should we store all the documents? What type of documents do we need to store? Does want the client to work with e-documents and convert them to some WORD extensions?
3. To have the ability to search through the documents => clarification: does the client have a technology preference? Elastic search? Default database SQL search?
4. etc.

The analyst and a client answer the questions.
Then I create a use-case diagram to summarize and clarify the requirements
### Use-case diagram with a scenario for 1 use-case


Scenario example for a document addition:
Stakeholders and interests:
Preconditions: user already logged in to the system
Main success scenario:
1. User selects to add an activity
2. System opens new activity page
3. User considering to BR1, BR2 adds information about new activity
4. User selects activity data signing
5. System creates an activity in a system.
Extensions:
5a. Web failure of any sort during activity creation:
 5a1. System reports failure to the user with advice, backs up to previous step. Data that user wrote need to be saved in a buffer or anywhere as a temporary.
 5a2. User either backs out of this use case, or tries again

BR1. Documents in new activity created by a manager can have only invoice type.
BR2. Activity date can be current date, but not earlier.

Such scenario can be transformed to a functional test-case.


