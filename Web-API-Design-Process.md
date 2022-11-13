<p>It is an example of Web API design process that is usual for me</p>

# Use-case
to account for the building(s) repair/modernization acts

## Use-case description
Get from the PO:
<p>The client wants to account for building(s) information incl. landlords and tenants. The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>

## Use-case scenario
Detailed and structured use-case description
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
    <td>Deadline start date is equal to or later than today. The deadline end date is equal to the start or later date.</td>
  </tr>
  <tr>
    <td>BR4</td>
    <td>Document is of Docx/XML/jpg/mp3 type and document size is less than 1 Gigabyte.</td>
  </tr>
</table>

# Use-case research
Find more information to check the scenario sufficiency, and add insufficient information.
<p>Do it by surveying our clients, analyst, and analysis of reliable domain sources:</p>
<details><summary>&#128142;Click to show/hide research</summary>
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
    <td>(1) describe an act; (2) to add act tasks; (6) to document repair progress</td>
    <td>Control act state/behavior e.g. create/edit/delete act; determine if the act is in process or suspended; get information about its tasks</td>
  </tr>
  <tr>
    <td>Task</td>
    <td>(2) add issue tasks; (3) find an implementer of the task; (4) to document acts of communication about task; (5) save task communication results; (6) document repair task progress;</td>
    <td>Control task state/behavior e.g. create/edit/delete task; add task checkpoint; change assigned to a utility service task</td>
  </tr>
  <tr>
    <td>Document</td>
    <td>(7) get and save result documents of repair task; (8) review task result documents</td>
    <td>Control work with files of different types(textual: Docs, XML; visual: jpg, png; audio: mp3, wow, etc.)</td>
  </tr>
</table>

# Activity details
Ativity, state, communication, modify ER, package diagrams on-demand

# Web API description
<table>
 <tr>
  <th>Operation Name</th>
  <th>Description</th>
  <th>Participants</th>
  <th>Resource(s)</th>
  <th>Events</th>
 </tr>
 <tr>
  <th>Operation Name</th>
  <th>Description</th>
  <th>Participants</th>
  <th>Resource(s)</th>
  <th>Events</th>
 </tr>
</table>
 
# Resources
<table>
 <tr>
  <th>Property Name</th>
  <th>Description</th>
 </tr>
</table>

# Web API Service settings
## Cache
in-memory, distributed

## Load balancing strategy
## Monitoring systems
## Communication details
Point-to-point, publish-to-point
## Authorization

# API profile
<p>For SOAP web service does not consider HTTP method and Safety data</p>
<table>
 <tr>
  <th>Resource path</th>
  <th>Operation name</th>
  <th>HTTP method</th>
  <th>Safety</th>
  <th>Request</th>
  <th>Response</th>
 </tr>
</table>

# Web API designing
Function
Miniservice Steps 
Macroservice Steps
Services patterns