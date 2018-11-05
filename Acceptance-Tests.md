

| **Full Description of Use Story**        | **Acceptance Test(s)**         | **Name(s) of Contributing Developer(s)**  |
| ------------- |:-------------:| -----:|
| | | |
| | | |


```diff
+ this text is highlighted in green
- this text is highlighted in red
```

| **User Story**  | 
|:-------------:|
|User can login with proper credential|
| **Acceptance Test(s)** |
|Positive test: User logs in with correct username and Password|
|Negative test: User logs in with incorrect username and correct Password|
|Negative test: User logs in with correct username and incorrect Password |
| **Name(s) of Contributing Developer(s)** |
|Devdas, Meer| 
| **User Story**  | 
|Admin can add new user to the system|
| **Acceptance Test(s)** |
|Database administrator can create user and assign role to the user directly in database. |
| **Name(s) of Contributing Developer(s)** |
|Devdas|
| **User Story**  | 
|Defects must be imported on the system for system to start its functionality or process. For now, defect information is created manually in the database.|
| **Acceptance Test(s)** |
|Database administrator can run the script to create defects in the database. |
| **Name(s) of Contributing Developer(s)** |
|Farhana| 
| **User Story**  | 
|Admin user can create/update/delete Environment information|
| **Acceptance Test(s)** |
|Positive test: Admin user can access the “Environment Information” UI after login with his credential. |
|Positive test: Admin can create new “Environment” by providing name and description |  
|Positive test: Admin can update existing “Environment” information by updating name or description| 
|Positive test: Admin can delete existing “Environment” information if it is not related to any deployment plan| 
|Negative test: Admin cannot delete existing “Environment” information if it is already related to any deployment plan|
|Negative test: Admin cannot create/update “Environment” information without providing name or description.|
| **Name(s) of Contributing Developer(s)** |
|Farhana, Devdas, Dinesh| 
| **User Story**  | 
|Admin user can create/update/delete Vendor Information|
| **Acceptance Test(s)** |
|Positive test: Admin user can access the “Vendor Information” UI after login with his credential.|
|Positive test: Admin can create new “Vendor” by providing name and description|
|Positive test: Admin can update existing “Vendor” information by updating name or description|
|Positive test: Admin can delete existing “Vendor” information if it is not related to any Application|
|Negative test: Admin cannot delete existing “Vendor” information if it is already related to any Application|
|Negative test: Admin cannot create/update “Vendor” information without providing name or description.|
| **Name(s) of Contributing Developer(s)** |
|Devdas, Michael| 
| **User Story**  | 
|Admin user can create/update/delete Application information and map it to vendors|
| **Acceptance Test(s)** |
|Positive test: Admin user can access the “Application Information” UI after login with his credential.|
|Positive test: Admin can create new “Application” by providing name and description|
|Positive test: Admin can update existing “Application” information by updating name or description|
|Positive test: Admin can delete existing “Application” information if it is not related to any defect yet|
|Positive test: Admin can select “Vendor” for the “Application” |
|Negative test: Admin cannot delete existing “Application” information if it is already related to any defect|
|Negative test: Admin cannot create/update “Application” information without providing name or description.|
| **Name(s) of Contributing Developer(s)** |
|Farhana, Michael | 
| **User Story**  | 
|A user can view defects list|
| **Acceptance Test(s)** |
|Positive test: Any user can access the “Defects List” UI after login with his credential.|
| **Name(s) of Contributing Developer(s)** |
|Devdas, Meer| 

| **User Story**  | 
|A user can search defect.|
| **Acceptance Test(s)** |
|Positive test: Any user can search Defect with defectId or any keyword or string inside the defect description |
|Negative test: User does not get any search result if defect Id or Search String is not valid|
| **Name(s) of Contributing Developer(s)** |
|Devdas, Farhana|
| **User Story**  | 
|CMA can enter defect fix information for each defect.|
| **Acceptance Test(s)** |
|Positive test: CMA can acess the “Defect Fix Detail” UI after login with his credential.|
|Positive test: CMA can create new “Defect” by providing all required information|
|Positive test: CMA can update “Defect fix Detail” by updating required information|
|Positive test: CMA can update status “Defect fix Detail” by updating to next possible status|
|Negative test: CMA cannot update status of “Defect fix Detail” to previous status|
| **Name(s) of Contributing Developer(s)** |
|Farhana | 
| **User Story**  | 
|CMA can group defects for deployment and can Create/Update/Delete the deployment plan for different application and environments.|
| **Acceptance Test(s)** |
|Positive test: CMA can access “Deployment Plan” UI after login with his credential.|
|Positive test: CMA can create deployment plan by providing mandatory information and selecting multiple defects which already have fix information. |
|Negative test: CMA cannot select defect for deployment which has already been deployed. |
|Negative test: CMA can cannot create “Deployment Plan” without planning to deploy in all available environments. |
|Negative test: CMA can cannot plan deploy in test environments before deploying in Dev environments.|
|Negative test: CMA can cannot plan deploy in Production environment before deploying in Test environments. |
| **Name(s) of Contributing Developer(s)** |
|Devdas, Farhana, Meer| 
| **User Story**  | 
||
| **Acceptance Test(s)** |
||
||
| |
| **Name(s) of Contributing Developer(s)** |
|| 

