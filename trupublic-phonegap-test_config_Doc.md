Hi Everyone,

Here is all you need to know to get your gwt application up and running in an android device .This will provide you the information about how to use phonegap plugin to create an .apk file by using existing gwt codebase....


Pre-Requisite: 
1)Eclipse Classic.
2)Android SDK.
3)ADT Plugin.
4)PhoneGap plugin latest version (from here :[phonegap plugin](http://phonegap.com/install/))
(Download 2.9.1 version )
5)A working and compiled gwt project.

Getting Started :
1) Create a android project -Launch Eclipse, and select menu item New > Android Project. Fill out the      three panels of the New Android Project
 
2) In the root directory of your project, create two new directories:
   /libs
   assets/www

3) Now prepare a war for your gwt project and copy all its contents as it is into this www folder. 

4) Copy cordova-1.7.0.js from your Cordova download earlier to assets/www

5) Copy cordova-1.7.0.jar from your Cordova download earlier to /libs

6) Copy xml folder from your Cordova download earlier to /res

7) Verify that cordova-1.7.0.jar is listed in the Build Path for your project. Right click on the /libs folder and go to Build Paths/>Configure Build Path.Then, in the Libraries tab, add cordova-1.7.0.jar to the project.

8) Change the class's extend from Activity to DroidGap

9) Replace the setContentView() line with this :  super.loadUrl("file:///android_asset/www/"yourhtmlfilename".html");

10) Right click on AndroidManifest.xml and select Open With > XML Editor

11) Paste the following permissions between the `<uses-sdk.../>` and `<application.../>` tags.

`<supports-screens 
    android:largeScreens="true" 
    android:normalScreens="true" 
    android:smallScreens="true" 
    android:resizeable="true" 
    android:anyDensity="true" />
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.VIBRATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECEIVE_SMS" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.WRITE_CONTACTS" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" /> 
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.BROADCAST_STICKY" />`


12) Support orientation changes by pasting the following inside the `<activity>` tag.
android:configChanges="orientation|keyboardHidden"

13) Deploy to Simulator:
Right click the project and go to Run As > Android Application
Eclipse will ask you to select an appropriate AVD. If there isn't one, then you'll need to create it.
  
Thank you .....  