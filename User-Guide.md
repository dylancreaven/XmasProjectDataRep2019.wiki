# User Guide

This is the user guide for my Data Representation And Querying Christmas Project 2019

## **Concept**
My idea for the project was to create a website for a hospital using a MongoDB database ( I chose to use University Hospital Galway as my base) and have the functionality for users, which would primarily be doctors and nurses, to be able to view all the patients they have, to add more, to remove them when they leave the hospital or to edit their details.


## **Components**
I have several different components in my project:

### Home
I had a basic home page with some text displaying the name of the project and with a button to navigate to the Login component

### Login
My Login page is a very late addition to the project, so the actual functionality is missing, but there is the skeleton of a login page. There are two input fields, an email one and a password one. The email one will only work if you insert an '@' symbol in your input and the password field will not show what you're typing to keep the password secure. After inputting the login details you can press the 'Submit' button to go to the List of Patients Component.

### PatientsList
This is the main focus of the project, to be able to see all the patients in the database. You will see a button to add a patient to the database in the createPatient component. If there are patients already in the database, you will also have the patients details (Name, Date of Birth, Place of Birth and a picture ID). Under each patient there is an Edit button to bring you to the Edit component to edit the details of the patient, and there is a delte button which will remove the patient from the database and immediately refresh the page to show the change.

### Create Patient
There is a form here with 4 different fields for you to input a Name, Date of Birth, Place of Birth and picture (functionality added to be able to browse your device for the picture) for your patient and submit it which will upload those details to our database to store them and then output them in the patientsList component listed above.

### Edit Patient
Very similar to the create patient in layout with the 4 different fields for you to input a Name, Date of Birth, Place of Birth and picture for your patient but this time it will use the ID of the patient (ID automatically created by database when a new patient is added) and will change the details of the patient selected to the details inputted by the user.

## App.js
in the app.js file I have inserted a navbar to be at the top of every component. It has a logo in the top left (logo of University Hospital Galway) with a home button and a patientsList button to go to the home/patientsList component from any other component in the project. I have also declared the url pathnames to get to any of the components.