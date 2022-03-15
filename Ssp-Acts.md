Getting and posting of acts is handled by `rezolveSession`'s `sspActManager` in the form of `SspAct` instances. A reminder, just like all other managers the `sspActManager` is already initialised for the developer.

Acts, save for historic items which will be covered at the end of this page, cannot be fetched in bulk. In order to get an act, proceed by calling `sspActManager`'s `getAct` method. Required parameters are the act's id and an optional parameter describing the act's image width. If no image exists this parameter is ignored by the developer.

```swift
rezolveSession?.sspActManager.getAct(actId: actId, completionHandler: { [weak self] (result: Result<SspAct, RezolveError>) in
   switch result {
      case .success(let act):
         // Handle success

         // Basic information         
         let scanId = act.scanId
         let id = act.id
         let dateCreated = act.dateCreated
         let dateUpdated = act.dateUpdated
         let status = act.status
         let name = act.name
         let shortDescription = act.shortDescription
         let longDescription = act.longDescription
         let merchantId = act.merchantId
         let ownerId = act.ownerId
         let images = act.images
         let questions = act.questions

         // Is buy act.
         let isBuy = act.isBuy

         // Is information act.
         let isInformationPage = act.isInformationPage

         // Act custom URL (used to resolve product/category using TriggerManager.resolve(url:)).
         let customUrl = act.customUrl

         // Form builder data. If an act is displayed through custom elements those elements will be available here.
         let pageBuildingBlocks: [PageElement]?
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

In order to fetch historical act submissions by the user proceed by calling `sspActManager`'s `submittedActs` method, while providing the entity id as a parameter. The request will return a `SspActSubmissionBundle` instance, while the submitted acts are the `data` property of this object.

Please note that answers in the act data are in `SspSubmissionAnswer` format. Meaning the text of the question is unavailable until the developer fetches the act. To get the question texts, the developer has to call the above-mentioned `getAct` with an adequate act id.

```swift
rezolveSession?.sspActManager.submittedActs(entityId: entityId, completionHandler: { [weak self] (result: Result< SspActSubmissionBundle, RezolveError>) in
   switch result {
      case .success(let bundle):
         let submittedActs = bundle.data
         // Handle success
         submittedActs.forEach {
                // User information
                let userId = $0.userId
                let entityId = $0.entityId
                let userName = $0.userName
                let personTitle = $0.personTitle
                let firstName = $0.firstName
                let lastName = $0.lastName
                let email = $0.email
                let phone = $0.phone

                // Submitted act information
                let scanId = $0.scanId
                let latitude = $0.latitude
                let longitude = $0.longitude
                let answers = $0.answers
                let actName = $0.actName
                let hasCoupons = $0.hasCoupons
            }
      }
    case .failure(let error):
        // Error handling
    }
})
```
