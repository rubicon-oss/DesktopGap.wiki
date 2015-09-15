To configure DesktopGap a configuration file has to be provided, similar to this one:

````
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <configSections>
    <section name="desktopGapConfiguration" type="DesktopGap.Configuration.DesktopGapConfiguration, DesktopGap.Core" />
  </configSections>
  
  <desktopGapConfiguration>
    <application 
      name="[TEST] Localhost App" 
      maxFrameNestingDepth="5" 
      baseUrl="http://localhost:3936"
      homeUrl="http://localhost:3936"
      alwaysOpenHomeUrl="true"
      allowCloseHomeTab="false"      
      alwaysShowUrl="true">
      <tabColors home="#CEECF5" application="#00FF00" nonApplication="#FF4000" />
    </application>    

    <security>
      <applicationUrls>
        <add domain="localhost" />
        <remove domain="localhost" path="/unsafe/content" />
      </applicationUrls>
      
      <startupUrls> 
        <add domain="localhost" path="/"  />
      </startupUrls>

      <allowedNonApplicationUrls>
        <add domain=".*" useRegex="true" /> 
        <remove domain="*.evil" />
      </allowedNonApplicationUrls>

      <addIns>			
        <add name="GuidService" />
      </addIns>
    </security>	

  </desktopGapConfiguration>
</configuration>
````


This file contains most of the necessary (but all of the required) configuration parameters.

## Details
Here, the configuration is explained step-by-step, from top to bottom.

### <configSections>

The head of the configuration is due to the use of C#'s Configuration classes, so this information does not have any effects on the configuration itself (except for probably invalidating it if changed)

````
<configuration>
  <configSections>
    <section name="desktopGapConfiguration" type="DesktopGap.Configuration.DesktopGapConfiguration, DesktopGap.Core" />
  </configSections>
````

### \<application\>
The next part is the configuration itself: In the <application> tag, information about the web application is stored:

The name of the web application (displayed in the title bar of DesktopGap):

_name="[TEST] Localhost App"_

The main URL, also to identify the web application. (requires a valid **absolute** URI path)

_baseUrl="http://localhost:3936"_

### Optional Attributes
Also, the attributes show their default values here.

(optional) Frame nesting depth, i.e. how deep frame-nesting can go.

_maxFrameNestingDepth="10"_

(optional) The main page of the web application, which will be opened on start if enabled. (requires a valid **absolute** URI path)

_homeUrl="http://localhost:3936"_

(optional) Opens either the homeUrl if present or baseUrl

_alwaysOpenHomeUrl="true"_

optional [Link Missing] Make the home tab behave like any other tab (or not)

_allowCloseHomeTab="false"_

(optional) Show the URL bar below the tab bar also on application Urls (e.g. for debugging)

_alwaysShowUrl="false"_

(optional) The icon to show for the application. Should be a valid **absolute** URI path.

_icon="http://localhost:3936/favicon.png"_

### \<tabColors\>
Color the tab headers according to their content.

(optional) Color for home tab.

_home="#CEECF5"_

(optional) Color for a tab containing an application URL.

_application="#00FF00"_

optional [Link Missing] Color for a tab containing an non-application URL.

_nonApplication="#FF4000"_

### \<security\>
* <applicationUrls> URLs belonging to the web application. Allow AddIn access.
* <startupUrls> URLs the application can be entered with (from external URLs and when starting). Subset of applicationUrls.
* <allowedNonApplicationUrls> External URLs that should be allowed in DesktopGap. No AddIn access.


For all these, valid sub-elements are:

_<add>_
_<remove>_


The domain part of a URL without the protocol. May start with a wildcard (*).

_domain=""_

### Optional Attributes
(optional) The path part of a URL, without the query string. May **end** with a wildcard (*).

_path=""_

(optional) Use proper regular expressions in domain and path parts.

_useRegex="false"_

* <addIns> Allows certain AddIns to be loaded when using the application.

For all these, valid sub-elements are:

_<add>_

The name of a particular AddIn.

_name=""_ 