# Welcome to the ASE_Lab3 wiki!

This Wiki encloses the development information, Wire frames and the Screenshots of Lab Assignment 3 of Advanced Software Engineering course.

Lab Assignment 3 is to create a web application where an user can register and login into the website. The user can also login through Facebook login credentials. User once logs in can search for a place and also able to view the nearby locations of them on google maps. User can also view the Reviews and also the Sentiment Analysis of all the reviews. 

My web application has different web pages and their functionality is explained below in detail.

## **1. Index**

The Index page is just a welcome page for the users. It allows users to login or Register to further explore the APIs. 

The Wireframe for the Index page:

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/WireFrames/2-Index.png)

The Screenshot for the [Index page](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Index%20-%201.PNG):

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Index%20-%201.PNG)

By clicking the Login or Register button, it navigates to the respective pages. 

## **2. Login**

The Login can be accessed by the users to login into the web application. User has two means of logging where he can directly type in the credentials or user can use **Facebook Login** Authentication Service. 

The Wireframe for the Login page:

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/WireFrames/3-Login.png)

The Screenshot for the [Login Page](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Login%20-%201.PNG):

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Login%20-%201.PNG)

User can type in the credentials and if user misses any credentials it throws an alert. The screenshot is attached below.

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Login%20Alert%20-%202.PNG)

If user clicks on the **"Login with Facebook"** button, it asks for authentication. The screenshot is attached below. 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Login%20Facebook%20OAuth%20-%203.PNG)

## **3. Register**

Register page allows user to register into the web application and make use of the APIs. The credentials are stored locally and can be retrieved. User has to enter basic information to register. 

The Wireframe for the Register page:

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/WireFrames/4-Register.png)

The Screenshot for the [Register page](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Register%20-%201.PNG): 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Register%20-%201.PNG)

## **4. Home**

Home page is where the two APIs **"Four Square Search API"** and **"Alchemy Sentiment Analysis API"** are implemented. The user can type the location and a key word to search for top five places in that locality. Once user gets the top five location, user can also view the reviews of that place and also the sentimental analysis of that particular location. 

The Wireframe for the Home page: 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/WireFrames/1-Home.png)

The Screenshot of the [Home page](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Home%20-%201.PNG):

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Home%20-%201.PNG)

The top five locations are displayed as below. 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Home%20-%202.PNG)

The location review and also the sentiment analysis of that review is displayed as below. 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Home%20-%203.PNG)

There is an another API that has been attached to the home page where user can view nearby locations of the search item in the **Google Maps**. It is discussed in the directions page.

 ## **5. Directions**

The user can view the nearest locations which he/she is looking for. By cliking on the **"View on Google Maps"** button the user will be directed to the page "Directions". 

The Wireframe for the Directions Page: 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/WireFrames/5-Directions.png)

The Screenshot for the [Directions Page](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Directions%20-%201.PNG):

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Directions%20-%201.PNG)

User can also edit the location in the search box and also google suggests some of the nearest locations which are related to the words that are typed. It has been implemented using the **Autocomplete feature**. The screenshot of it is attached below. 

![](https://github.com/BhavyaTeja/ASE_Lab3/blob/master/Documentation/Screenshots/Directions%20-%202.PNG)

The [Source Folder](https://github.com/BhavyaTeja/ASE_Lab3/tree/master/Source) has the JS Folder, CSS Folder and HTML Files. 