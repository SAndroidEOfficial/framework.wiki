> NOTE: You may find the full source of this application [here](https://github.com/SAndroidEOfficial/sandroide-fitbit)

# Introduction

---

## Requirements

1. A smartphone supporting Bluetooth 4.0-4.1 (aka Bluetooth Smart)
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/download/v0.5-beta/sandroide-bin-v0.5-beta.zip): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)

---

## Prepare your app for SAndroidE

Some steps are common to all SAndroidE based projects. Please follow our [Prepare your app for SAndroidE guide](https://github.com/SAndroidEOfficial/framework/wiki/Preparing-your-app-for-SAndroidE) before proceeding with next steps.

---

## Accessing the Fitbit API from your SAndroidE application

We should:


1.Add a new activity inside of the *application* tag of your [AndroidManifest.xml](https://github.com/SAndroidEOfficial/sandroide-fitbit/blob/master/example-app/app/src/main/AndroidManifest.xml) file. This activity named *Oauth2Activity* is included within the SAndroidE library and it allows to perform OAuth2 authentication required to get user's activity data.

```
        <activity android:name="it.unibs.sandroide.lib.item.restapi.Oauth2Activity"
            android:label="API OAuth2">
        </activity>
```

3.Then in our *MainActivity.java* file:

3.1 Extend the activity from *SandroideBaseActivity*;

3.1 Create RestAPI object 

To access the Fitbit api, you should register a Fitbit developer account and create a new app on *dev.fibit.com*, to get paramters and credentials to set in your SAndroidE app.

create the RestAPI object to use the fitbit_v1.json api specification file. This file is included within the Sandroide binary library. For a list of all the APIs available, just access [this folder](). Each json file represents an API, so you should use the file name, withouth *.json* extension, within the *new RestAPI()* function