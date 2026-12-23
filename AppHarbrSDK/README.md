# AppHarbr SDK for Unity

Ad quality solution for Unity publishers - blocks inappropriate ads and provides enhanced user experience.

## Installation

Choose one of the methods below. OpenUPM is recommended.

### Method 1: Via OpenUPM (Recommended)

**Using the OpenUPM CLI:**
```
npm install -g openupm-cli
openupm add com.appharbr.sdk
```

**Or manually via scoped registry** — add the following to your `Packages/manifest.json`:
```json
{
  "scopedRegistries": [
    {
      "name": "OpenUPM",
      "url": "https://package.openupm.com",
      "scopes": ["com.appharbr"]
    }
  ],
  "dependencies": {
    "com.appharbr.sdk": "<version>"
  }
}
```
Replace `<version>` with the version you want, for example `1.29.0`. Unity installs the package automatically.

### Method 2: Via Git URL

1. Open **Window → Package Manager**
2. Click the **+** button in the top-left corner
3. Select **Add package from git URL**
4. Enter:
```
https://github.com/appharbr/appharbr-unity-sdk.git?path=/AppHarbrSDK
```
5. Click **Add**

To install a specific version, add `#` followed by the version tag, for example:
```
https://github.com/appharbr/appharbr-unity-sdk.git?path=/AppHarbrSDK#1.29.0
```

### Method 3: Via .unitypackage

1. Download `AH-SDK-Unity-Plugin-<version>.unitypackage`
2. In Unity, select **Assets → Import Package → Custom Package...**
3. Select the downloaded file and click **Import**

The SDK is installed in `Assets/AppHarbrSDK`.

## Migrating from .unitypackage to Package Manager

If you previously imported AppHarbr SDK from a `.unitypackage` file and now install it with Method 1 or 2:

1. Install the new version using Method 1 or Method 2
2. The SDK automatically detects your old installation in `Assets/AppHarbrSDK`
3. A dialog asks if you want to remove the old version
4. Click **"Yes, Remove Old Version"**

**What happens during migration:**
- ✅ Old `Assets/AppHarbrSDK` folder is removed
- ✅ All meta files are cleaned up
- ✅ Your configuration is preserved
- ✅ SDK is now managed via Package Manager

The SDK is now located in `Packages/com.appharbr.sdk` instead of `Assets/AppHarbrSDK`.

## Updating the SDK

- **OpenUPM:** run `openupm add com.appharbr.sdk@<version>`, or change the version in `Packages/manifest.json`.
- **Git URL:** open **Window → Package Manager**, find "AppHarbr SDK" and click **Update**. If you installed a specific version, change the version tag at the end of the Git URL.
- **.unitypackage:** import the new `.unitypackage` over the existing `Assets/AppHarbrSDK` folder.

**Updating to 1.29.0 or later from an earlier version (iOS):** update EDM4U to 1.2.190 or later, then do a clean iOS build. If Unity asks about an existing build folder, choose **Replace**, not **Append**.

## Requirements

- **Unity:** 2022.3 or later
- **Platforms:** Android, iOS
- **Native dependencies:** resolved with [External Dependency Manager for Unity](https://github.com/googlesamples/unity-jar-resolver) (EDM4U) 1.2.190 or later
- **iOS:** the native SDK is installed with Swift Package Manager only. Keep Swift Package Manager enabled in the EDM4U iOS Resolver settings (it is on by default). CocoaPods is not supported from version 1.29.0.
- **Ad Networks:** Compatible with all major mediation platforms

## Features

- Ad quality monitoring and blocking
- Inappropriate content filtering
- Enhanced user experience
- Automatic legacy SDK migration
- Full Unity Package Manager support

## Documentation

- [Changelog](https://github.com/appharbr/appharbr-unity-sdk/releases)
- [Latest Release](https://github.com/appharbr/appharbr-unity-sdk/releases/latest)

## Support

For technical support or questions:
- **Email:** parag.b@appharbr.com
- **Website:** https://appharbr.com
- **Issues:** https://github.com/appharbr/appharbr-unity-sdk/issues

## License

Copyright © 2025 AppHarbr. All rights reserved.
