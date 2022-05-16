An example. The aim is to shothe w that my solutions are precise and structured. it gives good results.
Architecture solution for an estate domain with comments and clarifications.

Basic team members: analyst, architect, developers, testers
Development lifecycle: RUP (Rational Unified Process) Agile method.
**Stages of the RUP**:
Inception, Elaboration, Construction, Transition.

So, let`s go stage by stage:

1. Inception
The aim: is to describe what should be done, to understand if it`s valuable/feasible and if it needs to be decomposed to several systems instead one.

An analyst talks with a customer then come to me with a preliminary concept:
Concept

I ask clarifying questions about the requirements, technological stack.

Then propose changes to the concept.

When we agreed on a concept then the analyst goes to approve the concept with the customer. 
Also, the analyst can ask me to assist in approving and talking with the customer together.

2. Elaboration.
The aim is to describe and approve that is how to implement the system incl. how much time it can take.
* Use-case view
I take the concept and create a use-case model to document high-level details and prepare functionality test cases.
Use-case model with scenarios.

Approve it with the analyst.
Create a basic test kit.
Test kit.

Comment. The model has information only about the customer domain(i.e. independent of technical details), therefore will be used by all stakeholders in the future to talk about system modifications.

* Design view.
Let`s convert use-cases to components to get a preliminary services list.
Component diagram

Each component is a potential service viz. subsystem.
Each subsystem has its own requirements and is logically(later physically in a code) separated from others.
Common components we will put to a core level of the system.

Comment. Begin to create an entity-relationship diagram.

Now let`s take the component that is most in-demand and describe its details.
* Activity view
Now let`s dive into component details and describe what`s happening in each of them.

Now we have an active order for the component.
Comment. Continue to develop the entity-relationship diagram.

* Interaction view.
As we already have an action order, then now there is a need to understand who initiates which action.
For that let`s take an activity, entity-relationship diagrams, and produce a sequence diagram.

* State machine view
Now can be devised each entity state changes

* Structural view
Now based on previously described diagrams let`s describe functions, variables and unit-tests.

Now let`s to design a class diagram.
Metrics.
Evaluate.
3. Construction.
The aim is to implement an architecture solution.
Primarily we talk about solutions that developers implement. Each developer get its subsystem her/him needs to implement.
With each of them we talk about low-level code details.
Developer consult about code constructs efficiency, we approve their implementation plan and they implement the solution.
Then I talk with testers and give to them a basic test kit that was approved with the analyst.
Testers need to fulfill test kit with auxiliary rare or specific cases.
E.g.
4. Transition.
After developers implemented approved architecture solution I review the code and product to understand if we get the product we need. Approve it.
Then developers ask testers to check their implementation. Testers should approve.
And then the product is delivered to the customer.
