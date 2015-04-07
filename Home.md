Welcome to the mymuseum wiki!

To fix the geolocation problem, i followed this
http://stackoverflow.com/questions/19491875/phonegap-cordova-geolocation-not-working-on-android

where i added 

(in platform/android/AndroidManifest.xml)
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_LOCATION_EXTRA_COMMANDS" />

(in www/js/app.js)
 var options = { timeout: 30000, enableHighAccuracy: true, maximumAge: 50000 };
and i passed options for the getcurrentposion function

Create icons and splash screen

Follow this http://blog.ionic.io/automating-icons-and-splash-screens/
