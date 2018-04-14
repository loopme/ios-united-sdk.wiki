**360 VIDEO** / **PRELOADED VIDEO** / **RICH MEDIA** / **STATIC IMAGE**  
The `LoopMeInterstitial` class provides the facilities to display a full-screen ad during natural transition points in your application.

![](https://raw.githubusercontent.com/wiki/loopme/sdk-ios/images/interstitial.gif?token=ACxpulApoYzc1X6zUiYPavNHR4VT0w1Oks5a27bqwA%3D%3D)

* Firstly you need to import `LoopMeInterstitial.h` file in your code.

```objective-c
#import "LoopMeInterstitial.h"
```

* Add the property of LoopMeInterstitial type

```objective-c
@property (nonatomic, strong) LoopMeInterstitial *interstitial;
```

* Initialise the LoopMe interstitial ad using the unique appKey you received when registering your app via the [LoopMe Dashboard](https://app.loopme.com). For test purposes you can use test appKeys constants defined in LoopMeInterstitial.h (`TEST_APP_KEY_INTERSTITIAL_PORTRAIT` or `TEST_APP_KEY_INTERSTITIAL_LANDSCAPE`).

```objective-c
self.interstitial = [LoopMeInterstitial interstitialWithAppKey:YOUR_APPKEY preferredAdTypes:LoopMeAdTypeAll delegate:self];
```
* You can filter ads for every ad spot by `preferredAdTypes` parameter. See `LoopMeAdType` enum in `LoopMeAdType.h` file.

* Starts loading ad content process. It is recommended triggering it in advance to have interstitial ad ready and to be able to display instantly in your application.

```objective-c
[self.interstitial loadAd];
```

* Displaying the Interstitial. Can be user-initiated (e.g press on button) or publisher-initiated (e.g. end of game level)

```objective-c
[self.interstitial showFromViewController:self];
```

* Auto loading mode is anabled by default. After fisrt call `loadAd` automatically will be load next video. There is not necessary call `loadAd` again.

```objective-c
self.interstitial.autoLoading = YES;
```

* Check status if ad is ready to show. Show ad if it is ready.

```objective-c
if (self.interstitial.isReady) {
   [self.interstitial showFromViewController:self animated:YES];
};
```

* Disable auto loading mode. After that you should `loadAd` load next ad by yourself whenever you need it.
 
```objective-c
self.interstitial.autoLoading = NO;
```

* Do not load video without wi-fi. Set NO by default
 
```objective-c
self.interstitial.doNotLoadVideoWithoutWiFi = YES;
```
* Integration example:

```objective-c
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