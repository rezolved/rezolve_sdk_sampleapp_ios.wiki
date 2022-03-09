A necessary feature for any online shopping platform is management of the user's payment methods and their preferred delivery addresses.  Payment cards are the default payment method supported by **Rezolve Inside™ SDK**.


## Managing Payment methods
All payment method management is handled by the `rezolveSession`'s `walletManager` in the form of `PaymentCard` instances. A reminder, just like all other managers the `walletManager` is already initialised for the developer.

In order to **add a payment method** to the user's payment methods, proceed by calling `walletManager`'s `create`, providing the payment method in the `PaymentCard` format as a parameter. `Address` must be created and its id must be assigned to `PaymentCard` before creating.

```swift
rezolveSession?.walletManager.create(paymentCard: cardToSave, completionHandler: { [weak self] (result: Result<PaymentCard, Error>) in
   switch result {
      case .success(let card):
         // Handle success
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
 
In order to **update a specific payment method**, proceed by calling `walletManager`'s `update`, providing the updated payment method in the `PaymentCard` format as a parameter.

```swift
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

In order to **delete a specific payment method**, proceed by calling `walletManager`'s `delete`, providing the payment method to delete in the `PaymentCard` format as a parameter.

```swift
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

## Managing Delivery addresses

All address management is handled by the `rezolveSession`'s `addressbookManager` in the form of `Address` instances. A reminder, just like all other managers the `addressbookManager` is already initialised for the developer.

In order to **add a user address** to the user's address book, proceed by calling `addressbookManager`'s `create`, providing the address in the `Address` format as a parameter.

```swift
rezolveSession?.addressbookManager.create(address: address, completionHandler: { [weak self] (result: Result< Address, RezolveError>) in
   switch result {
      case .success(let address):
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```

In order to **get a list of user's addresses**, proceed by calling `addressbookManager`'s `getAll`.

```swift
rezolveSession?.addressbookManager.getAll(completionHandler: { [weak self] (result: Result<[Address], RezolveError>) in
   switch result {
      case .success(let addresses):
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```

In order to **get a specific address**, proceed by calling `addressbookManager`'s `get`, providing the address's `id` as a parameter.

```swift
let addressId = "42"
rezolveSession?.addressbookManager.get(id: addressId, completionHandler: { [weak self] (result: Result<Address, RezolveError>) in
   switch result {
      case .success(let address):
         // Handle success
      }
    case .failure(let error):
        // Error handling
    }
})
```
 
In order to **update a specific address**, proceed by calling `addressbookManager`'s `update`, providing the updated address in the `Address` format as a parameter.

```swift
rezolveSession?.addressbookManager.update(address: addressToUpdate, completionHandler: { [weak self] (result: Result<Address, RezolveError>) in
   switch result {
      case .success(let address):
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```

In order to **delete an address**, proceed by calling `addressbookManager`'s `delete`, providing the address to delete in the `Address` format as a parameter.

*Warning*: Address should not be used by credit card at the time of deleting

```swift
rezolveSession?.addressbookManager.delete(address: addressToDelete, completionHandler: { [weak self] (result: Result<Void, RezolveError>) in
   switch result {
      case .success():
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```

## Managing Phone numbers

All phone number management is handled by the `rezolveSession`'s `phonebookManager` in the form of `Phone` instances. A reminder, just like all other managers the `phonebookManager` is already initialised for the developer.

In order to **add a phone number** to the user's phone book, proceed by calling `phonebookManager`'s `create`, providing the address in the `Phone` format as a parameter.

```swift
rezolveSession?.phonebookManager.create(phoneToCreate: phone, completionHandler: { [weak self] (result: Result<Phone, RezolveError>) in
   switch result {
      case .success(let phone):
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```

In order to **get a list of user's phone numbers**, proceed by calling `phonebookManager`'s `getAll`.

```swift
rezolveSession?.phonebookManager.getAll(completionHandler: { [weak self] (result: Result<[Phone], RezolveError>) in
   switch result {
      case .success(let phoneNumbers):
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```
 
In order to **update a specific phone number**, proceed by calling `phonebookManager`'s `update`, providing the updated phone number in the `Phone` format as a parameter.

```swift
rezolveSession?.phonebookManager.update(phone: phoneToUpdate, completionHandler: { [weak self] (result: Result<Phone, RezolveError>) in
   switch result {
      case .success(let phone):
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```

In order to **delete a phone number**, proceed by calling `phonebookManager`'s `delete`, providing the phone number to delete in the `Phone` format as a parameter.

```swift
rezolveSession?.phonebookManager.delete(phone: phoneToDelete, completionHandler: { [weak self] (result: Result<Void, RezolveError>) in
   switch result {
      case .success():
         // Handle success
    case .failure(let error):
        // Error handling
    }
})
```