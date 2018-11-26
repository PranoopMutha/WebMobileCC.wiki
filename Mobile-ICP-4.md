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
<p> We have been given the base code for Maps, Photo Capture, Audio Record and File Storage. We need to add the main logic and complete the assignment. </p>

**Approach:**
1. For the maps activity, we will be using the Android Maps with the Map Marker customization for the location to show and we also use the LatLng in built class to retrieve the latitude and longitude through a method called **getLastKnownLocation()** which is being retrieved through the listener and the current location which takes the **GPS_PROVIDER** help.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/location_code.JPG)


1. For the camera, its a straight forward logic of capturing the image for which we request permission for the camera, and for storing the clicked photo, we request the gallery permission. Once we click the photo, we save it in the gallery.

1. For the audio recording, we have start and stop button for the recording, in the similar way we also have the start and stop for the playing the recorded audio also. So for this, we set on click listeners for the all the buttons. The next thing is we have the default classes of Media Recorder and Media Player in android studio which makes our work easy for recording and playing the audio. The only thing we need to do is integrate the listener and recorder and media player class and set a path for saving the audio by getting the permission for storage.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/audio_record_code1.jpeg)


![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/audio_listener_code.JPG)

1. For the saving of the file, we String Builder and Buffered Reader class. First we open a file and then we give text area to enter the text into the file and we click the save button to save to a particular path in the project. Then when we click open again, it shows the text we have written into the file.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/file_save_code.JPG)

**_Location:_**

It displays the current location of the user, with a customized marker.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/Location_display_output.jpeg)

**Audio:**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/audio_record_permission.jpeg)

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/media_permission.jpeg)

**File Storage:**

In the below screenshot, I have already tried writing hello to the file and saved it. Then I am trying to give some more text as input to the file.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/file_storage_input_2.jpeg)

Once you click save, it shows you a prompt at the screen below **"Saving to desired file location"**

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/file_storing_to_app.jpeg)

Once you click open, you can the new text appended in the new line.

![](https://github.com/PranoopMutha/WebMobileCC/blob/master/In%20Class%20Programming/Mobile%20-%20ICP4/documentation/file_storage_output_2.jpeg)

<br>

**Source Code Link:**[Mobile_ICP_4_Source_Code](https://github.com/PranoopMutha/WebMobileCC/tree/master/In%20Class%20Programming/Mobile%20-%20ICP4/source/CameraMapsApplication)

**References:**
1. [Maps API Key ](https://console.cloud.google.com/apis/credentials?folder=&organizationId=&project=androidhardware-222119)
1. [https://www.youtube.com/watch?v=-eFoX4K59qM](Audio Recording and Storage)
1. [https://stackoverflow.com/questions/44587187/android-how-to-write-a-file-to-internal-storage](File Writing)





