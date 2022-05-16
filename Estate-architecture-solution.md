An example. The aim is to show that my solutions are precise and structured. it gives good results.
Architecture solution for an estate domain with comments and clarifications.

Basic team members: analyst, architect, developers, testers
Development lifecycle: RUP (Rational Unified Process) Agile method.
**Stages of the RUP**:
Inception, Elaboration, Construction, Transition.

So, let`s go stage by stage:

1. Inception
An analyst talks with a customer then come to me with a preliminary concept:
Concept

I ask clarifying questions about the requirements

Then propose changes to the concept.

When we agreed on a concept then the analyst goes to approve the concept with the customer. 
Also, the analyst can ask me to assist in approving and talking with the customer together.

2. Elaboration (design architecture framework)
In this stage, we describe a system from several points of view to have a precise description of what needs to be done and how much time it takes. 
* Use-case view
I take the concept and create a use-case model to document high-level details and prepare functionality test cases.
Use-case model with scenarios.

Approve it with the analyst.
Comment. The model will be used in the future to talk about modifications to the system.
It has only domain logic description and it can be used by anybody who has expertise in it(any stakeholders, analysts, testers, documentation writers, managers, etc.).
* Design view.
Let`s convert use-cases to components to get a preliminary component diagram.
Component diagram

Each component is a potential service viz. subsystem.
Each subsystem has its own requirements and is logically(later physically in a code) separated from others.
Common components we will put to a core level of the system.

Comment. Begin to create entity-relationship diagram.
* Activity view
Now let`s dive into component details and describe what`s happening in each of them.

Comment. Continue to develop the entity-relationship diagram.
* State machine view.
As we already have action order, so now we need to find 

