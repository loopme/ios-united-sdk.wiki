An appKey is required to use the `loopme-ios-sdk`. This is a unique identifier connecting a certain ad spot in your application with LoopMe ad network. After registering in [LoopMe Dashboard Tool](https://app.loopme.com) you can create multiple personal appkeys to call ads from your application. Typically they look like this **e18c19fa43** but for checking if your integration is OK, it is recommended to use special test appkeys: 
**test_interstitial_p** - this one always has a portrait fullscreen ad. You can see the appropriate test appkeys in instructions to every type of integration.

iOS SDK will raise size of your application on 300KB.

Requires `Xcode 7` or higher, `iOS 10.0` and above. Built using `ARC`.