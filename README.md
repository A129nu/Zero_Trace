# ZERO TRACE: build your APK (no Android Studio needed)
1. Create a free account at github.com, then a new repository (any name, can be private).
2. Upload everything in this folder, including the hidden .github folder (drag the files in, or use the "uploading an existing file" link).
3. Open the repo's Actions tab, choose "Build APK", then Run workflow. Wait about 5 to 8 minutes.
4. Open the finished run, download the zero-trace-apk artifact, unzip it, and you get app-debug.apk.
5. Copy it to your Android phone, tap it, and allow "Install unknown apps" when asked.
This is a debug build for testing and sharing. A Play Store release needs a signed AAB (ask Claude for the signing setup).
