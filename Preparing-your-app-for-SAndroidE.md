Some steps are common to all SAndroidE based projects. These steps are needed to prepare your smartphone and include SAndroidE into your personal application.

These steps are in order:

1. [Copy SAndroidE XML files to your smartphone](#copy-SAndroidE-XML-files-to-your-smartphone)
1. [Install the Flasher app to your smartphone](#install-the-Flasher-app-to-your-smartphone)
1. [Install Android Studio](#install-android-studio)
1. [Prepare your Android application for SAndroidE](#prepare-your-android-application-for-sandroide)
1. [Implement your app logic](#implement-your-app-logic)

## Copy SAndroidE XML files to your smartphone

First step is to copy the SAndroidE XML files contained in the [SAndroidE zip binary package](https://github.com/SAndroidEOfficial/framework/releases/latest) to your smartphone, by connecting it to your PC using a micro USB cable. 

It is sufficient to upload them to the root of smartphone internal storage, to make SAndroidE work correctly. Please don't put them inside of any sub-folder!

![xml-files-to-device-int-storage-600px.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/845629722-xml-files-to-device-int-storage-600px.jpg)

## Install the BLEEMbeddedFlasher App to your smartphone

Second step is to copy the flasher.apk file contained in the [SAndroidE zip binary package](https://github.com/SAndroidEOfficial/framework/releases/latest) to your smartphone always using the  micro USB cable already used.

Before installing an App starting from its .apk file, you need to give your phone the possibility of installing App from Unknown sources. You can select this option from the *Security* voice of the *Settings* menu. 

After that, open any *File manager* application you may have installed in your smartphone (such as the *Archive* app)  and simply click on the "flasher.apk" file.

## Install Android Studio

Of course you must install [Android Studio](https://developer.android.com/studio/index.html), the official development environment to develop Android Apps. 

## Prepare your Android application for SAndroidE

Start creating a project, with an empty activity, supporting the latest Android version.

![sarduinorasp.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/2614958696-sarduinorasp.jpg)

Choose the latest Android API available, or at least the API 19:

![arduino-app-dev-11.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/3181259966-arduino-app-dev-11.jpg)

Select to create an empty activity which would be filled with our app's layout:

![arduino-app-dev-12.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/1448415725-arduino-app-dev-12.jpg)

Take the default suggested *MainActivity.java* as name for our home activity:

![arduino-app-dev-13.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/4159635791-arduino-app-dev-13.jpg)

---

### Sandroide Library inclusion

Copy the *SAndroidE.aar* file from the [Sandroide binaries zip](https://github.com/SAndroidEOfficial/framework/releases/latest) to your app's **libs** folder.

![arduino-app-dev-2.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/2052142795-arduino-app-dev-2.jpg)

Then add the following lines into your app's *build.gradle* file and click on *Sync now* to include the library into your project.

```
allprojects {
    repositories {
        jcenter()
        flatDir {
            dirs 'libs'
        }
    }
}

dependencies {
    compile(name:'SAndroidE', ext:'aar')
}
```
Your build.gradle should resemble like the one in the figure below:

![arduino-app-dev-3.jpg](http://es3.unibs.it/SAndroidE/tutorial/tutorialImages/424208369-arduino-app-dev-3.jpg)

Now the application has access to SAndroidE library classes.

> **NOTE**: Please pay attention to the include *Sandroide.aar* exact file name. If this includes a version number, you must correct the dependency line in the *build.gradle* file accordingly. 

> **NOTE**: SAndroidE is currently provided as *.aar* Android library file, instead of the common Java library format (*.jar*), to let your App automatically inherit all the permissions required by SAndroidE framework for 
working correctly with your devices.

To use more functionalities could be necessary to add more lines to configuration files. See tutorials for further information, here some shortcuts:

* [Add Beacons](https://github.com/SAndroidEOfficial/framework/wiki/Using-Beacons-in-SAndroidE#using-beacons-in-your-application)
* [Use FitBit APIs](https://github.com/SAndroidEOfficial/framework/wiki/Accessing-Fitbit-API-using-SAndroidE)
### Inherits from *SandroideApplication*

Your application must extend *SandroideApplication*! You need to modify your *AndroidManifest.xml* file by adding the attribute *android:name="it.unibs.sandroide.lib.activities.SandroideApplication"* to the application tag, as shown in this example:

```
   <application 
        android:allowBackup="true" 
        android:label="@string/app_name"
        android:icon="@mipmap/ic_launcher"
        android:name="it.unibs.sandroide.lib.activities.SandroideApplication">
```

### Inherits from *SandroideBaseActivity*

Your activity must extend *SandroideBaseActivity*! You need to modify your activity java file in this way:

```
     public class MainActivity extends SandroideBaseActivity {
          // YOUR ACTIVITY CODE
          // YOUR ACTIVITY CODE
          // YOUR ACTIVITY CODE
     }
```

> **NOTE**: This is needed to let your activity perform initialization steps needed by SandroidE, such as requesting permissions and initializing the Bluetooth layer.

## Implement your app logic

Now, you are ready to implement your own application business logic inside of your application. You can now proceed to our [Tutorials Section](https://github.com/SAndroidEOfficial/framework/wiki#tutorials) to learn by examples.
