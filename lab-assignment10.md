Objective

The main aim of this tutorial is to develop REST services for CRUD operation in MongoDB, this REST service is used in web application which contains Admin Login, Employee Registration, Home page where admin can view list of employees and also admin can update/delete details. This application has to be deployed in Amazon AWS.
Application Desciption

This application is mainly to perform CRUD operations in Mongo DB with REST Service. Application contains Login page where the Admin has to login with valid details. After login list of employees are fetched from Mongo DB and displayed on Home Screen. Admin can also add new employees by giving employee details. Apart from this admin can update the employee details and can delete the existing employee
Admin Login Screen
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Admin%20Fill%20Login.jpg)

Validation if no details entered in Login
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Admin%20Login.jpg)
Validation if invalid email id is entered
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Admin%20Valid%20Email.jpg)
Login page with valid details
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Admin%20Login%20Crct.jpg)

Once the admin is logged in successfully, the admin can view employee details which are fetched from MongoDB. So initially the connection is made to MongoDB by specifying the respective Collection Name.
Mongo DB Collection with no details
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Mlab%20null.PNG)
Home Screen with No Details
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Null%20Home.jpg)
To add employee details 'Click here to add new employees!!!' has to be clicked which will redirected to employee register page. Here the admin can select all the employee details and once submits the form the details are stored in Mongo DB and the same is displayed in Home screen

Employee Registration Screen
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Employee%20Add.jpg)
Employee Details Displayed in Home Screen
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Fist%20Employee%20Home.jpg)

Employee Details stored in Mongo DB
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/First%20Emp%20Mlab.PNG)
Once again if the admin logout and login again, all the record in DB are displayed in Home screen. 
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/All%20Emp%20List.jpg)
Apart from adding new employees, admin can update the employee details. The updated details will be stored in Mongo DB and the same in displayed in Home Screen also.

Update Link in Home Screen
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Update%20Emp%20Home.jpg)
Update Details Screen where Salary and Address is changed
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Update%20Screen.jpg)
Updated details in Home Screen
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Updated%20Home.jpg)
Admin can also delete the user from the Home screen, the deleted user is also removed from Mongo DB and the user is not displayed in Home screen.
Delete Link in Home Screen
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/Delete%20Home.jpg)
Home Screen after deleting user
![](https://github.com/akhilbeerelli/AseLabAssignments/blob/master/lab10/Documention/After%20Del%20Home.jpg)