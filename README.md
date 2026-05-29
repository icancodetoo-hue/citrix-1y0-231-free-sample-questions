# Deploy and Manage Citrix ADC 13 with Citrix Gateway (1Y0-231) Free Sample Questions

Prepare for the **Deploy and Manage Citrix ADC 13 with Citrix Gateway** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/citrix/1y0-231/).*

## Sample Questions

### Question 1

Scenario: A Junior Citrix Administrator needs to create a content switching virtual server on a Citrix ADC high availability (HA) pair. The NSIP addresses are 192 168.20.10 and 192.168.20.11. The junior administrator connects to NSIP address 192.168.20.10 and saves the changes.
The following day, a Senior Citrix Administrator tests the new content switching virtual server, but it is NOT working. The senior administrator connects to the HA pair and discovers that everything the junior administrator configured is NOT visible.
Why has the Citrix ADC lost the newly added configurations?

- A) The junior administrator made the changes and did NOT force a failover to save the configurations
- B) The junior administrator connected to the NSIP of the secondary Citrix ADC in the HA pair
- C) The Citrix ADC appliances have different firmware versions
- D) Both Citrix ADCs in the HA pair restarted overnight

<details>
<summary>Click to reveal answer</summary>

**Answer: B) The junior administrator connected to the NSIP of the secondary Citrix ADC in the HA pair**
</details>

---

### Question 2

Scenario: A Citrix Administrator downloaded and deployed Citrix Application Delivery Management (ADM) in an environment consisting of six Citrix ADCs and 100 virtual servers. When viewing the Citrix ADM console, the administrator sees only 30 virtual servers.

Why is the administrator unable to see all 100 virtual servers?

- A) The Citrix ADC and Citrix ADM firmware versions are NOT the same
- B) Citrix ADM is using a free license
- C) The nsroot passwords are NOT the same across all the Citrix ADCs
- D) Additional Citrix ADM systems need to be deployed to see all virtual servers

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Citrix ADM is using a free license**
</details>

---

### Question 3

A Citrix Administrator needs to provide access to Microsoft SharePoint through Citrix Gateway for users connecting from a web browser using the Citrix Gateway plug-in.
How can the administrator configure this?

- A) Configure Citrix Gateway in ICA proxy mode
- B) Set clientless access to OFF
- C) Enable SSL bridge mode
- D) Set clientless access to ON

<details>
<summary>Click to reveal answer</summary>

**Answer: D) Set clientless access to ON**
</details>

---

### Question 4

Scenario: A Citrix Administrator suspects an attack on a load-balancing virtual server (IP address 192.168.100.25). The administrator needs to restrict access to this virtual server for 10 minutes.
Which access control list (ACL) will accomplish this?

- A) add ns acl rule1 DENY -destIP 192.168.100.25 -TTL 600000
- B) add simpleacl rule1 DENY -srcIP 192.168.100.25 -TTL 600000
- C) add ns acl rule1 DENY -destIP 192.168.100.25 -TTL 600
- D) add simpleacl rule1 DENY -srcIP 192.168.100.25 -TTL 600

<details>
<summary>Click to reveal answer</summary>

**Answer: C) add ns acl rule1 DENY -destIP 192.168.100.25 -TTL 600**
</details>

---

### Question 5

Scenario: A Citrix Administrator is configuring load balancing on a Citrix ADC appliance for company web servers. The administrator needs to create a custom monitor that will look for a specific keyword response from the website, which will be used to keep services in an UP state.

The administrator can configure an HTTP-ECV monitor with the keyword in the_____________ to meet this requirement. (Choose the correct option to complete the sentence.)

- A) Special Parameters - Receive String field, and the Reverse option enabled
- B) Special Parameters - Receive String field
- C) Basic Parameters - Receive String field
- D) Basic Parameters - Send String field

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Special Parameters - Receive String field**
</details>

---

### Question 6

Scenario: A Citrix Administrator needs to implement a Citrix ADC solution. The appliance must be able to grow with increasing bandwidth demand and SSL offload performance.
Which two Citrix ADC platforms should the administrator choose to accommodate these requirements? (Choose two.)

- A) CPX
- B) MPX
- C) VPX
- D) BLX
- E) SDX

<details>
<summary>Click to reveal answer</summary>

**Answer: B) MPX and E) SDX**
</details>

---

### Question 7

A Citrix Administrator needs to integrate an existing certification-based authentication policy into an existing Citrix Gateway virtual server.
Which three steps can the administrator take to accomplish this? (Choose three.)

- A) Bind the existing CERT authentication policy to the Citrix Gateway virtual server
- B) Enable the two-factor option on the existing CERT authentication profile
- C) Enable client authentication on the SSL parameters of the virtual server
- D) Change the client certificate to mandatory on the SSL parameters of the virtual server
- E) Create a CERT authentication policy and bind it to the Citrix Gateway virtual server

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Bind the existing CERT authentication policy to the Citrix Gateway virtual server and C) Enable client authentication on the SSL parameters of the virtual server and D) Change the client certificate to mandatory on the SSL parameters of the virtual server**
</details>

---

### Question 8

A Citrix Network Engineer informs a Citrix Administrator that a data interface used by Citrix ADC SDX is being saturated.
Which action could the administrator take to address this bandwidth concern?

- A) Add a second interface to each Citrix ADC VPX instance
- B) Configure LACP on the SDX for management interface
- C) Configure LACP on the SDX for the data interface
- D) Configure a failover interface set on each Citrix ADC VPX instance

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Configure LACP on the SDX for the data interface**
</details>

---

### Question 9

A Citrix Administrator receives user complaints about latency while accessing an application that is load balanced on the Citrix ADC.

Which tool can the administrator use to gather information regarding response time, client network latency, and server-side processing time?

- A) Citrix Application Delivery Management (ADM)
- B) WAN Insight
- C) Security Insight
- D) HDX Insight

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Citrix Application Delivery Management (ADM)**
</details>

---

### Question 10

A Citrix Administrator would like to see what Endpoint Analysis and SSO failures have occurred since configuring a new Citrix Gateway.

Which tool can the administrator use to see this data?

- A) Citrix ADC dashboard
- B) Citrix Application Delivery Management (ADM) Gateway Insight
- C) Citrix Application Delivery Management (ADM) Security Insight
- D) aaad.debug

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Citrix Application Delivery Management (ADM) Gateway Insight**
</details>

---

### Question 11

A Citrix Administrator receives user complaints about latency while accessing a published application that is load-balanced on the Citrix ADC.
Which Citrix Application Delivery Management (ADM) feature can the administrator use to gather information regarding response time, client network latency, and server-side processing time?

- A) WAN Insight
- B) Security Insight
- C) Web Insight
- D) Gateway Insight

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Web Insight**
</details>

---

### Question 12

Users are connecting through clientless access.

Which Citrix Gateway configuration does a Citrix Administrator need to enable to provide users with multiple connection options after successful authentication?

- A) Endpoint Analysis
- B) nFactor
- C) Client choices
- D) Clientless access

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Client choices**
</details>

---

### Question 13

Which Citrix Gateway license type should a Citrix Administrator install for Micro VPN support?

- A) Upgrade
- B) Universal
- C) Option
- D) Platform

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Universal**
</details>

---

### Question 14

A Citrix Administrator wants a select group of users to use clientless access only when connecting through the Citrix Gateway.

What can the administrator create to achieve this requirement?

- A) session policy bound to the user group
- B) An authentication policy bound to the load balancing virtual server
- C) An authentication, authorization, and auditing (AAA) virtual server with nFactor authentication
- D) session policy bound to global

<details>
<summary>Click to reveal answer</summary>

**Answer: A) session policy bound to the user group**
</details>

---

### Question 15

Scenario: A Citrix Administrator needs to:

• give users the ability to directly change their passwords from their Microsoft Windows machines.
• force remote users to change their passwords on their next logon based on compliance and security policies.

What can the administrator configure to achieve these requirements?

- A) AlwaysON VPN
- B) Access Control
- C) SmartAccess
- D) Micro VPN

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Access Control**
</details>

---

### Question 16

If VLAN 20 is bound to an interface tagged in an environment where a Citrix ADC is configured with default settings, which VLAN(s) will be bound to that interface?

- A) VLAN 1 tagged and VLAN 20 tagged
- B) VLAN 20 untagged
- C) VLAN 1 untagged and VLAN 20 tagged
- D) VLAN 20 tagged

<details>
<summary>Click to reveal answer</summary>

**Answer: D) VLAN 20 tagged**
</details>

---

### Question 17

Scenario: A Citrix Administrator would like to grant access to a Junior Citrix Administrator on the Citrix ADC. The administrator would like to grant full access to everything except:

Shell -

User configuration -

Partition configuration -
Which preexisting command policy would meet the needs of this scenario?

- A) Network
- B) Operator
- C) Sysadmin
- D) Superuser

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Sysadmin**
</details>

---

### Question 18

Scenario: A Citrix ADC MPX is using one of four available 10G ports. A Citrix Administrator discovers a traffic bottleneck at the Citrix ADC.
What can the administrator do to increase bandwidth on the Citrix ADC?

- A) Add two more 10G Citrix ADC ports to the network and configure VLAN
- B) Add another 10G Citrix ADC port to the switch, and configure link aggregation control protocol (LACP)
- C) Purchase another Citrix ADC MPX appliance
- D) Plug another 10G Citrix ADC port into the router

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Add another 10G Citrix ADC port to the switch, and configure link aggregation control protocol (LACP)**
</details>

---

### Question 19

Scenario: A Citrix Administrator made changes to a Citrix ADC, deleting parts of the configuration and saving some new ones. The changes caused an outage that needs to be resolved as quickly as possible. There is no Citrix ADC backup.
What does the administrator need to do to recover the configuration quickly?

- A) Restore from the revision history
- B) Run high availability (HA) file synchronization
- C) Restart the Citrix ADC
- D) Run saved versus running configuration

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Restore from the revision history**
</details>

---

### Question 20

Scenario: A Citrix Administrator gives permissions to team members to access their own admin partition. This will allow them to add resources for different departments and manage them without making changes to the default Citrix ADC partition and configuration.

One team member trying to use the command line interface (CLI) to troubleshoot an authentication issue could NOT use aaad.debug. However, the team member has full permissions on the admin partition.

What can be the cause of this issue?

- A) The team member does NOT have shell access by design
- B) The team member does NOT have permission to use the CLI
- C) The team member is NOT using the CLI correctly
- D) The team member needs to troubleshoot the issue from the GUI

<details>
<summary>Click to reveal answer</summary>

**Answer: A) The team member does NOT have shell access by design**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 1Y0-231 Practice Simulator**](https://mockingowl.com/exams/citrix/1y0-231/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 1Y0-231 Exam**](https://mockingowl.com/exams/citrix/1y0-231/)

---

*1Y0-231 practice test, Citrix ADC 13, 1Y0-231 exam, Citrix Gateway, Citrix ADC deployment*
