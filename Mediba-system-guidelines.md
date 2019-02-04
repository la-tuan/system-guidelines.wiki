## How to walk this guideline

These guidelines are summarized with reference to IPA, OWASP, KDDI requirements (security checklist) and mediba's quality checklist, and the contents of the guidelines are appropriate for developers to consider in application development.
Please apply these guidelines referring to the elements necessary for system development related to the characteristics of the system.

- Since development in mediba is in line with these guidelines, it is necessary to read them all.
   - Confirm what is written and what kind of things to care
   - Understand the knowledge gained from past cases at our company
   - Understand what IPA, OWASP, or KDDI must comply with
- Check within the team as a development policy such as new development, large scale renovation
   - When handling with personal information and security related, it is necessary to follow the guidelines in principle
   - Use it as a check item to ensure that there is no missing consideration before designing or before releasing
- As these guidelines update the contents as necessary, always check the contents of updates

## Introduction

Our services play an importance roles on society, so providing systems that support these services with safe, high quality products is the responsibility of people involved in those systems.
In this guideline, we describe contents what we want people involved in developing and operating our systems to understand and protect. Even outside the items mentioned here, everyone involved in the system should constantly touch various information, improve the skills and abilities, and maintain quality.

## Matters to consider before developing

### Compliance with the quality control process

The quality management process is established with knowledge gained from past failure cases.
Please　observe each check item, review, approval.

### Functions Sharing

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