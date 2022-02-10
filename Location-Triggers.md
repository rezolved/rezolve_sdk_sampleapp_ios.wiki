One of the most powerful tools you can take advantage of with **Rezolve Inside™ SDK** is **Location Triggers**. It keeps a reference of the user's location, and through a decision making mechanism it sends unobtrusive **Push Notifications** at the right time, thus enticing customers into an action when it is deemed proper.

## Initialising
The entry point of **Location Triggers** is run once, in order to inform the backend about the user's essential information.

```swift
let checkInPayload = RXPCheckIn(
    applicationId: APP_BUNDLE,
    version: APP_VERSION,
    os: "IOS",
    pushToken: APP_PUSH_TOKEN,
    pushTokenType: tokenType,
    apiKey: REZOLVE_API_KEY
)
rezolveSession?.rxpManager.requestCheckIn(checkInPayload: checkInPayload, completionHandler: { (result: Result<RXPCheckInSuccess, RezolveError>) in
    switch result {
    case .success(let success):
        print("[RXP] Access token success -> \(success.sessionAccessToken)")
    case .failure(let error):
        // Error handling
    }
})
```

> :information_source: The `pushTokenType` can be either `"APN_DEBUG"` or `"APN_RELEASE"`. This decision is based on whether you are running the application in Xcode's debugging mode, or from the AppStore/TestFlight.

## Getting available Interest Tags
With the current user already in `check-in` state, as seen in the previous section, we can now fetch the state of the user's **Interest Tags**. An array of `RXPTag` models will be provided as a response to this request, indicating the following parameters for each item:

- `tagId` A unique identifier for this item
- `name` Descriptive name of the Interest Tag
- `state` Indicates whether the Tag is `"UNDEFINED"`, `"ENABLED"` or `"DISABLED"` for this user

```swift
rezolveSession?.rxpManager.getAllTags(completionHandler: { (result: Result<[RXPTag], RezolveError>) in
    switch result {
    case .success(let models):
        print("[RXP] Tags success -> \(models)")
    case .failure(let error):
        // Error handling
    }
})
```

## Updating Interest Tags
The defining step that subscribes your audience into your established **Location Triggers** is updating the user's chosen **Interest Tags**, as seen on the following example:

```swift
let tags = RXPSelectedTagList(tags: [
    RXPSelectedTag(tagId: 1, enabled: true),
    ...
    ...
])
rezolveSession?.rxpManager.updateUserTags(tagsPayload: tags, completionHandler: { (result: Result<[RXPTag], RezolveError>) in
    switch result {
    case .success(let models):
        print("[RXP] Tags update success -> \(models)")
    case .failure(let error):
        // Error handling
    }
})
```

## Invoking Location Tracking
After the user has identified to the backend service, and his/her **Interest Tags** are set, the last step would be to engage **Location Tracking**. Following, is an example of a class that would handle `startMonitoring`, `stopMonitoring` the user's location at will:

```swift
class RezolveLocationService {
    var rezolveSsp: RezolveSsp?
    
    private var nearbyEngagementsManager: NearbyEngagementsManager? {
        return rezolveSsp?.nearbyEngagementsManager
    }
    
    init() {
        // Ask permission to show Push Notifications
    }
    
    func startMonitoring() {
        nearbyEngagementsManager?.startMonitoringForNearbyEngagements()
        nearbyEngagementsManager?.delegate = self
    }
    
    func stopMonitoring() {
        nearbyEngagementsManager?.stopMonitoringForNearbyEngagements()
        nearbyEngagementsManager?.stopUpdatingDistanceFromNearbyEngagements()
        nearbyEngagementsManager?.resetNotificationSuppressData()
        nearbyEngagementsManager?.delegate = nil
    }
}
```

You can initialise this class at the point where the SDK's `rezolveSdk?.createSession` is finished:

```swift
rezolveSsp = rezolveSdk?.createRezolveSsp(callback: {
    // Additional initialisation if needed
})
```

An extension to handle the **Rezolve Location** delegation methods would be as follows:

```swift
extension RezolveLocationService: NearbyEngagementsManagerDelegate {
    func didStartMonitoring(for circularRegions: [CLCircularRegion], coordinate: CLLocationCoordinate2D, radius: Int) {
        // Informs that the SDK has started monitoring regions
    }
    
    func didEnter(circularRegion: GeofenceData) {
        // The user has entered in region with data `circularRegion`
    }
    
    func didExit(circularRegion: GeofenceData) {
        // The user has left region with data `circularRegion`
    }
    
    func didUpdateCurrentDistanceFrom(location: CLLocationCoordinate2D, geofences: [GeofenceData], beacons: [BeaconData]) {
        // The user updated their current distance from regions
    }
    
    func didReceiveInAppNotification(engagement: EngagementNotification) {
        // Whilst Push Notifications are not allowed, this can function as a fallback
    }
    
    func didFail(with error: Error) {
        // Error handling
    }
}
```