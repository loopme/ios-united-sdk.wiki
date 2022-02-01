After four years of preparation and debate the GDPR was finally approved by the EU Parliament on 14 April 2016. Enforcement date: 25 May 2018 - at which time those organizations in non-compliance may face heavy fines. 

The EU General Data Protection Regulation (GDPR) replaces the Data Protection Directive 95/46/EC and was designed to harmonize data privacy laws across Europe, to protect and empower all EU citizens data privacy and to reshape the way organizations across the region approach data privacy. [Read more](https://www.eugdpr.org/)

The `LoopMeGDPRTools` class provides facilities for managing user consent. 

LoopMe SDK supports 3 cases of managing consents:
 1. If your application already has the **Consent Management Platform (CMP) (Consent Framework)** implemented, **LoopMe SDK** will automatically get consent string from the default storage.
 2. You have no CMP implemented, **LoopMe SDK** shows GDPR consent pop-up to ask user for the consent for the first time. <br> We recomend you to show GDPR window right after main screen loaded. Call `showGDPRWindowFromViewController` method from `LoopMeGDPRTools` 

```objectivec
[[LoopMeGDPRTools sharedInstance] showGDPRWindowFromViewController: self];
```

```swift
LoopMeGDPRTools.sharedInstance().showGDPRWindow(from: self)
```
 3. You manage users consent with your custom solution different from **GDPR Consent Framework**, then you can pass user consent by setting `true`, `false` or `string` value.<br>
To do it call `setCustomUserConsent:`

```objectivec
[[LoopMeGDPRTools sharedInstance] setCustomUserConsent: true];
```

```objectivec
    [LoopMeGDPRTools sharedInstance].userConsentString = @"true";
```

```swift
LoopMeGDPRTools.sharedInstance().setCustomUserConsent(true)
```

```swift
LoopMeGDPRTools.sharedInstance().userConsentString = "true"
```


