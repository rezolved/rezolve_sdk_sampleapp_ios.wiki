Wondering how to get information about your users activities? The User Activity Manager is your answer. It provides information about the historical transactions that the user has performed. The User Activity will display user activities based on your filter criteria (whether it be date, the scan identifier)

## User Activity Manager

Manager offers the following features:

- Get orders from server.
- Get transaction history from server.
- Get transaction history with the provided identifier.
- Post a history item to server.

All SDK related Managers like **userActivityManager** are already initialised for the developer. 

## Get orders from server

To fetch the list of orders from the server, call the **getOrders** function.

- Parameters:
    - date: Optional date. Defaults to the date/time the method is called.
    - completionHandler: A closure to be called when the task is completed.

Server will provide an array of `HistoryTransaction` in case of success or an error if failed.

```swift
rezolveSession?.userActivityManager.getOrders() { (result: Result<[HistoryTransactionDetails], RezolveError>) in
    switch result {
    case .success(let orders):
        {
            orders.forEach {
                // Order's information
                let status = $0.status
                let shippingMethod = $0.shippingMethod
                let shippingAddress = $0.shippingAddress
                let storeDetails = $0.storeDetails
                let price = $0.price
                let paymentMethod = $0.paymentMethod
                let partnerId = $0.partnerId
                let orderId = $0.orderId
                let location = $0.location
                let items = $0.items

                // Merchant's information
                let merchantPhone = $0.merchantPhone
                let merchantName = $0.merchantName
                let merchantId = $0.merchantId
                let merchantEmail = $0.merchantEmail
                let merchantPhone = $0.merchantPhone
                let merchantName = $0.merchantName

                // Client's information
                let firstName = $0.firstName
                let lastName = $0.lastName
                let phone = $0.phone
                let email = $0.email
                let billingAddress = $0.billingAddress

                // Extra information
                let additionalAttributes = $0.additionalAttributes
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```