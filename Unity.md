# Unity documentation


## Setup

OpenAdAdapter is Unity's script/controler (MonoBehavior) and must be assigned to Empty object, renamed to OpenAdAdapter.
Canvas must be set in "Screen Space - Camera" render mode and Main camera must assigned to canvas.
OpenAdAdapter object has Canvas property. Drag and drop UI canvas to OpenAdAdapter's canvas property.

### iOS setup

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

Next time you build for iOS select "Append". It will save changes made in Xcode project.


OpenAdAdapter class has set of static and non-static methods. Static methods are similar to static methods on iOS and Android platforms and provide same functionality show/hide ads and check rewards. Non-static methods are added to be used with Unity3D UI in a sample app. `Assets/OpenAdAdapter/OpenAdAdapterExample.unity`

`ShowTopBanner` - Shows banner in the top

`ShowBottomBanner` - Shows banner in the bottom

`HideBanner` - Hides banner

`ShowFullscreen` - Shows fullscreen Ad

`ShowVideo` - Shows video Ad

`ShowRewarded` - Shows rewarded video Ad

`HasReward` - Checks if reward is available

`FetchReward` - Returns Reward as multiline string. Every line contains key/value separated by tab (amount, network, currency). Check CmdCheckReward to see how to parse that string.