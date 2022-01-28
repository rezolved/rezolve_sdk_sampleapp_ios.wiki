In order to present information about user's activities throughout the app, you will need to use the **Activity Manager**. It provides insights on purchase history, shipping method, delivery address, total product pricing, and other useful details. Your search criteria depends entirely on providing a Date object, so you can get history items based on specific timeframes.

## User Activity Manager

The following features are available:
- Get all available orders.
- Get transaction history items for a time period.
- Get transaction history items with the provided identifier.
- Post a history item.

> :information_source: All SDK related Managers like **userActivityManager** are already initialised for the developer. 

## Get orders from server

To fetch the list of orders from the server, call the **getOrders** function.

- Parameters:
    - **date**: Optional date. Defaults to the date/time the method is called.
    - **completionHandler**: A closure to be called when the task is completed.

Result will be an array of `HistoryTransactionDetails` in case of success, or an error if it failed.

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

Description of the fields for the **HistoryTransactionDetails** model:

- Parameters:
    - **timestamp**: Order placement timestamp.
    - **status**: Order's status.
    - **shippingMethod**: Order's shipping method.
    - **shippingAddress**: Order's shipping address. _***Optional**_
    - **storeDetails**: Order's store details. _***Optional**_
    - **price**: Order's price.
    - **phone**: Client's phone.
    - **paymentMethod**: Payment method used at order placement.
    - **partnerId**: Partner's Id.
    - **orderId**: Order's id.
    - **merchantPhone**: Merchant's phone.
    - **merchantName**: Merchant's name.
    - **merchantId**: Merchant's id.
    - **merchantEmail**: Merchant's email.
    - **lastName**: Client's last name. _***Optional**_
    - **merchantId**: Products being part of an order.
    - **location**: Optional order placement location. _***Optional**_
    - **firstName**: Client's first name. _***Optional**_
    - **email**: Client's email. _***Optional**_
    - **billingAddress**: Client's billing address. _***Optional**_
    - **additionalAttributes**: Additional details. _***Optional**_


## Get transaction history items for a time period

To fetch a list of historical transactions from the server, call the **getHistoryItems** function.

- Parameters:
    - **from**: Optional initial date.
    - **to**: Optional end date.
    - **completionHandler**: A closure to be called when the task is completed.

Result will be an array of `HistoryItem` in case of success, or an error if it failed.

```swift
rezolveSession?.userActivityManager.getHistoryItems() { (result: Result<[HistoryItem], RezolveError>) in
    switch result {
    case .success(let orders):
        {
            orders.forEach {
                // Information
                let id = $0.id
                let catalogName = $0.catalogName
                let productName = $0.productName
                let merchantName = $0.merchantName
                let type = $0.type
                let partnerId = $0.partnerId
                let merchantId = $0.merchantId
                let entityId = $0.entityId
                let catalogId = $0.catalogId
                let productId = $0.productId
                let location = $0.location
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```

Description of the fields for the **HistoryItem** model:

- Parameters:
    - **id**: The history item identifier.
    - **catalogName**: The catalog name. _***Optional**_
    - **productName**: The product name. _***Optional**_
    - **merchantName**: The merchant name.
    - **type**: The type.
    - **partnerId**: The partner identifier.
    - **merchantId**: The merchant identifier.
    - **entityId**: The entity identifier. _***Optional**_
    - **catalogId**: The catalog identifier.
    - **productId**: The product identifier. _***Optional**_
    - **location**: The location.

## Get transaction history items with the provided identifier

To fetch a list of historical transactions from the server, call the **getHistoryItems** function.

- Parameters:
    - **id**: The scan identifier.
    - **completionHandler**: A closure to be called when the task is completed.

Result will be an array of `HistoryItem` in case of success, or an error if it failed.

```swift
rezolveSession?.userActivityManager.getHistoryItems() { (result: Result<[HistoryItem], RezolveError>) in
    switch result {
    case .success(let orders):
        {
            orders.forEach {
                // Information
                let id = $0.id
                let catalogName = $0.catalogName
                let productName = $0.productName
                let merchantName = $0.merchantName
                let type = $0.type
                let partnerId = $0.partnerId
                let merchantId = $0.merchantId
                let entityId = $0.entityId
                let catalogId = $0.catalogId
                let productId = $0.productId
                let location = $0.location
            }
        }

    case .failure(let error):
        // Error handling
    }
})
```

Description of the fields for the **HistoryItem** model:

- Parameters:
    - **id**: The history item identifier.
    - **catalogName**: The catalog name. _***Optional**_
    - **productName**: The product name. _***Optional**_
    - **merchantName**: The merchant name.
    - **type**: The type.
    - **partnerId**: The partner identifier.
    - **merchantId**: The merchant identifier.
    - **entityId**: The entity identifier. _***Optional**_
    - **catalogId**: The catalog identifier.
    - **productId**: The product identifier. _***Optional**_
    - **location**: The location.

## Post a history item

To post a history item to server, call the **postHistoryItem** function.

- Parameters:
    - **historyItem**: The history item to be posted.
    - **completionHandler**: A closure to be called when the task is completed.

Result will be an array of `HistoryItem` in case of success, or an error if it failed.

```swift
let historyItem = HistoryItem(...)

rezolveSession?.userActivityManager.postHistoryItem(historyItem) { (result: Result<HistoryItem, RezolveError>) in
    switch result {
    case .success(let historyItem):
        {
            // Information
            let id = historyItem.id
            let catalogName = historyItem.catalogName
            let productName = historyItem.productName
            let merchantName = historyItem.merchantName
            let type = historyItem.type
            let partnerId = historyItem.partnerId
            let merchantId = historyItem.merchantId
            let entityId = historyItem.entityId
            let catalogId = historyItem.catalogId
            let productId = historyItem.productId
            let location = historyItem.location
        }

    case .failure(let error):
        // Error handling
    }
})
```

Description of the fields for the **HistoryItem** model:

- Parameters:
    - **id**: The history item identifier.
    - **catalogName**: The catalog name. _***Optional**_
    - **productName**: The product name. _***Optional**_
    - **merchantName**: The merchant name.
    - **type**: The type.
    - **partnerId**: The partner identifier.
    - **merchantId**: The merchant identifier.
    - **entityId**: The entity identifier. _***Optional**_
    - **catalogId**: The catalog identifier.
    - **productId**: The product identifier. _***Optional**_
    - **location**: The location.