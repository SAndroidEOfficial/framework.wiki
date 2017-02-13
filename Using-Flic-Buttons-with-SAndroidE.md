*NOTE: This tutorial should be tested and confirmed with [Beta 0.4 version here](https://github.com/SAndroidEOfficial/framework/releases/tag/v0.4-beta-gio). When tutorial will be fixed and Beta 0.4 confirmed to be ok, the changes from branch **gio** should be merged to **master** branch. Then a new release named *v0.4-beta* @ master branch should be created and the old tag **v0.4-beta-gio** may then be removed*

SAndroidE allows your app to easily detect and react to Flic Buttons click.

Using a flic button is as easy as:

* detecting and assigning it a name, using the dedicated *Grab Flic Button* in the Flasher app
* using it by following the [MainActivityFlic example application](https://github.com/SAndroidEOfficial/framework/blob/gio/app/src/main/java/it/unibs/sandroide/test/MainActivityFlic.java)

## Detecting flic

First we need to assign each flic button a name. We can do it by starting the Flasher application. 

![Starting the flasher app](images/TutorialFlic/flic-begin.jpg)

If the message *Flic app is not installed* appears, then we need to download the [Flic app](https://play.google.com/store/apps/details?id=io.flic.app) from Shortcut Labs from the Google Play Store. When installed, just restart the app again and the message should have been disapperead.

If this is the case, then just click on the *Grab Flic* and select the desired Flic to connect.

![Grabbing flic](images/TutorialFlic/flic-grab.jpg)

After selection, we give our flic a name and confirm. We repeat the process for two flic buttons and name them *white* and *cyan*. 

![Assign the name](images/TutorialFlic/flic-name.jpg)

To be sure everything is ok, we check the stored resources.

![Show stored resources](images/TutorialFlic/flic-resources.jpg)

As you can see 2 resources of type ble_button are created, named  *white_flicbutton* and *cyan_flicbutton*. The suffix *_flicbutton* is automatically added by SAndroidE to our input.

## Using Flic buttons within our SAndroidE app

