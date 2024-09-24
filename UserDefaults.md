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

## Shortcuts

OGoWebUI has `-s`, `-sa` shortcuts:
```
  if ([[ud objectForKey:@"s"] boolValue])
    [sn enableAdaptorDebugging];
  if ([[ud objectForKey:@"sa"] boolValue])
    [LSBaseCommand setDebuggingEnabled:YES];
```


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
- `OGoStringTableManagerDebugEnabled` (bool)
- `PGDebugEnabled` (bool)
- `LSSessionChannelTimeOut` (default 300, seconds)
- `SkyCommandProfileFilename` (filename, can write command performances)
- `LSDebuggingEnabled` (bool)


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

## NGObjWeb

```
{
  NGObjWeb_doc_                         = "NSUserDefaults for NGObjWeb";

  NGLogDefaultAppenderClass             = "NGLogStderrAppender";
  NGLogDefaultLogLevel                  = "INFO";
  NGLogDefaultLogEventFormatterClass    = "NGLogEventDetailedFormatter";
  WOAdaptor                             = "WOHttpAdaptor";
  WOAdaptorLogPath                      = "";
  WOAdditionalAdaptors                  = ( );
  WOApplicationBaseURL                  = "/WebObjects";
  WOApplicationSuffix                   = ".woa";
  WOAutoOpenInBrowser                   = NO;
  WOCGIAdaptorURL                       = "http://localhost/cgi-bin/WebObjects";
  WOCachingEnabled                      = YES;
  WOComponentExtensions                 = ( wo );
  WOComponentLoadWOOFiles               = NO;
  WOComponentRequestHandlerKey          = "wo";
  WOCompoundElementPool                 = NO;
  WOContextClass                        = WOContext;
  WOCoreOnApplicationException          = NO;
  WOCoreOnAwakeComponentInCtxDealloc    = NO;
  WOCoreOnHTTPAdaptorException          = NO;
  WOCoreOnRecursiveSubcomponents        = NO;
  WOCoreOnXmlRpcFault                   = NO;
  WODebugActions                        = NO;
  WODebugComponentAwake                 = NO;
  WODebugComponentDefinition            = NO;
  WODebugComponentLookup                = NO;
  WODebugCursor                         = NO;
  WODebugHttpTransaction                = NO;
  WODebugKeyPathAssociation             = NO;
  WODebugResourceLookup                 = NO;
  WODebugStaticLinkProcessing           = NO;
  WODebugTakeValues			= NO;
  WODebugZipResponse                    = NO;
  WODebuggingEnabled                    = NO;
  WODefaultResourceManager              = "WOResourceManager";
  WODefaultSessionTimeOut               = 3600;
  WODefaultLanguages = ( 
    English, 
    German, 
    Danish, 
    Dutch,
    French, 
    Spanish, 
    Italian, 
    Portuguese, 
    ptBR
  );
  WODescriptiveElementIDs               = NO;
  WODirectActionRequestHandlerKey       = "x";
  WODontZipResponse                     = NO;
  WOEnableComponentsWithoutClasses      = NO;
  WOExpirationTimeInterval              = 120;
  WOFormAlwaysPassDown                  = YES;
  WOFrameworksBaseURL                   = "/WebObjects/Frameworks";
  WOGenerateMissingResourceLinks        = NO;
  WOHttpAdaptorForkCount                = 0;
  WOHttpAdaptorReceiveTimeout           = 120;
  WOHttpAdaptorSendTimeout              = 120;
  WOHttpAdaptor_LogStream               = NO;
  WOHttpAllowHost                       = ();
  WOHttpTransactionUseSimpleParser      = NO;
  WOHttpTransactionLoggerConfig         = {
    "Appenders" = (
        {
            "Class"     = "NGLogStdoutAppender";
            "Formatter" = {
               "Class" = "NGLogEventDetailedFormatter";
            };
        },
    );
  };
  WOIncludeCommentsInResponse           = YES;
  WOIsRedirectionEnabled                = NO;
  WOKeyPathAssociationsCacheSize        = 200;
  WOListenQueueSize                     = 5;
  WOLogComponents                       = NO;
  WOLogDefaultsOnStartup                = NO;
  WOLogPageCache                        = NO;
  WOLogScriptDealloc                    = NO;
  WOLogScriptInit                       = NO;
  WOLogScriptKVC                        = NO;
  WOLogXmlRpcSelectorMapping            = NO;
  WONoProxySuffixes                     = ( );
  WONoSelectionString                   = "WONoSelectionString";
  WOOutputValidationEnabled             = NO;
  WOPageCacheSize                       = 30;
  WOPageRefreshOnBacktrack              = YES;
  WOPageRequestHandlerDebugEnabled      = NO;
  WOParsersUseUTF8                      = NO;
  WOPermanentPageCacheSize              = 30;
  WOPort                                = 20000;
  WOProfileApplication                  = NO;
  WOProfileComponents                   = NO;
  WOProfileDirectActionRequestHandler   = NO;
  WOProfileElements                     = NO;
  WOProfileHttpAdaptor                  = NO;
  WOProfileLoading                      = NO;
  WOProfileResponse                     = NO;
  WOProjectSearchPath                   = ();
  WORedirectURISafetySuffix             = "/view/view/view/view";
  WOResourceRequestHandlerKey           = "y";
  WOResourceURLAssociationDebugEnabled  = NO;
  WORunMultithreaded                    = NO;
  WOSMTPHost                            = "mail";
  WOSendMail                            = "/usr/lib/sendmail";
  WOSessionStore                        = "WOServerSessionStore";
  WOSimpleHTTPParserDebugEnabled        = NO;
  WOSimpleHTTPParserFileIOBoundary      = 16384;
  WOSimpleHTTPParserHeavyDebugEnabled   = NO;
  WOSimpleHTTPParserMaxUploadSizeInKB   = 262144;
  WOStatsStylesheetName                 = "WOStats.xsl";
  WOSubmitButtonEnableValueSync         = NO;
  WOWatchDogRequestTimeout              = 10;
  WOUseRelativeURLs                     = YES;
  WOUseGlobalCookiePath                 = YES;
  WOValueAssociationsCacheSize          = 200;
  WOWorkerThreadCount                   = 0;
  WOxFileExtensions                     = ( wox, xtmpl, xhtml );
  WOxElemBuilder_LogAssociationMapping  = NO;
  WOxElemBuilder_LogAssociationCreation = NO;
  WOxComponentElemBuilderDebugEnabled   = NO;
  WOxLogBuilderQueue                    = NO;
  WOxBuilderClasses = ( 
    WOxTalElemBuilder,
    WOxControlElemBuilder,
    WOxMiscElemBuilder,
    WOxHTMLElemBuilder,
    WOxXULElemBuilder,
    WExCalElemBuilder,
    WExDnDElemBuilder,
    WExExtElemBuilder,
    WOxExtElemBuilder,
    WOxComponentElemBuilder
  );
  WOxAssociationClassMapping = {
    "http://www.skyrix.com/od/binding"    = WOKeyPathAssociation;
    "http://www.skyrix.com/od/constant"   = WOValueAssociation;
    "http://www.skyrix.com/od/javascript" = WOScriptAssociation;
    "http://www.skyrix.com/od/so-lookup"  = SoLookupAssociation;
    "OGo:bind"                            = WOKeyPathAssociation;
    "OGo:value"                           = WOValueAssociation;
    "OGo:script"                          = WOScriptAssociation;
    "OGo:url"                             = WOResourceURLAssociation;
    "OGo:label"                           = WOLabelAssociation;
    "OGo:bool"                            = WOBoolAssociation;
    "OGo:path"                            = SoLookupAssociation;
  };
  SoClassRegistryDebugEnabled          = NO;
  SoDebugKeyLookup                     = NO;
  SoDebugTraversal                     = NO;
  SoDebugProductLoading                = NO;
  SoDebugProductRegistry               = NO;
  SoDebugRequestClassification         = NO;
  SoLogSecurityDeclarations            = NO;
  SoOFSDebugFactory                    = NO;
  SoOFSDebugPlistObject                = NO;
  SoOFSDebugRestore                    = NO;
  SoOFSDebugNegotiate                  = NO;
  SoOFSDebugAuthLookup                 = NO;
  SoOFSWebMethodDebugEnabled           = NO;
  SoOFSResourceManagerDebugEnabled     = NO;
  SoObjCClassDebugEnabled              = NO;
  SoObjectDAVDispatcherDebugEnabled    = NO;
  SoObjectXmlRpcDispatcherDebugEnabled = NO;
  SoObjectSOAPDispatcherDebugEnabled   = NO;
  SoObjectDataSourceDebugEnabled       = NO;
  SoObjectRequestHandlerDebugEnabled   = NO;
  SoObjectMethodDispatcherDebugEnabled = NO;
  SoPageInvocationDebugEnabled         = NO;
  SoProductResourceManagerDebugEnabled = NO;
  SoRendererDebugEnabled               = NO;
  SoRedirectToDefaultMethods           = YES;
  SoSecurityManagerDebugEnabled        = NO;
  SoPreferredNamespacePrefixes = {
    "DAV:" = "D";
    "http://www.skyrix.com/od/binding"            = "var";
    "http://www.skyrix.com/od/constant"           = "const";
    "http://www.skyrix.com/od/javascript"         = "js";
    "http://www.w3.org/1999/xhtml"                = "html";
    "http://www.w3.org/TR/REC-html40"             = "html4";
    "http://www.w3.org/1999/xlink"                = "xlink";
    "http://www.w3.org/1999/XSL/Transform"        = "xsl";
    "http://www.w3.org/1999/02/22-rdf-syntax-ns#" = "RDF";
    "http://www.wapforum.org/DTD/wml_1.2.xml"     = "wml";
    "http://schemas.microsoft.com/hotmail/"       = "hm";
    "http://schemas.microsoft.com/exchange/"      = "X";
    "urn:schemas:contacts:"                       = "A";
    "urn:schemas:calendar:"                       = "C";
    "http://schemas.microsoft.com/mapi/proptag/"  = "pt";
    "http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul" = "xul";
    "http://www.ietf.org/internet-drafts/draft-ietf-calsch-many-xcal-01.txt" =
      "xcal";
    "http://apache.org/dav/props/" = "ap";
    "http://webdav.org/cadaver/custom-properties/" = "cdv";
  };
  SoDefaultWebDAVPropertyNames = (
    "{DAV:}creationdate",
    "{DAV:}getcontentlength",
    "{DAV:}getlastmodified",
    "{DAV:}getetag",
    "{DAV:}resourcetype",
    "{DAV:}getcontenttype",
    "{DAV:}displayname",
    "{DAV:}href",
    "{http://apache.org/dav/props/}executable"
  );
  SoWebDAVFormatOutput = NO;
  DAVParserDebugProp = NO;
  
  SoWebDAVDisableCrossHostMoveCheck = NO;
  
  SoWebDAVDefaultAllowMethods = (
    GET, HEAD, POST, OPTIONS, MKCOL, MKCALENDAR, DELETE, PUT,
    LOCK, UNLOCK, COPY, MOVE, REPORT
    /* , NOTIFY, POLL, SUBSCRIBE, UNSUBSCRIBE */
  );

  SoWebDAVDetectionMethods = (
    OPTIONS,
    MKCOL,
    MKCALENDAR,
    PROPFIND,
    PROPPATCH,
    DELETE,
    PUT,
    LOCK,
    UNLOCK,
    COPY,
    MOVE,
    
    /* WebStore specialties */
    SEARCH,
    NOTIFY,
    POLL,
    SUBSCRIBE,
    UNSUBSCRIBE,
    BCOPY,
    BDELETE,
    BMOVE,
    BPROPFIND,
    BPROPPATCH
  );
  
  SoRequestDispatcherRules = (
    "context.soRequestType='WebDAV'  => renderer = 'SoWebDAVRenderer' ; high",
    "context.soRequestType='XML-RPC' => renderer = 'SoXmlRpcRenderer' ; high",
    "context.soRequestType='SOAP'    => renderer = 'SoSOAPRenderer' ;   high",
    "*true* => renderer = 'SoDefaultRenderer' ; fallback",
    
    "request.isSoSOAPRequest=YES   => dispatcher = 'SoObjectSOAPDispatcher'",
    "request.isSoWebDAVRequest=YES => dispatcher = 'SoObjectWebDAVDispatcher'",
    "request.isSoXmlRpcRequest=YES => dispatcher = 'SoObjectXmlRpcDispatcher'",
    "*true* => dispatcher = 'SoObjectMethodDispatcher'; fallback",
    
    "request.isSoSOAPRequest=YES   => requestType = 'SOAP'",
    "request.isSoWebDAVRequest=YES => requestType = 'WebDAV'",
    "request.isSoXmlRpcRequest=YES => requestType = 'XML-RPC'",
    "*true*                        => requestType = 'METHOD'; fallback",
    
    "request.isSoWebDAVRequest=YES => useAcquisition = NO",
    "headers.translate='f'         => useAcquisition = NO; high",
    "method='GET'                  => useAcquisition = YES; low",
    "method='HEAD'                 => useAcquisition = YES; low",
    "method='POST'                 => useAcquisition = YES; low",
    "*true*                        => useAcquisition = NO; fallback",
  );
}
```


## Links

- http://www.opengroupware.org/en/install/macosx/macosx.html
