The Account API provides access to configuration settings that affect the entire TeamHaven Account.

* [Account theme](#account-theme)
* [Account support details](#account-support-details)
* [Account name](#account-name)

## Account theme

The Account's display theme is used when displaying pages which are not Project-specific or when the selected Project does not have a display theme of it's own.

### Get Account theme

    GET /api/account/theme

#### Response

```javascript
{
  AccentBackgroundColor: '#0081c6',
  AccentForegroundColor: '#ffffff',
  AccentBorderColor: '#008186',
  BoxBackgroundColor: '#ffffff'
}
```

### Update Account theme

    PUT /api/account/theme

### Reset Account theme

    DELETE /api/account/theme

Resets the Project's theme so that the Account's theme is used instead.

## Account support details

This information is displayed on the TeamHaven Login page when connecting to TeamHaven via a Dedicated Domain or a Custom Domain. Once logged in, it is also available via the Help menu. This is intended to help users get in touch with your company's support team.

### Get Account support details

    GET /api/account/support

### Update Account support details

    PUT /api/account/support

## Account settings

### Get Account settings

    GET /api/account/settings

#### Response

```javascript
{
  Modules:
  {
    Https: true,
    DesignRoles: true,
    WhiteLabel: true
  },
  DefaultCountry: 'GB',
  CollectorsCanChangePasswords: true,
  ClientsCanChangePasswords: true,
  PrimaryAccountHolderUserID: 1234
}
```

## Account name

### Get Account naming

    GET /api/account/name

#### Response

```javascript
{
  Name: 'My Company',
  ShortName: 'mycompany',
  CustomDomain: 'reports.mycompany.com'
}
```

### Update Account naming

    PUT /api/account/name
