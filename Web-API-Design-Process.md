1. Get Requirements, concept, UI, and brief process description
Functional requirement:
To have the ability to account for the building(s) issues(e.g. repairings, improvements)
To have the ability to account for the building issues changes.

2. Domain module graph
Analyze the domain.
Create the graph to understand:
- if to add a new service (where to put the process) or integrate the process into the existing service;
- what minimal and maximum meaningful services can be provided to the clients;
- how services will evolve horizontally and vertically.
<IMAGE WITH GRAPH>

<choose business process module to develop>
4. Business process
Describe the scenario, business rules, and tests
**_First, create a scenario for "(1) describe an issue", then transform to E2E test:_**
<table>
  <tr>
    <th>Successful scenario</th>
    <th>UI test (essentials)</th>
  </tr>
  <tr>
    <td>
      <ol>
         <li>Manager adds issue name considering BR1</li>
         <li>Manager adds issue description considering BR2</li>
         <li>Manager adds issue deadline range considering BR3</li>
         <li>Manager attaches issue documents</li>
         <li>Manager adds a comment about an issue</li>
         <li>Manager saves described issue</li>
      </ol></td>
    <td>
      <ol>
         <li>Given open IssueCreation page</li>
         <li>When Manager enter Name according to BR1, Description(BR2), Deadline(BR3), attach document(s)(BR4)</li>
         <li>And Manager click Save button</li>
         <li>Then Manager should see message {SuccessullIssueCreation}</li>
      </ol></td>
  </tr>
  <tr>
    <td>Extension point: User didn`t write name or description, thus fields are empty</td>
    <td>
       <ol>
         <li>Given open IssueCreation page</li>
         <li>When Manager enter Deadline(BR3), attach document(s)(BR4)</li>
         <li>And Manager click Save button</li>
         <li>Then Manager should see message {AbsentIssueValues}</li>
      </ol></td>
  </tr>
</table>

<table>
  <tr>
    <th>Business Rule</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>BR1</td>
    <td>Name is longer, then 4 symbols</td>
  </tr>
  <tr>
    <td>BR2</td>
    <td>Description has 2 or more words</td>
  </tr>
  <tr>
    <td>BR3</td>
    <td>Deadline start date is equal or later, than today. Deadline end date is equal to start or later date.</td>
  </tr>
  <tr>
    <td>BR4</td>
    <td>Document is of docx/xml/jpg/mp3 type and document size is less, then 1 Gigabyte.</td>
  </tr>
</table>

**_Second, considering UX/UI tests, create unit test description._**
<p>Description of unit test for sub-process "(1) describes an issue" of process "to repair/modernize something in buildings":</p>
<ol>
  <li>Check if issue is not empty object</li>
  <li>Check if name and description are not empty and have values obeyed to BR1, BR2</li>
  <li>Check if issue was created by requesting new issue id from a database</li>
  <li>Check if issue documents were added by requesting each added document id from a database</li>
</ol>


Describe process steps:
(activity diagram, state diagrams on-demand)
EXAMPLE textual

Find entities:
IMAGE
db is relational or non-relational, ORM to use(ER, SQLite, linq2db)
+normalization
Database is rational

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