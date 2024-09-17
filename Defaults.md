# UserDefaults for OGo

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



## Links

- http://www.opengroupware.org/en/install/macosx/macosx.html
