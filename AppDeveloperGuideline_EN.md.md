## 1.First of all
In this guideline, guidelines on application development in mediba are divided into the following major items, and each sets it.

* How to make general application
* Server side application (API)
* Front end application
* Smartphone application
* Internal application handling personal information

##### Documents to be referred to
Some of the things mentioned in this guideline, especially matters related to security, are made with reference to the following documents.
Since very useful information is stated, developers should always read them regardless of their area.

* [OWASP Top 10: Ja] (https://www.owasp.org/images/7/79/OWASP_Top_10_2013 _ JPN.pdf)
* [OWASP Mobile Security Project: En] (https://www.owasp.org/index.php/OWASP_Mobile_Security_Project)


## 2. Common precautions on programming
- Is there any incomplete initialization timing and variable initialization
  > If the previous request content does not initialize the variable and remains dragged etc.

- Watch out for functions that process one by one in loop processing
  > Destination, subject, body, etc. in mail sending function
- No hard coding that is environment dependent
  > To make things that are environment dependent are to be defined in config

- Do not divert data items and variables for purposes different from the original purpose
- When doing a logged-in judgment of auID, it does not judge by the existence of VTKT in cookie, it is confirmed authentication to coDeisy using the value of VTKT of cookie
- Is the test code prepared with the source code as well?
- When repairing or deleting an existing logic, be careful of the degrease of parts other than this refurbished part
  > When logic is complex and collateral by desk verification is difficult, it is necessary to fold the normal case of the existing function as a test case

- If the nest becomes deep, consider functionalization
- Make the variable name as meaningful as possible, and do not use temporary variables with meaningless names as much as possible
- Be careful of empty character determination processing
  > In case of PHP, use empty etc.

- Do not use global variables as much as possible
- Prepare a mechanism to prevent double execution