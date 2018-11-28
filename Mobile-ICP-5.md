Web, Mobile and Cloud Computing - ICP 5

Team 6:
<hr>

**Name:** Avinash, Banala
**Class Id:** 2

**Name:** Pranoop, Mutha
**Class Id:** 19
<hr>
<hr>

**Objective:**
<p> In this ICP, we are being made to done some CRUD operations using SQLlite and login functionality with Firebase in Android. So, in the SQLLite the employee or user detail was taken and we need to perform a insert, update and delete operation using SQLLite. And coming to the firebase, the user needs to login using email and password. </p>

**Approach:**
The working or logic is similar to both of them. It is just, when we enter the details, we retrieve it through id and validate them if needed, or else just set them to the variable and set it to the database fields and commit them.

**SQL Lite:**

<p>Here, We have taken a simple example of user name and contact. So, when we run the application, </p>

* It opens the home page with a "+" icon to the right end of the page. Once you click the "+" icon, the main page appears asking to enter the name of the user and his contact number. 
* You have save, edit and delete options. So once you enter the details and click on Save, it directs to a page where you can see all the contact details of all the users and prompts the user with confirmation message "Inserted details successfully". 
* If any time, you want to edit, you need to just click on the user and it redirects to the page where you have entered the details. There you change the details and click on edit. It gives a prompt saying "Edited details successfully". 
* -If at all you want to delete the contact permanently, you can delete the button by clicking the delete button.


**Fire Base:**
<p> For this part, we need to make a single login application using email and password. This part is bit simple than the SQL Lite as it doesn't need much configuration or coding part. We need to just create a application in fire base and give the package name that you are using in your project. Then when you create, it gives you a json file which you need to add in the app folder. Then the fire base itself verifies for the successful connection. Once we create a successful connection, we need to create a schema and database so that we can save the user details after logging in. For the email, we need to go to authentication tab and enable the email for our project. The fire base gives and API key which we need to place in the Manifest file for authorization. </p>


**Workflow:**

**<p>This is how the home page looks, when we run the app for SQL Lite.</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/sql%20lite/welcome%20page.jpeg)

**<p>Once we click the button, it display the page to enter the details.</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/sql%20lite/contact%20home%20page.jpeg)

**<p>Next we fill up the details and we click add.</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/sql%20lite/contact%20filled.jpeg)

**<p>Editing the name - Changing name from Pranoop Mutha to Pranoop</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/sql%20lite/editing%20the%20name%20filled.jpeg)

**<p>Inserting new contact and showing the list of contacts</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/sql%20lite/inserted%20new%20contact.jpeg)

**<p>Page after deleting the contact</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/sql%20lite/contact%20deleted.jpeg)


***

***

**Fire Base:**

**<p>This is how the home page looks, when we run the app for Fire Base.</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/weclome%20page.jpeg)

**<p>When you click the register button, it directs to the register page asking for name and contact details. Below are couple of examples</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/registration%20fillede.jpeg)

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/registration%20filled%202.jpeg)


**<p>If at all the user is already registered, it validates saying registration unsuccessful.</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/registration%20unsuccessful.jpeg)


**<p>So once you give the right details and click register, the details will be sent to fire base and we can see the users info in the fire base.</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/firebase%20users.JPG)

**<p> When you click login, it directs you to the login page. If at all the login is not correct, it prompts you with an error</p>**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/home%20page.jpeg)


![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP5/documentation/firebase/login%20validation.jpeg)

**<p>For the final step, once you are done saving, you can logout of the app to return to the Home Page.</p>**


**ICP 5 Source Code Link:** 

[Click here for Source Code](https://github.com/PranoopMutha/WebMobileCC/tree/master/In%20Class%20Programming/Mobile%20-%20ICP5/source/ICP_5)

**References:**



1. [Saving details to SQL Lite](https://developer.android.com/training/data-storage/sqlite)

1. [Android SQL Lite Intro](https://www.tutorialspoint.com/android/android_sqlite_database.htm)

1. [Fire Base Authentication](https://console.firebase.google.com/project/fir-app-d1120/authentication/users)