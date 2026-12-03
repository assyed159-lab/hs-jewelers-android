# HS Jewelers & Cosmetics — Android app source

This project opens the existing HS Jewelers & Cosmetics online shop inside an Android app:

**https://take.app/hsjewelers**

The splash screen displays the exact original logo image uploaded by the shop owner in this conversation. The app launcher icon is made from that same logo artwork. No replacement/generated logo is used.

## Build a free APK with GitHub Actions

1. Download and extract this ZIP on your phone or computer.
2. Sign in to GitHub and create a **Public** repository named `hs-jewelers-android`.
3. Upload the *contents* of the extracted `HS_Jewelers_Android_App` folder into the repository's main branch. The `.github` folder must also be uploaded.
4. Open the repository's **Actions** tab and enable GitHub Actions if GitHub asks.
5. Wait for **Build HS Jewelers Android APK** to finish successfully (usually a few minutes).
6. Open that completed workflow run, scroll to **Artifacts**, and download `HS-Jewelers-Android-APK`.
7. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
8. Send `app-debug.apk` to customers. On Android, they may need to allow installation from the browser/file app used to download it.

Every push to `main` also starts a new APK build. The workflow artifact is a temporary download and expires after 30 days. For a permanent public download URL, create a GitHub Release and attach a signed release APK; this debug workflow is for testing and initial sharing.

## Included
- Android app named **HS Jewelers & Cosmetics**
- Original logo splash screen
- App launcher icon based on the supplied logo
- Existing Take App store embedded in the app
- Back navigation and external phone/email/SMS links

## Important
- The APK is built by GitHub Actions after you upload this project; this ZIP itself is source code, not an already-built APK.
- This is a free, unsigned debug APK. Android may show a security warning during installation.
- Product listings, prices, checkout and order management stay in Take App.
- The app needs an internet connection.
- Offer push notifications are **not connected yet**. They require a push notification provider, HTTPS/domain configuration, and customer permission. Do not advertise notifications as active until this is completed and tested.
- This project does not publish the app to Google Play.
