UserDefaults are a configuration mechanism used by OGo/SOPE
that is part of the Objective-C `Foundation` library (e.g.
gnustep-base, libFoundation or the Apple Foundation).

They can be written in a persistent way using the `defaults` 
tool, like:
```
defaults write NSGlobalDomain WOUseWatchDog NO
```
or specified as transient arguments, like:
```
ogo-webui-5.5 -WOUseWatchDog NO
```
They are scoped using "domains", e.g. `NSGlobalDomain` applies 
to all processes. But settings can also be written on a per
program basis, like:
```
defaults write ogo-webui-5.5 WOUseWatchDog NO
```

The "default" defaults are often in the `Defaults.plist` file
contained in bundles. E.g. `BaseUI/Defaults.plist`.



## WatchDog

The watch dog is part of NGObjWeb `WOWatchDogApplicationMain`.

- `WOLogFile` `-`
  `-` for stdin/out?
- `WONoDetach` `YES`
  - do not invoke w/ watchdog
- `WOPidFile`
- `WORespawnDelay` (5)
- `WOUseWatchDog`  (YES)

## Bundle Manager

OGo has most of the functionality implemented in so called
"bundles". Bundles combine a shared library w/ associated
resources.
In addition SOPE has the `NGBundleManager` which implements
bundle discovery and manages dependencies between them.

- `NGBundleManagerDebugEnabled` `NO`
  - similar to a Java `CLASSPATH`

## Resource Manager

- `WEResourceManagerDebugEnabled` `NO`
- `WEResourceManagerComponentDebugEnabled` `NO`
- `WOApplicationSuffix` (e.g. `woa`)
- `WOResourcePrefix`
- `OGoResourceManagerDebugEnabled` `NO`
- `OGoResourceManagerComponentDebugEnabled` `NO`

## OGoContextManager

- `LSOfficeModel` - bundle containing the EOModel
- `LSAdapter`     - database driver, e.g. `"PostgreSQL"`
- `LSAdapter` - connection dictionary for database
  - `userName`     (def `"OGo"`)
  - `databaseName` (def `"OGo"`)
  - `port`         (def `5432`)
  - `hostName`     (e.g. `dbserver.local`, def: `127.0.0.1`)
- `LSTimeZones`   - array of timezones, e.g. `( "MET", "GMT", "PST" )`
  - this varies between the Foundation libraries
- `OGoBundlePathSpecifier` (e.g. `"OpenGroupware.org-5.5"`)
- `OGoFHSBundleSubPath`    (e.g. `"lib/opengroupware.org-5.5"`)
- `LSSessionAccountLogEnabled` (def `YES`)
  - I think this says whether all logins are tracked in the OGo table for that

### LDAP Settings

- `LSAuthLDAPServer` (def `""`)
- `LSAuthLDAPServerRoot (def `"c=DE"`)
- `LSAuthLDAPServerPort` (def `389`)
- `LSLDAPLoginField` (def `uid`)
           @"OGoModel",                    @"LSOfficeModel",
           OGO_DBADAPTOR,                  @"LSAdaptor",
           timeZoneNames,                  @"LSTimeZones",
	         condict,                        @"LSConnectionDictionary",
           bps,                            @"OGoBundlePathSpecifier",
           fsp,                            @"OGoFHSBundleSubPath",
           [NSNumber numberWithBool:YES],  @"LSSessionAccountLogEnabled",


## Byte Buffer

- `ProfileByteBufferEnabled`


## HTTP Adapter

- `WOCoreOnHTTPAdaptorException`   (bool)
- `WOHTTPAdaptorCapitalizeHeaders` (bool)
- `WOHttpAdaptor_LogStream`        (bool)
- `WOAdaptorLogPath` (string)
- `WOHttpTransactionUseSimpleParser` (bool, e.g. `YES`)
  - used by ZideStore
  - TODO: check what the difference is, might not be
    necessary anymore

## `WOComponent`

- `WODebugComponentAwake`
- `WODebugTakeValues`
- `WOCoreOnAwakeComponentInCtxDealloc`

## `WOApplication`

- `WOProjectDirectory` ("rapid turn-around path")
- `WOApplicationSuffix`
- `WOProfileApplication`
- `WOPageCacheSize`
- `WOPermanentPageCacheSize`
- `WOPageRefreshOnBacktrack`
- `WOExpirationTimeInterval`
- `WOLogDefaultsOnStartup`
- `WOComponentRequestHandlerKey`    (string)
- `WODirectActionRequestHandlerKey` (string)
- `WOResourceRequestHandlerKey`     (string)
- `WODefaultSessionTimeOut`
- `WOCachingEnabled`    (bool)
- `WODebuggingEnabled`  (bool)
- `WOCGIAdaptorURL`     (string)
- `WOAutoOpenInBrowser` (bool)
- `WOApplicationBaseURL`
- `WOFrameworksBaseURL`

## `WOSession`

- `WOProfileComponents`
- `WOLogPageCache`
- `WORunMultithreaded`
- `WODefaultLanguages`




## TODO

- `skyrix_id` (e.g. `"OGo@power1"`)
- `LSAttachmentPath` (e.g. `"/Users/helge/Library/OGoDocs"`)
  - this is where blobs are stored, directory has to exist
  - should be mapped to a volume w/ running in a Docker
- `LSNewsImagesPath ` (e.g. `"/Users/helge/Library/OGoNews"`)
  - similar to the `LSAttachmentPath`, just for the news app
- `WOHttpAllowHost` - array of hosts that are allowed to connect
  - '(shire.in.skyrix.com, groove.in.skyrix.com, 127.0.0.1, localhost, power1 )'
- `scheduler_participantRolesEnabled` - `YES`
  - I think this is stuff like `ORGANIZER` vs `ATTENDEE`
  - TODO: figure out what this affects
- `OGoMinimumActiveSessionCount` `YES`
  - TODO: check what this does
- `WOMinimumActiveSessionCount` `0`
  - TODO: check what this does
- `OGoObjectLinkTypeMap` - a dictionary that maps labels to WOComponent's
  - e.g.: `{ CustomerOf = OGoPersonLinkEditor; Mother = OGoPersonLinkEditor; }`
  - in OGo all objects can be linked (a special form of an
    extended attribute) and those components are used to
    create the links
- `ImapLogEnabled` `NO`
- `MailConfigEnabled` `YES`
  - whether to enable the Postfix(?) config panels
- `SkyShowPageTimings` `YES`
  - I think this shows the rendering performance in
    a footer of the web frontend
- `SkyDockablePagesOrdering` (array of strings)
  - Apparently one can put projects into the dock?
- `SkyDockLogo`
- `SkyDockLogoLink`
- `SkyDockLogoMenuAlignment` (gets lowercased)



## BaseUI

```
  /* SkyButtonFrame/SkyButton dynamic element */

  SkyButtonInactiveButtonTextColor = "#AAAAAA";
  SkyButtonActiveButtonTextColor   = "black";

  SkyButtonTextMode = NO;

  /* SkyButtonRow dynamic element */

  SkyButtonRowDefaultButtonsLeft  = NO;
  SkyButtonRowHideInactiveButtons = YES;
  SkyButtonRowOrdering = ( clip, mail, delete, edit, move, new );

  /* ordering of dockable pages */

  SkyDockablePagesOrdering = (
    "Registration",
    "UserManager",
    "News",
    "Persons",
    "Enterprises",
    "Projects",
    "Scheduler2",
    "Jobs",
    "Imap"
  );

  SkyDockTextMode          = NO;
  SkyDockShowBookmarks     = YES;
  SkyDockShowDesktop       = YES;
  SkyDockLogo              = "skyrix_logo.gif";
  SkyDockLogoLink          = "http://www.skyrix.com";
  SkyDockLogoMenuAlignment = "right";
  mail_editor_type         = "internal";
  mail_send_type           = "plain";  
  
  SkyPageRefreshTimeout = 300;
  SkyEditorPageTimeOut  = 3600;
  SkyShowPageTimings    = NO;
  OGoDebugDnD           = NO;
  OGoDebugPageRefresh   = NO;
  
  /* the maximum width of a dock label, used by SkyDockedProjects */
  OGoDockLabelWidth     = 18;

  OGoWindowFrameFocusScriptTemplate = "<script language='JavaScript'>
<!-- hide, generated by OGoWindowFrame
  if (document.$formName$) {
    if (document.$formName$.$fieldName$) {
      document.$formName$.$fieldName$.focus();
      document.$formName$.$fieldName$.select();
    } 
  }
// -->
</script>";
```



## Links

- http://www.opengroupware.org/en/install/macosx/macosx.html
