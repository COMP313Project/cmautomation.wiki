### Test Objectives

* User management functionality created
* Functionality to create & track defect-fixes/changes for all the applications from the vendors at all the environments are implemented.
* Search functionality for defect-fix/change information is implemented in the system. 

###  Types Of Testing

**Unit Testing**

The strategy for unit testing of individual subsystems is described. This includes an indication of the subsystems that will undergo unit tests or the criteria to be used to select subsystems for unit test. Test cases are NOT included here.

**Integration Testing**

The integration testing strategy is specified. Describe the tests that will be performed in order to verify the interfaces between the subsystems of the software system. This section includes a discussion of the order of integration of subsystems. Test cases are NOT included here.

**Acceptance Testing**

The strategy for testing the software once it has been installed on the user site is specified. This section includes a discussion of the order of acceptance by software function. Test cases are NOT included here.

**Stress Testing**

Not Applicable

**Performance Testing**

Refer to the functional requirements that specify acceptable performance.

**Testing Tools**

Describe the tools that you will use for testing

### Schedule and Deliverables

| **SL**        | **Task**         | **Effort (person days)**  |  **Duration (days)**  | **Dependencies**  |
| ------------- |:-------------:| :-------------:|:-------------:|-----:|
| 1.     | Design all of Prototype| 3 |2 | |
| 2.      | Database Design      |   3 |2 |1 |
| 3.      | Create Project documentation      |   6 |6 |1,2 |
| 4.      |Design project structure (MVC)      |   1 |1 |1,2 |
| 5.      | Develop and test “Log-in” UI     |   1 |1 |1,2 |
| 6.      | Develop and test “Home Page” and integrate with “Log-in”      |   1 |1 |1,2 |
| 7.      | Develop and test “User Creation and Role Assignment UI     |   2 |2 |1,2 |
| 8.      | Create DB script to get Defect information    |   1 |1 |2 |
| 9.      | Develop and test “Defect List UI”      |   2 |2 |1,2,8 |
| 10.      | Develop and test “Defect Fix Detail UI” and integrate with “Defect List UI”    |   3 |3 |1,2,9 |
| 11.      | Develop and test “Deployment plan list UI”     |   2 |2 |1,2 |
| 12.      | Develop and test “Deployment plan” UI and integrate with “Deployment plan list UI”      |   3 |3 |1,2,11 |
| 13.      | Develop and test “Deployment Checklist” UI and integrate with “Deployment plan list UI”     |   3 |3 |1,2,11 |
| 14.      | Develop and test “QA Checklist” UI and integrate with “Deployment plan list UI”     |   3 |3 |1,2,11 |
| 15.      | Create test data     |   2 |2 |2 |
| 16.      | Perform system test      |   4 |4 | |
| 17.      | Defect fix and perform test again      |   5 |5 |16 |
| 18.      | Perform Acceptance test       |   2 |2 |17 |
| 19.      | Deploy the solution      |   3 |3 |18 |
