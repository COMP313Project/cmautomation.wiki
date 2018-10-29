### END-USER & ADMINISTRATOR MANUALS

1.  Instruction on how to install and configure your system/application documenting all external software dependencies that need to be setup manually.

The application has the following systems requirements:
* Java version 8
* JRE 1.8

External software
* MySQL Workbench 6.3- This serves as the database server for the application
* Apache Tomcat server v 8.5+-- hosts and serves the application

2.  A user guide for the administrator (use screen shots of your system/application and briefly discuss each screen shot).
Login as Admin from the login page 

![](https://lh4.googleusercontent.com/HQLjFI02timljwVAgjPOHGvuNBRlg5rMQBFC_KbbYto5s7IdLizeFL_Q4Np1ZYXc0-077izlf77wPMME1Je7WY2PGOr47EPhK8AcR9tcDuCc4Fap8q7vsixlbpIHr5pTI-PmnFqT)

Admin can view application list and can assign roles

![](https://lh6.googleusercontent.com/pnGNWNjaH15q1t4IfAJLt5D3bOtF0WPD09OnHJhu1VLNC20_shmzVJAbwxFdrxRHJB5Mc8ILtVEfEv248y8-3IVoHsLSwpW7RiyqSgRO9AQwfKGTz1rWc6n0ozNTqjICwtf7YaVB)

3.   A user guide for the normal user (use screen shots of your system/application and briefly discuss each screen shot).

Login as User provided by admin from the login page 

![](https://lh4.googleusercontent.com/HQLjFI02timljwVAgjPOHGvuNBRlg5rMQBFC_KbbYto5s7IdLizeFL_Q4Np1ZYXc0-077izlf77wPMME1Je7WY2PGOr47EPhK8AcR9tcDuCc4Fap8q7vsixlbpIHr5pTI-PmnFqT)

User Add/Update application by inputting application ID and Name

![](https://lh4.googleusercontent.com/i6FsR7AIeT34ogkGxauZTL8e4QeakI_gT7J02zuRYe8nW5SRfEUwYqK9oJWY6A3P-fngWqIzKdVmgWiaJE6uoTTj_SxU7Shs6nhvHVNTLSECS2ppNqWnLeH49clZ_QYpcxFKAni_)

Defect Add/Update from the defect fix detail 

![](https://lh3.googleusercontent.com/dUYze7MRn8Z0UqEuHPt1O4zM5AIYsLgWDwSsr7g9S6HCfuWJGrn6lb4HIoM9gyMCkPwGDarvaACQsRW0EUDqxFZ9OLzB_VZJq19JKJmO3KEtyelXyYKwanJ9oVl-Ufnmum8ANeJ0)

Defect list can be updated and delete

![](https://lh3.googleusercontent.com/lc2xviwYDoMeqav3zoqbbg6UEr0nWxvLNMQix0kbyYojwuJJgn6EoV72aJvFUZAeZoDdQK8cycT2WoFj8bByOfmTwWyR-Frb5o9rWX-yBeXvY4XgxzrnF6NmIpGPo4XSzH0PJmqz)

Deployment Plan can be added by filling the inputs

![](https://lh4.googleusercontent.com/Lfb9fw8wQaE-YURBFrJol8mv2PEpoDSjIz3-tl1NW7xcFlIftMc7JakjSdHgbCmM_wbp0xHs8esX0fdjy-7pLij76pxgZflERglpbxxnOtMlNrTI9YU_np_n5bt4kQG6uV8Y_9zx)

Depending on the role of user, some parts of the application they cannot access

![](https://lh5.googleusercontent.com/B3vJrcIfOYFIk45xh6YgJ_U2yaM-ocNxmRW5Rz4P-eU_zLnjTwmahC9dRfXX8LmTc-8MbKw56OGmR_WnUs3n23-EW7dKvQXpVzhnIlilgjQFtI1WE90CW84o6ScV0RP_6QKWPxRh)


| Release 1|
|:-------------:|
|**Iteration 1**|
|User can login with proper credential|
|Admin can add new user to the system|
|Defects must be imported on the system for system to start its functionality or process. For now, defect information is created manually in the database.|
|Admin user can create/update/delete Environment information|
|Admin user can create/update/delete Vendor Environment|
|Admin user can create/update/delete Application information and map it to vendors|
|**Iteration 2**|
|A user can view defects list|
|A user can search defect with defect ID.|
|CMA can enter defect fix information for each defect.|
|CMA can group defects for deployment.|
|CMA can Create/Update/Delete the deployment plan for different application and environments.|

| Release 2|
|:-------------:|
|**Iteration 1**|
|A user(CMA, TSA, QA, general user) can view the list of all scheduled 
deployment plan.|
|A user can navigate to deployment plan, deployment checklist and QA Checklist.|
|TSA can Create/Update/Delete deployment checklist information|
|**Iteration 2**|
|QA can Create/Update/Delete QA checklist information|
|User can search defect list using the application|
|A user can view the defect dependency while creating deployment plan.|
|A user can search deployment list plan using Application and Deployment Title.|


