# mediba System Guidelines

<! - START doctoc generated TOC please keep comment here to allow auto update ->
<! - DO NOT EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE ->


- [How to walk through these guidelines] (%) E 3% 82% A 4% E 3% 83% E 3% 82% A 3% 82% A 3% E 3% 83% 89% E 3% 83% A 3% % B 3% E 3% 81% AE% E 6% AD% A 9% E 3% 81% 8 D% E 6% 96% B 9)
- [Introduction] (#% E 3% 81% AF% E 3% 81% 98% E 3% 82% 81% E 3% 81% AB)
- [Items to consider before developing] (%% E 9% 96% 8 B% E 7% 99% B A% E 3% 81% 99% E 3% 82% 8 B% E 5% 89% 8 D% E 3% 81% AB% E 8% 80% 83% E 6% 85% AE% E 3% 81% 99% E 3% 82% 8 B% E 3% 81% B 9% E 3% 81% 8 D% E 4% BA% 8 B% E 9% A 0% 85)
  - Compliance with the quality control process (% compliance with quality control process) (%% E5% 93% 81% E 8% B 3% AA% E 7% AE% A 1% E 7% 90% 86% E 3% 83% 97% E 3% 83% AD% E 3% % BB% E 3% 82% B 9% E 3% 81% AE% E 9% 81% B 5% E 5% AE% 88)
  - [Function sharing] (#% E 6% A 9% 9 F% E 8% 83% BD% E 3% 81% AE% E 5% 85% B 1% E 6% 9 C% 89)
  - [Performance requirements and architecture] (%% E 6% 80% A 7% E 8% 83% B D% E 8% A 6% 81% E 4% B B% B 6% E 3% 81% A 8% E 3% 82% A 2% E 3% 83% BC% E 3% 82% AD% E 3% 83% 86% E 3% 82% AF% E 3% 83% 81% E 3% 83% A 3)
  - [Whether or not the transition requirement is acceptable] (Either% A 7% A 7% B B% E 8% A 1% 8 C% E 8% A 6% 81% E 4% B B% B 6% E 3% 81% AE% E 5% 8 F% AF% E 5% 90% A6)
  - [Requirements for handling services] (83% BC% E 3% 83% B 3% 81% 86% E 3% 82% B 5% E 3% 82% 8 A% E 6% 89% B 8% 93% E 3% 82% B 9% E 3% 81% AE% E 8% A 6% 81% E 4% BB% B 6)
  - [Source code management] (BC% E3% 83% 89% E3% 83% 9E% B3% E3% 82% B3% E3% 82% B3% E3% 82% B3% E3% 83% % E 3% 83% 8 D% E 3% 82% B 8% E 3% 83% A 1% E 3% 83% B 3% E 3% 83% 88)
Matters to be observed on a daily basis (Elements to be observed on a daily basis) (8% E 6% 97% A 5% E 5% B 8% B 8% E 7% 9 A 84% E 3% 81% AB% E 6% B 3% A 8% 81% 99% E 3% 82% 8 B% E 4% BA% 8 B% E 9% A 0% 85)
  - [Strength of password] (% of password) (B%% E3% 83% 91% E 3% 82% B 9% E 3% 83% AF% E 3% 83% BC% E 3% 83% 89% E 3% 81% AE% E 5% BC% B 7 % E 5% BA% A 6)
  - [Applications to be used] (% of applications used) (A%) E 5% 88% A 9% E 7% 94% A 8% E 3% 81% 99% E 3% 82% 8 B% E 3% 82% A 2% E 3% 83% 97% E 3% 83% AA % E 3% 82% B 1% E 3% 83% BC% E 3% 82% B 7% E 3% 83% A 7% E 3% 83% B 3)
  - [Other notes] (8%% E 3% 81% 9% E 3% 81% AE% E 4% BB% 96% E 6% B 3% A 8% E 6% 84% 8 F% E 4% BA% 8 B% E 9% A 0% 85 )
- [To read before development] (% to be read before development) (% to be read before development) (%% E 9% 96% 8 B% E 7% 99% BA% E 5% 89% 8 D% E 3% 81% AB% E 8% AA% AD% E 3% 82% 80% E 3% 81% B 9% E 3% 81% 8 D% E 3% 82% 82% E 3% 81% AE)
- [Business-specific guidelines] (3% E8% A5% E5% 88% A5% E3% 82% A% E3% 83% 89% E3% 83% A9 % E 3% 82% A 4% E 3% 83% B 3)

<! - END doctoc generated TOC please keep comment here to allow auto update ->

## How to walk this guideline

These guidelines are summarized with reference to IPA, OWASP, KDDI requirements (security checklist) and our quality checklist, and currently the contents of the guidelines are appropriate for developers to consider in application development I will.
Please apply these guidelines referring to the elements necessary for system development related to the characteristics of the system.

- Since we are subject to development in line with these guidelines, we always read it all
   - Check what is written and what kind of things to care
   - Understand the knowledge gained from past cases at our company
   - Understand what IPA, OWASP, or KDDI must comply with
- Check within the team as a development policy such as new development, large scale renovation
   - In particular, handling personal information and security related principles follow the principle guidelines
   - Use it as a check item to ensure that there is no missing consideration before designing or before releasing
- As these guidelines update the contents as necessary, we always check the contents of updates

## Introduction

We place great importance on the impact of our services on society, and the system that supports that service is the responsibility of those involved in the system to provide safe, high quality products.
In this guideline, when we develop and operate the system, we will decide what we want you to understand and protect the people involved in the system.
Even outside the items mentioned here, everyone involved in the system should constantly touch various information, improve the skills and abilities, and maintain quality.

# Matters to consider before developing

### Compliance with the quality control process

The quality management process is established with knowledge gained from past failure cases.
Please check each check item, review, approval.

### Sharing Features

- To ensure that functions and screens to be provided do not cause recognition discrepancies among related parties
  - Write login availability, cache availability, URL, API endpoint etc
  - Identify the use of ads and measurement tags
  - If there is a function to be provided only to a specific user
- Make sure that the created document is properly updated so that leakage does not occur during repair

### Performance Requirements and Architecture

- Response to be satisfied, assuming performance in advance
- In principle, to make the mechanism to minimize DB access as much as possible (maximize use of cache & redundant configuration of cache)
- Consider scalability considering future access increase and data volume increase (scale up, scale out)
- Consider system configuration considering Disaster Recovery (disaster countermeasure)
- Response when bursting, to consider preventive measures to not burst
- DB should be divided according to service scale and specifications and consider the optimum configuration
- Are you considering the architecture considering the case of closing the service

### Whether migration requirements are allowed

- existence of migration data, necessity of creating a migration tool, system shutdown at the time of transition, presence / absence of data maintenance on design / development schedule / man hour, whether there are transition requirements to be taken into consideration at the time of switching To be confirmed

### Requirements for services to be handled

Confirm requirements of service to be handled, clarify functions to be strengthened and establish review points
- Whether personal information is handled
- Whether handling of settlement · points
- Non-functional requirement including SLA


### Source Code Management

- Manage product assets in private repositories of github (under contract with Organization)
- In principle, we will use GitHub Flow and git-flow, but we will optimize with the team according to PJ size and release cycle, etc. We clearly state in README what kind of flow it is going to have as a team common recognition

# Points to be noted on a daily basis

### Strength of password

- Systems that accept multifactor authentication such as tokens and public key certificates are actively used
- Passwords are easy to remember even if they are made with "English word" + "symbol or number" + "system identifier"

### Application to use

- Because Chrome and Firefox applications are likely to be embedded with vulnerabilities, pay close attention to use
- Because Adobe products and Office products are often subject to vulnerabilities, updates are mandatory

### Other notes

- Be careful when clicking the link in the mail, as much as possible when executing the attached file
    - Read carefully the mail address of the person who has been sent
    - Please be careful when it differs from the wording of the usual e-mail or job title
- When you do business outside the office,
 - When bringing the terminal to the outside, use a terminal for taking out
 - Always have a terminal (carry a toilet as well)
 - Make it a screensaver with a password
 - When connecting to WiFi, use trustworthy vendors (charge is better)

# What to read before development

- [How to make an IPA secure website] (https://www.ipa.go.jp/security/vuln/websecurity.html)
- [IPA Security and Programming Course] (https://www.ipa.go.jp/security/awareness/vendor/programmingv2/index.html)
- [Security Checklist] (SecurityCheckList.md)

## Business-specific guidelines

- [Application Development Guidelines] (AppDeveloperGuideline.md)
- [AWS Infrastructure Guideline] (AWSInfraBuildGuideline.md)
- [Security Guidelines] (SecurityGuideline.md)
- [Test Guidelines] (TestGuideline.md)
- [Application Log Guidelines] (AppLogGuideline.md)
- [Release Guidelines] (ReleaseGuideline.md)
- [System operation guidelines] (OpsGuideline.md)
- [Subcontract Development Guidelines] (OutsouceDevelopmentGuideline.md)