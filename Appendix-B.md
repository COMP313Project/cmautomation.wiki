## Test Plan
### Goals
* New users can be created successfully
* Users can login into the system.
* Users can create/update/ delete defect-fix/change information.
* All information regarding deployment of defect-fix/changes are stored in real time and always in sync.
* The new system will reduce time for record keeping by great extent and thus increase CM team efficiency.
* The new system will reduce risk of data loss and error which were caused due to multiple file handling.

### Assumptions

Any assumptions which may affect the understanding or execution of this plan should be recorded here:

* Additional should have functionalities
* Bugs fixing or debugging

### Risks and Assets

* MySQL DB implementation
* Bugs during the testing

### Scope

* The project scope includes:
* The user will be able to login after entering credentials.
* System administrator will be able to import defect information from existing bug tracking system through database script
* User will be able to insert/update/delete changes/defects fixes in the system.
* The user will be able to search any defect-fix/change in the system
* Below are the functionalities of the system which are out of scope for the project
* Exporting data to PDF, word and excel format.
* Functionality of building deployment/release schedule.
* Role based user access functionality.
* Report generation & printing functionalities

### Features To Be Tested

**Should Have**

| **SL**        | **Story**         | **Estimate (hr)**  |
| ------------- |:-------------:| -----:|
| 1.      | User can search defect list using the application| 15 |
| 2.      | A user can view the defect dependency while creating deployment plan.     |   18 |
| 3. | A user can search deployment list plan using Application and Deployment Title.     |    20 |

**Could Have**

| **SL**        | **Story**         | **Estimate (hr)**  |
| ------------- |:-------------:| -----:|
| 1.      | System can export all defects related information in a document file or an excel file.| 25 |
| 2.      | UI will be created for “User Creation & Role Assignment”    |   20 |
| 3. | A user can search deployment list plan using Application and Deployment Title.     |    20 |

**Features Not To Be Tested**

| **SL**        | **Story**         | 
| ------------- |:-------------:|
| 1.      | Report functionality for individual defect fix | 
| 2.      | Report functionality for Deployment Plan  |  
| 3. | Import all the user credential  |   