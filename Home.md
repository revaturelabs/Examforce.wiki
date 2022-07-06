This application is open for all users with internet access, upon visiting the home page anonymous user is able to sign up for a new account and after username/password authentication are able to access the customized Home page where individuals will be able to review one or more exams assigned to them by Administrators.



### I) Installation
1) Create Roles & Profiles <br />
[[Roles and Profiles]]
2) Install Packages <br />
[Examforce](https://login.salesforce.com/packaging/installPackage.apexp?p0=04t8Z000000tcG2QAI)
3) Registration is enabled via Administration panel within Digital Experiences|Workspaces utilizing "Build Your OWN (LWC)" template. After user enters uniquely identifying information (Name, username, password, etc.) a Contact record is created within Salesforce. Contact will automatically relate to an existing Account and profile, both of which are specified within Administration panel | Login & Registration | Registration Page Configuration.

### II) Diagrams
1) ERD
[Examforce.pdf](https://github.com/revaturelabs/Examforce/files/9048659/Examforce.pdf)

2) Dependency Tree
3) Wireframe

### III) Additional Resources
- [[Development Standards]]
- [[Feature Requirements]]



Below is pending review:




- For account, we created an Account labeled Examforce
- For profile, we cloned an existing Partner Community Login User profile 
     Tip: You will want to periodically revisit this profile to expand its security profile.


