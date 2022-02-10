The creation of a customer profile is handled automatically for the developer when the customer logs in, assuming a profile needed to be created.

The developer can only fetch and update a Customer's profile. These actions are handled by `rezolveSession`'s `customerProfileManager` in the form of `CustomerProfile` instances. A reminder, just like all other managers the `customerProfileManager` is already initialised for the developer.

In order to get a logged in customer's profile, proceed by calling `customerProfileManager`'s `get` method. The only required parameter is the `completionHandler` block, since the user is already logged in.

```swift
rezolveSession?.customerProfileManager.get(completionHandler:  { [weak self] (result: Result<CustomerProfile, RezolveError>) in
                        switch result {
                        case .success(let profile):
                           // Handle success
                        case .failure(let error):
                           // Error handling
                        }
})
```

In order to update a logged in customer's profile, proceed by calling `customerProfileManager`'s `update` method, providing the updated profile in the `CustomerProfile` format as a parameter. Please note that this procedure should be performed after a customer's first login after creating a profile.

```swift
rezolveSession?.customerProfileManagerupdate(customerProfile: CustomerProfile, completionHandler:  { [weak self] (result: Result<CustomerProfile, RezolveError>) in
                        switch result {
                        case .success(let profile):
                           // Handle success
                        case .failure(let error):
                           // Error handling
                        }
})
```

The developer also has the option of updating the customer's Marketing Authorization. To do this proceed by calling `customerProfileManager`'s `update` method, providing the updated Marketing Authorization in the `Bool?` format as a parameter.

```swift
rezolveSession?.customerProfileManagerupdate(useMarketingAuthorization: Bool, completionHandler:  { [weak self] (result: Result<Bool?, RezolveError>) in
                        switch result {
                        case .success(let marketingAuthorizationStatus):
                           // Handle success
                        case .failure(let error):
                           // Error handling
                        }
})
```
