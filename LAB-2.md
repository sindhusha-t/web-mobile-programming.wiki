# CSEE5590/490: Web/Mobile Programming (Summer 2019)
LAB ASSIGNMENT       
TEAM ID: 5      
Team members:     
Sravan Kumar Pagadala, Class ID: 12    
Nagarjuna Kolla, Class ID: 6   
Sushmanth Makkena, Class ID: 9    
Sindhusha Tiyyagura, Class ID: 17    

# TASK-1  ::: Developing MEAN stack application for User Authentication.    

## i. Introduction
1) Main page with LogIn and SignUp options.
2) After signing up - User details are stored in the MongoDB as a document with the user email, firstname, lastname, encrypted password details.
3) After saving the details - User will be redirected to the LogIn page( including few validations ), authenticated by matching the user details.
4) After Logging In, User profile is shown with all the details provided during the registration. 

## ii. Objectives
The main objective of the web application is:
1) to create a basic web application using MEAN stack where user details are stored and retrieved from the MongoDB account or automatically logged In based on the user session and JWT token.

## iii. Approaches/Methods
1) We have created the server code using NodeJS, ExpressJS and MongoDB connections.   
To give `npm install` - to install all the libraries mentioned in the package.json files.   
Then giving `node app.js` or `nodemon` :-    
where node command doesn't check for any changes to the app.js file - where as nodemon command checks for file changes and reruns automatically.    
The following server code will be ran at localhost:3000 port number.
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/running%20server.png)

2) In the server side code:- We are using mongoose library to connect to the MongoDB - Document Database.   
app.js file opens the port number 3000 for MongoDB CRUD operations.   
models folder contains the MongoDB URL connection using mongoose library connect() function and the User model schema along with the validations and jwttoken.   
Before saving the details to the MongoDB - the password is hashed and then stored in the mongoDB.    
Register/Authenticate/userprofile does the operations like {saving the details to the MongoDB using save() function}/ {getting the jwttoken generated for particular user using passport library} / {getting or retrieving the details of the user from mongoDB server} respectively. 
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/MongoDB%20cloud%20storage.png)

3) In the client side: code is written in Angular6.    
 To give `npm install` - to install all the libraries mentioned in the package.json files.   
Then giving `ng server --open`:- which starts listening on port number 4200.
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/running%20client.png)

Created LogIn, signUp, User, UserProfile components using `ng g component name`.   
Created Auth Service using `ng g service name`.   

## iv. Workflow
1) Initially LogIn page is loaded --> Where auth service checks whether there is any local storage with the JWTtoken value.    
If present -> User is automatically authenticated and redirected to the UserProfile page.   
If there is no token present -> then User is redirected to the LogIn Page.
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/signin%20page.png)

2) In SignUp page -> User details are stored in the MongoDB by connecting to the port:3000/api/register URL which is a localhost server URL.   
During the storing process -> password is hased/encrypted and stored for non human readable format.
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/sign%20up%20page.png)

3) If the user tries to register again --> It shows an error message as shown below.
There are validations mentioned for the user details at both client side and Userschema side.
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/sign%20up%20for%20duplicate%20email.png)

4) The SignUp page after successful registration of User details.
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/sign%20up%20after%20successful.png)

5) There are validations mentioned for LogIn page as well.  LogIn calls localhost:3000/api/authenticate server URL for authenticating the user. 
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/LogIn%20After%20invalid%20details.png)

6) UserProfile is launched in two cases:    
a) When User Logging In for the first time.   
b) When user hits the page again without logging out.    
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/User%20Profile.png)

7) MongoDB storage Screenshot:
![](https://github.com/sindhusha-t/web-mobile-programming/raw/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation/MongoDB%20cloud%20storage.png)

## v. Datasets and Parameters
We have used MongoDB for storing the user details.

# vii. Evaluation & Discussion
Initially we faced issues with the JWTtoken. We have learnt a lot trying to fix the errors and understand what is going in the backend working.

## viii. Conclusion
We have learnt how to automatically authorize the user to the main page using JWTtoken(authentication server(middle layer between client and server) before hitting the actual server). 

## ix. Links:
### Source code: 
https://github.com/sindhusha-t/web-mobile-programming/tree/master/LAB-2/Task-1%20MEAN%20Authentication/client
https://github.com/sindhusha-t/web-mobile-programming/tree/master/LAB-2/Task-1%20MEAN%20Authentication/server
### Documentation: 
https://github.com/sindhusha-t/web-mobile-programming/tree/master/LAB-2/Task-1%20MEAN%20Authentication/Documentation

## Video Link:
