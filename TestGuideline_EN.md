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

| Development system | KDDI service grade | Personal information handling availability | Settlement · Charging · Point related function presence / absence | Development scope | Unit test implementation | Concatenation test implementation | Comprehensive test implementation |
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