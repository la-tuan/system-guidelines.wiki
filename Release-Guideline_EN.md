# Introduction
In this guideline, we divide guidelines on service releases in mediba into the following major items, respectively.

* Release structure
* Release flow
* Things to keep in mind for each release component
* After release completion

# 1 Basic concept of guidelines
## 1.1 Purpose
This guideline aims to make the release work of the system safely and smoothly.

## 1.2 Scope
Mainly apply for release to commercial (production) environment

## 1.3. Management of these guidelines
The management of this guideline shall be the system development department.
These guidelines shall be reviewed as appropriate when it is judged that modification is necessary.
These guidelines are posted in places where they can be viewed from within the company.

# 2. Release structure
In establishing the release plan, we will describe the structure to be decided below.

## 2.1. Release person
It is important to clarify release personnel in component units .
Considering the possibility that the main charge member will not be able to participate in the work on the day of the release, it is desirable to have a secondary charge for support and double checking as well.

## 2.2. Participants
Organize the internal and external stakeholders in the release, decide on the means of communication and share it.
The main participants to be conscious of are listed below.
* Project manager
* Service organization
* External vendor charge
* KDDI Services
* Opposition system contact
* Other, cooperative CP official etc ...

## 2.3. Contact / response flow when problems occur
Clarify the contact method and the escalation destination and the corresponding flow when the problem occurred, and share it among stakeholders.　

## 2.4. Release structure in large scale project
Regarding the release of projects that span multiple services, in addition to the contents up to the previous section, there are further considerations.

### Confirm existence of special team structure.
* In the case of having, period and team release conditions need to be clarified.
* If a 24-hour team structure is necessary, clarify responsibilities for each hour.
* We allocate according to circumstances, such as increasing the number of personnel during the time period when the load is expected to be high.

### When regular reporting is necessary, details are to be recognized between stakeholders.

* Identify to whom · when · how to report · what to report.

### Clarify the relationships before and after work with other services.

* When having systems or data linkage, create a time chart etc. so that you can visually grasp the relationship.

# 3. Release flow
In implementing the release, items to consider are described below.

## 3.1. Release time schedule
The time schedule is not only for organizing and grasping the release work flow.

It also roles as prior confirmation of the oversight of implementation details; formulation of release time schedule of cooperating other services as mentioned in the previous section 1.4; and judgment standards for grasping the service impact range (period) .

So let's create it not only for large-scale projects but also for small-scale releases.

Some other points to consider are listed below.
* Assemble release schedule in consideration of online, job, other system cooperation etc, .
* Confirm the influence scope from the release sequence of each component such as front, backend, DB etc, and consider the schedule with the least risk.
* In any procedure in the release, make sure to have the buffer as much as possible in the work required time. 
However, if there is a maintenance switchover, the period will be examined based on the time schedule, so do not take more buffers than necessary.
* The release of the application should be performed at the timing at which switching back of the linked API and system does not occur.

## 3.2. Release procedure manual
* Describe release procedures as clearly as possible in component units.
* For procedures that depend on personal development environment, modify them or clarify the necessary environment setting steps deal with environment difference in procedure.
* Ensure that environment settings such as personal home directory etc are not included in the procedure.
* The work procedure itself adopts a method with as little risk as possible.
* If risks occur, share and describe the risks content and recovery plans in advance with members.
* Regarding not only the type of components, but also procedure documents should be templated and maintained so that they can be 
used.
* Team review should be carried out so that work can be performed other than the member who created the procedure manual.
* When the workers are different for each component, adjust properly the timing of each release operation.
* When performing a preliminary release of some components, make sure that there is no influence on other components.
* Consider alternative methods as much as possible if there are procedures depending on specific person.
* Establish a roll-back procedure in component units.
* Decide in advanced whether to release all or only a part of the released objects.
* Confirm to the stakeholders whether or not the service can be used by general users during the release work.
* If switching to maintenance mode is necessary, also create start and end procedures for that.
* During maintenance, establish a method to confirm the operation verification of the service from the inside of the company.
* For AWS, consider procedures where risks are minimized as much as possible, such as implementing deployment in AZ units.
* Procedures that can be performed on both the console and the CLI are specified in both.
* Confirm that the invalidation monitoring setting procedure is included.
* When there is cooperation with the opposite system, the timing of the first operation should be clarified.
* In the case of batch cooperation, please also check whether manual cooperation is required for the first time.
* Confirm whether it is necessary to detach the server (instance) from LB. If necessary, incorporate that procedure.
* When changing the DB structure and manipulating large amounts of data, clarify the backup and rollback procedures and grasp the necessary work time　of those procedures.
* Rehearsal with production or environment having nearby data is recommended to conduct if possible.
* If explicit creation and deletion of caches is necessary, clarify and create that procedure.
* Confirm that the application procedures necessary for communication and API use are completed in cooperating external systems and services, and if possible verify them beforehand.
* Application - Please grasp the necessary number of days until completion of counter-party 's response and describe the contact point to act as contact point.

## 3.3. Before Release Operation Implementation
Those that can be prepared in advance should be completed on the day before work and checked again before release. Do not forget to review the preparation content.

If there are risks of changing time schedule or procedures or oversights found at the preliminary preparation stage, promptly escalate to the responsible person and review the release plan.

Other points to consider are described below.

* Jobs, processes, batches to be stopped are properly stopped.
* When implementing maintenance mode switching, confirm that the service is in a maintenance state from the outside network.Confirmation should be carried out not only by developers but also by persons concerned.
* When releasing work impacting to the alert monitoring, apply for disablement monitoring. If monitoring is conducted by outside partner company, check the application rules of the monitoring company and make an application without omission.

## 3.4. When there is maintenance switching
The following points to consider when changing to maintenance will be described below.

### 3.4.1. Verification during Maintenance
* Establish environments and methods that can be verified during maintenance.
* Prepare permission IP in advance.
* When implementing temporary setting and link destination change for maintenance, make sure the contents before and after work.
* Check for restrictions on verification during maintenance. Regarding parts that can not be verified, prepare a procedure that allows promptly verification after cancellation of maintenance.
* When simultaneously releasing with other cooperating services and systems, consider verification during maintenance on the opposite side.

### 3.4.2. Maintenance release
* At the time of canceling maintenance, make sure that verification wording or function is not released.
* Particular attention should be paid when temporary setting change, such as direction of cooperation system.
* The timing of cancellation of maintenance should be mutual recognized with project manager and service staffs in advance.
* Data may be registered due to actions of general users after cancellation, making data recovery, etc. difficult, which can be a major risk.

## 3.5. About switching back when release fails
The following points to consider when fail-back is described.

### 3.5.1. Implementation of fail-back
The points you should decide at the stage of developing the time schedule/release procedure are listed below.

* Criteria for fail-back
* Also assume a pattern caused by cooperating system side.
* The user impact is also organized beforehand together with the judgment criteria.
* Person in charge who makes judgment on fail-back
* Period during which you can conduct fail-back
* Be sure to decide when to make the final decision of sfail-back.
* Components to be switched back and versions to be fail-back
* If the range varies depending on the cause of the return (judgment criterion), it is necessary to divide the pattern.
* When targeting multiple components, grasp the effect of time lag.
* Procedure of fail-back work, time schedule

### 3.5.2. Implementation of fail-back
* Do not be impatient.
* Report progress to the stakeholders before conducting fail-back.
* Notify the time required for work and the date and time to be completed.
* When performing data recovery, you should obtain a dump of data before recovery if possible .
* Because it may be necessary to investigate the cause of the switchback or when the data is updated by the user in the non-normal system state.

### 3.5.3. Action after fail-back
Share the cause of the fail-back to the related parties and negotiate the next action
After fail-back, you should check the status of other services and other systems that are cooperating.
In case of a fail-back happening only on the opposite system side, etc., confirm the normality of the service with person in charge.
# 4. Notes for each release component
Here are some things to keep in mind as components to be released:

## 4.1. Application Deployment
* When git is used to manage release material, confirm that the target branch and refurbishment contents are included certainly.
* For caches, confirm that there is no data of previous deployment.
### 4.1.2. Confirmation of Deployment Target
* When deploying, check the target server (instance).
* Perform double check if possible.
* When detaching the target server (instance) from the LB, make sure that there is no user access from the log etc, and then execute it.
### 4.1.3. Connection with the opposite systems
* In the initial(first time) cooperation, confirm that communication and response are surely received by log confirmation etc.
* If an unexpected error occurs, contact the counterpart systems personnel promptly.
* In the case of a file I / F, items to be confirmed are listed below.
    Write permission to send / receive folder is as expected.
    The free space of the send / receive folder is sufficient.
    If possible, visually check whether the file was successfully transmitted to the destination recipient server.
    The send / receive file size must not be 0 byte etc.
    The contents of the transmission / reception file are normal. Special attention should be paid to character codes and so on.
## 4.2. DB operation
Deciding the work order of deployment in considering the possible impact to application caused by structural / data change.
### 4.2.1 DB structure change
* When there is a possibility that the assumption of the amount of data to be retained, such as table addition, may increase, check the free space of the dbspace of the creation environment.
* Prepare procedures for confirmation work on the day of release and procedures to deal with concrete thresholds and NG cases.
* When changing to existing table (column addition / column name / change of data type and item length), confirm whether there is any index whose status is Invalid, and for indexes that are invalid, include procedures to re-create.
### 4.2.2 Data manipulation
* Even when it is necessary to manipulate data, in principle, do not operate with manual (command, PHPMyAdmin, etc.).
* Use a format that executes DML using the configuration management tool.
* For items that can be operated on the operation management screen, use that as much as possible.
### 4.2.3. Data migration
* Be sure to rehearse when migrate data between environments.
* Prepare specific check items and fail-back procedure.
## 4.3. About caching
* Understand the type and usage of the system cache to be released.
* If manual cache deletion is possible, include it in the procedure.
* In the case of a cache that can not be deleted, grasp the time when the cache expires and share it with related parties.
# 5. Review after release completion
## 5.1. Nearest hat / failure that occurred during release work and immediately after release
* Examine the presence or absence of items to be checklisted and cooperate with the quality control department.
* Posting on Talknote's "Quality Management (System-based Proper Complete)"