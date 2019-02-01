## 1.First of all
In this guideline, guidelines on application development in mediba are divided  into the following major items, and regulated.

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
- Is there any incomplete variable initialization and initialization timing.
  > If the previous request content does not initialize the variable and deliver　that etc.

- Careful of functions that process one by one in loop processing
  > Destination, subject, body, etc. in mail sending function
- No hard coding that is environment dependent
  > Items that are environment dependent are to be defined in config

- Do not divert(re-use) data items and variables for purposes different from the original purpose
- When doing a logged-in judgment of auID, don't judge by the existence of VTKT in cookie, confirm authentication to coDeisy by using the value of VTKT of cookie
- Test code prepared with the source code as well
- When repairing or deleting an existing logic, be careful of the degrease of parts other than this modified part
  > When logic is complex and collateral by desk verification is difficult, it is necessary to include the normal case of the existing function as a test case

- If the nest becomes deep, consider functionalization
- Make the variable name as meaningful as possible, and do not use temporary variables with meaningless names as much as possible
- Be careful of empty character determination processing
  > In case of PHP, use empty etc.

- Do not use global variables as much as possible
- Prepare a mechanism to prevent double execution

## 3. How to make general application

### 3.1 User management

- When handling personal information and settlement processing, be sure to communicate by SSL
- When using SSL, implement not to use both HTTP and HTTPS to acquire resources in the application (=using HTTPS)

#### 3.1.1 Registration
- Create screen transitions that will agree to the privacy policy
- Be sure to prepare an ID that can uniquely identify the user on the DB
- Password uses one-way hash
 > Use Salt in calculating hash and implement it so that it has a different value even with the same password
- Hash function for password creation recommends * bcrypt *
- For mechanical account creation and access by means of bots, etc., implement countermeasures such as CAPTCHA according to the characteristic of the service

#### 3.1.2 Delete
- In the case of logical deletion, following the privacy policy, delete properly (masking of unnecessary information, deletion of attribute information, etc.)

#### 3.1.3 Login
- It is recommended to implement countermeasures such as account locking in principle for multiple login attempts for the same ID (rough estimate 5 or more)
  > Lock out for a certain period of time after locking, or incorporate password reissue processing depending on the importance of the system

### 3.2 Treatment of information belonging to individuals
- Geo data, face photographs require management equivalent to personal information


### 3.3 Treatment related to billing

#### 3.3.1 Settlement
- au service is to use "au simple settlement"(au kantan kessai) as a rule
  > * Other settlement than "au kantan kessai" will be defined as necessary *

#### 3.3.2 Credit card
- As a general rule mediba does not keep card number
- Do not keep card number as clear text
- Send with the POST method so that it will not be recorded in the access log
- The first 6 digits and the last 4 digits of the card number can be saved

#### 3.3.3 Security
- Make it connectable to the commercial environment only from the security room
  > Or, only those who are permitted to connect can connect with a specific terminal
- Only released with approval by the quality control department
  > Get approval for all development-related reviews
- Personal information and settlement information should be managed in a separate database from contents

### 3.4 Handling points
- Since there are multiple states such as provisional grant, definite grant, cancellation, etc., design should be made considering that point processing according to the state is executed
- Points have currency value, so ensure security equivalent to billing system

### 3.5 Error handling
* Screen display
  - Make sure that an appropriate error screen is displayed even when an unexpected exception (connection error, data inconsistency, etc.) occurs
  - Defining default and else values ​​in a conditional branch
  - For PHP, try / catch
* Timeout setting
  * Set timeout for connection with the opposite system, data processing such as batch, etc. and error handling when exceeding it
  * The timeout setting value should be set to a value that is consistent with the opposite system or middleware
* Log output
  * Set to output logs when ERROR / WARNING
  * Refer to the log guidelines for log output items
* Monitor settings
  * All services are to be linked with the monitoring system in principle
  * To set the monitoring, set the alert level appropriately

### 3.6 Session handling
- Session management should use DB as a rule
- Session ID should be implemented using the generation logic attached to the framework or implemented and used so that it can not be easily guessed when implementing it independently

### 3.7 Cache handling
- Clarify the presence / absence of cache for all requests and grasp the scope of impact
  > If you do not set cache-control, unintended behaviors may occur because it depends on the browser
- Be sure to set expire
- Clarify and design what cash is to be cached at which layer

### 3.8 Handling of Cookies
Cookie management is performed for each service (or for each domain), and care should be taken as described below.

- Notes on storage
  - Do not store personal information or information belonging to individuals
  - Do not store more than 4 KB of data in the same cookie
  - When setting Expire, max-age, do not set it as a permanent period and make settings according to the usage
- Notes on issuance
  - If you use the same name for cookie name, be sure to check it as unexpected harm will come out
  - Concerning the use of cookies in auone.jp and auone.jp subdomains, check with KDDI as necessary
  - When Expire and Max-age are set, Max-age takes precedence

### 3.9 Handling of tags

Since the following tags may cause unintended behavior, it is necessary to manage and understand the scope of impact.

- Ad tag
- Measurement tag
- One Tag

## 4. Server side application (API) development
Items you would like to keep in mind when developing API (mainly RESTFul) are described below.

### 4.1 Authentication method when calling API
- If the API wants to accept requests only from a specific server, use token-based authentication
- Token to be issued should be different for each service
- Place the token in the HTTP header and communicate with HTTPS

### 4.2 How to properly handle requests
- It is assumed that requests from users will be unexpected
- Validation should be done before processing
- Do not store the requested one in the DB as it is, reject what you do not want to store (do not process) as an error

### 4.3 Linking with the database
- Do not hard-code DB connection password to source code
- Call from environment variables
- Use local network unless there are special requirements

#### 4.3.1 When using RMDB
- Perform optimization using EXPLAIN
- Always use the prepare statement and do not pass the value directly to the DB

#### 4.3.2 When using KVS
- EXPIRE value is set appropriately
- Designation of assignment destination and weight are set
  - The server setting in cache of yii, the setting of weight is properly done
- In principle, Key value should not be automatically generated by hashing, but should be specified as Prefix
  - hashKey: false
  - keyPrefix: Fixed project (excluding cases where hash is required such as restriction of maximum character string length (trade-off with merit of hash))

### 4.4 Safe Debugging Method
As a premise, there are conventions as below:
- Do not use debug codein commercial environment
- Comments that are not suitable for commercial environments such as unnecessary debugging codes and comments have been deleted

For safe debugging, please
- Use the program standard log level or prepare a function dedicated to the debug log and set a flag judgment function similar to the log level
- Select the contents of the log to be output according to the log level
- Make the log level itself dependent on the httpd environment variable

### 4.5 Availability maintenance
- Designing to assume that APIs are operated on multiple servers
  - Do not write shared data to local disk

### 4.6 About log output by API
- Specify the server name, time stamp etc in the log on supposing with AWS
- Isolate the log level in the operation phase and do not output the debug log in the production environment

### 4.7 Redirector function
- Redirect destination must be managed in the DB or redirected only for authorized URL using signature

### 4.8 Version control
- Manage versions so that you can grasp the state of access to each version
- Control process by version and maintain healthy condition

## 5. Front-end application development
The items you want to keep in mind when developing front ends such as HTML, Ajax, Single Page Application, etc. are described below.

### 5.1 Handling of user input values ​​and response values ​​from DB
- Manipulating values ​​via DOM must always be sanitized using a text function etc., on the premise that an illegal character string is included
- When outputting return values ​​from API and DB, always escape and sanitize as XSS measures

### 5.2 Prevent request forgery
- When sending a request from the front end to the API, use one of the following values ​​to prevent counterfeiting of requests (CSRF countermeasure)
  - Server generated tokens
  - Session ID (Recently many frameworks are compatible)

### 5.3 About using JSONP
- Do not use JSONP as a rule
  - When it is necessary to use it by all means review and confirm the safety of the program source and implement it so that sensitive information is not included in the information in the file accessed via JSONP

### 5.4 Javascript created by others (third party)
- If you need to load Javascript created by others for advertisement display etc., please allow Javascript only from trusted sources
- Static Javascript source file is preferable, but if it is not so, check it using HTTP transaction etc. so that it is not read from the site which Javascript does not understand
- Obfuscated external Javascript is to refuse as a security reason

## 6. Smartphone application development

### 6.1 Authentication and password management
- Do not use PIN for content that requires authentication (such as premium content), use password (based on policy) for authentication
  - In rare cases, the device itself may have password generation function, but do not use it because entropy is suspicious
  - Biometric authentication other than fingerprint authentication provided by iOS is not yet a reliable technology and should not be used
- When storing passwords in memory, be sure to erase them from memory after use is over
- If the service to be provided deals with very sensitive information such as charges and so on, introduce multi-factor authentication
- When device authentication is required, do not use UID or MAC address, generate device token when installing or registering account.
  - The generation method shall be hash (random key + OS version + current date and time + package file name), etc., completely uniquely so that a similar hash value is not calculated on another device
  - This device token can be used as session ID and encryption key
- If you make a mistake in the password, you intend to generate a Delay of about 2 seconds and lock out by about 10 attempts
- Hash generation using SHA-2
- It is recommended that the user notify the strength when creating the password

### 6.2 Reverse engineering measures
- Abstraction as a static C library
- Obfuscating the entire code using paid or open source tools
- Make sure that the debugger is not attached to the process
  - Example) android: debuggable = "false"
- On Android, logging written before reboot is readable by any application, so you should turn off logging
- iOS 4.3 and Android 4.0 or less are excluded from targets because memory contents can be dumped

### 6.3 Communication
- Designing applications under the premise that lines and WiFi provided by ISP are not secure
- Be sure to check that the SSL certificate is valid
- Check the domain to communicate with the application (especially when updating the application internally, check the tokens and allow updates only on communication from the authorized system)
- To introduce a mechanism that refuses HTTP communication as a countermeasure against tools to tamper with HTTPS communication using SSLStrip and others
- If possible, make sure you know that you are SSL communicating on the UI
- to use a certificate signed with a trusted CA

### 6.4 Secure storage of data
- To distinguish what kind of data is stored in the device and to divide how to store and use data according to the level
- Implement it so that sensitive information is not saved in the device but saved on the server side
- Do not save cache data or temporary data on shared storage
- When saving sensitive information, save it after encrypting it using AES etc. (Be careful not to be displayed in cache or log)
- When generating the encryption key, use PBKDF 2 and stretch the hash value (about 1000 times depending on the capacity of the system)
- Save the encryption key on the memory for the minimum time and erase it immediately when it is finished
- Never save the password in clear text!
- Use iOS keychain when saving passwords and other sensitive data fragments of small data size (such as keys and login tokens) in iOS.
- When displaying sensitive information on the UI, erase it from the memory immediately after the display is completed
- Do not save sensitive information in common string variables, use arrays etc (there are cases where you can still reference even if new values ​​are substituted in memory)
- Do not store sensitive information on external storage such as SD card
- Incorporate a mechanism that can delete sensitive information using remote wipe etc.
- To substitute data such as account number that does not need to be directly displayed to the user with a token or the like and not to store unnecessary sensitive information on the device

### 6.5 Session management
- The application activates the login status of the user, and checks it at the screen transition
- Release the memory if the user's session expires
- Designed so that the session ID can be invalidated on the server side
- To invalidate expired sessions, we recommend that you keep fewer timeout values

### 6.6 About using third party libraries and code
- Check whether it is a trusted library, before use
  - Sharing within the company and keeping it structured so as to obtain approval
- Manage the name and version of the framework to be used, and keep track of patches and vulnerability information
- If you have external resource provision (Javascript etc) such as ad network, please check with us beforehand whether it is safe to pay attention or not

### 6.7 About provisioning, distribution and testing
- Implement a compulsory update so that the provider can control the application version on the provider side
- Delete older version applications with security issues from AppStore etc.
- Perform API vulnerability testing on a regular basis
- Before releasing, make sure that obfuscation processing is being done
- use a certificate issued from a trusted CA and sign the application


## 7. Internal application handling personal information

Please pay attention to the following points when developing in-house application handling personal information.

- In principle, there is no function to download all items at once
- Designing as browsing, editing, deleting etc as an architecture based on Need-to-know, it can divide the authority for required functions and give it
- Designed to be able to acquire operation history
  - Operation history should be saved for at least 1 year
- Restricting access sources
- E-mail address, address and telephone number are partially masked with an asterisk except for really necessary screens
- Do not include personal information in GET request