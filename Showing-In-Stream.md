**PRELOADED VIDEO**  / **EXPANDABLE BANNER**
The `LoopMeAdView` class provides facilities to display a custom size ads during natural transition points in your application.

![](https://github.com/loopme/sdk-ios/wiki/images/adview.gif)

* Firstly you need to import LoopMeAdView.h file in your code.

```objectivec
#import "LoopMeAdView.h"
```

* Add the property of LoopMeAdView type

```objectivec
@property (nonatomic, strong) LoopMeAdView *adView;
```

* Initialise the LoopMe AdView using the unique appKey you received when registering your app via the [LoopMe Dashboard](https://app.loopme.com/). 

For testing purposes you can use next app keys: 
- Image banner ad 300x250 - c86c5dc282 
- Expandable banner 320x50 - 15ddef01d6
  
**IMPORTANT**:
- for expandable banner use `kLoopMeExpandableBannerSize` constant (320, 50);

```objectivec
CGRect adFrame = kLoopMeExpandableBannerSize;
```

- for mpu banner use `kLoopMeMPUBannerSize` constant (300, 250);

```objectivec
CGRect adFrame = kLoopMeMPUBannerSize;
```

```objectivec 
self.adView = [LoopMeAdView adViewWithAppKey:YOUR_APPKEY frame:adFrame delegate:self];
```

* Starts loading ad content process. It is recommended triggering it in advance to have ad ready to be displayed and to be able to display instantly in your application.

```objectivec
[self.adView loadAd];
```

* Add adView as a subview to your view, LoopMeAdView is inherited from UIView class. It is recommended to add adView to your view when the ad content was loaded

```objectivec
- (void)loopMeAdViewDidLoadAd:(LoopMeAdView *)adView {
    [yourView addSubview:adView];
}
```

* Sometimes there is a necessity to pause/resume the ad's activity during natural transitions between your views or view controllers. You can use this method to manage ad visibility

```objectivec
 - (void)setAdVisible:(BOOL)visible; 
 ```

* Do not load videofile without wi-fi. Set NO by default
 
```objectivec
self.interstitial.doNotLoadVideoWithoutWiFi = YES;
```

**Displaying in scrollable content**

**IMPORTANT**: if adView will be added to scrollable content, you should pass instance of your scrollView (f.e tableView) when initialise adView, to let it manage ad content activity (f.e pause/resumes video when ad visibility changes)

```objectivec
self.adView = [LoopMeAdView adViewWithAppKey:YOUR_APPKEY frame:adFrame scrollView:tableView delegate:self];
```

* Enabling minimized mode. Represents copy of original ad added on top of `UIWindow`'s right-bottom corner. Minimised ad appears/disappears on the screen during scrolling when visibility of original ad is changed
<details>
 <summary>Example</summary>
 ![](https://github.com/loopme/sdk-ios/wiki/images/minimized.gif)
</details>

```objectivec
self.adView.minimizedModeEnabled = YES;
```

* Also you should let adView know when scrolling happens

```objectivec
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    [self.adView updateAdVisibilityInScrollView];
}
```

```objectivec
#import "LoopMeAdView.h"

/* ... */  

@property (nonatomic, strong) LoopMeAdView *adView;

/* ... */  

CGRect adFrame = CGRectMake(0, 0, 300, 250);
self.adView = [LoopMeAdView adViewWithAppKey:YOUR_APPKEY frame:adFrame delegate:self];

/* ... */

[self.adView loadAd];

/* ... */

- (void)loopMeAdViewDidLoadAd:(LoopMeAdView *)adView {
    [yourView addSubview:adView];
}
```
   
* It is recommended to implement `LoopMeAdViewDelegate` in order to receive notifications during the loading/displaying ad processes, that you can use to trigger subsequent in-app events:
   * `-loopMeAdViewDidLoadAd`: triggered when adView has been loaded the ad content
   * `-loopMeAdView: didFailToLoadAdWithError:`: triggered when adView failed to load the ad content
   * `-loopMeAdViewVideoDidReachEnd`: triggered when adView video ad has been completely watched
   * `-loopMeAdViewDidReceiveTap`: triggered when adView ad was tapped
   * `-loopMeAdViewDidExpire`:  triggered when the adView's loaded ad content is expired
   * `-loopMeAdViewWillLeaveApplication`: triggered when your application is about to go to the background, initiated by the SDK
   * `-loopMeAdViewWillDisappear`: triggered when the adView will disappear from the screen
   * `-loopMeAdViewWillAppear`: triggered when the adView did disappear from the screen