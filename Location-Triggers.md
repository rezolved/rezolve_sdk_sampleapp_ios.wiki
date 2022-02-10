One of the most powerful tools you can take advantage of with **Rezolve Inside™ SDK** is **Location Triggers**. It keeps a reference of the user's location, and through a decision making mechanism it sends unobtrusive **Push Notifications** at the right time, thus enticing customers into an action when it is deemed proper.

## Initialising
The entry point of **Location Triggers** is run once, in order to inform the backend about the user's necessary information.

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
With the current user already in `check-in` state, as seen in the previous section, we can now fetch the state of the user's **Interest Tags**. An array of `RXPTag` models will be provided as a response to this request indicating the following parameters for each item:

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
After the user has identified to the backend service, and his/her **Interest Tags** are set, the last step would be to engage **Location Tracking**.

```swift
let rezolveSsp = rezolveSdk?.createRezolveSsp(callback: {
    // Placeholder for possible actions
})

private var nearbyEngagementsManager: NearbyEngagementsManager? {
    return rezolveSsp?.nearbyEngagementsManager
}
```