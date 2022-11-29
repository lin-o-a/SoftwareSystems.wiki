_Tooltip:_
_in the solution some paragraphs are hidden. To open them, please, click to(if you are using a computer) or tap by finger(for touch screen devices) "&#128142;Click to show/hide…" text_

# User story
<p>The client wants to account for building information incl. landlords and tenants.
The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>
<details><summary>&#128142;Click to show/hide comments</summary>
<p><b>Comment 1: </b>if a tenant(not a landlord) pays for it, then the sum is included in his/her rent payment.</p>
<p><b>Comment 2: </b>in property management, a building is called an object, thus in a system should be this term.</p>
<p><b>Comment 3: </b>property manager has a right to see all tenants' rent payments, but tenants have not.</p>
<p><b>Comment 4: </b>facility service we do not account for now, but considering for the future.</p>
</details>

# Functional requirements
**_Let`s extract requirements from the User story_**
<ol>
  <li>To have the ability to account of objects(buildings), landlords, tenants</li>
  <li>To have the ability to account of object issues(e.g. repairings, improvements)</li>
  <li>To have the ability to account (including calculations) for object payments</li>
</ol>

# Description of processes

## Process list
**_Let's extract processes from the requirements_**
<ul>
  <li>to account buildings/landlords/tenants</li>
  <li>to repair/modernize something in buildings</li>
  <li>to account payments.</li>
</ul>

## Package diagram
**_Let's describe packages across which are spread the processes:_**
<ol>
  <li>Account management package involves an account of buildings, landlords and tenants incl. rental documents management</li>
  <li>Maintenance management package involves building(s) repairing, modernization and related activities as issue management</li>
  <li>Transaction management package involves building(s) payment calculation and documentation</li>
</ol>

<details><summary>&#128142;Click to show/hide comments </summary>
<p><b>Comment 0. </b>Package = System = C# Solution.</p>
<p><b>Comment 1. </b>A system is a logical unit that combines its subsystems by an idea considering a domain logic.</p>
<p><b>Comment 2. </b>This is a diagram of REM and related systems:</p>
<p><b>Comment 3. </b>What's the aim of such division?</b> Every developer works only with 1 and several related services at a time and does not need to store all the project every time.</p>
<p><b>Comment 4. </b>Sub-systems of the system are independent and do not communicate with each other, thus developers work in parallel and do not disturb each other.</p>
</details>

**_Let's show the package structure in a diagram (made considering General system and graph theories)_**
<p>In a diagram, except for packages with real estate domain logic(Facility, Property, Account Management packages) there are some with technical domain logic:</p>
<p>e.g. <em>File Data Management</em> that is used to convert file documents from/to different extensions or manage their storing(e.g. database) configurations; <em>Core Management</em> that consists of <em>Code Management</em> package(dependency injection mechanism) and one another <em>Security Management</em>(data encryption algorithms for authorization, sensitive user settings, etc.).</p>

<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/PackageDiagram.png"/>

## Process details survey
**_Let`s delineate the second process "to repair/modernize something in buildings" details._**
<p>Do it by surveying our client and/or analyst:</p>
<table>
  <tr>
   <th>№</th>
   <th>Question</th>
   <th>Answer</th>
  </tr>
  <tr>
   <td>1</td>
   <td>What to repair?</td>
   <td>&#x1F538; Heating system or broken floor</td>
  </tr>
  <tr>
   <td>2</td>
   <td>Where to repair?</td>
   <td>&#x1F538; In apartment(s), common room(s), whole building(s)</td>
  </tr>
  <tr>
   <td>3</td>
   <td>How to repair?</td>
   <td>Not important, because it`s doing by a &#x1F538; utility service</td>
  </tr>
  <tr>
   <td>4</td>
   <td>How to find a utility service?</td>
   <td>A client(an owner of REM system) has a &#x1F538; list of utility services with whom have active &#x1F538; contracts. &#x1F538; Call send message to them</td>
  </tr>
  <tr>
   <td>5</td>
   <td>What to tell them?</td>
   <td>Describe an &#x1F538; issue(what, where, what do you need to repair). Ask about the implementation deadline and cost</td>
  </tr>
  <tr>
   <td>6</td>
   <td>If we agreed on the issue, then what information to save? An agreement or talk information?</td>
   <td>There is a need to document an &#x1F538; agreement about repair(what, who, for what cost, when...)</td>
  </tr>
  <tr>
   <td>7</td>
   <td>When a utility service repairs something, then do we need to document a repair &#x1F538; progress?</td>
   <td>Yes, document when and for what period repairing was in progress, suspend, review states</td>
  </tr>
  <tr>
   <td>8</td>
   <td>How to know that the repair is done?</td>
   <td>&#x1F538; A utility service calls, send a message with result-proof documents(textual and/or image and/or sound files) via email</td>
  </tr>
  <tr>
   <td>9</td>
   <td>Is there a need to document the call, &#x1F538; to attach the documents to the issue?</td>
   <td>Yes and document that repair is done and will be reviewed</td>
  </tr>
  <tr>
   <td>10</td>
   <td>How to review the result?</td>
   <td>&#x1F538; By yourself or by an assistant or by inspection of the result proofs</td>
  </tr>
  <tr>
   <td>11</td>
   <td>If the review was successful, then to &#x1F538; document that the repair was done successfully?</td>
   <td>Yes and add &#x1F538; e-signature to the &#x1F538; result document</td>
  </tr>
</table>
<p><b>Comment. </b>By the symbol &#x1F538; are marked valuable things(i.e. entities) that potentially can be saved to a database</p>

## Process data that is represented in Entity-Relationship diagram
<p><b>Comment 0. </b>The entities are valuable things marked by &#x1F538; symbol in the survey.</p>
<p><b>Comment 1. </b>Look at the diagram from the right bottom corner to the left top corner</p>
<p><b>Comment 2. </b>The diagram is also called a database conceptual model of entities</p>
<p><b>Comment 3. </b>It is made based on the survey and by using David Hay practices; categorization and conceptual clustering methods</p>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ERDiagram.png"/>

**_Database normalization. NF:_**
<ul>
  <li>To satisfy 1NF all nested values are extracted to tables e.g. tasks are extracted to a table Task instead writing tasks separated by commas to Issue table Issue</li>
  <li>Each table made from described entities will have records each of which has an id to satisfy 2NF</li>
  <li>3NF is satisfied e.g. Task table does not contain File(Document) table values to be without transitive dependency among task data and file data(documents).</li>
</ul>

## Process steps
**_Let's number and name "to repair/modernize something in buildings" process steps that will be automated by the REM system:_**
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ProcessSteps.jpg">

**_Let's categorize process steps:_**
<table>
  <tr>
    <th>№</td>
    <th>Category</th>
    <th>Steps</th>
  </tr>
  <tr>
   <td>1</td>
   <td>Work with issue</td>
   <td>(1) describe an issue; (2) add issue tasks; (6) document repair progress</td>
  </tr>
  <tr>
   <td>2</td> 
   <td>Work with task</td>
   <td>(2) add issue tasks; (3) find an implementer of the task; (4) to document acts of communication about task; (5) save task communication results; (6) document repair task progress; (8) review task result documents </td>
  </tr>
  <tr>
   <td>3</td>
   <td>Work with documents</td>
   <td>(7) get and save result documents of repair task; (8) review task result documents (9) sign task result(and other) documents</td>
  </tr>
  <tr>
   <td>4</td>
   <td>Work with notifications</td>
   <td>(10) send a message to a manager about task progress or modernization or with result documents or with a clarification about task</td>
  </tr>
</table>
</details>

**_Let's transform categories to classes:_**
<details><summary>&#128142;Click to show/hide categories transformation</summary>
<table>
  <tr>
    <th>Process Category</th>
    <th>Unified Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Work with issue</td>
    <td>IssueController</td>
    <td>Control issue state/behavior e.g. create/edit/delete issue; determine if the issue is in process or suspended; get information about its tasks</td>
  </tr>
  <tr>
    <td>Work with task</td>
    <td>IssueTaskController</td>
    <td>Control task state/behavior e.g. create/edit/delete task; add task checkpoint; change assigned to a utility service task</td>
  </tr>
  <tr>
    <td>Work with documents</td>
    <td>DocumentController</td>
    <td>Control work with files of different types(textual: docs, XML; visual: jpg, png; audio: mp3, wow, etc.)</td>
  </tr>
  <tr>
    <td>Work with notifications</td>
    <td>NotificationService and CommunicationController</td>
    <td>NotificationService is a part of CommunicationController. First - controls notifications to issue or task e.g. send a notification to participants of a process. The latter(CommunicationController) is used to choose what system will be used to send messages</td>
  </tr>
</table>
</details>

**_Let's transform steps into class functions:_**
<details><summary>&#128142;Click to show/hide steps transformation</summary>
<p><b>Comment 0. </b>Function Name is written in a form of "ClassName=>FunctionName()".</p>
<p><b>Comment 1. </b>A step can be made up of several functions, then in the Function Name column will be written several names separated by " / " symbols e.g. step "(1) describe an issue", the unified name "CreateIssue()/ChangeIssue".</p>
<p><b>Comment 2. </b>A step can be named differently in classes. Such names are separated by commas.</p>

<table>
  <tr>
    <th>Step Name</th>
    <th>ClassName=>FunctionName()</th>
  </tr>
  <tr>
    <td>(1) describe an issue</td>
    <td>Made up of IssueController=>Create() and IssueController=>Change()</td>
  </tr>
  <tr>
    <td>(2) add issue tasks</td>
    <td>Described in IssueController=>CreateTask() and IssueTaskController=>Create()</td>
  </tr>
  <tr>
    <td>(3) find an implementer of the task</td>
    <td>IssueController=>FindUtilityService()</td>
  </tr>
  <tr>
    <td>(4) to document acts of communication about task</td>
    <td>TaskController=>TaskCheckPointService=>Create()</td>
  </tr>
  <tr>
    <td>(5) save task communication results</td>
    <td>IssueTaskController=>AddResult()</td>
  </tr>
  <tr>
    <td>(6) to document repair task progress</td>
    <td>Described in IssueController=>IssueStateController=>Change() and TaskController=>TaskStateController=>Change() and TaskController=>TaskCheckPointService=>Create()</td>
    <td></td>
  </tr>
  <tr>
    <td>(7) get and save result documents of repair task</td>
    <td>Made up of DocumentController=>Add() and DocumentController=>Change()</td>
  </tr>
  <tr>
    <td>(8) review task result documents</td>
    <td>DocumentController=>Open()</td>
  </tr>
  <tr>
    <td>(9) sign task result(and other) documents</td>
    <td>DocumentController=>Sign()</td>
  </tr>
  <tr>
    <td>(10) send message</td>
    <td>Made up of NotificationService=>CreateRequest() and NotificationService=>SendRequest()</td>
  </tr>
</table>
</details>

# Technical preferences
<p>REM system should be written using</p>
<ul><li>.NET 5, C#/Java, JS, NodeJs, React(microfrontend), Cucumber(E2E tests), Jasmine(JS tests)</li></ul>

# Code
**Solution is created mostly using a monolithic architecture with SOA but has examples of how to do the solution using miniservices(a balanced mix of monolithic architecture and microservices(SOA i.e. service-oriented architecture variant)).**
**Both variants are flexible and effective if they are developed and maintained considering corresponding architecture variant rules.**

**_Let's sequentially transform described before "to repair/modernize something in buildings" process to code._**
**_Above were described packages and their internal structure(classes and their functions). Let's represent components of <em>Issue Management</em> of <em>Real Estate Management</em> package in a Component diagram_**
## Component diagram
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ComponentDiagram.png" />

## Class structure
**_Let's represent <em>Issue Management</em> and a related <em>Account Management(with Document Management inside it)</em> components' classes and functions in a Class diagram._**
**Monolithic variant**
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ClassDiagram.png" />

**Miniservice variant**
<details><summary>&#128142;Click to show/hide miniservice diagram</summary>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/MiniserviceClassDiagram.png"/>
</details>

<p><b>Comment 1. </b>From Class diagram was generated C# code structure(and moved to a visual studio .NET 5 project) that will be used later.</p>
<p><b>Comment 2. </b>Communication and Notification services now are not in the structure to remove a redundant complexity.</p>
<p><b>Comment 3. </b>DocumentController can be made with E. Gamma Strategy pattern to choose with what type of document will be working </p>

## Flexibility details
<table>
  <tr>
    <th>№</th>
    <th>Question</th>
    <th>Answer</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Why functionality is spread across packages?</td>
    <td>Each package is a subset of independent functionality. Hence it can be reused in other systems by importing the package and related Database, DI packages. They are encapsulated logically and physically by modifiers e.g. internal or protected, etc.</td>
  </tr>
  <tr>
    <td>2</td>
    <td>What is a controller class?</td>
    <td>It is a class with an action order of a process. Each action is usually defined by a call to a service that implements the action</td>
  </tr>
  <tr>
    <td>3</td>
    <td>What are controller classes for?</td>
    <td>For accelerating REM system flexibility. It is easy to change the action order or substitute it at all. Also, the services that are called from a controller can be changed independently and do not influence controller action order</td>
  </tr>
  <tr>
    <td>4</td>
    <td>How to reuse services from one package in another?</td>
    <td>Via controller class. A controller class is like a manager of a department who can find and connect his/her people with another department service to do some job</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Why we do not extract each class function to a separate service? Such service could be reused in other components or packages</td>
    <td>It would be reused not efficiently: 1. code will be messed up and hard to manage, because of too many general functions, functions' mixed domain purposes, code viscous changes(one of Design smells) 3. Will be more files and classes, therefore the code will be hard to read, then to change</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Why interfaces?</td>
    <td>Because of SOLID principles obeying, General system theory rules adoption, etc.</td>
  </tr>
</table>

## Implementation details
<p>Let's describe a way in which we will get code for a part of the "to repair/modernize something in buildings" process.
Consider that to repair something REM system manager needs to "(1) describe an issue", so let's create a code for this step.</p>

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
    <td>Name is longer than 4 symbols</td>
  </tr>
  <tr>
    <td>BR2</td>
    <td>Description has 2 or more words</td>
  </tr>
  <tr>
    <td>BR3</td>
    <td>Deadline start date is equal to or later than today. The deadline end date is equal to the start or later date.</td>
  </tr>
  <tr>
    <td>BR4</td>
    <td>Document is of docx/XML/jpg/mp3 type and document size is less, than 1 Gigabyte.</td>
  </tr>
</table>

**_Second, considering UX/UI tests, create a unit test description._**
<p>Description of unit test for sub-process "(1) describes an issue" of process "to repair/modernize something in buildings":</p>
<ol>
  <li>Check if the issue is not an empty object</li>
  <li>Check if the name and description are not empty and have values obeyed to BR1, BR2</li>
  <li>Check if the issue was created by requesting a new issue id from a database</li>
  <li>Check if issue documents were added by requesting each added document id from a database</li>
</ol>

**_Third, put unit test description to project structure that was generated from Class diagram_**
<details><summary>&#128142;Click to show/hide comments </summary>
<p><b>Comment 1. </b>In this project is used TDD to create an REM system because it helps to capture a clear vision of domain processes and their implementation(i.e. code)</p>
<p><b>Comment 2. </b>In some cases I translate unit test descriptions to pseudo-code and put it to project</p>
<p><b>Comment 3. </b>Or implement essential code in a project by myself and other is finished by a developer</p>
<p><b>Comment 4. </b>You can found code in architectureSolution1 root</p>
</details>
Example of what a developer gets to transform to code(with possible code constructions and descriptions)
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/IssueControllerCodeExample.png" />