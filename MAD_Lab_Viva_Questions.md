# MAD Lab — Viva Questions and Answers

> Covers: Java · XML · AndroidManifest · All 14 Programs

---

## Section 1 — Android Basics

**Q1. What is Android?**
Android is an open-source mobile operating system developed by Google, based on the Linux kernel. It is used in smartphones, tablets, and other devices.

**Q2. What is Android Studio?**
Android Studio is the official Integrated Development Environment (IDE) for Android app development. It provides tools for writing, testing, and debugging Android applications.

**Q3. What is an APK?**
APK stands for Android Package Kit. It is the file format used to distribute and install applications on Android devices.

**Q4. What is the minimum SDK / API level?**
The minimum SDK is the lowest Android version your app supports. In our programs we use API 24 (Android 7.0 Nougat), meaning the app runs on any device with Android 7.0 or higher.

**Q5. What language is used in these programs?**
Java is used as the programming language. XML is used for designing the user interface (layouts).

**Q6. What is the difference between Java and XML in Android?**
Java handles the logic and behavior of the app (what happens when a button is clicked). XML handles the visual design and structure of the screen (how it looks).

---

## Section 2 — AndroidManifest.xml

**Q7. What is AndroidManifest.xml?**
`AndroidManifest.xml` is a required configuration file in every Android project. It contains essential information about the app such as the package name, activities, permissions, and the launcher activity.

**Q8. What is the purpose of `<uses-permission>` in the manifest?**
It declares a permission the app needs from the user. For example:
```xml
<uses-permission android:name="android.permission.SEND_SMS"/>
```
This tells Android that the app needs permission to send SMS messages.

**Q9. What is an `<intent-filter>` in the manifest?**
An `<intent-filter>` tells Android what kind of actions an activity can respond to. The launcher activity uses:
```xml
<action android:name="android.intent.action.MAIN"/>
<category android:name="android.intent.category.LAUNCHER"/>
```
This marks the activity as the starting point of the app and adds it to the app drawer.

**Q10. What is `android:exported` in an activity tag?**
It controls whether other apps can start that activity. The main/launcher activity must have `android:exported="true"`. Other activities that are only used within the app have `android:exported="false"`.

**Q11. What is `android:screenOrientation`?**
It locks the screen to a specific orientation. Values include:
- `portrait` — always upright
- `landscape` — always sideways

Used in Program 2.

**Q12. What permissions are required to send and receive SMS?**
```xml
<uses-permission android:name="android.permission.SEND_SMS"/>
<uses-permission android:name="android.permission.READ_SMS"/>
<uses-permission android:name="android.permission.RECEIVE_SMS"/>
```

**Q13. What permissions are required for Google Maps?**
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.INTERNET"/>
```

**Q14. Where is the Google Maps API key placed in the manifest?**
Inside the `<application>` tag using a `<meta-data>` tag:
```xml
<meta-data
    android:name="com.google.android.geo.API_KEY"
    android:value="YOUR_API_KEY_HERE"/>
```

---

## Section 3 — XML Layouts

**Q15. What is `activity_main.xml`?**
It is the layout file that defines the visual structure of `MainActivity`. Every activity has a corresponding XML layout file stored in `res/layout/`.

**Q16. What are the common layout types in Android?**
- `LinearLayout` — arranges views in a single row or column
- `RelativeLayout` — positions views relative to each other or the parent
- `ConstraintLayout` — positions views using constraints, flexible and recommended
- `FrameLayout` — stacks views on top of each other

**Q17. What is `match_parent` and `wrap_content`?**
- `match_parent` — the view expands to fill its parent container
- `wrap_content` — the view sizes itself just enough to fit its content

**Q18. What is `android:id`? Why is it used?**
`android:id` gives a unique identifier to a view in XML so it can be referenced in Java code using `findViewById()`. Example:
```xml
android:id="@+id/buttonLogin"
```
In Java:
```java
Button btn = findViewById(R.id.buttonLogin);
```

**Q19. What is `android:hint`?**
It shows placeholder text inside an `EditText` when it is empty, to guide the user on what to type. Example: `android:hint="Enter Username"`.

**Q20. What is `android:inputType`?**
It defines the type of keyboard shown and the input behavior for an `EditText`. Common values:
- `textPassword` — hides characters
- `textEmailAddress` — shows email keyboard
- `phone` — shows number pad
- `numberDecimal` — allows decimal numbers

**Q21. What is a `TextView`?**
A `TextView` is a UI element used to display text on the screen. The user cannot edit it directly.

**Q22. What is an `EditText`?**
An `EditText` is an input field where the user can type text. It extends `TextView`.

**Q23. What is a `Button`?**
A `Button` is a clickable UI element. A click listener is attached to it in Java to perform an action.

**Q24. What is a `Spinner`?**
A `Spinner` is a dropdown list that allows the user to select one item from a set of options. It requires an `ArrayAdapter` to populate its items.

**Q25. What is a `RadioGroup` and `RadioButton`?**
A `RadioGroup` is a container that holds multiple `RadioButton` elements. Only one `RadioButton` can be selected at a time within a group.

**Q26. What is a `ToggleButton`?**
A `ToggleButton` is a two-state button (ON/OFF). The `android:textOn` and `android:textOff` attributes set the label for each state.

**Q27. What is an `ImageView`?**
An `ImageView` is used to display images. The image source is set using `android:src="@drawable/imagename"`.

**Q28. What is a `ListView`?**
A `ListView` displays a scrollable list of items. It requires an `ArrayAdapter` to bind data to it.

**Q29. What is a drawable resource file?**
A drawable resource is an XML file stored in `res/drawable/` that defines shapes, gradients, and borders. It can be applied as a background to any view using `android:background="@drawable/filename"`.

**Q30. What is a `<shape>` element in a drawable XML?**
The `<shape>` element defines a geometric shape (rectangle by default). It can contain `<gradient>`, `<corners>`, `<stroke>`, and `<solid>` elements to style it.

**Q31. What is `android:gravity` vs `android:layout_gravity`?**
- `android:gravity` — aligns the content inside the view (e.g., text inside a TextView)
- `android:layout_gravity` — aligns the view itself within its parent container

**Q32. What is `android:orientation` in LinearLayout?**
It sets the direction in which child views are arranged:
- `vertical` — stacked top to bottom
- `horizontal` — arranged left to right

---

## Section 4 — Java (Activity and Core Concepts)

**Q33. What is an Activity?**
An Activity represents a single screen in an Android app. Every screen the user sees is backed by an Activity class that extends `AppCompatActivity`.

**Q34. What is `onCreate()`?**
`onCreate()` is the first method called when an Activity starts. It is where you set the layout using `setContentView()` and initialize UI components using `findViewById()`.

**Q35. What is `setContentView()`?**
`setContentView(R.layout.activity_main)` links the Java Activity to its XML layout file. It inflates and displays the specified layout on screen.

**Q36. What is `findViewById()`?**
`findViewById(R.id.viewId)` searches the current layout for a view with the given ID and returns a reference to it so you can interact with it in Java.

**Q37. What is `R` in Android?**
`R` is an auto-generated class by Android Studio. It contains integer references to all resources (layouts, drawables, strings, IDs) so they can be accessed in Java code.

**Q38. What is an Intent?**
An Intent is a messaging object used to request an action from another component. It is commonly used to start a new Activity or open an external app.

**Q39. What is the difference between Explicit Intent and Implicit Intent?**

| Feature | Explicit Intent | Implicit Intent |
|---------|----------------|-----------------|
| Target | Specifies exact Activity class | Specifies action, Android picks handler |
| Usage | Navigate between activities in the same app | Open browser, send email, make a call |
| Example | `new Intent(this, NewActivity.class)` | `new Intent(Intent.ACTION_VIEW, uri)` |

**Q40. How do you start a new Activity?**
```java
Intent i = new Intent(MainActivity.this, SecondActivity.class);
startActivity(i);
```

**Q41. How do you pass data between activities?**
Using `putExtra()` when sending and `getStringExtra()` when receiving:
```java
// Sending
intent.putExtra("key", "value");

// Receiving
String value = getIntent().getStringExtra("key");
```

**Q42. What is a `Toast`?**
A `Toast` is a small popup message that appears briefly on the screen and disappears automatically. It is used to show quick feedback to the user.
```java
Toast.makeText(this, "Message", Toast.LENGTH_SHORT).show();
```

**Q43. What is `Toast.LENGTH_SHORT` vs `Toast.LENGTH_LONG`?**
- `LENGTH_SHORT` — message shows for about 2 seconds
- `LENGTH_LONG` — message shows for about 3.5 seconds

**Q44. What is a `Handler` and why is it used in the splash screen?**
A `Handler` is used to schedule code to run after a delay. In the splash screen (Program 5) it waits 3 seconds then launches the home screen:
```java
new Handler().postDelayed(new Runnable() {
    public void run() {
        startActivity(new Intent(MainActivity.this, MainScreen.class));
        finish();
    }
}, 3000);
```

**Q45. What does `finish()` do?**
`finish()` closes the current Activity and removes it from the back stack. In the splash screen it prevents the user from pressing Back and returning to the splash.

**Q46. What is `WindowManager.LayoutParams.FLAG_FULLSCREEN`?**
It removes the status bar and makes the activity display in full screen mode. Used in the splash screen:
```java
getWindow().setFlags(FLAG_FULLSCREEN, FLAG_FULLSCREEN);
```

---

## Section 5 — UI Controls and Event Handling

**Q47. What is a `View.OnClickListener`?**
It is an interface used to handle button click events. You implement the `onClick(View v)` method to define what happens when the button is clicked.

**Q48. What is `getText().toString()`?**
`getText()` returns the content of an `EditText` as an `Editable` object. `.toString()` converts it to a plain `String` for comparison or storage.

**Q49. What is `.trim()`?**
`.trim()` removes leading and trailing whitespace from a String. It is used to prevent login failures caused by accidental spaces.

**Q50. What is an `ArrayAdapter`?**
An `ArrayAdapter` connects a data source (like a String array) to a UI element like a `Spinner` or `ListView`. It converts each data item into a view to display.

**Q51. What is an `AlertDialog`?**
An `AlertDialog` is a popup dialog box used to show important messages or ask for confirmation. It can have buttons like OK, Cancel, or custom actions.

**Q52. What is `AlertDialog.Builder`?**
`AlertDialog.Builder` is used to construct an `AlertDialog` step by step — setting the title, message, and buttons before calling `.show()` to display it.

**Q53. How do you handle a menu item click in Java?**
By overriding `onOptionsItemSelected()`:
```java
public boolean onOptionsItemSelected(MenuItem item) {
    if (item.getItemId() == R.id.php) {
        Toast.makeText(this, "PHP Page", Toast.LENGTH_SHORT).show();
    }
    return super.onOptionsItemSelected(item);
}
```

**Q54. How is an options menu created?**
By overriding `onCreateOptionsMenu()` and inflating a menu XML file:
```java
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menus, menu);
    return true;
}
```

---

## Section 6 — SharedPreferences (Program 8)

**Q55. What is SharedPreferences?**
SharedPreferences is a lightweight local storage mechanism in Android used to store small amounts of key-value data (like strings, booleans, integers) that persist even after the app is closed.

**Q56. How do you save data in SharedPreferences?**
```java
SharedPreferences sp = getSharedPreferences("MyPrefs", Context.MODE_PRIVATE);
SharedPreferences.Editor editor = sp.edit();
editor.putString("username", "admin");
editor.apply();
```

**Q57. How do you read data from SharedPreferences?**
```java
SharedPreferences sp = getSharedPreferences("MyPrefs", Context.MODE_PRIVATE);
String username = sp.getString("username", "");
```

**Q58. What is `Context.MODE_PRIVATE`?**
It means the SharedPreferences file is private to this app only. Other apps cannot read or write to it.

**Q59. What is the difference between `apply()` and `commit()` in SharedPreferences?**
- `apply()` — saves asynchronously (in the background), does not return a result. Preferred.
- `commit()` — saves synchronously (on the main thread), returns `true` or `false`.

---

## Section 7 — SQLite Database (Program 9)

**Q60. What is SQLite?**
SQLite is a lightweight, file-based relational database built into Android. It does not require a separate server process and stores data in a local `.db` file on the device.

**Q61. What method is used to open or create a SQLite database?**
```java
SQLiteDatabase db = openOrCreateDatabase("MyDB", Context.MODE_PRIVATE, null);
```
If the database exists it opens it; if not, it creates a new one.

**Q62. How do you create a table in SQLite from Java?**
```java
db.execSQL("CREATE TABLE IF NOT EXISTS records(" +
           "id INTEGER PRIMARY KEY AUTOINCREMENT, " +
           "name VARCHAR, course VARCHAR, fee VARCHAR)");
```

**Q63. What is `execSQL()`?**
`execSQL()` executes a single SQL statement that does not return data (CREATE, INSERT, UPDATE, DELETE).

**Q64. What is `rawQuery()`?**
`rawQuery()` executes a SELECT statement and returns a `Cursor` object containing the results.
```java
Cursor c = db.rawQuery("SELECT * FROM records", null);
```

**Q65. What is a `Cursor`?**
A `Cursor` is a pointer to the result set of a database query. You iterate through it using `moveToFirst()` and `moveToNext()` to read each row.

**Q66. What is `SQLiteStatement` and why is it preferred?**
`SQLiteStatement` is a pre-compiled SQL statement. Using `bindString()` with it is safer than string concatenation because it prevents SQL injection attacks.

**Q67. What is `PRIMARY KEY AUTOINCREMENT`?**
It automatically assigns a unique incrementing integer ID to each new row inserted in the table. You do not need to provide the ID manually.

**Q68. What is `getColumnIndex()`?**
It returns the column number (index) for a given column name in the Cursor result set, so you can retrieve that column's value using `getString(index)`.

---

## Section 8 — SMS and Email (Programs 10 and 11)

**Q69. What class is used to send SMS in Android?**
`SmsManager` class. You get an instance using `SmsManager.getDefault()` and call `sendTextMessage()`.

**Q70. What is a `BroadcastReceiver`?**
A `BroadcastReceiver` is a component that listens for system-wide broadcast announcements (like incoming SMS, battery low, boot completed). In Program 10 it is used to detect and display incoming SMS messages.

**Q71. What is `onReceive()` in BroadcastReceiver?**
It is the method called automatically when the registered broadcast event occurs. The incoming SMS data is extracted here from the Intent's bundle using PDU objects.

**Q72. What is a PDU?**
PDU (Protocol Data Unit) is the raw byte format in which SMS messages are transmitted. `SmsMessage.createFromPdu()` converts the raw bytes into a readable `SmsMessage` object.

**Q73. What Intent action is used to send an email?**
`Intent.ACTION_SEND` with MIME type `message/rfc822`. This opens the device's email client.

**Q74. What is `Intent.createChooser()`?**
It wraps an intent to display a chooser dialog, letting the user pick which app to use (e.g., Gmail, Outlook) instead of automatically picking one.

**Q75. What is `IntentFilter`?**
An `IntentFilter` specifies what types of intents a `BroadcastReceiver` or Activity should respond to. In Program 10 it filters for incoming SMS broadcasts.

---

## Section 9 — Google Maps (Program 12)

**Q76. What is `SupportMapFragment`?**
`SupportMapFragment` is a fragment that displays a Google Map. It is added in the XML layout and loaded asynchronously using `getMapAsync()`.

**Q77. What is `OnMapReadyCallback`?**
It is an interface implemented by the Activity. The `onMapReady()` method is called when the Google Map has finished loading and is ready to use.

**Q78. What is `LatLng`?**
`LatLng` is a class that represents a geographic location using latitude and longitude coordinates.
```java
LatLng location = new LatLng(12.9716, 77.5946);
```

**Q79. What is `addMarker()`?**
It places a pin/marker on the map at a specified location with an optional title.
```java
mMap.addMarker(new MarkerOptions().position(location).title("My Location"));
```

**Q80. What is `moveCamera()`?**
It moves the map's viewpoint to a specified location. `CameraUpdateFactory.newLatLngZoom()` sets both the position and zoom level.
```java
mMap.moveCamera(CameraUpdateFactory.newLatLngZoom(location, 15));
```

---

## Section 10 — Screen Orientation and Intents (Programs 2 and 4)

**Q81. How do you fix an activity to portrait or landscape mode?**
By setting `android:screenOrientation` in the `<activity>` tag in `AndroidManifest.xml`:
```xml
android:screenOrientation="portrait"
android:screenOrientation="landscape"
```

**Q82. How do you open a URL in a browser using an Intent?**
```java
Uri url = Uri.parse("https://www.google.com");
Intent i = new Intent(Intent.ACTION_VIEW, url);
startActivity(i);
```
This is an implicit intent — Android picks the default browser to handle it.

**Q83. What is `Uri.parse()`?**
It converts a String into a `Uri` object that Android can use with intents to open URLs, dial numbers, or send emails.

---

## Section 11 — App Deployment (Program 14)

**Q84. What is a Keystore?**
A Keystore is a binary file that stores the private key used to digitally sign your APK. Without the keystore you cannot update your app on the Play Store.

**Q85. What is a signed APK?**
A signed APK is an APK file that has been digitally signed with a private key. Google Play requires all APKs to be signed before they can be published.

**Q86. What is the difference between debug and release build?**
- Debug build — used during development, automatically signed with a default debug key, cannot be published.
- Release build — optimized, signed with your own keystore, ready for distribution on the Play Store.

**Q87. What is `versionCode` and `versionName` in `build.gradle`?**
- `versionCode` — an integer that must increase with every new release. Google Play uses this to determine which version is newer.
- `versionName` — a human-readable version string shown to users (e.g., "1.0", "2.3.1").

**Q88. What is the Google Play Console?**
The Google Play Console is the web portal at `play.google.com/console` where developers upload, manage, and monitor their Android apps on the Google Play Store.

---

## Section 12 — Mixed / Tricky Questions

**Q89. What is the Activity lifecycle?**
The main lifecycle methods in order are:
`onCreate()` → `onStart()` → `onResume()` → `onPause()` → `onStop()` → `onDestroy()`

**Q90. What is `AppCompatActivity`?**
`AppCompatActivity` is the base class for activities that use the Support Library. It provides backwards compatibility for newer Android features on older devices.

**Q91. What is `R.layout.activity_main`?**
It is a reference to the compiled layout resource. `R.layout` refers to the `res/layout/` folder, and `activity_main` is the name of the XML file (without `.xml`).

**Q92. What is the difference between `Toast` and `AlertDialog`?**

| Feature | Toast | AlertDialog |
|---------|-------|-------------|
| User interaction | None — auto-dismisses | Requires button click to dismiss |
| Use case | Quick feedback | Confirmation or important message |
| Blocking | Non-blocking | Blocking — user must respond |

**Q93. What is `android:textSize` and what unit is recommended?**
`android:textSize` sets the size of text. The recommended unit is `sp` (scale-independent pixels), which respects the user's font size accessibility settings.

**Q94. What is `dp` vs `sp` vs `px`?**
- `dp` (density-independent pixels) — use for layout sizes, margins, padding
- `sp` (scale-independent pixels) — use for text sizes only
- `px` (pixels) — avoid; does not scale across screen densities

**Q95. What is `android:padding` vs `android:margin`?**
- `padding` — space between the view's border and its content (inside)
- `margin` (`layout_margin`) — space between the view's border and neighboring views (outside)

**Q96. What does `@+id/` mean vs `@id/`?**
- `@+id/name` — creates a new ID resource named `name`
- `@id/name` — references an existing ID that was already created

**Q97. What is `MenuInflater`?**
`MenuInflater` is used to inflate (load) a menu XML resource file into a `Menu` object so it can be displayed in the options menu.

**Q98. What is `EdgeToEdge.enable(this)`?**
It enables edge-to-edge display, allowing the app's content to draw behind the system bars (status bar and navigation bar) for a more immersive look. Available in newer AndroidX versions.

**Q99. What is the difference between `startActivity()` and `startActivityForResult()`?**
- `startActivity()` — launches a new activity without expecting a result back.
- `startActivityForResult()` — launches an activity and expects it to return a result when it finishes (used when you need data back from the launched activity).

**Q100. Why do we call `finish()` after starting the next activity in the splash screen?**
To remove the splash screen from the back stack. If we don't call `finish()`, pressing the Back button from the home screen would return to the splash screen, which is undesirable behavior.

---

*End of Viva Questions — 100 Questions covering all 14 Programs*
