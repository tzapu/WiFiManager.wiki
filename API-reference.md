This is the detailed documentation of every class and function of the WiFiManager library. Some parts have been simplified to be easier to understand, so if you look at the source code, you might see some differences.


### void WiFiManager::resetSettings()
##### Description
Need to call it only after lib has been started with autoConnect or begin
##### Signatures
```void resetSettings()```
##### Arguments
none
##### Return value   
none

### void WiFiManager::begin()
##### Description
##### Signatures
`void begin();`
##### Arguments
none
### Return value
none

# Signatures
`void begin(char const *apName);`
## Arguments
pointer to char array with name of AP
## Return value
none
   
    
# Signatures

## Arguments
none
## Return value

    boolean autoConnect();

# Signatures
boolean autoConnect(char const *apName);
## Arguments
none
## Return value
    
# Signatures
boolean hasConnected();
## Arguments
none
## Return value    
    
    
# Signatures
String  beginConfigMode(void);
## Arguments
none
## Return value    

# Signatures
void    startWebConfig();
## Arguments
none
## Return value
    
# Signatures
String  getSSID();
## Arguments
none
## Return value   
    
# Signatures

## Arguments
none
## Return value
    String  getPassword();

# Signatures

## Arguments
none
## Return value    void    setSSID(String s);

# Signatures

## Arguments
none
## Return value    void    setPassword(String p);

# Signatures

## Arguments
none
## Return value



    //sets timeout before webserver loop ends and exits even if there has been no setup. 
    //usefully for devices that failed to connect at some point and got stuck in a webserver loop
    //in seconds
# Description
# Signatures

## Arguments
none
## Return value    void    setTimeout(unsigned long seconds);
    void    setDebugOutput(boolean debug);

    //sets a custom ip /gateway /subnet configuration
    void    setAPConfig(IPAddress ip, IPAddress gw, IPAddress sn);
    
    int     serverLoop();