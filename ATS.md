Starting in iOS 9.0 and OS X v10.11, a new security feature called App Transport Security (ATS) is available to apps and is enabled by default. It improves the privacy and data integrity of connections between an app and web services by enforcing additional security requirements for HTTP-based networking requests. Specifically, with ATS enabled, HTTP connections must use HTTPS [RFC 2818](https://tools.ietf.org/html/rfc2818). Attempts to connect using insecure HTTP fail. Furthermore, HTTPS requests must use best practices for secure communications.

While Apple does not announces new [ATS deadline](https://developer.apple.com/news/?id=12212016b&1482372961), we recommend you configure your SDK ATS settings at this time as follows:

* Add the following to your app's plist file to allow any insecure connection:

You can do this by two ways either by:
 
1) Editing source code of .plist
```xml
    <key>NSAppTransportSecurity</key>
    <dict>
       <key>NSAllowsArbitraryLoads</key>
       <true/>
    </dict>
```
2) Or adding a new Dictionary entry to your app's .plist file called `NSAppTransportSecurity`. Then add an entry to that dictionary with a key of `NSAllowsArbitraryLoads` and a value of `YES`. Please see the gif bellow. 
![](https://raw.githubusercontent.com/wiki/loopme/sdk-ios/images/ats.gif?token=ACxpumLY_g0HjNUjE2_4IjzLbZQnkejSks5a27lkwA%3D%3D)