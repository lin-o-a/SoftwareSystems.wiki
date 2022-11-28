# Introduction
For about 10 years I investigate how to build high-quality systems, hold my team(s) in a stressless state, and to save from hard deadlines/expensive mistakes.

With time the vision of such a successful <u>development process</u> has emerged after analysis of dozens of articles, and books about huge catastrophes (e.g. NASA lander explosion or airline software crash) and best long-live reliable XEROX or IBM systems; thinking about own experience regarding big enterprise/small systems creation and regularities of teams/partners collaboration.

This <u>development process</u> is flexible and usually set up according to system peculiarities, because almost every system is unique and should be treated/created with care to be useful for the customers.

The <u>process</u> contains a mix of Evolutional(established by R. Riordan from Microsoft Corporation 1999) and microservices ADDR lifecycles, some Agile, Plan-Driven, and SOA(incl. microservices) concepts. It consists of the waterfall and spiral lifecycles' best traits.

Let’s describe <u>it</u> in high(namely macro process) and low(namely micro process) levels of details (similar to Grady Booch but the content of levels will be distinct).

# Macro process
_(first two phases is a part of waterfall)_:

1. Preliminary analysis phase.
During this phase, we collect requirements, investigate domain theory, consult with domain experts about their future system utilization, and analyze the marketplace to provide innovative system variations.
The aim is to comprehend the system, find out its aims, aims‘ objections, and system boundaries, and agree on them with stakeholders.

2. Designing phase.
So now we have knowledge about the domain, some technology ideas, and clients' wishes.
Based on it all can be designed high-level architecture.
If to be more precise, <u>based on gathered domain knowledge</u> it is possible to describe system sub-components(parts) in textual form and UML diagrams.
Also can be defined, as a database model. <u>Based on marketplace analysis</u> for each sub-component can be chosen the most flexible heterogeneous architecture style that enables making changes to the system faster with fewer efforts.
<u>Based on domain experts' thoughts</u> we define software that covers real user wishes, rather abstract claims.
The aim is to choose, define and agree on high-level architecture that will be as fast as possible developed/evolved with small efforts.
Also important to consider system sub-components compatibility and efficiency(look at hardware resources, processor time and space possibly occupied by each sub-component, and bandwidth used in communication devices).

# Micro process
3. Development of sub-components phase.
It consists of spiral and ADDR (microservices Higginbotham) lifecycles, and Agile/Plan-driven principles.
The aim is to analyze and describe/design/implement/test/deploy the sub-components(sometimes with related sub-components).
## Development phase stages
### Analysis
* investigate sub-component domain with an analyst and domain experts
* describe processes in use-case scenarios(care about system robustness)
* if possible, then describe API methods
* discern processes‘ steps and care about their correctness(can be represented in activity diagram)
* describe using scenarios a kit of tests and ask testers to develop it according to the PO/analyst's wishes e.g. about UI
### Design
* describe(or finish the description) processes specifications with functions/their input/output data(API methods)
* devise/invent processes‘ abstractions(put database entities to ER diagram and code classes to a list), apply data/design patterns on-demand
* create a state machine diagram for abstractions with complex state change or to see how changes states during abstractions interactions
* connect processes and their abstractions to understand their interactions in details(maybe used sequence or communication diagram); apply design(incl. communication, security, etc.) patterns to create reusable and flexible connections 
* put abstractions and processes into a class diagram
* evaluate classes quality according to 5 modularity criteria of Myer
* describe roles, and rights of the classes and their users, investigate security limitations; add info to class diagram on-demand
* describe unit and integration tests in a textual form
* generate from the class diagram a code skeleton

`During the analysis and design stages, we consult a lot with clients, and domain experts and continuously check market trends to produce an effective system`

### Implementation
* take API description, skeleton, and textual tests and use them to implement code with the most effective constructions, make investigations to adopt them if it is needed, and set up technologies using prototype experience
* test an increment(implemented code)
### Deployment
* deploy increment to (a) client(s)
### Post-analysis
* think about clients reaction to the increment(future possible preferences)
* think about team efficiency(what to improve in SDLC if it is needed)

# Conclusions
Here is described a variation of possible SDLC. It is important to remember that almost any client and any project are unique in their experience, viewpoints, and wishes. There is no silver bullet as Ideal SDLC. Therefore I used to adopt and mix the best practices on-demand by a situation.