Click and Collect enables users to select products online, and pick them up in-store. The consumer may either pay online, or pay in-store. The Click and Collect flow is no different from in the Cart Buy or Instant Buy examples, it is only the user-chosen values that change.

> :information_source: Please note that your Resolve Commerce Engine must have Pick Up In Store enabled under the Advanced menu, for this option to apply.

## Choices returned by PaymentOptionManager

When you call `PaymentOptionManager.getProductOptions`, it returns a list of your **Payment** and **Shipment** options.

```swift
let sampleCheckoutProduct = createCheckoutProductWithVariant(product: product)
let sampleMerchantID = "12"

rezolveSession?.paymentOptionManager.getPaymentOptionFor(checkoutProduct: sampleCheckoutProduct, merchantId: sampleMerchantID) { (result: Result<PaymentOption, RezolveError>) in
    switch result {
    case .success(let option):
        {
            // For this example we will assume that the user chooses the first option. Instead, we should display all available options and provide the ability to choose from a User Interface.
            let paymentMethod  = option.supportedPaymentMethods.first!
            let shippingMethod = option.supportedDeliveryMethods.first!
        }

    case .failure(let error):
        // Error handling
    }
})
```

## Creating the Delivery Unit/Delivery Method

`DeliveryMethod` has no need of an id for the object creation, so an empty `String` used to feel the `addressId` present in the constructor. See the `extension_attributes` node for this store id.

```swift
"extension_attributes": [ { "value": "2", "code": "pickup_store" } ]
```

Create the DeliveryMethod as follows:

```swift
// Standard Shipping example
let deliveryMethod = CheckoutShippingMethod(type: "flatrate", addressId: address.id)

// Click & Collect example
let deliveryMethod = CheckoutShippingMethod(type: "storepickup", pickupStore: store.pickupStore)
```

`DeliveryMethod` is then passed to create the `CheckoutBundleV2`, which is used to get totals before purchasing the product.