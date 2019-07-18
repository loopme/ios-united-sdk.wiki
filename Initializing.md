Before start using `LoopMeSDK` you have to initialiaze it. 

* Import `LoopMeSDK.h` in your **first** `ViewController`.

```objectivec
#import "LoopMeSDK.h"
```

* Call `initSDKFromRootViewController:completionBlock :` to initialize SDK. 

```objectivec

[[LoopMeSDK shared] initSDKFromRootViewController:self completionBlock:^(BOOL success, NSError *error) {
    if (!success) {
        NSLog(@"%@", error);
    }
}];

```

* You can configure `LoopMeSDK` by passing `LoopMeSDKConfiguration` object into `initSDKFromRootViewController:sdkConfiguration:completionBlock:`.


* Do not load video without wi-fi. Set NO by default
 
```objectivec
LoopMeSDKConfiguration *configuration = [LoopMeSDKConfiguration new];
configuration.doNotLoadVideoWithoutWiFi = YES;
```

* Get SDK initialization state

If you want to know LoopMe sdk's current intialization state check `LoopMeSDK.shared.isReady` property.