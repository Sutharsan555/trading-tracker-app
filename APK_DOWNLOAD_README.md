# APK Download Setup

## Overview
The website now includes a "Download App" tab where users can download the Android APK file.

## Setup Instructions

### 1. Build the APK
First, you need to build the APK file. You can use the automated script:

```powershell
cd "C:\Users\USER\Desktop\tracking app"
.\build-apk.ps1
```

Or follow the manual instructions in `BUILD_APK_GUIDE.md`.

### 2. Copy APK to www Directory
After building, the APK will be located at:
```
C:\Users\USER\Desktop\tracking app\android\app\build\outputs\apk\debug\app-debug.apk
```

Copy this file to the `www` directory:
```powershell
Copy-Item "android\app\build\outputs\apk\debug\app-debug.apk" -Destination "www\app-debug.apk"
```

### 3. Test the Download
1. Open your website
2. Click on the "Download App" tab in the sidebar
3. Click the "Download APK" button
4. The APK should download to your device

## Important Notes

- **File Name**: The website expects the APK to be named `app-debug.apk` in the `www` directory
- **Update APK**: Whenever you rebuild the APK, remember to copy the new version to the `www` directory
- **File Size**: The APK is typically 5-15 MB in size
- **Security**: This is a debug APK. For production, create a signed release APK

## Customization

If you want to use a different APK filename, edit `www/index.html` and change this line:
```html
<a href="app-debug.apk" download="TradeTracker-Pro.apk" class="btn btn-primary">
```

Change `app-debug.apk` to your desired filename.

## Troubleshooting

### APK Not Found (404 Error)
- Make sure `app-debug.apk` exists in the `www` directory
- Check the filename matches exactly (case-sensitive)

### Download Not Starting
- Check browser console for errors
- Verify the file path is correct
- Try accessing the APK directly: `http://localhost:port/app-debug.apk`

### APK Won't Install on Phone
- Enable "Install from unknown sources" in Android settings
- Make sure the APK is not corrupted
- Try building a fresh APK
