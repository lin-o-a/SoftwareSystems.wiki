<p>It is an example of a Web API design process that is usual for me</p>

# Use-case
<p>Get a use-case from a PO or analyst, for e.g.:</p>
<p>to account for the building(s) repair/modernization acts</p>

## Use-case description
<p>Get a use-case description from a PO or analyst:</p>
<p>The client wants to account for building(s) information incl. landlords and tenants. The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>

## Use-case scenario
<p>Create a detailed scenario:</p>
<p>Detailed and structured use-case description</p>
<table>
  <tr>
    <th>Successful scenario</th>
  </tr>
  <tr>
    <td>
      <ol>
         <li>Manager adds act name considering BR1</li>
         <li>Manager adds act description considering BR2</li>
         <li>Manager adds act deadline range considering BR3</li>
         <li>Manager attaches act documents</li>
         <li>Manager adds a comment about an act</li>
         <li>Manager saves described act</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td>Extension point: User didn`t write name or description, thus fields are empty</td>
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
    <td>BR3</td>
    <td>Deadline start date is equal to or later than today.</td>
  </tr>
  <tr>
    <td>BR4</td>
    <td>Document is of Docx/XML/jpg/mp3 type and document size is less than 1 Gigabyte.</td>
  </tr>
</table>

# Use-case research
<p>Find more information to check the scenario sufficiency, and add insufficient information.</p>
<p>Do it by surveying our clients, analyst, and analysis of reliable domain sources:</p>
<details><summary>&#128142;Click to show/hide research example</summary>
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
   <td>Describe an &#x1F538; act(what, where, what do you need to repair). Ask about the implementation deadline and cost</td>
  </tr>
  <tr>
   <td>6</td>
   <td>If we agreed on the act, then what information to save? An agreement or talk information?</td>
   <td>There is a need to document an &#x1F538; agreement about repair(what, who, for what cost and in what currency, when...)</td>
  </tr>
</table>
</details>

# Entities
<p>Find resources by looking through the research. Some nouns are entities (marked by &#x1F538; symbol)</p>
<img src="https://github.com/lin-o-a/architectureSolution1/blob/main/Diagramm/ERDiagram.png"/>

**_Database normalization. NF:_**
<ul>
  <li>To satisfy 1NF all nested values are extracted to tables e.g. tasks are extracted to a table Task instead writing tasks separated by commas to Issue table Issue</li>
  <li>Each table made from described entities will have records each of which has an id to satisfy 2NF</li>
  <li>3NF is satisfied e.g. Task table does not contain File(Document) table values to be without transitive dependency among task data and file data(documents).</li>
</ul>

# Digital capabilities
<table>
  <tr>
    <th>Capability</th>
    <th>Activity</th>
    <th>Activity Step</th>
    <th>Participant(s)</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Document an act</td>
    <td>Execute task</td>
    <td>Add task</td>
    <td>Property or facility manager</td>
    <td>Describe a repair/modernization issue</td>
  </tr>
  <tr>
    <td>Document an act</td>
    <td>Execute task</td>
    <td>Start task</td>
    <td>Utility servicce</td>
    <td>Utily service manager take a task on process</td>
  </tr>
  <tr>
    <td>Document an act</td>
    <td>Execute task</td>
    <td>Document progress</td>
    <td>Property or facility manager or utility service</td>
    <td>Change task details</td>
  </tr>
 </table>

# Activity details
<p>Activity, state, communication, modify ER, deployment, object lifetime for dependency injection diagrams on-demand. Decide on which tiers to distribute the system.</p>
<img src="https://github.com/lin-o-a/SoftwareSystems/blob/main/FC8EEF1D-B983-4905-8DB0-A1D0631DF0B6.jpeg" />

# Web API description
<table>
 <tr>
  <th>Operation Name</th>
  <th>Description</th>
  <th>Participants</th>
  <th>Resource(s)</th>
  <th>Events</th>
  <th>Details</th>
 </tr>
 <tr>
  <td>CreateAct</td>
  <td>Create a new act for a building</td>
  <td>Property and/or Facility manager</td>
  <td>Act</td>
  <td>ActCreated</td>
  <td>synchronous</td>
 </tr>
 <tr>
  <td>AddTask</td>
  <td>Add a new task to the act of the building</td>
  <td>Property and/or Facility manager</td>
  <td>Act, Task</td>
  <td>TaskAdded</td>
  <td>synchronous</td>
 </tr>
</table>

# Choose the communication type
<p>RPC(e.g. SOAP) or messaging(e.g. REST)</p>
<p>SOAP is effective for the company's internal needs because it is less complex because has no asynchronous mechanism and is called by a standard local call mechanism. SOAP service is fast to emulate for the testing(mock by SOAPUI). SOAP is platform-independent and language-independent.
Important: as SOAP service is called as a local function, thus there is a dependency on the SOAP service interface(usual coupling between interfaces in an application). If some changes are introduced to the SOAP service, then all consumers of the SOAP service should be notified. It is comfortable if SOAP services are made in one company and it is fast to notify consumers, their needs are known, and consumers can come to ask for implementation clarification.</p>

<p>REST is effective if we need an asynchronous messaging ability, but this is the reason why it is more complex in implementation, also it has limited platform support, and needs proprietary protocols. But the same as SOAP it can be used by clients from different languages via the Internet and HTTP transport protocol.</p>

<p>Internal infrastructure services such as a database binding service or system health report service can be RPC(SOAP). Other - REST.</p>

<p>For SOAP services can be created a project of WCF type. For REST services - ASP.NET Framework Web App. For both at once - WCF.</p>

# Resources
<p>For REST let's identify the resources</p>
<table>
 <tr>
  <th colspan="2">Act</th>
 </tr>
 <tr>
  <th>Name</th>
  <th>The unique name</th>
 </tr>
 <tr>
  <td>Description</td>
  <td>The description of the building(s) damage</td>
 </tr>
</table>

# API profile
<p>For SOAP web service does not consider Resource path, HTTP method and Safety columns</p>
<table>
 <tr>
  <th>Resource path</th>
  <th>Operation name</th>
  <th>HTTP method</th>
  <th>Safety</th>
  <th>Request</th>
  <th>Response</th>
 </tr>
 <tr>
  <td>/building</td>
  <td>CreateAct()</td>
  <td>Post</td>
  <td>unsafe</td>
  <td>act, buildingId</td>
  <td>actId</td>
 </tr>
</table>

# API documentation
<p>WSDL for SOAP. OpenAPI(now a.k.a. OAS, earlier Swagger) in JSON(JS object notation) or its superset YAML, JSON is effective for data transmitting and human-readable, YAML is not and it is effective for configurations storing</p>

# Web API service and environment
## Communication of the services
<p>To communicate services can adopt messaging.
As a MOM system can be used the <b>RabbitMQ message broker</b>.
To communicate a service(client or producer) sends a message via the MOM system to a server(receiver). A message can be sent to one app(<b>Point-To-Point Pattern</b>) or to multiple(<b>Publish-Subscribe Channel</b>). The RabbitMQ is used like a message bus(pattern) to send messages.
</p>
<p>To send a message in a sync way is used <b>Polling Consumer</b>(a client is blocked till the answer). To send a message to a receiver a client: opens a channel(<b>Channel Adapter Pattern</b> covers it), defines a queue with a route key, and opens a socket(endpoint - <b>Message Gateway</b>).</p>
<p>To be sure that a message was delivered use <b>Guaranteed Delivery Pattern</b>(save a message to a store, check if it was sent, if not, then repeat the sending).</p>
<p>A delivered message may have inappropriate parameter types and a receiver will not work with it, therefore the message can be put by MOM to <b>Invalid Message Channel</b> for a utility monitoring check or to <b>Dead Letter Channel</b></p>

<p>I've created a checklist and use it for the projects:</p>
<table>
 <tr>
  <th>Question</th>
  <th>Possible answer</th>
 </tr>
 <tr>
  <th>Do we need a cache mechanism? Shared? How to invalidate cache on stale data?</th>
  <td>in-memory application cache(IIS), distributed(in e.g. Redis database cache). Unshared(local for an app), shared(for the apps). "Write-through", "write-back", "cache aside", or "read-through cache </td>
 </tr>
 <tr>
  <th>Is our web service stateless or stateful?</th>
  <td>If a client host is responsible for a client application state storing => Web API stateless. If a server and a client are responsible for a state storing => stateful</td>
 </tr>
 <tr>
  <th>What monitoring systems to adopt?</th>
  <td>To get errors (from active services) on the server(Raygun, Sentry), and a logging system to write down a service unusual activity</td>
 </tr>
 <tr>
  <th>Will we share the service code on a client demand(code-on-demand feature)?</th>
  <td>Yes if the clients need to enhance our code</td>
 </tr>
 <tr>
  <th>What system load? Do we need to transfer large-grain data or fine-grain? How often? How many clients will interact with a Web API?</th>
  <td>E.g. for large-grain hypermedia data is used REST services. </td>
 </tr>
 <tr>
  <th>Do We need a load-balancing strategy? What? On what server?</th>
  <td>On Azure? RabbitMQ? "least connections" to find a server with at least a number of active connections, "Weighted least connections" to consider a server capacity, and "URL hash" to serve content unique per server(prevent cache duplication)</td>
 </tr>
 <tr>
  <th>How much data will be in a database?</th>
  <td>Is it Big Data? Maybe we need a sharding strategy(horizontal - split data range, vertical - split entity data properties, key(hash function) server choice</td>
 </tr>
 <tr>
  <th>Do we need to replicate a database?</th>
  <td>If yes, then for e.g. can be used Azure geo-replication continuously synch. secondary database.</td>
 </tr>
 <tr>
  <th>What network characteristics?</th>
  <td>Network link throughput, application bandwidth</td>
 </tr>
 <tr>
  <th>What intermediary systems to adopt?</th>
  <td>Proxy for cache, gateway, etc.</td>
 </tr>
</table>

<p>More about caching invalidation: "write-through cache" - to write data to a cache, then to a database; "write-back cache" - for big data parts to write to cache, then with an interval to a database; "cache aside" - for SELECT(often data read) systems, a client asks cache if nothing, then database(an app write to the cache); "read-through cache" when cache and database stay consistent(external library write to the cache). "write-around" which mixes caching strategies: data is always written to database and read data is going to the cache(for rare data update applications)</p>

<p>If cache storage should be evicted, then use such eviction policies:</p>
<p><b>First In First Out</b> - evict first data.</p>
<p><b>Last In First Out</b> - evict recent data.</p>
<p>Evict <b>Least Recently Used.</b></p>
<p>Evict <b>Least Frequently Used.</b></p>
<p>Evict by <b>Random Selection.</b></p>

## Authorization
<p>Identify rights on resources, and capabilities, and make a matrix of rights and the roles system. The rights matrix and roles system can be for resources, processes, UI elements, etc.</p>

# Web API designing
    //SOAP interface code
    [ServiceContract]
    public interface IMaintenanceService
    {
        [OperationContract]
        Act GetAct(Guid id);
        [OperationContract]
        Guid CreateAct(Act act, Guid buildingId);
    }

    //REST interface code
    [ServiceContract]
    public interface IMaintenanceService
    {
        [WebGet(UriTemplate = "act/{actID}")]
        [OperationContract]
        Act GetAct(string id);
     
        [WebInvoke(Method = "POST", UriTemplate = "act")]
        [OperationContract]
        Guid CreateAct(Act act, string buildingId);
    }

## Miniservice Steps
1. Create an act
2. Create act tasks
3. Add task-supported documents
4. Sign supported documents by e-signature

## Logical microservices list
1. Act management service 
2. Task management service
3. Document management service
4. Document signing service

## Logical microservices steps
1. Act management service: add a name, description, start/end date, and building; attach the act to another building(s), etc.
2. Task management service: add a name, description, start/end date, type, utility service, state, checkpoint description, report, change/set task implementer
3. Utility management creation: etc. add a name, salary per hour or task-price list, etc.
4. Document management service: convert a document to PDF/DOCX, etc.
5. Document signing service: etc.

## Architectural styles
* To work with data models can be used onion architecture and DDD.
* To communicate the services will be built based on event-based architecture
<img src="https://github.com/lin-o-a/SoftwareSystems/blob/main/Architecture.jpeg" />

## Design patterns
* For e.g. if all tasks are finished and closed, then the act can be closed too. To notify the facility manager that the act can be closed => can be used observer design pattern.
* To have an ability easily substitute UI or mock databases => can be used hexagonal pattern.
<p>To choose design patterns I describe them in a system of interrelated patterns:</p>
<img src="https://github.com/lin-o-a/SoftwareSystems/blob/main/AEB9C41F-09B6-443F-963A-AEABFD9C1723.jpeg" />

## Describe each microservice in JTBD style for each developer
<p>Attach to a job task a miniservice or microservice summary, steps, and design patterns.</p>
<p><i>Job story: When I get information about a new act I want to document act details incl. tasks So I can monitor act execution of the tasks by utility services.</i></p>