# SimpleEasy download page

## Deploy on Render
1. Put these files in a GitHub repository.
2. In Render choose **New → Static Site** and connect the repository.
3. Set **Publish Directory** to `.` (the repository root). No build command is needed.
4. Deploy.

## Add the APK
Copy your signed Android APK to:
`downloads/SimpleEasy.apk`

The download buttons already point to `/downloads/SimpleEasy.apk`.

Important:
- Use the same Android signing key for every update.
- Do not upload `.jks`, passwords, `SecretS.py`, API keys, or server secrets.
- Update the filename in `index.html` if you choose a different APK filename.
