# How am I doing software products?

## Miniservices 
Earlier I worked in the monolithic paradigm, then SOA microservices, and then came to SOA miniservices - that is a balanced approach to architecture - the mix of both.

Miniservice system looks like this:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/miniservices.png"/>

**Traits.**
* Zero-trust principle of microservices helps to support loose coupling.
The absence of the zero-trust principle in miniservices helps to support a “stable intermediate form” of the microservices and develop them naturally, substitute/remove microservices on-demand and deploy to a customer as a whole unit of functionality, rather than scattered sometimes unrelated pieces of a process.
* The hierarchy of microservices and miniservices is comprehended faster because of clear and natural relationships.
A shared database that is an anti-pattern for microservices is a GOOD pattern for miniservice because helps to implement a holistic unit of functionality that can be used effectively as an independent(self-contained) service. Such independent service covers the whole customer requirement or its rational(considering domain) part that can be connected with other self-contained services to provide developers with a comprehensive WebAPI without redundant management of incomprehensible microservices.
* The Event Sourcing pattern of microservices helps to exchange miniservices states without direct cooperation thus without high coupling.
API Gateway to provide e.g. protection from SQL injections.

## Monolithic architecture:
<p>Clarification: it is a type of architecture that helps to design/implement independent self-contain systems.</p>
<p>What’s the problem with it? Chaotic complexity drastically decreases code readability, modifiability, and reliability. What are the causes of chaotic complexity and how to prevent its appearance(or how to re-engineer)?</p>
<table>
  <tr>
    <th>Cause</th>
    <th>Solution</th>
  </tr>
  <tr>
    <td>System is divided into components, components on classes not according to the domain knowledge(DDD), therefore with time system structure becomes more confused, thus it becomes harder to introduce changes</td>
    <td>To use DDD, describe the natural hierarchy of processes, and entities and according to this hierarchy divide system into components, components on classes, and classes on definite code constructions that describe a class state and functions</td>
  </tr>
  <tr>
    <td>Components and classes have a high logical and physical coupling, therefore changes to one component/class imply changes to the other(i.e. code has rigidity, fragility, viscosity design smells). Important, the low coupling is a monolithic approach, not a high one.</td>
    <td>To remove logical coupling we apply DDD, polymorphism, interfaces, etc. To remove physical - SOA(miniservice/microservice architecture) that establish a division of a system on physical services</td>
  </tr>
  <tr>
    <td>Data exchange between our and integrated(some distributed system that is made by far located team) systems is unreliable</td>
    <td>Usually monolithic systems use CORBA/DCOM. These technologies are great but for teams that communicate a lot. If teams are located far away from each other and has a weak communication, then we can apply SOA and RPC, messaging technology(MOM) between its services</td>
  </tr>
  <tr>
    <td>Systems/their components should be written in the same platform/language/etc. Thus to connect with other systems there is a need to find one that is coded using the same tech stack.</td>
    <td>Again, by applying to monolithic system SOA, RPC/messaging we are able to connect(integrate one system with another) systems/components coded using different technologies(platforms, OS, languages, etc.)</td>
  </tr>
  <tr>
    <td>Absent or too deep class inheritance tree</td>
    <td>Using DDD and SOA helps to understand if the inheritance is/isn’t needed</td>
  </tr>
</table>

A monolithic system looks like this one:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/monolithic.png"/>

### Conclusions about the monolithic approach
The best system is a balanced solution by using:
* techniques applied usually to build a high-quality monolith(DDD, RDD, low coupling and high cohesion, inheritance adopted according to DDD, polymorphism, etc.)
* SOA to a whole system division
* appropriate communication way(File Transfer, messaging, etc.) depending on aims/teams organization
* DDD to describe/code system.

## Microservice architecture:
This architecture is diametrically opposite to monolithic, therefore we can take some of its best traits, and mix them with monolithic traits to create a balanced solution
<table>
  <tr>
    <th>Problem</th>
    <th>Useful trait</th>
  </tr>
  <tr>
    <td>It is hard to comprehend because microservice systems consist of too many parts in contrast to monolithic systems that consist of a too small amount of parts </td>
    <td>This division principle can be used to divide a system into microservices and miniservices(which unite microservices) that will be easier to comprehend, than thousand of unrelated microservices. By the way, Higginbotham calls miniservice architecture a cell-based, this type of architecture is used by Uber company</td>
  </tr>
  <tr>
    <td>It is insecure, use time on messaging instead of fast direct “talk” between services on-demand(look at “Enterprise integration pattern” of Hohpe)</td>
    <td>Messaging is effective in some cases e.g. we need to integrate remote systems and need reliable and asynchronous communication. In some other cases, we can use synchronous RPC or File Transfer</td>
  </tr>
  <tr>
    <td>Has a problem with operational complexity because each service is deployed independently, coordinating operations across a path of services is often difficult. Additionally, multiple services may be involved in fulfilling a request, so root cause analysis can be impossible with traditional monitoring tools </td>
    <td>The same, messaging is expensive but provides systems with reliability, so every system needs an analysis to understand is messaging if worth it</td>
  </tr>
</table>

`* has a problem with operational complexity because each service is deployed independently, coordinating operations across a path of services is often difficult. Additionally, multiple services may be involved in fulfilling a request, so root cause analysis can be impossible with traditional monitoring tools;
`* has limited environmental control`;
`* security threats.`
`Independent microservices are standalone applications that have to communicate with each other. If the infrastructure layers that facilitate resource sharing across services are poorly configured, the result is a suboptimal application with a slow response time. `
`* open Source and Third-Party Code Vulnerabilities”`
``For a whole description, please visit https://www.kiuwan.com/overcoming-microservices-architecture-risks/`

The microservice system looks like this:
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/microservices.png"/>

### Conclusions about the microservice approach
* Cons: in hard to comprehend and manage the same as monolithic. Has too low coupling instead balanced and the same with cohesion - it is low instead to be balanced.
* Pros: faster to deploy and share the microservices with clients; faster to create logically and physically separated services that in some situations are easier to change without severe consequences for other(related) services.

## Miniservices reasoning
Miniservice architecture unites the best traits of monolithic and microservices architecture styles/techniques and helps to implement a balanced solution. Such a solution is easy to understand, faster to modify/remove components, fast to deploy and integrates systems made on different technologies.
* It gives the ability to hold the stable intermediate form of the system to comprehend its structure and describe it to the next teams who want to finish the software system we do.
* Miniservice consists of microservices i.e. miniservice is like a proxy class(look at “Object-oriented analysis and design” Grady Booch) that coordinates communication of some passive objects(microservices). This is an SOA architecture that increases a system's transaction reliability.
* We can hold the relative primitives' size of microservice and miniservice to cope with domain complexity - we decide what size it has considering responsibility and its sub-responsibilities.
* Microservices (to exchange data in their miniservice) use reliable synchronous data exchange using RPC and the REST protocol.
* Each miniservice or microservie can be made by trusty design/integration/etc. patterns.
* Easier to deploy and host
