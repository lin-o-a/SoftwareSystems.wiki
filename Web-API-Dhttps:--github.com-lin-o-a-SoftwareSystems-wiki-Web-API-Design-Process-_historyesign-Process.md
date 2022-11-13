# Use-case
to account for the building(s) repair/modernization acts

# Use-case description
Get from the PO:
<p>The client wants to account for building(s) information incl. landlords and tenants. The tenants pay rent for living there(should be accounted for).
A building can be repaired or improved by utility or facility services(any information should be accounted for).</p>

# Use-case scenario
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

# Entities
<p>Find entities by looking through the research. Some nouns are entities (marked by &#x1F538; symbol)</p>
<p>Use a currency data model pattern for future currency data management.</p>
IMAGE

# Processes
<p>Find actions made upon the entities by looking through the research</p>
1. to describe an act
2. to add tasks
3. to find an implementor(i.e. utility service)
4. to document communication acts, document repair progress, etc.
5. to save communication results(incl. repair agreement)
6. to document repair progress

# Entities with processes
<p>Connect entities and processes made upon them</p>
<table>
  <tr>
    <th>Entity</th>
    <th>Processes</th>
    <th>Detailed Summary</th>
  </tr>
  <tr>
    <td>Act</td>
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

# Categorize 