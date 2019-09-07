# Single Page Application development with Web services Mashup (Angular 7)

By NagaBabu Chilkuri(class id = 4) and Bharani Yellanki(class id = 27)

Table of Contents:
* Introduction
* App Components
* Output

## Introduction :
The aim is to create an web application where a user can search for calorific value, recipes of the different types of food items. A user first has to register in order to search. The details are the outputs that are returned from an API call. Another feature implemented is text to speech which will read out loud the keyword that is being searched.

## App Components :
The application is divided into 3 modules to achieve the above functionalities.
1. Register
2. Login 
3. Search

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.18.18%20PM.png)

### Register :
A user has to first sign up in order to search. On the home page, up on clicking on SIGN UP, a user navigates to Register page which shall ask for Name, UserID and Password. Validations are set and a user cannot submit the form without the required fields

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.19.59%20PM.png)

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.17.10%20PM.png)

### Login : 
The login page is the default home page of the application. Up on submitting the credentials, the details are verified with the details that are stored in the local storage.  

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.16.41%20PM.png) 

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.19.43%20PM.png)

### Search :
Details about a food item can be searched. A service called HostService is created which is run upon clicking on search and an API call will be made to Nutritionix  which returns the output. A text to voice feature is also implemented where the searched keyword is read out loud using Voicerss API.

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.18.43%20PM.png)

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.17.54%20PM.png)

### Output : 

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-3/Documentation/Screen%20Shot%202019-09-05%20at%208.20.42%20PM.png)



 