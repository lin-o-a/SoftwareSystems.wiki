Get Requirements, concept, UI, and brief process description

Extract processes from the requirements

Put each process to own domain field(domain graph)
miniservice, microservice

Create scenarios(of domain process step, from a UI point of view)
Create business rules in a table-ordered way

ER diagram, get entities, normalize

Categorize process steps around entities (to find services)
Categorize scenario steps to packages(miniservices) or to the logical hierarchy of microservices to be able to manage the structure
At once define boundaries and communication rules(reuse only infra or domain packages according to domain rules)

Let's take a category and its steps
Let's order steps and share between miniservices(API, components) with infra support services and UI/microservices and UI
Choose projects types, SOAP/REST, and security demands
Non-functional requirements for steps, network characteristics, and deployment diagram

Activity, sequences, communication, state diagram on-demand - extend scenario with business rules and new info and put to the diagram
Create a test pack from the scenarios and diagrams

Put to team epic miniservice description(microservices), function+steps domain descriptions, code classes with some functions, textual form tests 

Put to JTBD microservice and assign