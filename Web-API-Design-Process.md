1. Get Requirements, concept, UI, and brief process description
Functional requirement:
To have the ability to account for the building(s) issues(e.g. repairings, improvements)

2. Processes
Extract processes from the requirements:
to repair/modernize something in buildings

3. Domain module graph
Create the graph to understand:
- if to add a new service (where to put the process) or integrate the process into the existing service;
- what minimal and maximum meaningful services can be provided to the clients;
- how services will evolve horizontally and vertically.
<IMAGE WITH GRAPH>

<choose business process module to develop>
4. Business process
Describe the scenario, business rules, and tests

Describe process steps:
(activity diagram, state diagrams on-demand)
EXAMPLE textual

Find entities:
IMAGE
db is relational or non-relational, ORM to use(ER, SQLite, linq2db)
+normalization

Unite entities and process steps => API with functions+descriptions
deployment diagram, SOAP/REST, network performance, data size, abstraction quality, extendability/evolvability, 
Raygun/Sentry or Logger(monitoring tools), SonarQube(for styles)
API
WSDL, OpenAPI(Swagger)

Create service graph
Of miniservices and their microservices or just microservices
GRAPH 2
Create service algorithm to understand the process
(add details to activity diagram)

Separate between classes(choose patterns) and functions

Create class diagram(comm, seq, state on-demand)
DIAGRAM

Convert each to code(Visual Paradigm)
CODE

Create JTBDs for each microservice, put a description for each service with code, process description
JTBD example