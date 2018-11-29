Web, Mobile and Cloud Computing - Lab 1

Team 6:
<hr>

**Name:** Avinash, Banala
**Class Id:** 2

**Name:** Pranoop, Mutha
**Class Id:** 19
<hr>
<hr>

**Objective:**

**<p>Create an android application having following features:</p>**

**1. Service:Use at least two hardware features like Location or Sensors or Media or Camera etc...**
**1. API:Use any of the Machine Learning/ Social Media related API (Except the one used in ICP3)**
**1. Storage: Use either Fire base or open SQLite or file storage**
**1. Layout:Use at least one Grid Layout**






**Features:**






We have used the Camera and Location features services here. We have used one of the IBM Watson features of Visual. We have used Grid layout inside the rows and columns. We can give our customized cell features such as the rowCount, columnCount, orientation etc.











**Camera:**









In this hardware, we use the Camera API, for which it allows us to capture pictures and videos in your applications through the android.hardware.camera2 API for controlling device camera or the camera Intent which can be used to capture images or videos through Camera object. We have some default classes like Camera, Surface View which presents a live camera to the user, Media Recorder which is used to record video from the camera.















**Android Maps SDK:**















With the Maps SDK for Android, you can add maps based on Google Maps data to your application. The API automatically handles access to Google Maps servers, data downloading, map display, and response to map gestures. You can also use API calls to add markers, polygons, and overlays to a basic map, and to change the user's view of a map area. These objects provide additional information for map locations and allow user interaction with the map. 









**Approaches/Methods:**









**Watson Visual Recognition:**







The key part of the code lies in this part:




**_VisualRecognition service = new VisualRecognition("2016-05-20");_**

**_IamOptions iamOptions = new IamOptions.Builder()_**

  **_.apiKey("<iam_api_key>")_**

  **_.build();_**

**_service.setIamCredentials(iamOptions);_**

**_System.out.println("Classify an image");_**

**_ClassifyOptions options = new ClassifyOptions.Builder()_**

  **_.imagesFile(new File(SINGLE_IMAGE_FILE))_**
 
 **_.build();_**

**_ClassifiedImages result = service.classify(options).execute();_**

**_System.out.println(result);_**






Here, we need to obtain the key for Visual Recognition service by signing up to IBM Cloud and then we insert this snippet into our code and the image will be sent as a file where it says “SINGLE_IMAGE_FILE”. Then we use the IamOptions and the Classify Builder object for the accessing of credentials and holding the image file respectively.










**Grid Layout:**




Sample Code Snippet for Grid Layout






<GridLayout xmlns:android="http://schemas.android.com/apk/res/android"

    xmlns:tools="http://schemas.android.com/tools"

    android:id="@+id/GridLayout1"

    android:layout_width="wrap_content"

    android:layout_height="wrap_content"

    android:orientation="vertical"

    tools:context=".GridLayoutActivity"> </GridLayout>











**Hardware Features:**








**Camera API:**





We need to add the below 2 lines in the Manifest file for access of Camera API.




  _<uses-permission android:name="android.permission.CAMERA" _

  _uses-feature android:name="android.hardware.camera" />_





Depending on our requirement, we need to add other permissions for external storage, audio recording permission etc.






**Maps SDK:**




The API allows you to add these graphics to a map:



•	Icons anchored to specific positions on the map (Markers).

•	Sets of line segments (Polylines).

•	Enclosed segments (Polygons).

•	Bitmap graphics anchored to specific positions on the map (Ground Overlays).

•	Sets of images which are displayed on top of the base map tiles (Tile Overlays).


Here, we are also using the Marker for the Map which is an extra feature included, through which we point out the current location on loading the map page. We can add a customized image for the marker to point out at a place. We can even give the zoom percentage for the map. We can also add details or get the address for the maps etc.








**WORKFLOW: **







**Home Page:**







This is the home page of the application i.e. once we launch the application, this page pops up, where it asks for login details. If at all we have an account, you can directly login to the app or you need to click the register button. 










![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/home%20page.jpeg?raw=true)













**Register Page:**









Once we click the register button, it navigates to the registration home page, which looks like this.










![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/reg%20home%20page.jpeg?raw=true)











We have done a couple of validations for the registration page for the blank email id or password, which it won’t accept.








![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/reg%20validation%201.jpeg)













![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/reg%20validation%202.jpeg)












Once you get successfully registers, you go back to the login page and get logged in with the same credentials. If at all the credentials doesn’t match, it gives a prompt saying wrong username or password. 











![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/login%20validation.jpeg?raw=true)












On successful login, it directs you to the main page of the application. 













![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/main%20page.jpeg?raw=true)











Here you have the two hardware implementations (Camera and Maps) along with the Machine Learning API (Watson Visual Recognition). Once you click the Camera, it navigates to the Camera Home Page.













![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/camera%20home%20page.jpeg?raw=true)












Here, once you click the Camera button, it asks you for the clicking any pic from the Mobile Camera and once you click the image, the Camera API takes the image stores it and sends it as an input to the Visual Recognition API, which then analyses that image and gives the characteristics of that image. 













**Examples:**














![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/api%20result%201.jpeg)



















![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/api%20result%202.jpeg)













Once it’s done, you navigate to the main page by clicking on the Home icon on the bottom of the screen. Now we move to the Maps implementation. 









So, once we click on the Maps button, it directs us to the Maps Home Page and on load, it gives the current location of the user along with the Marker and the latitude and longitude details.













![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/location%20output.jpeg?raw=true)















If at all we want to know the location of any other place, we can just enter the location in the text area on the top of the page and click “View Location Details” to get the desired location. 












![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/location%20output.jpeg?raw=true)










Once we are done with all the things, we can logout of the application by clicking the logout button. It directs us to the home page back again.















![](https://github.com/PranoopMutha/WebMobileCC/blob/master/Lab%20Assignments/Lab%204/documentation/main%20page.jpeg?raw=true)











References:




1.	https://developer.android.com/guide/topics/media/camera#java




2.	https://developers.google.com/maps/documentation/android-sdk/intro


3.	https://www.ibm.com/support/knowledgecenter/en/DSXDOC/analyze-data/visual-recognition-overview.html


4.	https://developers.google.com/maps/documentation/ios-sdk/marker


5.	https://console.firebase.google.com/project/fir-app-d1120/database


6.	https://developer.android.com/reference/android/widget/GridLayout






Wiki: https://github.com/PranoopMutha/WebMobileCC/wiki/Lab-4




Source Code: https://github.com/PranoopMutha/WebMobileCC/tree/master/Lab%20Assignments/Lab%204/source/Lab_4





YouTube Video: https://youtu.be/VEPkiW2H46w






























