# MAD Lab — Step-by-Step Android Studio Setup Guide

> **Environment:** Android Studio (any recent version) · Java · API 24 (Android 7.0 Nougat)

---

## How to Read This Guide

Each program section tells you:
1. **What to create** — project name, activities, resource files.
2. **Where to put each file** — exact location in the project tree.
3. **What to do step by step** — every click, every right-click, every menu.

### Android Studio Project Tree Reference

```
app/
├── manifests/
│   └── AndroidManifest.xml
├── java/
│   └── com.example.appname/
│       └── MainActivity.java          ← your Java files go here
└── res/
    ├── drawable/                       ← XML shapes, images
    ├── layout/                         ← activity_*.xml files
    ├── menu/                           ← menu XML files
    └── values/
        └── themes/
            └── themes.xml
```

---

## Program 1 — Hello World

### Project Setup
1. Open Android Studio → click **New Project**.
2. Select **Empty Views Activity** → click **Next**.
3. Fill in:
   - **Name:** `HelloWorld`
   - **Package name:** `com.bca.helloworld`
   - **Language:** Java
   - **Minimum SDK:** API 24
4. Click **Finish** and wait for Gradle to sync.

### Files to Edit

| File | Location in Project |
|------|---------------------|
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.bca.helloworld → MainActivity.java` |

### Step-by-Step

**Edit `activity_main.xml`:**
1. In the left panel (Project view), expand `app → res → layout`.
2. Double-click `activity_main.xml` to open it.
3. Click the **Code** tab (top-right of the editor, not Design or Split).
4. Select all existing code (`Ctrl+A`) and replace with the code from the lab file.

**Edit `MainActivity.java`:**
1. Expand `app → java → com.bca.helloworld`.
2. Double-click `MainActivity.java`.
3. Replace all code with the code from the lab file.

### Run the App
- Click the green **Run ▶** button in the toolbar, or press **Shift+F10**.
- Select your emulator or connected device → click **OK**.

---

## Program 2 — Screen Orientation

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `ScreenOrientation`
   - **Package name:** `com.bca.screenorientation`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Create the Second Activity
1. In the Project panel, right-click `app`.
2. Go to **New → Activity → Empty Views Activity**.
3. In the dialog:
   - **Activity Name:** `MainActivity2`
   - **Layout Name:** `activity_main2` (auto-filled)
4. Click **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `AndroidManifest.xml` | `app → manifests → AndroidManifest.xml` |
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `activity_main2.xml` | `app → res → layout → activity_main2.xml` |
| `MainActivity.java` | `app → java → com.bca.screenorientation → MainActivity.java` |
| `MainActivity2.java` | `app → java → com.bca.screenorientation → MainActivity2.java` |

### Step-by-Step

**Edit `AndroidManifest.xml`:**
1. Expand `app → manifests`.
2. Double-click `AndroidManifest.xml`.
3. Replace with the corrected manifest code. This file sets `MainActivity` to portrait and `MainActivity2` to landscape.

**Edit `activity_main.xml`:**
1. Expand `app → res → layout → activity_main.xml`.
2. Switch to **Code** view and replace with the lab code.

**Edit `activity_main2.xml`:**
1. Open `activity_main2.xml` from the same layout folder.
2. Replace with the lab code.

**Edit both Java files:**
1. Open each `.java` file from `app → java → com.bca.screenorientation`.
2. Replace contents with the lab code.

---

## Program 3 — Login Window

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `LoginPrgm`
   - **Package name:** `com.bca.loginprgm`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Create Drawable Resource Files

**Create `bg_outer.xml`:**
1. In the Project panel, expand `app → res`.
2. Right-click the `drawable` folder → **New → Drawable Resource File**.
3. In the dialog:
   - **File name:** `bg_outer`
   - **Root element:** `shape`
4. Click **OK**.
5. Replace the generated XML with the `bg_outer.xml` code from the lab file.

**Create `bg_inner.xml`:**
1. Right-click `drawable` → **New → Drawable Resource File**.
2. **File name:** `bg_inner` · **Root element:** `shape` → **OK**.
3. Replace with `bg_inner.xml` code from the lab file.

### Files to Edit

| File | Location |
|------|----------|
| `bg_outer.xml` | `app → res → drawable → bg_outer.xml` |
| `bg_inner.xml` | `app → res → drawable → bg_inner.xml` |
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.bca.loginprgm → MainActivity.java` |

### Step-by-Step

1. Edit both drawable XML files as created above.
2. Open `activity_main.xml` (Code view) → replace with lab code.
3. Open `MainActivity.java` → replace with lab code.

> **Test credentials:** username = `admin`, password = `pass`

---

## Program 4 — Explicit and Implicit Intent

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P4`
   - **Package name:** `com.example.p4`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Create the Second Activity
1. Right-click `app` → **New → Activity → Empty Views Activity**.
2. **Activity Name:** `NewActivity` · **Layout Name:** `activity_new` → **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `activity_new.xml` | `app → res → layout → activity_new.xml` |
| `MainActivity.java` | `app → java → com.example.p4 → MainActivity.java` |
| `NewActivity.java` | `app → java → com.example.p4 → NewActivity.java` |

### Step-by-Step

1. Open `activity_main.xml` (Code view) → replace with lab code (two buttons).
2. Open `activity_new.xml` → replace with lab code (TextView saying "Welcome to Explicit Intent").
3. Open `MainActivity.java` → replace with lab code.
4. Open `NewActivity.java` → replace with lab code.

> **Implicit Intent** opens Google in Chrome. **Explicit Intent** opens `NewActivity`.  
> Internet permission is NOT needed here since the implicit intent is handled by the browser app.

---

## Program 5 — Custom Splash Screen

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P5`
   - **Package name:** `com.example.p5`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Add a Splash Image
1. Find any image (PNG recommended, e.g., a "Welcome" image).
2. Rename the file to `img.png`.
3. Copy the file (`Ctrl+C`).
4. In Android Studio, expand `app → res → drawable`.
5. Right-click `drawable` → **Paste** → click **OK** in the dialog.

### Create the Home Screen Activity
1. Right-click `app` → **New → Activity → Empty Views Activity**.
2. **Activity Name:** `MainScreen` · **Layout Name:** `activity_main_screen` → **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `activity_main_screen.xml` | `app → res → layout → activity_main_screen.xml` |
| `MainActivity.java` | `app → java → com.example.p5 → MainActivity.java` |
| `MainScreen.java` | `app → java → com.example.p5 → MainScreen.java` |

### Step-by-Step

1. Open `activity_main.xml` → replace with splash screen code (shows the image).
2. Open `activity_main_screen.xml` → replace with home screen code (shows "Welcome to Home page").
3. Open `MainActivity.java` → replace with splash code (uses `Handler` to wait 3 seconds then launch `MainScreen`).
4. Open `MainScreen.java` → replace with lab code.

> The splash screen auto-navigates to the home screen after **3 seconds**.

---

## Program 6 — UI with All Views

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P6`
   - **Package name:** `com.example.p6`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Add a Profile Image
1. Find any user/profile image and rename it `img.png`.
2. Right-click `app → res → drawable` → **Paste** → OK.

### Create Three Drawable Resource Files

Repeat the following steps for **each** of the three files:

**`bg_outer.xml`:**
1. Right-click `drawable` → **New → Drawable Resource File**.
2. Name: `bg_outer` · Root element: `shape` → OK.
3. Replace generated XML with `bg_outer.xml` lab code.

**`bg_inner.xml`:**
1. Right-click `drawable` → **New → Drawable Resource File**.
2. Name: `bg_inner` · Root element: `shape` → OK.
3. Replace with `bg_inner.xml` lab code.

**`bg.xml`:**
1. Right-click `drawable` → **New → Drawable Resource File**.
2. Name: `bg` · Root element: `shape` → OK.
3. Replace with `bg.xml` lab code.

### Files to Edit

| File | Location |
|------|----------|
| `bg_outer.xml` | `app → res → drawable` |
| `bg_inner.xml` | `app → res → drawable` |
| `bg.xml` | `app → res → drawable` |
| `activity_main.xml` | `app → res → layout` |
| `MainActivity.java` | `app → java → com.example.p6` |

### Step-by-Step

1. Create all three drawable files as above.
2. Open `activity_main.xml` → replace with lab code (contains Name, Email, Sex, Country fields + Submit button).
3. Open `MainActivity.java` → replace with lab code (Spinner populated with country list, AlertDialog on Submit).

---

## Program 7 — Options Menu

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P7`
   - **Package name:** `com.example.p7`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Fix the Theme (Required for Menu to Appear)
1. Expand `app → res → values → themes`.
2. Open `themes.xml`.
3. Change the parent theme to `Theme.AppCompat.DayNight.DarkActionBar` as shown in the lab code.
4. Open `themes.xml (night)` and make the same change.

### Create the Menu Resource File
1. In the Project panel, expand `app → res`.
2. Right-click the `res` folder → **New → Android Resource File**.
3. In the dialog:
   - **File name:** `menus`
   - **Resource type:** Menu  *(select from dropdown)*
   - **Root element:** `menu` (auto-filled)
4. Click **OK**.
5. The file appears at `app → res → menu → menus.xml`.
6. Replace its contents with the `menus.xml` lab code (PHP, JAVA, C# items).

### Files to Edit

| File | Location |
|------|----------|
| `menus.xml` | `app → res → menu → menus.xml` |
| `themes.xml` | `app → res → values → themes → themes.xml` |
| `themes.xml (night)` | `app → res → values → themes → themes.xml (night)` |
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.example.p7 → MainActivity.java` |

### Step-by-Step

1. Edit `themes.xml` (both files) as above.
2. Create `menus.xml` as above.
3. Open `activity_main.xml` → replace with lab code (empty ConstraintLayout is fine).
4. Open `MainActivity.java` → replace with lab code. The key methods are `onCreateOptionsMenu()` (inflates the menu) and `onOptionsItemSelected()` (handles clicks).

> Tap the **⋮ (three-dot)** icon in the app's top-right corner to open the menu.

---

## Program 8 — Read/Write Local Data (SharedPreferences)

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P8`
   - **Package name:** `com.example.p8`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Create the Second Activity
1. Right-click `app` → **New → Activity → Empty Views Activity**.
2. **Activity Name:** `MainActivity2` · **Layout Name:** `activity_main2` → **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `activity_main2.xml` | `app → res → layout → activity_main2.xml` |
| `MainActivity.java` | `app → java → com.example.p8 → MainActivity.java` |
| `MainActivity2.java` | `app → java → com.example.p8 → MainActivity2.java` |
| `AndroidManifest.xml` | `app → manifests → AndroidManifest.xml` |

### Step-by-Step

1. Open `activity_main.xml` → replace with lab code (Username, Password fields + Save and Next buttons).
2. Open `activity_main2.xml` → replace with lab code (Fetch button + display fields).
3. Open `MainActivity.java` → replace with lab code (Save button writes to `SharedPreferences`, Next opens `MainActivity2`).
4. Open `MainActivity2.java` → replace with lab code (Fetch button reads from `SharedPreferences` and displays values).
5. Open `AndroidManifest.xml` → verify `MainActivity2` is registered (Android Studio adds it automatically when you create the activity).

### How it Works
- Screen 1: Enter username/password → tap **Save** → tap **Next**.
- Screen 2: Tap **Fetch** → the saved username and password appear.

---

## Program 9 — SQLite Database (CRUD)

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `SQLiteApp`
   - **Package name:** `com.bca.sqlite`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Create the Student Model Class
1. In the Project panel, expand `app → java → com.bca.sqlite`.
2. Right-click the package name → **New → Java Class**.
3. **Name:** `Student` → press **Enter**.
4. Replace the generated class body with the `Student.java` lab code.

### Create Two More Activities
**ViewActivity:**
1. Right-click `app` → **New → Activity → Empty Views Activity**.
2. **Activity Name:** `ViewActivity` · **Layout Name:** `activity_view` → **Finish**.

**EditActivity:**
1. Right-click `app` → **New → Activity → Empty Views Activity**.
2. **Activity Name:** `EditActivity` · **Layout Name:** `activity_edit` → **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `Student.java` | `app → java → com.bca.sqlite` |
| `activity_main.xml` | `app → res → layout` |
| `activity_view.xml` | `app → res → layout` |
| `activity_edit.xml` | `app → res → layout` |
| `MainActivity.java` | `app → java → com.bca.sqlite` |
| `ViewActivity.java` | `app → java → com.bca.sqlite` |
| `EditActivity.java` | `app → java → com.bca.sqlite` |

### Step-by-Step

1. Edit `Student.java` — this is a simple data model with `id`, `name`, `course`, `fee` fields.
2. Edit `activity_main.xml` — form with Name, Course, Fee fields and OK/View buttons.
3. Edit `MainActivity.java` — OK button inserts a record; View button opens `ViewActivity`.
4. Edit `activity_view.xml` — just a `ListView` that fills the screen.
5. Edit `ViewActivity.java` — reads all records from SQLite and populates the ListView; tapping a row opens `EditActivity`.
6. Edit `activity_edit.xml` — shows ID, Name, Course, Fee fields with Edit, Delete, Back buttons.
7. Edit `EditActivity.java` — Edit updates the record, Delete removes it, Back goes to `ViewActivity`.

### App Flow
```
MainActivity  →(View button)→  ViewActivity  →(tap row)→  EditActivity
    (Insert)                    (Read All)                  (Update/Delete)
```

---

## Program 10 — Send and Receive SMS

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P10`
   - **Package name:** `com.example.p10`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `AndroidManifest.xml` | `app → manifests → AndroidManifest.xml` |
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.example.p10 → MainActivity.java` |

### Step-by-Step

**Edit `AndroidManifest.xml`:**
1. Open the manifest file.
2. Add the three SMS permissions **inside** `<manifest>` but **outside** `<application>`:
   ```xml
   <uses-permission android:name="android.permission.SEND_SMS" />
   <uses-permission android:name="android.permission.READ_SMS" />
   <uses-permission android:name="android.permission.RECEIVE_SMS" />
   ```
3. Add the `<receiver>` tag **inside** `<application>` for receiving SMS.
4. Replace the entire file with the lab manifest code.

**Edit `activity_main.xml`:**
1. Replace with lab code (phone number field, message field, Send button, TextView for received messages).

**Edit `MainActivity.java`:**
1. Replace with lab code.

### Important Notes
- **Emulator:** SMS sending works on emulators using the emulator console. To test SMS receive on emulator, open the emulator's **More (⋮) → Phone → send an SMS**.
- **Physical device:** Grant SMS permissions when the app first asks.
- On Android 10+, the app must be set as the **default SMS app** to receive SMS in the background.

---

## Program 11 — Send an Email

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P11`
   - **Package name:** `com.example.p11`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.example.p11 → MainActivity.java` |

### Step-by-Step

1. Open `activity_main.xml` → replace with lab code (To, Subject, Message fields + Send button).
2. Open `MainActivity.java` → replace with lab code.

### No Special Permissions Needed
Email is sent via an **implicit intent** — Android opens whichever email app (Gmail, Outlook, etc.) is installed on the device. No INTERNET permission required in the manifest.

### Important Notes
- This uses `Intent.ACTION_SEND` with MIME type `message/rfc822`, which specifically targets email clients.
- If no email app is installed the app shows a Toast "No email client found".
- Test on a **physical device** or an emulator that has Gmail installed and is signed in.

---

## Program 12 — Display Map

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P12`
   - **Package name:** `com.example.p12`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Add Google Maps Dependency

**Step 1 — Open `build.gradle` (Module level):**
1. In the Project panel, look for two `build.gradle` files.
2. Open the one that says **`build.gradle (Module: app)`** — NOT the project-level one.
3. In the `dependencies { }` block, add:
   ```groovy
   implementation 'com.google.android.gms:play-services-maps:18.2.0'
   ```
4. Click **Sync Now** in the yellow bar that appears.

**Step 2 — Get a Google Maps API Key:**
1. Go to [https://console.cloud.google.com](https://console.cloud.google.com).
2. Create a project (or select an existing one).
3. Go to **APIs & Services → Library**.
4. Search for **Maps SDK for Android** → click it → click **Enable**.
5. Go to **APIs & Services → Credentials → Create Credentials → API Key**.
6. Copy the generated API key.

### Files to Edit

| File | Location |
|------|----------|
| `AndroidManifest.xml` | `app → manifests → AndroidManifest.xml` |
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.example.p12 → MainActivity.java` |

### Step-by-Step

1. Open `AndroidManifest.xml` → replace with lab code. Paste your API key where it says `YOUR_API_KEY_HERE`.
2. Open `activity_main.xml` → replace with lab code (a single `<fragment>` tag for the map).
3. Open `MainActivity.java` → replace with lab code.
4. To change the map location, edit the `latitude` and `longitude` values in `MainActivity.java`.

> Default coordinates in the lab code are set to **Bangalore (12.9716, 77.5946)**. Change these to any location you want.

---

## Program 13 — Login Module with TextView Feedback

### Project Setup
1. New Project → **Empty Views Activity** → Next.
2. Fill in:
   - **Name:** `P13`
   - **Package name:** `com.example.p13`
   - **Language:** Java · **Min SDK:** API 24
3. Click **Finish**.

### Files to Edit

| File | Location |
|------|----------|
| `activity_main.xml` | `app → res → layout → activity_main.xml` |
| `MainActivity.java` | `app → java → com.example.p13 → MainActivity.java` |

### Step-by-Step

1. Open `activity_main.xml` → replace with lab code. The layout includes:
   - A title TextView ("Login Form")
   - Username EditText
   - Password EditText
   - Login Button
   - A result TextView (initially empty — shows "Valid Login" or "Invalid login")

2. Open `MainActivity.java` → replace with lab code.

### Difference from Program 3
| Feature | Program 3 | Program 13 |
|---------|-----------|------------|
| Feedback method | Toast only | Toast + **TextView changes** |
| Valid credentials | admin / pass | isbr / 1234 |
| Background styling | Gradient drawables | Plain white |

> To change the valid credentials, edit `VALID_USERNAME` and `VALID_PASSWORD` constants in `MainActivity.java`.

---

## Program 14 — Deploy Android Application

### No New Code Required
Program 14 is a **process walkthrough** — it uses the Hello World app from Program 1.

### Step-by-Step Deployment Process

#### Step 1 — Prepare the App
1. Open the **Hello World** project from Program 1.
2. Ensure the app runs without errors on the emulator.
3. In `MainActivity.java`, make sure there are no `Log.d()` debug statements left in production code.

#### Step 2 — Generate a Signed APK

1. In Android Studio, click **Build** (top menu) → **Generate Signed Bundle / APK**.
2. Select **APK** → click **Next**.
3. On the keystore screen:
   - Click **Create new...** (first time only)
   - **Key store path:** Choose a location on your computer, e.g., `C:\keys\mykey.jks`
   - **Password:** Set a strong password (remember it!)
   - **Key alias:** e.g., `mykey`
   - **Key password:** Same or different password
   - **Validity (years):** 25
   - Fill in **Certificate** fields (at least First and Last Name)
   - Click **OK**
4. Click **Next**.
5. Select **release** as the build variant.
6. Click **Finish**.
7. Wait for the build to complete. A notification appears at the bottom. Click **locate** to find the APK.
8. The signed APK is at: `app/release/app-release.apk`

#### Step 3 — Test the Signed APK on a Device

**Using ADB (Android Debug Bridge):**
1. Connect your Android phone via USB.
2. Enable **Developer Options** on the phone: Settings → About Phone → tap **Build number** 7 times.
3. Enable **USB Debugging** in Developer Options.
4. Open a terminal/command prompt and run:
   ```bash
   adb install path\to\app-release.apk
   ```

**Manual install:**
1. Copy the APK to your phone.
2. Enable **Install from unknown sources** (Settings → Security).
3. Open the APK file on the phone to install.

#### Step 4 — Publish on Google Play Console

1. Go to [https://play.google.com/console](https://play.google.com/console) and sign in with a Google account.
2. Pay the **one-time $25 registration fee** (required for a developer account).
3. Click **Create app**:
   - App name, default language, select App/Game, Free/Paid → **Create app**.
4. Complete the **Dashboard checklist** — every item must have a green tick:
   - **App access:** Choose all features accessible (for a simple app)
   - **Ads:** Select "No ads"
   - **Content rating:** Fill the questionnaire
   - **Target audience:** Select age group
   - **Store listing:** Add title, short description, full description, screenshots (minimum 2), feature graphic (1024×500 px), app icon (512×512 px)
5. Go to **Production → Releases → Create new release**.
6. Click **Upload** and select your `app-release.apk` file.
7. Add **Release notes** (what's new in this version).
8. Click **Save** → **Review release** → **Start rollout to Production**.

#### Step 5 — Monitor After Release
1. In the Google Play Console, go to **Android Vitals** to monitor crashes.
2. Go to **Ratings and reviews** to respond to user feedback.
3. To push an update: increment `versionCode` in `build.gradle`, build a new signed APK, upload it as a new release.

---

## Quick Reference — Common Operations

### How to Create a New Activity
1. Right-click `app` in the Project panel.
2. **New → Activity → Empty Views Activity**.
3. Set the **Activity Name** (e.g., `SecondActivity`).
4. Layout name is auto-filled as `activity_second`.
5. Click **Finish**.
6. Android Studio creates: `SecondActivity.java`, `activity_second.xml`, and registers it in `AndroidManifest.xml`.

### How to Create a Drawable Resource File (Shape/Gradient)
1. Expand `app → res`.
2. Right-click `drawable` → **New → Drawable Resource File**.
3. Set **File name** (e.g., `bg_button`) and **Root element** (e.g., `shape`).
4. Click **OK**.
5. Edit the generated XML in the Code view.

### How to Create a Menu Resource File
1. Expand `app → res`.
2. Right-click `res` → **New → Android Resource File**.
3. Set **File name** (e.g., `main_menu`).
4. Set **Resource type** to `Menu` from the dropdown.
5. Click **OK**.
6. File created at `app → res → menu → main_menu.xml`.

### How to Add an Image to Drawable
1. Have the image file ready on your computer (PNG preferred).
2. Rename it to a simple lowercase name with no spaces (e.g., `img.png`).
3. In Android Studio, right-click `app → res → drawable`.
4. Click **Paste** (or drag and drop the file into the folder).
5. In the dialog that appears, click **OK**.
6. Reference it in XML as `@drawable/img`.

### How to Add a Dependency (e.g., Google Maps)
1. In the Project panel, find **Gradle Scripts**.
2. Open `build.gradle (Module: app)` — the second one listed.
3. In the `dependencies { }` block, add the library line.
4. Click **Sync Now** in the banner that appears.

### How to Switch Between Design and Code View
- At the top-right corner of any open XML file, you'll see three icons:
  - **Code** — raw XML editing (always use this).
  - **Split** — side-by-side XML and preview.
  - **Design** — drag-and-drop visual editor.

### How to Run on Emulator
1. Click **Tools → Device Manager** (or the phone icon in the toolbar).
2. Click **Create device**.
3. Select a phone model (e.g., Pixel 6) → Next.
4. Select a system image — download **API 24** if not present → Next → Finish.
5. Click the green **▶** play button next to the device to start it.
6. Press **Shift+F10** to run your app.

---

*End of Setup Guide — 14 Programs*
