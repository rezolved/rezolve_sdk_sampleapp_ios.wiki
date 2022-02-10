One of the most powerful tools you can take advantage of with RezolveSDK, is the Location Triggers. It keeps a reference of the user's location and through a decision making mechanism it sends unobtrusive Push Notifications at the right time, thus enticing customers into an action when it is deemed proper.

## Initialising Location
The entry point of Smart Triggers is run once, in order to inform the backend about the user's necessary information.

```swift
let checkInPayload = RXPCheckIn(
    applicationId: UIApplication.appBundle(),
    version: UIApplication.appVersion(),
    os: "IOS",
    pushToken: pushToken,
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