**360 VIDEO** / **PRELOADED VIDEO** / **RICH MEDIA** / **STATIC IMAGE**  
The `LoopMeInterstitial` class provides the facilities to display a full-screen ad during natural transition points in your application.

![](https://github.com/loopme/sdk-ios/wiki/images/interstitial.gif)

* Firstly you need to import `LoopMeInterstitial.h` file in your code.

```objectivec
#import "LoopMeInterstitial.h"
```

* Add the property of LoopMeInterstitial type

```objectivec
@property (nonatomic, strong) LoopMeInterstitial *interstitial;
```

* Initialise the LoopMe interstitial ad using the unique appKey you received when registering your app via the [LoopMe Dashboard](https://loopme.me). For test purposes you can use test appKeys constants defined in LoopMeInterstitial.h (`TEST_APP_KEY_INTERSTITIAL_PORTRAIT` or `TEST_APP_KEY_INTERSTITIAL_LANDSCAPE`)

```objectivec
self.interstitial = [LoopMeInterstitial interstitialWithAppKey:YOUR_APPKEY delegate:self];
```

* Starts loading ad content process. It is recommended triggering it in advance to have interstitial ad ready and to be able to display instantly in your application.

```objectivec
[self.interstitial loadAd];
```

* Displaying the Interstitial. Can be user-initiated (e.g press on button) or publisher-initiated (e.g. end of game level)

```objectivec
[self.interstitial showFromViewController:self];
```

* Auto loading mode is anabled by default. After fisrt call `loadAd` automatically will be load next video. There is not necessary call `loadAd` again.

```objectivec
self.interstitial.autoLoading = YES;
```

* Check status if ad is ready to show. Show ad if it is ready.

```objectivec
if (self.interstitial.isReady) {
   [self.interstitial showFromViewController:self animated:YES];
};
```

* Disable auto loading mode. After that you should `loadAd` load next ad by yourself whenever you need it.
 
```objectivec
self.interstitial.autoLoading = NO;
```

* Do not load video without wi-fi. Set NO by default
 
```objectivec
self.interstitial.doNotLoadVideoWithoutWiFi = YES;
```
* Integration example:

```objectivec
#import "LoopMeInterstitial.h"

/* ... */  

@property (nonatomic, strong) LoopMeInterstitial *interstitial;

/* ... */

self.interstitial = [LoopMeInterstitial interstitialWithAppKey:YOUR_APPKEY delegate:self];

/* ... */

[self.interstitial loadAd];

/* ... */

[self.interstitial showFromViewController:self];

```
 * It is recommended to implement `LoopMeInterstitialDelegate` in order to receive notifications during the loading/displaying ad processes, that you can use to trigger subsequent in-app events:
   * `-loopMeInterstitialDidLoadAd`: triggered when interstitial has been loaded the ad content
   * `-loopMeInterstitial: didFailToLoadAdWithError:`: triggered when interstitial failed to load the ad content
   * `-loopMeInterstitialVideoDidReachEnd`: triggered when interstitial video ad has been completely watched
   * `-loopMeInterstitialWillAppear`: triggered when interstitial ad will appear on the screen
   * `-loopMeInterstitialDidAppear:`: triggered when interstitial ad did appear on the screen
   * `-loopMeInterstitialWillDisappear`: triggered when interstitial ad will disappear from the screen
   * `-loopMeInterstitialDidDisappear`: triggered when interstitial ad did disappear from the screen
   * `-loopMeInterstitialDidReceiveTap`: triggered when interstitial ad was tapped