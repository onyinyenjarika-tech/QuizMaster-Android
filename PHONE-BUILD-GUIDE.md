# Build QuizMaster using only your Android phone

You do not need a laptop for this method. GitHub's cloud computers will compile the Android project and give you an APK file to download.

## What you need
- A free GitHub account (create one at https://github.com if needed).
- Chrome and a stable internet connection.

## Steps
1. Download and extract `QuizMaster-Android-Project.zip` on your phone using My Files / Files.
2. In Chrome, sign in at https://github.com.
3. Create a new repository named `QuizMaster-Android`, choose Public or Private, and create it. Do not add a README, license, or .gitignore during creation.
4. Open the new empty repository. Choose **Add file → Upload files**.
5. In your phone's file picker, open the extracted `QuizMaster-Android-Project` folder and upload the *contents* of that folder (including the `.github` folder). If the file picker hides dot-folders, enable showing hidden files or use GitHub's web editor to add `.github/workflows/build-apk.yml` with the same path and contents as the supplied workflow file.
6. Commit the upload to the `main` branch.
7. In the repository, open the **Actions** tab. Select **Build QuizMaster APK** and, if needed, tap **Run workflow**.
8. Wait for the workflow to finish with a green check mark. Open that completed run and scroll to **Artifacts**.
9. Download `QuizMaster-debug-APK`. Extract the downloaded artifact ZIP. Inside it is `app-debug.apk`.
10. Tap `app-debug.apk` to install. Android may ask you to allow Chrome or Files to install unknown apps. Only enable this for the app you intentionally downloaded, then turn it off again afterward.

## Important
- This produces a **debug/testing APK**. It is suitable for initial testing, not a final Google Play release.
- Do not share a debug APK as though it were an official Play Store app. For public release, create a signed release build / Android App Bundle and complete Google Play's testing, privacy, and store-listing requirements.
- The current game has offline play and a per-device local leaderboard. Online multiplayer, accounts, global rankings, and advertising are not built yet.
- Keep your GitHub account secure. Never publish passwords, signing keys, or private credentials in the repository.
