## D3.JS and Android Studio


### Web, Mobile and Cloud Computing - Lab 3

Team 6:

***

**Name: Avinash, Banala Class Id: 2**

**Name: Pranoop, Mutha Class Id: 19**

***







###                     Part-1
**Question 1:**




**Visualise the twitter friends list through the D3.js**





**_Objective:_**









The below each question will follow different approaches to solve. Coding is done to perform the evaluation of each individual snippet to build a web app that populates the Twitter Friend List by using the visualization with D3 and the android app is developed to enable the social login to the app. 







_**Explanation:**_






In this, the followers are visualized from the twitter account and visualized through the Data Driven Documents (D3) to get the certain visualisations.






![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/twitter1.PNG)











These are the keys which I have developed for visualising the twitter friends list through the D3.js







![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/api%20keys.PNG?raw=true)









We assign the consumer Api keys and secret token keys to generate the graph assigned to the friends count.











![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/twitter2.PNG)










In this height and width is assigned to set the values right such that the graph is visualised. Translate is used for the margins at the top and left.













![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/twitter3.PNG)




















![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/twitter4.PNG)



















**Java Script:**













It is characterized by the dynamic, weakly typed and programming scripted elements. In this javascript is used to get the json elements and also to visualize the graph.












![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/twitter5.PNG)















**Output:**












After all the necessary operations,we finally achieved the graph for the visualisation.
























![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Twitter%20Friends%20list/Documentation/imagetwitter.png)










### Part – 2

**Objective:**
<p>
Create a login application in Android which has the Login and Register Functionality. Also include the OAuth Login.
**Overview:** 
1. In this lab assignment, we have included 3 xml pages, one for register, one for the login and other for home page, we have corresponding java activities for each of the page.
1. We have used the FB login over here.
</p>

**Implementation:**
For the Facebook login, we follow these steps:
1. Login to developers.facebook.com
1. Create a new app and give the package name of your project and the Main activity.
1. Then we need to create a key hash using the key store from android folder and openssl library.
1. Then we need to paste it in the developers.facebook.com to authorize our login through android.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot%20(110).png)

* The facebook button widget code will also be included in the development, we need not create a new button for that and we also need not create a on click functionality also.

* Once we create the app, we get an AppID, which we need to use it in the android to fetch the details of the user.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot%20(111).png)

* Coming to the code part, in strings.xml, we use the facebook app id and give in the manifest.xml and we validate it using the Facebook SDK.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot%20(109).png)
 
We retrieve the facebook data using the Facebook graph and display the objects in the home page which comes after successful login.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot%20(108.png)

For login and register, these are the steps:
1.	Once the user clicks the register button, it goes to the register page and asks for the details of the user like email id, password, confirm password and contact number.

2.	We have several validations like 
* email or password or confirm password cannot be empty.
![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-213800.jpg)

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-213819.jpg)

* Password and confirm password should be equal.
![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-213831.jpg)

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-213839.jpg)

3.	Once the details are valid, it registers the user.
4.	Once you click login, it asks to enter the Email id and password.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-213945.jpg)

5.	It validates the username and password combination and logs in.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-214034.jpg)

6.	Once it logged on, it navigates to the Home Page and displays the user details.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-214034.jpg)






![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-213953.jpg?raw=true)









![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%203/Android/Documentation/Screenshot_20181031-214042.jpg)













[Source Code Link for Part 2](https://github.com/PranoopMutha/WebMobileCC/tree/master/Lab%20Assignments/Lab%203/Android/Source/android)



 
 
 
 
 
 
 

