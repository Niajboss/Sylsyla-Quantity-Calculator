SYLSYLA QUANTITY RECORD BOOK - ANDROID PROJECT

This is an Android Studio project that wraps the existing offline HTML calculator in an Android WebView app.

APP DETAILS
- App name: Sylsyla Quantity Record Book
- Package: com.sylsyla.quantityrecordbook
- Offline use: Yes
- Data storage: WebView localStorage on this phone
- CSV summary: Saved to the phone's Downloads folder (Android 10+)

BUILD APK
1. Install Android Studio on a computer.
2. Open this project folder in Android Studio.
3. Allow Gradle sync to finish. Use JDK 17.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location. Usually:
   app/build/outputs/apk/debug/app-debug.apk

IMPORTANT
- This ZIP is the Android Studio project source, not a prebuilt APK.
- No cloud backup is included. Clearing app data or uninstalling the app can erase locally stored quantities.
- Make a CSV summary backup regularly using Download Summary.


ONLINE APK BUILD (GitHub Actions)
1. Create a new GitHub repository.
2. Upload/extract all files in this project into the repository, including the hidden .github folder.
3. Open the repository's Actions tab.
4. Select "Build Sylsyla APK" and click "Run workflow", or push to main.
5. When the workflow finishes, open the run and download the artifact named:
   Sylsyla-Quantity-Record-Book-APK
6. Extract the artifact ZIP to get app-debug.apk.
