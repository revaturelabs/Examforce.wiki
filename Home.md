### I) Installation
1) Create Roles & Profiles <br />
[[Roles and Profiles]]
2) Install Packages <br />
[Custom Objects](https://login.salesforce.com/?ec=302&startURL=%2Fpackaging%2FinstallPackage.apexp%3Fp0%3D04t8Z000000HsFZQA0)

### II) Diagrams
1) ERD
[Examforce.pdf](https://github.com/revaturelabs/Examforce/files/9048659/Examforce.pdf)

2) Dependency Tree
3) Wireframe

### III) Additional Resources
- [[Development Standards]]
- [[Feature Requirements]]



Below is pending review:
### Our application is open for all users with internet access, upon visiting the home page anonymous user is able to sign up for a new account and after username/password authentication able to access customized Home page where individuals will be able to review one or more exams assigned to them by Administrators.

Registration is enabled via Administration panel within Digital Experiences|Workspaces utilizing "Build Your OWN (LWC)" template. After user enters uniquely identifying information (Name, username, password, etc.) a Contact record is created within Salesforce. Contact will automatically relate to an existing Account and profile, both of which are specified within Administration panel | Login & Registration | Registration Page Configuration.
- For account, we created an Account labeled Examforce
- For profile, we cloned an existing Partner Community Login User profile 
     Tip: You will want to periodically revisit this profile to expand its security profile.
- Objects: Standard Account, Contact and User objects
     Tip: User object contacts several useful methods to identify current users. For example, getUserId() method within Userinfo Class. 
 
Moving past User and Contact object onto Assigned_Exam__c and Answered_Question__c:
The purpose of Assigned_Exam__c object is to represent a unique instance(copy) of the Exam__c object, differentiated using auto generated number, so that multiple Individuals are able to take the "same" exam simultaneously. With exam answers stored inside Answered_Question__c object for future reviews. 

Assigned_Exam__c fields:
- Score - Total score achieved by the user out of 100%
-Answered_Question__c fields:
- User Answer - Actual answer provided by an individual (For example, true in a True/False question or C in the multiple choice category)
Answered Correct - A boolean value displaying whether individual correctly answered the question
 
Lastly, Exam__c, Question__c and Question_Pool__c objects:
Exam__c is a collection of Questions and General Information as specified by an Administrator. At the moment, Questions are generated manually and stored within Question__c object which contains majority of required fields, with the exception of Question Categories that are stored within Question_Pool__c object. Question Pools represent questions with related topics, for example all Javascript questions or all Visualforce questions would be assign to a different question pool which will be used to generate a unique Exam as specified by an Administrator. 

