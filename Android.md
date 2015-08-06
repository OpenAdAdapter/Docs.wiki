# Android Documention

**`com.openadadapter.OpenAdAdapter`** is class with a set of static methods. 

## Setup:

Add `OpenAdAdapter.onStart(this);` in activities `onStart()` and respectively `onCreate`, `onPause`, `onResume`, `onStop`, `onBackPressed`.

Call `OpenAdAdapter.initFromUrl(this, url);` at startup

## Methods:

`showTopBanner` - Shows banner in the top

`showBottomBanner` - Shows banner in the bottom

`hideBanner` - Hides banner

`showFullscreen` - Shows fullscreen Ad

`showVideo` - Shows video Ad

`showRewarded` - Shows rewarded video Ad

`hasReward` - Checks if reward is available

`fetchReward` - Returns Reward object (amount, network, currency)

