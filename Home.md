icam_app Flutter APP

Monitorear las aguas a la vez en que se cree una comunidad que permita cuidar las aguas

Funcionalidades
=> Funcionalidad reportar ==> 

=> Código QR para obtener el índice y determinar si el cuerpo de agua (bahía) es apta para nadar o para el consumo

=> Gestos


Project setup on Android studio

https://flutter.dev/docs/get-started/install/macos

====================================================================================


Emulators

Set up the Android emulator
Start Android Studio


flutter doctor
flutter emulators

* Select menu "Tools > Android > AVD Manager”. In the opened popup, I chose Wipe Data option as can be seen below image. After that, I restarted emulator and it worked !!!


* Select menu "Tools > Android > SDK Manager"
* Click "SDK Tools" tab
* In > SDK Tools, Check "Android Emulator" checkbox
* Click "OK"

https://stackoverflow.com/questions/60306645/why-do-i-get-this-grpc-error-warning-emulatorservice-cpp448-cannot-find-cert


Android emulator errors
- unit tests fail with "libandroidicu.so" not found
- Crash while hot reloading
- E/eglCodecCommon(21677): glUtilsParamSize: unknow param 0x000088ef
SOlution This is an error that you see when your emulator has the "Use host GPU" setting checked. If you uncheck it then the error goes away. Of course, then your emulator is not as responsive anymore.

https://github.com/google/oboe/issues/421
https://github.com/alexa/avs-device-sdk/issues/1700
https://github.com/google/oboe/issues/421
https://github.com/alexa/avs-device-sdk/issues/1700

https://github.com/flutter/flutter/issues/40361

iOS simulator

Warning: Podfile is out of date
  This can cause issues if your application depends on plugins that do not support iOS.
  See https://flutter.dev/docs/development/packages-and-plugins/developing-packages#plugin-platforms for details.
  If you have local Podfile edits you would like to keep, see https://github.com/flutter/flutter/issues/45197 for instructions.
To regenerate the Podfile, run:
  rm ios/Podfile

Running Xcode build...
Xcode build done.                                           36.5s
Failed to build iOS app
Could not build the application for the simulator.
Error launching application on iPhone SE (2nd generation).
Error output from Xcode build:

rm ios/Podfile

- imulator/Runner.app/Frameworks/flutter_plugin_android_lifecycle.framework' is located outside of the allowed root paths.

Possible soljution
https://github.com/transistorsoft/flutter_background_geolocation/issues/119


====================================================================================



=================================================================
=================================================================


AquApp

Models

Node 'name’, ’location', 'coordinates', 'status', 'node_type_id',

NodeType 'name', 'separator', 'sensors'

sensorData 'variable', 'node_id', 'data'

User 'name', 'email', 'password','password', 'remember_token',

WaterBody
id: string;
name: string;
geojson: string;
nodes: string[];
IcampffAvg 
date: Date;
value: number;

DB tables
node_types
nodes
sensor_data
water_bodies


Endpoints

water-body.controller.ts
@get('/water-bodies')

sensor.controller.ts
@get('/sensors')

node.controller.ts
@get('/nodes')

node-type.controller.ts
@get('/node-types')

icampff.controller.ts
@get('/icampff-caches')
@get('/icampff-avg-caches')

data.controller.ts
@get('/data')

export-data.controller.ts
@get('/export-data-csv')
@get('/valid-dates')

user.controller.ts



=================================================================
=================================================================


Customizing The Look And Feel Of The Widgets


https://github.com/flutter/samples/
https://github.com/lohanidamodar/flutter_ui_challenges/tree/master/lib/src/pages
https://gallery.flutter.dev/#/
https://naaee.org/eepro/resources/water-quality-app

AquAPP video
https://www.youtube.com/watch?time_continue=1&v=0NUqgR1fIs4&feature=emb_title



UTILS 
https://www.italotreno.it/it/contatti-supporto/reclami

Colors palette https://api.flutter.dev/flutter/material/Colors-class.html

Dynamic Theme
https://medium.com/better-programming/how-to-create-a-dynamic-theme-in-flutter-using-provider-e6ad1f023899
https://pub.dev/packages/theme_provider

https://github.com/flutter/samples/blob/master/gallery/lib/themes/gallery_theme_data.dart

https://icons8.com/icons/set/reviews

https://jsonplaceholder.typicode.com/guide.html


https://jsonplaceholder.typicode.com/photos

Favorite widget https://flutter.dev/docs/development/ui/interactive


====================================================================================
====================================================================================


Cross-Platform Mobile Development Using Flutter

Why flutter?
Flutter is a Google’s mobile app development SDK that has widgets and tools for creating natively compiled cross-platform mobile applications from a single code base. Flutter has the following advantages over other cross-platform mobile app development frameworks:
* Fast development cycle: With stateful hot reload, you can repaint the app live without building it again.
* Single code base: Use a single code base to build applications in iOS and Android.
* Flexible UIs and widgets: A wide range of widgets and tools are available for building flexible apps.
* Native performance: The Flutter framework provides complete native support, even for scrolling, navigation, icons, and fonts.
* Open source: Flutter is open-source and available to use or study at free of cost.



====================================================================================

Clean Navigation in Flutter Using Generated Routes

https://medium.com/flutter-community/clean-navigation-in-flutter-using-generated-routes-891bd6e000df


Dart interfaces

https://dev.to/jay_tillu/interface-in-dart-208j
====================================================================================

Internationalizing Flutter apps
Multi-language feature on flutter

* How to track the device’s locale (the user’s preferred language).
* How to manage locale-specific app values.
* How to define the locales an app supports.

In this version of DemoApp the class that contains the app’s localizations, DemoLocalizations, includes all of its translations directly in per language Maps.

* Add device languages we are interested in to simulator

ISSUE 1: Flutter on iOS always chooses English for localization, even if the system's preferred language is not english (regardless of the device's language (in Settings > General > Language))
Hoping this gets prioritised. I encounter the same issue, and Flutter always picks English even when I have translations for other languages present and device set to another lang.
https://github.com/flutter/flutter/issues/14128

SOLUTION:
* Use
// resolves the app's locale when when the app is started,
// and when the user changes the device's locale.
localeResolutionCallback: (Locale locale, Iterable<Locale> supportedLocales) {
  print('device Locale is $locale');

 // check if the current device locale is supported
  for (var supportedLocale in supportedLocales) {
    if (locale.countryCode == supportedLocale.countryCode) {
      return supportedLocale;
    }
  }
  return locale;

},
 
* Instead of 

// resolves the app's locale when when the app is started,
// and when the user changes the device's locale.
localeResolutionCallback: (Locale locale, Iterable<Locale> supportedLocales) {
  print('device Locale is $locale');

// check if the current device locale is supported
          for(var supportedLocale in supportedLocales){
            if(supportedLocale.languageCode == deviceLocale.languageCode ||
                supportedLocale.countryCode == deviceLocale.countryCode){
              // the app will support the language
              return supportedLocale;
            }

            // if the locale of the device is not supported, use first one
            // from the list (English, in this case)
            print('supportedLocales.first ${supportedLocales.first}');
            return supportedLocales.first; // default locale
          }


ISSUE 2: DropdownButton raise "The getter 'itemHeights' was called on null" when locale/language changed

“I have this same issue with Hindi as well because the characters used in that language are larger than English ones. Thus, switching between the English and Hindi locales causes this issue.”

https://github.com/flutter/flutter/pull/50366

SOLUTION: upgrade flutter to 1.17.0

* MBP-de-Laura:icam_app lauraschiatti$ flutter --version
Flutter 1.12.13+hotfix.8 

*  Change log for Flutter 1.17.0
50366 Fix Dropdown 'itemHeights' was called on null crash (cla: yes, customer: crowd, f: material design, framework, severe: crash, waiting for tree to go green)

====================================================================================

Changing font size based on Localization of Language
// app’s current locale
Locale myLocale = Localizations.localeOf(context);
print('myLocale is $myLocale');


// use current locale to dynamically change the text size througout
// the app because English and Spanish texts have different sizes
Text(
  getTranslated(context, "map_text"),
  style: TextStyle(
      fontSize: myLocale.languageCode.contains(ENGLISH) ? 20.0 : 15.0
  ),

====================================================================================


3 Data persistance methods => Cache locally on Flutter with Localstorage
Shared preferences, Local database, Writing and reading a file

Wraps platform-specific persistent storage for simple data 

It really depends on the data you want to store.

SQLite
Large amounts of same structured data should be stored in a SQLite database as databases are designed for this kind of data. As the data is structured and managed by the database, it can be queried to get a sub set of the data which matches certain criteria using a query language like SQL. This makes it possible to search in the data. Of course managing and searching large sets of data influences the performance so reading data from a database can be slower than reading data from SharedPreferences.

SharedPreferences
SharedPreferences is a key/value store where you can save a data under certain key. To read the data from the store you have to know the key of the data. This makes reading the data very easy. But as easy as it is to store a small amount of data as difficult it is to store and read large structured data as you need to define key for every single data, furthermore you cannot really search within the data except you have a certain concept for naming the keys.

Example”, SharedPreferences are useful for storing user preferences, where there are just a handful of variables that need storing. SQLite on the other hand would be better for storing data where there is a large set of items, such as song titles in a music library which need to be searched through



Shared preferences plugin  https://pub.dev/packages/shared_preferences

Local database: SQLite database

1. create a Database Service to interact with the database => highly recommended to make the DB Service as a singleton object to avoid too many connections can reduce your app performance.


====================================================================================

Gesture Detector
GestureDetector(
    child: Text("Click here", style: TextStyle(decoration: TextDecoration.underline, color: Colors.blue)),
    onTap: () {
      // do what you need to do when "Click here" gets clicked
    }
)



Container(
  margin: EdgeInsets.only(top: 77),
  padding: EdgeInsets.all(10),
  child:
)

====================================================================================

url_launcher

Calling a web API

====================================================================================

flutter_launcher_icons 0.7.3

Run this command whenever we want to change the icon
flutter pub run flutter_launcher_icons:main  

https://www.woolha.com/tutorials/flutter-change-app-launcher-icon-name-android-ios

====================================================================================

google_maps_flutter 0.5.30

Flutter_map vs google maps?
As mentioned before, recommendation is to choose official libs due to guaranteed maintenance.
https://stackoverflow.com/questions/57575973/hide-google-maps-api-key-from-source-control-in-a-flutter-app/59590990#59590990

https://codelabs.developers.google.com/codelabs/google-maps-in-flutter/#3

STEPS: https://www.youtube.com/watch?v=UFJyCaScKD4

Parsing JSON with code generation
You might notice that the JSON data returned from the API endpoint has a regular structure. It would be handy to generate the code to marshal that data into objects that you can use in code. 
https://morioh.com/p/58922209fbdf


USEFUL DEMO: https://github.com/gerryhigh/Flutter-Google-Maps-Demo


Error: 
W/example.icamap( 8077): Accessing hidden method Lsun/misc/Unsafe;->getObject(Ljava/lang/Object;J)Ljava/lang/Object; (greylist, linking, allowed)


Solution:   Make sure you enable both APIs in google developers console. maps for iOS and maps for Android. Key can be shared or generate for each platform.

1. Enable Maps SDK for Android and Maps SDK for iOS
	On Google Cloud  console > API 
	On API enabled list add Maps SDK for Android


Generate your API Key 
1. Go to: https://console.developers.google.com/
2. Enable Maps SDK for Android
3. Enable Maps SDK for iOS
4. Under Credentials, choose Create Credential.
    * Note: For development, you can create an unrestricted API key that can be used on both iOS & Android. For production it is highly recommended that you restrict.
* More detailed instructions for Android can be found here: https://developers.google.com/maps/documentation/android-sdk/signup
* More detailed instructions for iOS can be found here: https://developers.google.com/maps/documentation/ios-sdk/get-api-key
The way you register your API key on iOS vs Android is different. Make sure to read the next sections carefully.
  

Can we fill color for countries in google_maps_flutter?
https://geojson-maps.ash.ms
https://stackoverflow.com/questions/60545216/can-we-fill-color-for-countries-in-google-maps-flutter



Google Play Services - Client Version vs Package Version ...

I/DynamiteModule(14371): Selected remote version of com.google.android.gms.maps_dynamite, version >= 202614000

W/PlatformUtils(14371): Build version must be at least 6301457 to support R in gmscore
I/Google Maps Android API(14371): Google Play services client version: 12451000
I/Google Maps Android API(14371): Google Play services package version: 202614040

Solution: use google_maps_flutter: 0.5.20+1



Error: E/GoogleMapController(15161): Cannot enable MyLocation layer as location permissions are not granted

Solution: Enabling the My Location Layer and Runtime Permissions in both iOS and Android
https://www.youtube.com/watch?v=fNklvY1FEao


Adding Google Maps to the app
https://codelabs.developers.google.com/codelabs/google-maps-in-flutter/#3

Error: flutter googlemap zoomcontrol position not appearing

google_maps_flutter] add zoom controls property


Error: flutter-google-maps-crash bug ==> map crashes

https://stackoverflow.com/questions/59508799/flutter-google-maps-trying-to-create-an-already-created-platform-view-view-id

Possible Solution => not sure if worked
This is a bug related to changes in Gradle 3.5.0. It's currently fixed in the Flutter master channel.
If you want to work around it now, add android.enableDexingArtifactTransform=false to your gradle.properties file to disable the new Gradle changes.

https://stackoverflow.com/questions/58106961/flutter-google-maps-crash-on-resize


Difference between com.google.android.geo.api_key and com.google.android.maps.v2.api_key?
https://stackoverflow.com/questions/48004345/difference-between-com-google-android-geo-api-key-and-com-google-android-maps-v2#:~:text=android.-,geo.,name%20for%20the%20API%20key.&text=This%20legacy%20name%20allows%20authentication,the%20API%20key%20metadata%20names.
====================================================================================

CONVERT JSON TO DART CLASS
https://www.youtube.com/watch?v=8fFoLs9qVQA
https://app.quicktype.io/


USER PLACEHOLDERS: https://jsonplaceholder.typicode.com/users


====================================================================================
flutter_config
Config Variables for your Flutter apps #
You wouldn't want to check-in your API keys to the source code.


how to store keys in a separate file?
https://pub.dev/packages/flutter_config

Create a new file .env in the root of your Flutter app:
API_URL=https://myapi.com
FABRIC_ID=abcdefgh


How do I get variables from Android Manifest in Flutter?
https://github.com/ByneappLLC/flutter_config/tree/master/doc


Fix Flutter Error : Cannot resolve symbol for properties and Gradle exception

https://www.youtube.com/watch?v=NJp14BeTjAs

=> Update compileSdkVersion  and targetSdkVersion from 28 to 29
=> Update GradleException() to FileNotFoundException()

Check errors in File > Project Structure ==> Problems
Flutter clean

====================================================================================

Favorite nodes functionality => favoriting nodes

=> persistant data (SQLite) ==> database in the device’s file system

￼
Error: E/SQLiteLog(12135): (1) no such table:

Solution: Increase db version. Uninstall the application and then reinstall it. It should work after that
Filter a list of elements: 
https://github.com/Ephenodrom/Flutter-Advanced-Examples/tree/master/lib/examples/filterList
https://stackoverflow.com/questions/49764905/how-to-assign-future-to-widget-in-flutter


How to go back and refresh the previous page in Flutter?


HIDE the soft keyboard
https://stackoverflow.com/questions/51652897/how-to-hide-soft-input-keyboard-on-flutter-after-clicking-outside-textfield-anyw

====================================================================================

Fetch data from external services

Error: SocketException: Failed host lookup: 'www.xyz.com' (OS Error: No address associated with hostname, errno = 7)

Adding internet permission is not only a solution. You also have to make sure that you are online whether it is mobile or emulator 
1. Make sure you are online whether it is mobile or emulator
2. Make sure you have given internet permission in your app's android/app/src/main/AndroidManifest.xml
<uses-permission android:name="android.permission.INTERNET"/>


After trying many of these solutions, I was going to just delete my current AVD and make it again, but when I clicked the down arrow on the AVD, I noticed "Cold Boot Now".

￼

Error:  error in SSL certificate (self-signed certificate) ==> 'CERTIFICATE_VERIFY_FAILED' exception is thrown,
HandshakeException: Handshake error in client (OS Error: CERTIFICATE_VERIFY_FAILED: unable to get local issuer certificate(handshake.cc:363))

Run flutter doctor --android-licenses

how we can disable the certificate verify ?  ==> Override HttpClient globally
https://github.com/dart-lang/http/issues/458
https://github.com/flutter/flutter/issues/19588#issuecomment-406779390


How to decode utf-8 from REST api in Dart code?

====================================================================================

Run async operation on widget creation

https://flutter.institute/run-async-operation-on-widget-creation

====================================================================================

Device orientation (Portrait and Landscape Views)
prevent device orientation changes while rotating and force portrait

In some situations, you want to update the display of an app when the user rotates the screen from portrait mode to landscape mode.

https://stackoverflow.com/questions/49418332/flutter-how-to-prevent-device-orientation-changes-and-force-portrait

===> Put the SystemChrome.setPreferredOrientations inside the Widget build() method.


SystemChrome.setPreferredOrientations([
        DeviceOrientation.portraitUp,
        DeviceOrientation.portraitDown,
      ]);



ios/Runner/Info.plist

Update
This solution mightn't work for some IOS devices as mentioned in the updated flutter documentation on Oct 2019.
They Advise to fixed the orientation by setting UISupportedInterfaceOrientations in Info.plist like this

From the list, keep only portrait
<array>
    <string>UIInterfaceOrientationPortrait</string>
</array>

IF WE WANT TO DISPLAY != WIDGETS ACCORDING TO THE ORIENTAtION

// get device orientation property
Widget _layoutDetails(){
  Orientation orientation = MediaQuery
      .of(context)
      .orientation;

  // portrait mode
  if(orientation == Orientation.portrait){

  }
  // landscape mode
  else{

  }
}



====================================================================================
flutter_echarts

Introducing Data Visualization Widgets for Flutter		 
Syncfusion Flutter Charts 



Stacked Line Chart

====================================================================================

IMPORTANT
What is the difference between functions and classes to create reusable widgets?

 it is possible to create widgets using plain functions instead of subclassing StatelessWidget.

On paper, both seem to do exactly the same thing: Create 2 Container, with one nested into the other. But the reality is slightly different.

Why that matters?
By using functions to split your widget tree into multiple widgets, you expose yourself to bugs and miss on some performance optimizations.
There is no guarantee that you will have bugs by using functions, but by using classes, you are guaranteed to not face these issues.

Here's a curated list of the differences between using functions and classes:

https://stackoverflow.com/questions/53234825/what-is-the-difference-between-functions-and-classes-to-create-reusable-widgets

====================================================================================

Print a textual representation of the entire render tree.

https://api.flutter.dev/flutter/rendering/debugDumpRenderTree.html

Date is in timestamp format ==> milliseconds

int timeInMillis = 1529211600000;
var date = DateTime.fromMillisecondsSinceEpoch(timeInMillis);
var formattedDate = DateFormat.yMMMd().format(date);


=> Converting timestamp
https://stackoverflow.com/questions/50632217/dart-flutter-converting-timestamp

====================================================================================

Compute ICAMpff using invemar service

http://buritaca.invemar.org.co/ICAMWebService/calculate-icam-ae/od/${datum.dissolvedOxygen}/no3/${datum.nitrate}/sst/${datum.totalSuspendedSolids}/ctt/${datum.thermotolerantColiforms}/ph/${datum.pH}/po4/${datum.phosphates}/dbo/${datum.biochemicalOxygenDemand}/cla/${datum.chrolophyllA}

http://buritaca.invemar.org.co/ICAMWebService/calculate-icam-ae/od/7.38/no3/73.5/sst/28.56/ctt/3880.0/ph/8.47/po4/50.67/dbo/14.56/cla/1.754


{
"calification": "INADECUADA",
"value": 47.09,
"acounterParameter": 8,
"trustfulness": 100,
"procedimiento": "sin error"
}



child: item.image != null
    ? Image.network(
  item.image,
  fit: BoxFit.cover,
)

Implement form with validation -> handle action and next focus
https://medium.com/flutterpub/flutter-keyboard-actions-and-next-focus-field-3260dc4c694

====================================================================================

Check Internet Connectivity

connectivity: ^0.4.3+1 
The connectivity plugin states in its docs that it only provides information if there is a network connection, but not if the network is connected to the Internet

data_connection_checker: ^0.3.4

Use You can use this package in combination with connectivity

=> listener of the internet connectivity and its source.


====================================================================================

Managing multiple Futures at once

https://medium.com/flutter-community/a-guide-to-using-futures-in-flutter-for-beginners-ebeddfbfb967

====================================================================================


Create CSV file in dart => writeExternalStorage

On pub spec.yaml
csv:
permission_handler 5.0.1+1
path_provider

https://stackoverflow.com/questions/61223071/the-method-permissionhandler-isnt-defined-for-the-class


====================================================================================


FINAL DELIVERY: You must come with 
* Your design document 
* Elevator pitch  • Short video, 30-60 seconds 
* A short presentation  • Brief introduction and design decisions 
* A demo (real device or simulator) 
* Some measures about your project  

====================================================================================

TODO:
* Check whether changes in device locale affect current locale
localeResolutionCallback:

* Add error for badly formatted lang  JSON


openssl req -newkey rsa:4096 \
            -x509 \
            -sha256 \
            -days 3650 \
            -nodes \
            -out utb.edu.co.crt \
            -keyout utb.edu.co.key


Secure Settings
ERROR: java.lang.SecurityException Neither user 10145 nor current process has android.permission.WAKE_LOCK

SOLUTION: add to profile/AndroidManifest.xml and debug/ AndroidManifest.xml
<uses-permission android:name="android.permission.WAKE_LOCK"/>



Secure Settings. ==> NOT IMPLEMENTED YET

build.graddle

defaultConfig {
    // TODO: Specify your own unique Application ID (https://developer.android.com/studio/build/application-id.html).
    applicationId "com.example.icamapp" //project.env.get("APP_ID")
    minSdkVersion 16
    targetSdkVersion 28
    versionCode flutterVersionCode.toInteger()
    versionName flutterVersionName
    testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"
    …
}


Behavior changes: apps targeting API 29+

Naming changes for non-SDK interface lists

In Android 9 (API level 28), the non-SDK inteface lists (greylists) were split between the following two lists:
* A list of unsupported non-SDK interfaces (light greylist) that could be used regardless of target API level.
* A list of blocked non-SDK interfaces (dark greylist) that could not be used if your app targeted API level 28 or higher.
Enabling access to non-SDK interfaces in Android 10


Enabling access to non-SDK interfaces on development devices (in Android 10) by changing the API enforcement policy.


Google built in a way to disable the hidden API restrictions globally on a given Android device, for testing purposes. The section in the link in the question titled How can I enable access to non-SDK interfaces? says the following:



