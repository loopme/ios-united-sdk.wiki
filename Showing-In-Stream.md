**360 VIDEO** / **PRELOADED VIDEO**  
The `LoopMeAdView` class provides facilities to display a custom size ads during natural transition points in your application.

![](https://github.com/loopme/sdk-ios/wiki/images/adview.gif)

* Firstly you need to import LoopMeAdView.h file in your code.

```objective-c
#import "LoopMeAdView.h"
```

* Add the property of LoopMeAdView type

```objective-c
@property (nonatomic, strong) LoopMeAdView *adView;
```

* Initialise the LoopMe AdView using the unique appKey you received when registering your app via the [LoopMe Dashboard](https://loopme.me). For test purposes you can use test appKeys constants defined in LoopMeAdView.h
(`TEST_APP_KEY_MPU`)   
  
```objective-c 
CGRect adFrame = CGRectMake(0, 0, 300, 250);
self.adView = [LoopMeAdView adViewWithAppKey:YOUR_APPKEY frame:adFrame delegate:self];
```

* Starts loading ad content process. It is recommended triggering it in advance to have ad ready to be displayed and to be able to display instantly in your application.

```objective-c
[self.adView loadAd];
```

* Add adView as a subview to your view, LoopMeAdView is inherited from UIView class. It is recommended to add adView to your view when the ad content was loaded

```objective-c
- (void)loopMeAdViewDidLoadAd:(LoopMeAdView *)adView {
    [yourView addSubview:adView];
}
```

* Sometimes there is a necessity to pause/resume the ad's activity during natural transitions between your views or view controllers. You can use this method to manage ad visibility

```objective-c
 - (void)setAdVisible:(BOOL)visible; 
 ```

* Do not load videofile without wi-fi. Set NO by default
 
```objective-c
self.interstitial.doNotLoadVideoWithoutWiFi = YES;
```

**Displaying in scrollable content**

**IMPORTANT**: if adView will be added to scrollable content, you should pass instance of your scrollView (f.e tableView) when initialise adView, to let it manage ad content activity (f.e pause/resumes video when ad visibility changes)

```objective-c
self.adView = [LoopMeAdView adViewWithAppKey:YOUR_APPKEY frame:adFrame scrollView:tableView delegate:self];
```

* Enabling minimized mode. Represents copy of original ad added on top of `UIWindow`'s right-bottom corner. Minimised ad appears/disappears on the screen during scrolling when visibility of original ad is changed
<details>
 <summary>Example</summary>
 ![](https://github.com/loopme/sdk-ios/wiki/images/minimized.gif)
</details>

```objective-c
self.adView.minimizedModeEnabled = YES;
```

* Also you should let adView know when scrolling happens

```objective-c
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    [self.adView updateAdVisibilityInScrollView];
}
```

```objective-c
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