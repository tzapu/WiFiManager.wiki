**This is draft outline for NEW API additions to be added to API reference**

# Public Methods

## autoConnect()
### autoConnect(char const *apName, char const *apPassword = NULL)
_auto connect to saved wifi, or custom, and start config portal on failures_

## startConfigPortal(char const *apName, char const *apPassword = NULL)

_manually start the config portal, autoconnect does this automatically on connect failure_

**returns bool**

## startConfigPortal()

_auto generates apname_

**returns bool**

## stopConfigPortal()

_manually stop the config portal if started manually, stop immediatly if non blocking, flag abort if blocking_

**returns bool**

## startWebPortal()

_manually start the web portal, autoconnect does this automatically on connect failure_

## stopWebPortal()

_manually stop the web portal if started manually_

## process()

_Run webserver processing, if setConfigPortalBlocking(false)_

**returns bool**

## getConfigPortalSSID()

_get the AP name of the config portal, so it can be used in the callback_

**returns String**


## getRSSIasQuality(int RSSI)

_get the wifi RSSI as a percentage quality value _

**returns int**

## resetSettings()

_erase wifi credentials_

## reboot()

_reboot esp_

## disconnect()

_disconnect wifi, without persistent saving or erasing_

**returns bool**

## erase()
## erase(bool opt)

_erase esp_

**returns bool**

## addParameter(WiFiManagerParameter *p)
_adds a custom parameter_

**returns false on failure_**

**returns bool**

# WiFiManagerParameter

## getParameters()

_returns the list of Parameters_

## getParametersCount()

_returns the Parameters Count_

**returns int**


# CALLBACKS

## setAPCallback( std::function<void(WiFiManager*)> func )

_called after AP mode and config portal has started_

## setWebServerCallback( std::function<void()> func )

_called after webserver has started_

## setConfigResetCallback( std::function<void()> func )

_called when settings reset have been triggered_

## setSaveConfigCallback( std::function<void()> func )

_called when wifi settings have been changed and connection was successful ( or setBreakAfterConfig(true) )_

## setSaveParamsCallback( std::function<void()> func )

_called when saving either params-in-wifi or params page_

## setPreSaveConfigCallback( std::function<void()> func )

_called when saving params-in-wifi or params before anything else happens (eg wifi)_


## setConfigPortalTimeout(unsigned long seconds)

_sets timeout before AP,webserver loop ends and exits even if there has been no setup._
_useful for devices that failed to connect at some point and got stuck in a webserver loop_
_in seconds setConfigPortalTimeout is a new name for setTimeout, ! not used if setConfigPortalBlocking_


## setConnectTimeout(unsigned long seconds)

_sets timeout for which to attempt connecting, useful if you get a lot of failed connects_

**REPLACES** `Timeout(unsigned long seconds)`

## _ConnectRetries(uint8_t numRetries)
_sets number of retries for autoconnect, force retry after wait failure exit_

## setSaveConnectTimeout(unsigned long seconds)

_sets timeout for which to attempt connecting on saves, useful if there are bugs in esp waitforconnectloop_

## setDebugOutput(bool debug)

_toggle debug output_

## setMinimumSignalQuality(int quality = 8)

_set min quality percentage to include in scan, defaults to 8% if not specified_

## setAPStaticIPConfig(IPAddress ip, IPAddress gw, IPAddress sn)

_sets a custom ip /gateway /subnet configuration_

## setSTAStaticIPConfig(IPAddress ip, IPAddress gw, IPAddress sn)

_sets config for a static IP_

## setSTAStaticIPConfig(IPAddress ip, IPAddress gw, IPAddress sn, IPAddress dns)

_sets config for a static IP with DNS_

## setBreakAfterConfig(bool shouldBreak)

_if this is set, it will exit after config, even if connection is unsuccessful._

## setConfigPortalBlocking(bool shouldBlock)

_if this is set, portal will be blocking and wait until save or exit, _
_is false user must manually `process()` to handle config portal,_
_setConfigPortalTimeout is ignored in this mode, user is responsible for closing configportal_

## setCustomHeadElement(const char* element)

_if this is set, customise style_

## setRemoveDuplicateAPs(bool removeDuplicates)

_if this is true, remove duplicated Access Points - defaut true_

## setRestorePersistent(bool persistent)

_setter for ESP wifi.persistent so we can remember it and restore user preference, as WIFi.\_persistent is protected_

## setShowStaticFields(bool alwaysShow)

_if true, always show static net inputs, IP, subnet, gateway, else only show if set via setSTAStaticIPConfig_

## setShowDnsFields(bool alwaysShow)

_if true, always show static dns, esle only show if set via setSTAStaticIPConfig_

## setShowPassword(bool show)

_toggle showing the saved wifi password in wifi form, could be a security issue._

## setCaptivePortalEnable(bool enabled)

_if false, disable captive portal redirection_

## setAPClientCheck(bool enabled)

_if false, timeout captive portal even if a STA client connected to softAP (false), suggest disabling if captiveportal is open_

## setWebPortalClientCheck(bool enabled)

_if true, reset timeout when webclient connects (true), suggest disabling if captiveportal is open_

## setWiFiAutoReconnect(bool enabled)

_if true, enable autoreconnecting_

## setScanDispPerc(bool enabled)

_if true, wifiscan will show percentage instead of quality icons, until we have better templating_

## setEnableConfigPortal(bool enable)

_if true (default) then start the config portal from autoConnect if connection failed_

## setHostname(const char * hostname)

_set a custom hostname, sets sta and ap dhcp client id for esp32, and sta for esp8266_

**returns bool**

## setShowInfoErase(bool enabled)

_show erase wifi onfig button on info page, true_

## setShowInfoUpdate(bool enabled)

_show OTA upload button on info page_

## setWiFiAPChannel(int32_t channel)

_set ap channel_


## WiFiAPHidden(bool hidden)

_set ap hidden_

## CleanConnect(bool enable)

_clean connect, always disconnect before connecting_

## setMenu(std::vector<const char*>& menu)

## setMenu(const char* menu[], uint8_t size)

_set custom menu items and order, vector or arr_
_see _menutokens for ids_

## setParamsPage(bool enable)

_add params to its own menu page and remove from wifi, NOT TO BE COMBINED WITH setMenu!_

## getLastConxResult()

_get last connection result, includes autoconnect and wifisave_

**returns uint8_t**

## getWLStatusString(uint8_t status)

_get a status as string_

**returns String**

## getModeString(uint8_t mode)

_get wifi mode as string_

**returns String**

## getWiFiIsSaved()

_check if the module has a saved ap to connect to_

**returns bool**

## getWiFiPass(bool persistent = true)

_helper to get saved password, if persistent get stored, else get current if connected_

**returns String**

## getWiFiSSID(bool persistent = true)

_helper to get saved ssid, if persistent get stored, else get current if connected_

**returns String**

## debugSoftAPConfig()

_debug output the softap config_

## debugPlatformInfo()

_debug output platform info and versioning_

## htmlEntities(String str)

_helper for html_

**returns String**

## setCountry(String cc)

_set the country code for wifi settings, CN_

## setClass(String str)

_set body class (invert), may be used for hacking in alt classes_

## setDarkMode(bool enable)

_set dark mode via invert class_

## String        getDefaultAPName()

_get default ap esp uses , esp_chipid etc_

## setHttpPort(uint16_t port)

_set port of webserver, 80_

## getConfigPortalActive()

_check if config portal is active (true)_

**returns bool**

## getWebPortalActive()

_check if web portal is active (true)_

**returns bool**