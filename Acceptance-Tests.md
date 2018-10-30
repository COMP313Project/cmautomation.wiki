![](https://lh5.googleusercontent.com/-Z1l_YhsYzE46x7PK4vmwBxQdSF8-dZj-rLVzzpSaTzv3QBPlTPJ97ZB4gnO2tSLgQ8w0bzSJyZ0HXnWNBzaJdGo5LxMUzBOgqD5Z3OnyeJ1dB_Xt0gSoSMs6eVmQrlh3iGehSKr)

| **Full Description of Use Story**        | **Acceptance Test(s)**         | **Name(s) of Contributing Developer(s)**  |
| ------------- |:-------------:| -----:|
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
|User can login with proper credential	|Positive test: User logs in with correct username and Password

Negative test: User logs in with incorrect username and correct Password


Negative test: User logs in with correct username and incorrect Password
	| |
|Admin can add new user to the system	|Database administrator can create user and assign role to the user directly in database.	| |
|Defects must be imported on the system for system to start its functionality or process. For now, defect information is created manually in the database.	|Database administrator can run the script to create defects in the database.	| |
|Admin user can create/update/delete Environment information	|Positive test: Admin user can access the “Environment Information” UI after login with his credential.

Positive test: Admin can create new “Environment” by providing name and description

Positive test: Admin can update existing “Environment” information by updating name or description

Positive test: Admin can delete existing “Environment” information if it is not related to any deployment plan


Negative test: Admin cannot delete existing “Environment” information if it is already related to any deployment plan


Negative test: Admin cannot create/update “Environment” information without providing name or description.
	| |
|Admin user can create/update/delete Vendor Information	|Positive test: Admin user can access the “Vendor Information” UI after login with his credential.

Positive test: Admin can create new “Vendor” by providing name and description

Positive test: Admin can update existing “Vendor” information by updating name or description

Positive test: Admin can delete existing “Vendor” information if it is not related to any Application


Negative test: Admin cannot delete existing “Vendor” information if it is already related to any Application


Negative test: Admin cannot create/update “Vendor” information without providing name or description.
	| |
|Admin user can create/update/delete Application information and map it to vendors	|Positive test: Admin user can access the “Application Information” UI after login with his credential.

Positive test: Admin can create new “Application” by providing name and description

Positive test: Admin can update existing “Application” information by updating name or description

Positive test: Admin can delete existing “Application” information if it is not related to any defect yet

Positive test: Admin can select “Vendor” for the “Application” 

Negative test: Admin cannot delete existing “Application” information if it is already related to any defect


Negative test: Admin cannot create/update “Application” information without providing name or description.
	| |
|A user can view defects list	|Positive test: Any user can access the “Defects List” UI after login with his credential.
	| |
|A user can search defect.	|Positive test: Any user can search Defect with defectId or any keyword or string inside the defect description  

Negative test: User does not get any search result if defect Id is invalid
	| |
|CMA can enter defect fix information for each defect.	|Positive test: CMA can acess the “Defect Fix Detail” UI after login with his credential.

Positive test: CMA can create new “Defect” by providing all required information

Positive test: CMA can update “Defect fix Detail” by updating required information

Positive test: CMA can update status “Defect fix Detail” by updating to next possible status


Negative test: CMA cannot update status of “Defect fix Detail” to previous status

	| |
|CMA can group defects for deployment and can Create/Update/Delete the deployment plan for different application and environments.	|Positive test: CMA can access “Deployment Plan” UI after login with his credential.

Positive test: CMA can create deployment plan by providing mandatory information and selecting multiple defects which already have fix information. 

Negative test: CMA cannot select defect for deployment which has already been deployed. 

Negative test: CMA can cannot create “Deployment Plan” without planning to deploy in all available environments. 	| |
