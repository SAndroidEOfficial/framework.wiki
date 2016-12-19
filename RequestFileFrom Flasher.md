# How to Request configuration files from the flasher App #

If you want to load the configuration file from the Flasher App, you should call the Flasher fileProvider.

## Send a Request for the File ##
```
#!java

public class MainActivity extends Activity {
    //The intent to start the GetConfigFileActivity of the Flasher APp
    private Intent mRequestFileIntent;
    /*The [ParcelFileDescriptor(https://developer.android.com/reference/android/os/ParcelFileDescriptor.html)
    * for the requested file */
    private ParcelFileDescriptor mInputPFD;
    //The intent EXTRA tag
    public final static String EXTRA_MESSAGE = "com.angelo.bleembeddedflasher.EXTRA_FILENAME";
    ...
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        //create the intent to request the file as an ACTION_PICK intent
        mRequestFileIntent = new Intent(Intent.ACTION_PICK);
        //put the requested filename into the intent as an EXTRA 
        String requestedFileName = "the_requested_filename_string";
        intent.putExtra(EXTRA_MESSAGE, requestedFileName);

        mRequestFileIntent.setType("txt/jxml");
        ...
    }
    ...
    protected void requestFile() {
        /**
         * When the user requests a file, send an Intent to the
         * server app.
         * files.
         */
            startActivityForResult(mRequestFileIntent, 0);
        ...
    }
    ...
}

```

## Access the Requested File ##

```
#!java

  /*
     * When the Activity of the app that hosts files sets a result and calls
     * finish(), this method is invoked. The returned Intent contains the
     * content URI of a selected file. The result code indicates if the
     * selection worked or not.
     */
    @Override
    public void onActivityResult(int requestCode, int resultCode,
            Intent returnIntent) {
        // If the selection didn't work
        if (resultCode != RESULT_OK) {
            // Exit without doing anything else
            return;
        } else {
            // Get the file's content URI from the incoming Intent
            Uri returnUri = returnIntent.getData();
            // parse the file
            BLEContext.initBLE(this.getApplicationContext(), "flasher", returnUri);
            //Parse the requested file using the XmlHandler methods...
            
        }
    }
```
