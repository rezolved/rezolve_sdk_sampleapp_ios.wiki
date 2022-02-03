A necessary feature for any online shopping platform is management of the user's payment methods and their preferred delivery addresses.  Payment cards are the default payment method supported by **Rezolve Inside™ SDK**.


# Managing Payment methods
All payment method management is handled by the `rezolveSession`'s `walletManager` in the form of `PaymentCard` instances. A reminder, just like all other managers the `walletManager` is already initialised for the developer.

In order to **add a payment** method to the user's payment methods, proceed by calling `walletManager`'s `create`, providing the payment method in the `PaymentCard ` format as a parameter.

```swift
let cardToSave = PaymentCard()
rezolveSession?.walletManager.create(paymentCard: cardToSave, completionHandler: { [weak self] (result: Result<PaymentCard, RezolveError>) in
   switch result {
      case .success(let card):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```

In order to **get a list of user's payment methods**, proceed by calling `walletManager`'s `getAll`.

```swift
rezolveSession?.walletManager.getAll(completionHandler: { [weak self] (result: Result<[PaymentCard], RezolveError>) in
   switch result {
      case .success(let cards):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```

In order to **get a specific payment method**, proceed by calling `walletManager`'s `get`, providing the payment method's `id` as a parameter.

```swift
let cardId = "1"
rezolveSession?.walletManager.get(id: cardId, completionHandler: { [weak self] (result: Result<PaymentCard, RezolveError>) in
   switch result {
      case .success(let card):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```
 
In order to **update a specific payment method**, proceed by calling `walletManager`'s `update`, providing the updated payment method in the `PaymentCard ` format as a parameter.

```swift
let cardToUpdate = PaymentCard()
rezolveSession?.walletManager.update(paymentCard: cardToUpdate, completionHandler: { [weak self] (result: Result<PaymentCard, RezolveError>) in
   switch result {
      case .success(let card):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```

In order to **delete a specific payment method**, proceed by calling `walletManager`'s `update`, providing the payment method to delete in the `PaymentCard ` format as a parameter.

```swift
let cardToDelete = PaymentCard()
rezolveSession?.walletManager.delete(paymentCard: cardToDelete, completionHandler: { [weak self] (result: Result<Void, RezolveError>) in
   switch result {
      case .success():
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```

# Managing Delivery addresses
