# iOS documentation

**`OpenAdAdapter`** is class with a set of static methods. 

## Setup:

Add following frameworks:-

    AdSupport.framework
    StoreKit.framework
    MessageUI.framework
    libxml2.2.dylib
    libz.dylib
    libsqlite3.0.dylib
    CoreTelephony.framework
    EventKit.framework
    EventKitUI.framework
    Security.framework
    Social.framework
    WebKit.framework

Other Linker Flags: -ObjC


Call startWithUrl method to initialize OpenAdAdapter. You must use your own json file.

e.g.

    [OpenAdAdapter startWithUrl:@"https://raw.githubusercontent.com/sample-data/oad1/master/ios-redir.json"];

## Methods:

`showTopBanner` - Shows banner in the top

`showBottomBanner` - Shows banner in the bottom

`hideBanner` - Hides banner

`showFullscreen` - Shows fullscreen Ad

`showVideo` - Shows video Ad

`showRewarded` - Shows rewarded video Ad

`hasReward` - Checks if reward is available

`fetchReward` - Returns Reward object (amount, network, currency)
