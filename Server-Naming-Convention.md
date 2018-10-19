# Server Naming Convention

## Purpose
Throughout the organizations I've worked with naming conventions have always been a struggle.  Typically no one is ever really happy with a naming convention and the reasons are as many as the number of people using them.

The outlined naming convention strategy below is something I've developed over the years with significant input from colleagues.  In many places, the naming convention is too simple or too complex.  Too simple means that there is no consistency of how systems are named (but might be ideal for small organizations).  Too complex means that the names are hard to remember and constantly having to look up information about how the system was named.

## Thought Process
When creating a naming convention, there are some things you want to consider:

* Should the naming be predictable (namely for scripting)?
* Do the systems require location info
* What constraints do I have in the naming of devices
* What information do I need or want to know about the device from its name

**Should the naming be predictable (namely for scripting)?**

In short, my answer is always going to be yes.  This would mean that when naming a server or switch or other device, I would prefer the name follow the same convention and that I can parse out what I need to know about the system from the name.

From my perspective, predictable relates specifically to length and location of info.  For example:

    D01-PW-EXCDB01 vs EXCH-DB01
    D01-PW-SOLAP01 vs SOLARWINDS01

In the above two examples, the name on the right hand could be a convention but how would that compare to other servers like Solarwinds.  The Solarwinds name would have to be something like SOLW-AP01 to keep in convention on the right side.

The example on the left hand side though, EXC is the same length and location in the positioning as SOL and while EXC might be a little short, it's pretty clear it's for exchange and SOL is pretty clear it's for Solarwinds.  This makes the scripting side quite easy because I can predictably create or extract information from the Server name.

**Do the Systems Require location info?**

This topic tends to be a bit tricky.  In a virtual world, VM's are portable and can likely move from datacenter to datacenter to cloud and back.  Knowing where a system is located can be handy but if it moves, how do you ensure the location is correct.

Compare that with physical equipment like ESX hosts and network switches and routers where they are not likely to move to another location without a good bit of work (perhaps likely to be rebuilt or at least reconfigured).

When it comes to VM's, there may be scenario's that they should never move to another physical location.  For example.  A SQL Always-On Cluster Node should likely stay in the same place since replication is employed to moved data to the other datacenter with it's own node.

The definition provided in this document allows for either to be used.  In the scenario that I have a single server and can or will use replication to move the VM to another site at some point (DR, testing, other), the VM would be named without a location code.  In the scenario that the system is physical or is not relying on the VM's portability to recover the service in some way, the System would have a location code assigned.

**What constraints do I have in the naming of devices?**

When naming a Windows system, there is a hard netbios limit of 15 characters and the names need to be unique in the domain.  This can be problematic if you are using a predictable process and using location codes.

When using a linux system that is domain joined, the same constraint applies to the name used on the domain, though the linux system doesn't have that constraint.

One of the provisions used here is for devices that allow longer names to tack on to the tail of the system name with an _ (underscore).  For example:

    D01-PN-NXSSW01_Naperville-IL
    This still follows the naming convention but provides a quick cheat to the location info indicating that D01 is located in Naperville, IL

**What information do I need or want to know about the device from its name?**

This question tends to be the one that has been hardest to define and often overlooked.  Simple names might tell me the product the server is running but not what it's doing or what OS it's running or what environment it's in.  On the flip side, a lot of space in the name can be wasted by using phrases like Prod or Test.

The critical information that I've come up with being needed over the years is as follows:

Name | Explanation
---- | -----------
Site Code | Defines a specific Site for systems that should be statically located at a one place (optional)
OS/Type | This identifies operating system info helping determine connectivity types
Environment | Production, QA, Dev, Test as appropriate, this can be extended with numbers for QA environments
Function | This can relate to a product or function associated with a group of systems
Role | The general role the device plays (ex. DB, AP, WB, SW=Switch, DC=Domain Controller, etc.)
Increment | Often there are more than one system that performs the same or similar function
Special | The last character is used to define unique characteristics like cluster, virtual name, etc.

## Break Out Explanation

**Site Code**

Generally, no one likes site codes.  They are often tough to make meaning full in a short amount of space or are cryptic.  Given the constraints of device names though, they are necessary.  Within site codes there's opportunity to create some meaning as well though.

Choose the First letter carefully.  As well defined starting letter can bring meaning to many locations.

Letter | Meaning
------ | -------
D | DataCenter
C | Call Center
B | Branch Location

Be creative when choosing the site code starting letter leaving two places for numbers allowing multiple.

Site Code | Definition
--------- | ----------
D01 | DataCenter 1 in Naperville, Primary DataCenter
D02 | DataCenter 2 in Virginia, DR Site
C01 | Call Center is Phoenix AZ
C02 | Call Center in Pittsburgh, PA
B01 | Branch Office location in Rockford, IL

***Examples of Systems with Site codes: Switches, UPS, ESX Host, SQL Server Cluster Node, Web Server in a Web Farm

**Environment**

There is a little bit of room to play around with this.  If you have a lot of Test or QA environments, it may be necessary to use numbers instead of letter since the re-use of letters can get arduous and seem ambiguous.

Value | Environment
----- | -----------
P | Production Systems
D | Development Systems
Q | QA Systems
T | Test/UAT systems

**OS/Type**

This list would likely not have too much change to it depending on your circumstances.  One of the nice things about knowing the OS or type is that you know something about how you will likely need to connect to it by looking at the name.

Value | OS or Type
A | Appliance (VM or Physical)
L | Linux
N | Network
S | Storage
E | ESX Host
W | Windows
U | Unix

**Function**

The function or product helps group systems together for similar functions where there may be different roles.  For example, a SharePoint Server may be for Application, Indexing, Web, Database and more.

Short | Function Description
----- | --------------------
VSI | Virtual Server Infrastructure (referring to Server VM host)
SPS | SharePoint Server
SAN | Storage Area Network (ideal for Storage switches)
NET | Generic Network Device description
NXS | Nexus Switch

As an example list above, you would need to expand this list as you build out different systems.

**Role**

The role is intended to help understand what the server is doing in the Function or Product grouping.  There two paths that you could follow here.  1.) stick with a static list and force everything to fit into it, 2.) have a dynamic list that defines roles better.

Option 1
Value | Role Description
----- | ----------------
AP | Application Server
WB | Web Server
DB | Database Server

Option 2
Value | Role Description
----- | ----------------
AP | Application Server
WB | Web Server
DB | Database Server
DC | Domain Controller
HV | HyperVisor
CS | Client Access Server (likely specific to Exchange)
MB | Mailbox Server
IX | Index Server

Of course Option 2 is just a short list of examples

**Increment**

Basic Incremental to differentiate servers in the same function and role area (often for redundancy)

​00-99

**Special**

While most systems are fairly straight forward, when working with redundancy and HA, there are special values that can be helpful in identifying and connecting to systems.

Value | Description
----- | -----------
N | Node in a Cluster (SQL DB Node)
C | Cluster Management Virtual Server
V | Virtual Server outside of the cluster management
M | Management/Out of Band Access (iLo, Drac, etc.)

## Example

Putting it all together, below is a table view of the naming convention.

Site Code | - | Environment | OS | - | Function | Role | Increment | Special | Explanation
--------- | - | ----------- | -- | - | -------- | ---- | --------- | ------- | -----------
D01 | - | P | W | - | EXC | DB | 01 | | Production Windows Exchange DB at DataCenter 01 in Naperville
D01 | - | P | E | - | VSI | HV | 01 | | Production ESXi HyperVisor at DataCenter 01 in Naperville
| | | P | W | - | INF | AP | 01 |  | Production Windows App Server for Infrastructure (portable)
C01 | - | P | W | - | SPS | DB | 01 | N | Production Windows SQL DB Node at Phoenix AZ Call Center for SharePoint
| | | P | W | - | SPS | DB | 01 | C | Production Windows SQL DB Cluster Management for SharePoint environment (portable)
| | | P | W | - | SPS | DB | 01 | V | Production Windows SQL DB Virtual Name/Instance for SharePoint environment (portable)


