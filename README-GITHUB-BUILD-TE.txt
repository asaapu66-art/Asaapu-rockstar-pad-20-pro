PHONE-ONLY APK BUILD (GitHub Actions)

1. Create a NEW GitHub repository (Public or Private) named Asaapu-Rockstar-Pad-20-Pro.
2. Extract this ZIP on your phone using Files / My Files app.
3. Open the extracted rockstar_android folder. Upload the CONTENTS of that folder to the repository root (not the outer folder). Make sure .github/workflows/android-apk.yml is included. If GitHub mobile hides .github, use Chrome > Desktop site and upload the .github folder too.
4. In the repository, open Actions. If prompted, enable workflows.
5. Select “Build Rockstar Pad APK” and tap “Run workflow” (or wait for the push workflow to start).
6. Wait until the run is green. Open that run, scroll to Artifacts, and download “Asaapu-Rockstar-Pad-20-Pro-debug-apk”.
7. Extract the downloaded artifact ZIP and tap app-debug.apk to install. Android may ask to allow Chrome/Files to install unknown apps.

If the build fails, open the failed run and share a screenshot of the error. Do not share your GitHub password or verification codes.

This is a DEBUG APK for testing/sideloading, not a Play Store release. GitHub Actions usage is subject to GitHub's current account limits and policies.
