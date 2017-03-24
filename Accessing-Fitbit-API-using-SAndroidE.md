> NOTE: You may find the full source code of this application [here](https://github.com/SAndroidEOfficial/sandroide-fitbit)

# Introduction

---

## Requirements

1. An Android smartphone
1. A micro USB cable to deploy application to your smartphone
1. [Android Studio](https://developer.android.com/studio/index.html)
1. [SAndroidE zip package](https://github.com/SAndroidEOfficial/framework/releases/download/v0.5-beta/sandroide-bin-v0.5-beta.zip): download and extract the zip file
1. Basic [programming knowledge of Android applications](http://developer.android.com)

---

## Prepare your app for SAndroidE

Some steps are common to all SAndroidE based projects. Please follow our [Prepare your app for SAndroidE guide](https://github.com/SAndroidEOfficial/framework/wiki/Preparing-your-app-for-SAndroidE) before proceeding with next steps.

---

## Accessing the Fitbit API from your SAndroidE application

To access the Fitbit API from your SAndroidE application you should:

1.First register a Fitbit developer account on *dev.fibit.com* and create a new app to get keys to put in your SAndroidE application. 

![Register your Fitbit App](images/TutorialFitbit/dev-fitbit-com.jpg)

> NOTE: You need to select *Server* as Authentication Type. Other parameters may be filled as you want. Please pay attention to the *Callback URL*: this is usually a public page related to your app, but may in fact be any existing public address on the internet. Only take care to use this same URL in your SAndroidE code in steps below.

2.Then add INTERNET permission to your [AndroidManifest.xml](https://github.com/SAndroidEOfficial/sandroide-fitbit/blob/master/example-app/app/src/main/AndroidManifest.xml)

```
    <manifest>

        <uses-permission android:name="android.permission.INTERNET" />

        <application>
        ....
        </application>

    </manifest>
```

3.Add a new activity inside of the *application* tag. This activity named *Oauth2Activity* is included within the SAndroidE library and it allows to perform OAuth2 authentication, which is mandatory to access the Fitbit user's data.

```
        <activity android:name="it.unibs.sandroide.lib.item.restapi.Oauth2Activity"
            android:label="API OAuth2">
        </activity>
```

4.In your activity create a RestAPI object and prepare it for Fitbit, by using the *api_fitbit_v1* specification and parameters generated in Step 1 of this tutorial:


```
        try {
            // You need to create a Fitbit developer account on dev.fitbit.com, and generate a new app, to get a valid oauth2_client_id
            fitbitAPI = new RestAPI(this,"api_fitbit_v1",new JSONObject()   // this is the name of the sandroide json file containing the Fitbit api specification
                    .put("oauth2_clientid", "228CLH")                   // this is your fitbit app OAuth 2.0 Client ID, generated on dev.fitbit.com
                    .put("redirect_uri", URLEncoder.encode("https://www.example.com/index.html?","UTF-8"))  // this must match with the url entered for your fitbit app on dev.fitbit.com
                    .put("expires_in", 604800)
                    .put("scope", "activity%20heartrate%20location%20nutrition%20profile%20settings%20sleep%20social%20weight")); // this is the list of permissions request from this android app

        } catch (JSONException e) {
            e.printStackTrace();
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }
```

> NOTE: API specifications currently supported by SAndroidE are all included in *SAndroidE.aar* as *raw* resources. For API names and specifications, please watch this [folder](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw) for files starting with *api_* and ending with *.json*.

5.Call the API method providing the data you need:

```
    fitbitAPI.runApiCall("daily_activity_summary", new JSONObject().put("user-id", "-").put("date", "2017-03-01"), new OnApiCallListener() {
                        @Override
                        public void onResult(int statusCode, String body) {
                            callListener(body);
                        }
                    });
```

Code above uses the *daily_activity_summary* from the [api_fitbit_v1 specification](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/api_fitbit_v1.json), to get a summary of daily activities in a specific date (minus means *currently logged in* in Fitbit API).

> NOTE: Please note that the SAndroidE specification included in [api_fitbit_v1 specification.json](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/api_fitbit_v1.json) is 1-1 with the [related Fitbit specification](https://dev.fitbit.com/docs/body/), that is it contains exactly one method for each method provided by the Fitbit counterpart. Parameters for each method also have same names as those mentioned in the Fitbit specification.

> NOTE: You can create, at anytime, your custom specification, by creating the *raw* resource folder in your application and a new file *api_whatyouwant.json* inside of it. For simplicity you can copy/paste the JSON specification from an [existing specification](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/) and modify it to your needs. Only remember to use *api_whatyouwant* instead of *api_fitbit_v1* in Step 4.

