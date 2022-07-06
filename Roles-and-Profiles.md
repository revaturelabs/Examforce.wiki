## Create Roles
- Administrator under the CEO role.
- Instructor under the the Administrator role.
- Create a Test Taker role underneath the Instructor role.

## Create Profiles
1) Clone Sales Manager profile to create the Instructor profile
  - Add read permissions to the Case Object
  - Assign to Users in the Instructor role
2) Assign the System Administrator profile to Users who are in the Administrator role
3) Clone the Standard User profile and assign new profile to those who are in the Test Taker role
  - Provide them CRE access to:
    - Assigned_Exam__c
    - Answered_Question__c
  - As well as read access to:
    - Question_Pool__c
    - Exam__c