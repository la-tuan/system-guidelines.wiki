## Introduction
In this guideline, guidelines on system operation in mediba are divided into the following major items, and they are respectively determined.

## Definition of terms
* Operation
  * Steady work that maintains the system.

* Maintenance
  * System restoration and system update work

* User
  * Service and system users.

## 1. Basic idea of ​​guidelines
### 1.1 Objectives
These guidelines are aimed at facilitating operation and maintenance work in the system.

### 1.2. Scope
It applies to operations related to system operation and maintenance work.

### 1.3. Management of these guidelines
* Management of this guideline shall be the operation / maintenance department.
* These guidelines shall be reviewed as appropriate when it is judged that review is necessary.
* Post these guidelines in places where they can be viewed from within the company.

## 2. Requirements for configuration management and maintenance
### 2.1. Account Management
Account management of the server taking security into account,
* 1 person as 1 account. Do not share accounts with others.
* Delete unused accounts immediately (such as retirees)
* Change passwords on a regular basis
* Grant only necessary authority
* Account management by the operation / maintenance department
* Issued accounts should be centrally managed
* Batch execution accounts should be documented and keep it

### 2.2. Server Maintenance

#### 2.2.1. Monitoring
To Find system failure early and make appropriate fault processing as soon as possible
* Make the following monitoring so that failure detection can be conducted
    - Server, NW equipment system status (ping, health check, resource usage etc)
    - Process operation status
    - Batch success status
    - Each kind of logs
* If an item to be monitored goes down, issue an alert
* Determining the message for failure

#### 2.2.2. Backup
Back up the data necessary for system restoration and investigation at the time of failure to prevent data loss.
* Scrutinize data need to be backed up for failure recovery and investigate
* Failure recovery
    - Database
    - Information file
    - Setting file
    - Source code
* Research
    - Access log
    - Operation log
 * Other
    - Documents, etc.
* Determining the backup method depending on the characteristics of the data
    - Time: real time, or stationary (hour, day, week, etc.)
    - Method: All data, difference etc.
* Determining the data storing period according to the characteristics of the system
* Determining the presence or absence of backup depending on the characteristics of the system
* Do not keep the storage location with the backup source
* Consider also the failure correspondence of the storage location
* Review backup policies


#### 2.2.3. Log
Be sure to manage each kind of logs. Compliance with [guidelines] (https://github.com/mediba-system/system-guidelines/blob/master/AppLogGuideline.md).

#### 2.2.4. SLA
In the case of having various outsourced services and players, consider using a Service Level Agreement (SLA) in order to clarify responsibility of operation and maintenance work 
* When concluding SLA, confirm that necessary items are listed
* SLA items are appropriate
    - Server operating ratio
    - Application operating ratio
    - Standard response time achievement ratio etc.
 * Check on SLA on monthly basis
 * Consider improvement of breach of SLA


### 2.3. Client terminal
When using a client terminal for operation and maintenance work, it is managed from the following viewpoints.

* Perform work only from terminals determined by maintenance requirements
* Maintenance requirements of each system should be formulated through review by experts
* The operation / maintenance section confirms that the terminal that is used satisfies the requirement
* Managing information to ensure the safety of the terminal being used
 + To use terminals collectively
 + Do not install unnecessary software
 Implement anti-malware measures such as anti-virus software
 + Do not connect to the network except in the specified place · method


### 2.4. Media management
In principle, connection of external media is prohibited.
However, when necessary for business, be sure to obtain management with permission from the responsible person.
The media to be used is managed according to the following.

* The media to be used should be centrally managed by the operation / maintenance department, and the use history should be recorded
* Make sure that viruses etc. are not included before connection
* Do not save data except during use
* Store the medium in a lockable place
* When discarding the medium, delete the data completely after deleting it


### 2.5. LAN connection
Each system shall have a management connection method capable of operation and maintenance work.
Also consider the following points when considering system configuration / connection method.

* It can not be connected for management from other than the specified place / method
* It can not be connected for management except by the person in charge of operation / maintenance
* Do not affect user communication due to heavy load of management connection or failure


## 3. Responding to vulnerabilities
### 3.1. Vulnerability management
Vulnerability information of OS and software making up the system, events that can pose a threat to other systems or elements thereof
(Hereinafter referred to as "security incident") in the operation / maintenance department.

#### 3.1.1. Security Incident Definition
In this guideline, the following events including the occurrence of the damage and the "suspicious element" are included
Define it as a security incident.

* Data destruction, tampering, spills (eavesdropping, illegal taking out of information, etc.)
* Stealing computer resources (such as unauthorized use of the system)
* Disturbance of service (attack on server, etc.)

#### 3.1.2. Management of security incidents

* Clarify the management system, response system and communication system for security incidents
* For each structure, establish a system according to the incident detection status, when each
  Prepare to be able to deal promptly in accordance with a predetermined correspondence system and communication system
 * Confirm the contents promptly about new vulnerability information and check the use / non-availability of vulnerability target and the application status of patch to each department
 * Judge it as an incident at the stage when a suspicion such as vulnerability attack is detected and promptly report and investigate
 * When an incident occurs in the user environment, promptly contact the operation / maintenance department and related departments
* Keep a record of each incident and its correspondence
	- Accrual date
	- detail
- Target equipment
- Action policy
- Reason for judgment
- Chief judge
- Action completion date

#### 3.1.3. Server vulnerability addressed

* In principle, taking into consideration the system impact, it will not always be updated
* If patch application is necessary, conduct verification after sufficient verification

#### 3.1.4. Client vulnerability address
* Managing security patches applied by patch distribution server
* Implement anti-malware measures such as antivirus software

### 3.2. Release
In the maintenance work, if it is necessary to change to the system for the following reasons, release work is carried out based on the policies of each system.

* If you need to add functionality to the service
* If a vulnerability is found in the system
* Others In the case that it is judged by the operation and maintenance department that the change is necessary for improving the service

When doing the work, it will be implemented according to the risk based on the viewpoint below.
* To clarify the work impact that occurs in advance
* Arranging the dangerous points in the work flow
* Prepare a back-off means when abnormality occurs
* To perform the release work with multiple names of workers and confirmers
* Acquiring and keeping work trail (work log, screen capture etc)
* Store the date and time of implementation, implementers, change history, results of implementation
* Consider problems and work efficiency improvement after release


### 3.3. Fault handling
In the event of a failure, in principle, service restoration is given top priority and prompt response is made.
In addition, in order to make prompt response possible, prepare for the following in advance.

* Clarification of correspondence system and communication system
* Understand the scope of impact for each failure point
* Prepare recovery procedure for each failure point
* Consider measures to prevent recurrence after disaster recovery

### 3.4. Outsourcing
In consideration of work quality and operational efficiency, if outsourcing is deemed desirable,
Consult with the information security committee on handling of information so that information leakage and unlawful acts do not occur,
Do it after obtaining permission.

#### 3.4.1. Clarification of outsourcing contents
When consigning work, clarify the following, obtain consent from the company, and agree with the contractor.
Leave record as written agreement with outsourcer, and prevent obscurity of contract.

Contents of commissioned work (point of responsibility division)
* Management and responsible persons and systems of consignor and contractor
* Working place (connection method)

#### 3.4.2. Management of commissioned work
In order to prevent acts other than entrusted work, the following details of the work and its risk
Review and manage to the minimum necessary.

* Scope of entrance / entrance / exit history
* Usage account authority / work history