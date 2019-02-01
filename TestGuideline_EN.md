# Introduction
In this guideline, we divide the guidelines on test activities in mediba into the following major items, respectively.

# 1. Basic idea of guidelines
## 1.1 Purpose
These guidelines are intended to facilitate testing activities in system development, to prevent the introduction of defects and to provide stable quality.

## 1.2. Scope
It applies to test activities in system development.

## 1.3. Management of these guidelines
The management of this guideline is the quality control department.
These guidelines will be revised as necessary when it is judged that review is necessary.
These guidelines will be posted on sites that can be viewed from within the company.

# 2. Test plan
## 2.1 What is a test plan?
Let's create a master test plan in the early stages of development.
The master test plan is a document prescribed in IEEE 829-2008 which is the standard of the document to be created in the test process in software development and is a test design method (approach) so that the test in the target project can be successful, And the content summarizing the way of thinking.

## 2.2 Items to be defined in the test plan
### 2.2.1 Test overview
Define the overview of what kind of tests will be performed on the target service and target system.
### 2.2.2 Test purpose
Define the test execution purpose.
Define for each test type such as function test, performance test, load test, security test for test level such as unit test, combination test, comprehensive test.
### 2.2.3 Target system and test scope
Define the test target system and the test scope for each test level.
### 2.2.4 Test schedule
Define a test schedule for each test level so that you can achieve the purpose of the test.
### 2.2.5 Test execution environment
Define the environment under which the test is executed and the environmental conditions such as device, OS, browser, native application and so on.
### 2.2.6 Communication plan, stakeholders
Define defect report tool, members who need implementation result/ test report, bug separation members, project manager etc.
### 2.2.7 Test criteria
Define start conditions, termination criteria, interruption criteria, additional criteria, and so on.
### 2.2.8 Test Deliverables
Define deliverables such as Master Test Plan, Level Test Plan, Test Design Document, Test Case, Defect Report, Test Report.
## 2.3 Items to be defined in the test plan
Items to be mainly aware of in test execution are described below.

### 2.3.1 About test level
* Define the test level to be performed depending on development scale, importance level, difficulty level, purpose of service, etc. and details to be executed at each test level.
* Test level refers to the stage of test work to systematically manage in a development project, such as unit test, join test, and comprehensive test.
* In mediba, projects that satisfy the following conditions are handled as development projects with high importance and difficulty level. Let's run the test level on multiple levels.

    * New construction service, system
    * Large scale renewal
    * Project that dealt with acquisition / display of personal information
    * New development and reconstruction related to point function
    * New development/modification related to billing function
    * Projects with high SLA standards (Life Media, KDDI Service, etc.)
    * Business requirements and operational requirements are complicated and the difficulty level of the overall requirement is high
    * New and existing development deal with Advertisement 
    * A case using a new design method at the front end
    * Project having concern about display depending on device model


* Below is a list of test levels and corresponding executing personnel and testing environment.
    * In principle, the executing staff will be responsible for the relevant test level.

| Test level | Implementation responsibility | Test environment |
| ------------- | ------------------------------------------------- | --------------------------- |
| Unit Test | Development Engineer | Development Environment |
| Integration Test | Development Engineer / Quality Control Officer | Development Environment / Staging Environment |
| Comprehensive Test | Service Representative / Quality Control Officer | Staging Environment / Commercial Environment |

* The conditions under which tests are divided into each test level are as follows. (Under consideration of detailed image condition below)

| Development system | KDDI service grade | Personal information handling | Settlement · Charging · Point related function | Development scope | Unit test implementation | Integration test implementation | Comprehensive test implementation |
| ------------ | ------------------------ | -------------------- | ---------------------------------- | -------------------- | ---------------- | ---------------- | ---------------- |
| au service | carrier grade | yes | yes | new | ○ | ○ | ○ |
| au service | carrier grade | yes | yes | added / repaired | ○ | ○ | ○ |
| au service | career grade | yes | yes | large scale renewal | ○ | ○ | ○ |
| au service | carrier grade | no | yes | new | ○ | ○ | ○ |
| au service | carrier grade | no | yes | addition / repair | ○ | ○ | ○ |
| au service | carrier grade | no | yes | large scale renewal | ○ | ○ | ○ |
| au service | carrier grade | yes | no | new | ○ | ○ | ○ |
| au service | carrier grade | yes | no | addition / repair | ○ | ○ | ○ |
| au service | career grade | yes | no | major renewal | ○ | ○ | ○ |
| au service | carrier grade | no | no | new | ○ | ○ | ○ |
| au service | carrier grade | no | no | addition / repair | ○ | ○ | ○ |
| au service | career grade | none | none | large scale renewal | ○ | ○ | ○ |
| au service | quasi-carrier grade | yes | yes | new | ○ | ○ | ○ |
| au service | Internet grade | yes | yes | new | ○ | ○ | ○ |
| mediba own company | - | yes | yes | new · added · repair | ○ | ○ | ○ |

# 3. Unit Test
* In the unit test, we verify whether the behavior of program(unit level) is as specified by the specification.
* Writing unit tests will lead to clarification and guarantee of specifications by describing the specifications of the target classes and methods as programs that operate.
* It is common to conduct testing by using a testing framework supported by various frameworks.
* It is desirable that the test code be managed in the same repository as the product code, incorporated in the CI environment and continuously executed automatically.
* The continued execution of automated tests can be a great help in expanding and refactoring.
* Also, as compared with the correction cost of bugs detected at the subsequent test level, if the minor bugs can be eliminated during the unit testing, the correction cost is lower. And in subsequent tests, we have advantage of focusing on dealing with specification bugs only.

## 3.1 Unit Test Pattern
Below is a pattern to effectively unit test. (Reference: http://xunitpatterns.com/)

* Automated test
    Make the test ready to run at any time
* Stable test
    * It is undesirable that the results are not constant for each test run, and need to be corrected
* Test as document
    * Test case is the most accurate document and can be read as specification
* Localization of the problem
    * Describe the test in small units to make it easier to identify the problem when the test fails
* Clear test
    * A test code with low readability is low in maintainability and affects the quality of the test, so describe it simple and easy to understand
* Independent test * Each test is not dependent on execution order
    * Independent tests are easy to add and change
    * Independent testing facilitates distributed execution
## 3.2 Viewpoint of unit test
### 3.2.1 About white box test and black box test
* White box test is a code viewpoint test
* Black box test is a behavioral test
    * Even if the coverage rate is high, if there is an error in behavior it is a bug
    * Even though we do not care about the coverage and test it randomly, it is difficult to find a code that have not been tested
* Note that it is not enough to go only one way
### 3.2.2 White box test
* What is the white box test?
    * Test to find bugs by executing statements, branches, conditions, etc. in code
    * Every statement, branch, condition must be executed once
    * Coverage rate (coverage rate): The percentage of statements, branches, conditions executed in the test

#### 3.2.2.1 Classification of indicators of white box test
##### 3.2.2.1.1 Statement coverage (covered by command) / C0
Percentage of statements executed at least once among all statements (instructions, statements) in the source code

##### 3.2.2.1.2 Branch Coverage (Branch Coverage) / C1
Percentage of branches that were tested at least once among all branches (branches) in the source code.
It is necessary to execute both when the condition is satisfied and when it is not taken.

##### 3.2.2.1.3 Condition Coverage (Conditional Coverage) / C2
Percentage at which both conditions of　success  and failure have been executed for the condition set in the branch.
When a plurality of conditions are set in the branch, whether execution for each condition is checked.

3.2.2.2 Concept of various coverage
```
public function myFunction ($ type)
{
if ($ type == 'A' || $ type == 'B') {
echo "Process 1";
} else {
echo "Process 2";
}

if ($ type == 'C') {
echo "Process 3";
}
}
```

* Statement coverage (coverage of instructions) / C0
  * The test case consists of the following two coverage ratios of 100%
    * $ type == "A" TRUE (process 1)
    * $ type == "C" TRUE (process 2)
* Branch coverage (branching coverage) / C1
  * The test case consists of the following 4 coverage rates 100% (2 * 2 = 4 ways)
    * $ type == "A" or $ type == "B" TRUE, $ type == "C" TRUE (invalid)
    * $ type == "A" or $ type == "B" TRUE, $ type == "C" FALSE
    * $ type == "A" or $ type == "B" FALSE, $ type == "C" TRUE
    * $ type == "A" or $ type == "B" FALSE, $ type == "C" FALSE

* Condition coverage (coverage coverage) / C2
  * The test case has the following 8 coverage ratios of 100%
  * Disassemble the first condition and capture it as three branches (2 ^ 3 = 8 ways)
    * $ type == "A" TRUE, $ type == "B" TRUE, $ type == "C" TRUE (invalid)
    * $ type == "A" TRUE, $ type == "B" TRUE, $ type == "C" FALSE (invalid)
    * $ type == "A" TRUE, $ type == "B" FALSE, $ type == "C" TRUE (invalid)
    * $ type == "A" TRUE, $ type == "B" FALSE, $ type == "C" FALSE
    * $ type == "A" FALSE, $ type == "B" TRUE, $ type == "C" TRUE (invalid)
    * $ type == "A" FALSE, $ type == "B" TRUE, $ type == "C" FALSE
    * $ type == "A" FALSE, $ type == "B" FALSE, $ type == "C" TRUE
    * $ type == "A" FALSE, $ type == "B" FALSE, $ type == "C" FALSE

#### 3.2.3 Black box test

* What is the black box test?
  * Test to see if the correct result is output as specified for a certain input
  * Pay attention to inputs and results and judge pass / fail of the test

##### 3.2.3.1 Equivalent splitting method

* A method of preparing respective representative values of "Valid equivalence" which is the input value expected by the program and "invalid equivalent", and confirming the execution result by using them as input values
  * Valid equivalence is greater than or equal to 0 and less than 1000, invalid equivalence is less than 0 and above 1000

##### 3.2.3.2 Boundary value analysis method

* How to check the execution result by executing the program with the value that is the boundary between the valid equivalence and the invalid equivalence as the input value
  * If the valid equivalence is greater than or equal to 0 and less than 1000, invalid equivalence is less than 0 and greater than or equal to 1000
    * Boundary values are -1, 0, 999, 1000

## 4. Performance test

It verifies the performance whether performance satisfying the requirement comes out.
Measure the processing capacity and response time per unit time by checking the content, quantity, and density test data that imitates actual work and check whether it is within the assumed range.

### 4.1 Validation contents by test type
#### 4.1.1 Target Performance
##### Validation contents
* Performance verification at peak time
* Number of concurrent accesses (instantaneous wind speed)
  * It meets the performance requirement value by considering increase of the number of accesses in the future
  * If the centralized access is predicted on a specific day / time after release, such as New Year's holidays, the performance test need to be conducted at these estimated number of accesses. Or the workaround measures in operation have been decided (for example: increase the number of servers)
* Response Time
  * Response time under each condition satisfies the requirement for user access
    * Response time in consideration with E2E is not measured by tool, so be careful
* Transaction data volume
  * Considering data volume increase in the next two years
    * It meets the response requirement for user access
    * It meets the requirement of batch processing (for example, processing is completed within 10 minutes in the case of 10 minute cycle processing)

##### Confirmation method
* Assumption at appeal or peak traffic time period (average x concentration rate)

#### 4.1.2 Stress check / limit performance
##### Validation contents
* Verification of burst line
  * Not only verification that satisfies the specified performance requirement but also confirm the limit value to what system can withstand

##### Confirmation method
* Increase about 5 req / sec

#### 4.1.3 Long time driving
##### Validation contents
* Stable operation verification

##### Confirmation method
* Continue to take peak traffic for more than 10 minutes

### 4.2 Items to be checked at the time of verification
* Report throughput, number of errors in load tool
* Web server resource (CPU, memory, loadaverages, DiskIO)
* DB resources
* Slow query
  * As a general rule, queries that take 100 ms or more are targets of tuning, excepting for those having specific reasons
  * Reference: SLA with KDDI regarding response is "average response time 2 seconds, latest delay 4 seconds"
* Cache Hit Ratio (to check in a state where the cache is effective and not effective)
* Error log

### 4.3 Test scenarios creation points.

* Number of requests to each page are calculated from PV ratio
* Pages and functions focused on appeal etc.

Assuming actual operation, confirm whether the following points have been followed in the scenario

* Transaction type
  * Scenarios corresponding to each transaction types(read, write, composite) are prepared
    * Get data by accessing a specific URL by Get
    * Data creation / update by Post / Put / Patch etc.
    * Data deletion by Delete
    * Even if the frequency of use is low, those that are assumed to have a high specific load such as file DL and list display will be examined

* Places subject to load
  * A scenario assuming the load situation on each resource and module is prepared and the following items are included as confirmation items
    * Cache design
      * Cache hit ratio, cache type (page, memory, query, CDN)
    * Consideration of parallel resources, number of DB connections
  
  * The part to be measured in one scenario are clarified ( Don't test on server stand alone)
    * Cache mechanism
    * Web server
    * DB
    * Other (KVS, etc.)

* The cases of load increasing etc are considering 
  * Momentary load increase due to burst traffic etc.
  * Load time
  * Load rise speed, trend

* Responding to events
  * In certain events (such as day of Smart Pass), changes in UI and conductors may occur, and loading methods and locations may differ significantly from normal times. In such a case, create a separate scenario that takes the following into account and test it
    * Variations in page capacity, such as number of images and image size
    * Dynamic module that becomes effective only at event
    * Difference in amount of data to be referenced, data type

### 4.4 Creating a Test Environment

Being in an environment assuming actual operation

* Server resource
  * Differences in performance between test resources and commercial resources, such as CPU and memory, can be considered
* Cache mechanism
  * Cache mechanism dependent on HW has the same configuration as commercial
* Replication
  * Being able to consider resources that run in parallel
    * Replication, write delay, etc.
* Database
  * The amount of test data is to be considered in operation in a commercial environment
  * Make the environment suitable to the commercial environment as much as possible.
    * Data type (file, text etc)
    * Data length
    * Number
    * Capacity per file
    * Overall capacity