> NOTE: You may find the full source code of this application [here](https://github.com/SAndroidEOfficial/sandroide-fitbit)

# Introduction

This tutorial explains how to interact with Fitbit devices, by using the [Fitbit API](https://dev.fitbit.com/docs/activity/) from your SAndroidE application. 

The Fitbit API exposes several information, such as calories, steps, heart rate, distance, floors, elevation, foods and other, stored on your Fitbit user account in the cloud. This data is available upon authentication, which is automatically displayed by SAndroidE the first time an api call is invoked.

Follow the steps down here, to integrate Fitbit into your application thanks to SAndroidE.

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

> NOTE: Select "Client" as Authentication Type. Other parameters may be filled as you want. Please pay attention to the *Callback URL*: this is usually a public page related to your app, but we'll redirect the authorization server response to the app itself. It will depend on values "android:scheme" (please, don't change this) and "android:host" inserted in the manifest. It has to be formatted in this way: "scheme-value"://"host-value"? (so in our case: sandroide-oauth://myapp?).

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
            android:label="API FitBit OAuth2"
            android:launchMode="singleInstance" >
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                **<data android:scheme="sandroide-oauth" android:host="myapp" />**
            </intent-filter>
        </activity>
```

4.In your activity create a RestAPI object and prepare it for Fitbit, by using the *api_fitbit_v1* specification and parameters generated in Step 1 of this tutorial:


```
        try {
            // You need to create a Fitbit developer account on dev.fitbit.com, and generate a new app, to get a valid oauth2_client_id
            fitbitAPI = new RestAPI(this,"api_fitbit_v1",new JSONObject()   // this is the name of the sandroide json file containing the Fitbit api specification
                    .put("oauth2_clientid", "228CLH")                   // this is your fitbit app OAuth 2.0 Client ID, generated on dev.fitbit.com
                    .put("redirect_uri", URLEncoder.encode("sandroide-oauth://studioperlavita?","UTF-8"))  // this must match with the url entered for your fitbit app on dev.fitbit.com
                    .put("expires_in", 604800)
                    .put("scope", "activity%20heartrate%20location%20nutrition%20profile%20settings%20sleep%20social%20weight")); // this is the list of permissions request from this android app

        } catch (JSONException e) {
            e.printStackTrace();
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }
```

> NOTE: API specifications currently supported by SAndroidE are all included in *SAndroidE.aar* as *raw* resources. For API names and specifications, please watch this [folder](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw) for files starting with *api_* and ending with *.json*.

5.Call the API method which provides the data you need. You have two ways to call it:

5.1 You can set the callback to be executed and then use the *runApiCall* with the same call-id. This is suggested if you want to use a same listener for consecutive calls.

```
        // first way: provide the listener once ...
        fitbitAPI.setOnApiCallListener("heartrate_intraday",new OnApiCallListener() {
            @Override
            public void onResult(int statusCode, String body) {
                try {
                    JSONObject responseObject = new JSONObject(body);
                    JSONArray dataset = responseObject.getJSONObject("activities-heart-intraday").getJSONArray("dataset");
                    String str="";
                    for (int i =0; i<dataset.length(); i++) {
                        JSONObject row = dataset.getJSONObject(i);
                        if (row.getInt("value")>100) {
                            str += String.format("High Heart Rate! was %d at %s\n",row.getInt("value"),row.get("time"));
                        }
                    }
                    printLine(str);
                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
        });

        btnIntradayHeartRate.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                try {
                    // first way: ... then execute the API call later, also multiple times with different parameters.
                    fitbitAPI.runApiCall("heartrate_intraday", new JSONObject()
                            .put("user-id", "-")
                            .put("date", "2017-02-20")
                            .put("end-date", "2017-02-20")
                            .put("detail-level", "1min"));
                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
        });
```

Code above uses the *heartrate_intraday* call-id from the [api_fitbit_v1 specification](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/api_fitbit_v1.json), to get intraday heart rate in a specific date.

> NOTE: Please note that *minus* character means *currently logged in user* in Fitbit API specification.


5.2 Or you can specify the callback inline, with the *runApiCall* method by specifying, at the same time, the call-id, dynamic parameters to use and the callback to be executed on success

```
        // second way: execute the API call with paramters, and specify inline, the callback to be executed on success
        btnFitbitSteps.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                try {
                    fitbitAPI.runApiCall("activity_intraday_time_series", new JSONObject()
                            .put("user-id", "-")
                            .put("resource-path", "activities/steps")
                            .put("date", "2017-02-20")
                            .put("end-date", "2017-02-20")
                            .put("detail-level", "1min")
                            .put("start-time", "00:00")
                            .put("end-time", "23:59"),new OnApiCallListener() {
                        @Override
                        public void onResult(int statusCode, String body) {
                            try {
                                JSONObject responseObject = new JSONObject(body);
                                JSONArray dataset = responseObject.getJSONObject("activities-steps-intraday").getJSONArray("dataset");
                                String str="";
                                for (int i =0; i<dataset.length(); i++) {
                                    JSONObject row = dataset.getJSONObject(i);
                                    if (row.getInt("value")>1) {
                                        str += String.format("Some steps! was %d at %s\n",row.getInt("value"),row.get("time"));
                                    }
                                }
                                printLine(str);
                            } catch (JSONException e) {
                                e.printStackTrace();
                            }
                        }
                    });
                } catch (JSONException e) {
                    e.printStackTrace();
                }
            }
        });
```

Code above uses the *activity_intraday_time_series* call-id from the [api_fitbit_v1 specification](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/api_fitbit_v1.json), to get intraday steps in a specific date.


You may note that the SAndroidE specification included in [api_fitbit_v1 specification.json](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/api_fitbit_v1.json) is mapped 1-1 with the [related Fitbit specification](https://dev.fitbit.com/docs/body/). This means it contains exactly one call-id for each method provided by Fitbit spec. Parameters for each call also have same names as those mentioned in the Fitbit spec.

> NOTE: You can create, at anytime, your custom specification, by creating the *raw* resource folder in your application and a new file *api_whatyouwant.json* inside it. For simplicity you can copy/paste the JSON specification from an [existing specification](https://github.com/SAndroidEOfficial/framework/tree/master/library/src/main/res/raw/) and modify it to your needs. Only remember to use *api_whatyouwant* instead of *api_fitbit_v1* in Step 4.

