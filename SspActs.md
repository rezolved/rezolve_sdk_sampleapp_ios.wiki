Getting and posting of acts is handled by `rezolveSession`'s `sspActManager` in the form of `SspAct` instances. A reminder, just like all other managers the `sspActManager` is already initialised for the developer.

Acts, save for historic items which will be covered at the end of this page, cannot be fetched in bulk. In order to get an act, proceed by calling `sspActManager`'s `getAct` method. Required parameters are the act's id and an optional parameter describing the act's image width. If no image exists this parameter is ignored by the developer.

```swift
rezolveSession?.sspActManager.getAct(actId: actId, completionHandler: { [weak self] (result: Result<SspAct, RezolveError>) in
   switch result {
      case .success(let act):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```

In order to post an act proceed by calling `sspActManager`'s `submitAct` method, providing the act's id and act data in `SspActSubmission` format as parameters. Please note that any answers to relevant act questions are a part of the act data in `SspSubmissionAnswer` format.

```swift
rezolveSession?.sspActManager.submitAct(actId: actId, actSubmission: sspActSubmission, completionHandler: { [weak self] (result: Result< SspActSubmission, RezolveError>) in
   switch result {
      case .success(let actSubmission):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```

In order to fetch historical act submissions by the user proceed by calling `sspActManager`'s `submittedActs` method, providing the entity id as a parameter. The request will return a `SspActSubmissionBundle` instance, while the submitted acts are the `data` property of this object. Please note that any question answers are a part of the act data in `SspSubmissionAnswer` format, meaning the text of the question is unavailable until the developer fetches the act. To get the question texts, the developer has to call the above-mentioned `getAct` with an adequate act id.

```swift
rezolveSession?.sspActManager.submittedActs(entityId: entityId, completionHandler: { [weak self] (result: Result< SspActSubmissionBundle, RezolveError>) in
   switch result {
      case .success(let response):
         let submittedActs = response.data
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```
