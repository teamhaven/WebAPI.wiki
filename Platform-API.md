The Platform API provides TeamHaven Mobile with platform-specific information.

    GET /api/platforms/android/version

Get information about the most recent version of TeamHaven Mobile for Android.

### Response

```javascript
{
  // Name of the platform
  Platform: "android",

  // Semantic version number of latest release
  Version: "2.0.0",

  // Date users on old versions must upgrade by
  UpgradeBy: "2013-02-01T14:49:40.223",

  // Url where the latest version can be downloaded from
  UpgradeUrl: "https://play.google.com/store/apps/details?id=com.teamhaven",

  // Url to the user guide
  UserGuideUrl: "https://dl.dropbox.com/s/slrxl22daquhdxh/TeamHaven%20Mobile%20for%20Android%20user%20guide.pdf",

  // Semantic version number of minimum supported operating system version
  MinimumSupportedOsVersion: "15.0.1",

  // Semantic version number of minimum safe operating system version
  MinimumSafeOsVersion: "12.0.1",

  // Semantic version number of minimum permitted operating system version
  MinimumPermittedOsVersion: "12.0.1"
}
```