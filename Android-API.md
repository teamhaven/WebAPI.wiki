The Android API provides TeamHaven Mobile for Android with specialised interface.

## Latest version

    GET /api/platforms/android/version

Returns information about the most recent version of TeamHaven Mobile for Android.

### Response

```javascript
{
  // Name of the platform
  Platform: "android",

  // Semantic version number of latest release
  Version: "2.0.0",

  // Date users on old versions must upgrade by
  UpgradeBy: "2013-02-01T14:49:40.223",

  // Localisation label of an upgrade notification
  UpgradeNotice: "/Android/UpgradeWarning",

  // Localisation label of a message to display once the UpgradeBy date has passed
  UpgradeError: "/Android/UpgradeError",

  // Url where the latest version can be downloaded from
  UpgradeUrl: "https://play.google.com/store/apps/details?id=com.teamhaven",

  // Url to the user guide
  UserGuideUrl: "https://dl.dropbox.com/s/slrxl22daquhdxh/TeamHaven%20Mobile%20for%20Android%20user%20guide.pdf"
}
```