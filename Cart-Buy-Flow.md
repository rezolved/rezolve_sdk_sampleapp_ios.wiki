## Add Product to the Cart

Call `CheckoutManagerV2.addProductToCart` to add the **Product** to **Cart**.

```swift
let sampleCheckoutProduct = createCheckoutProductWithVariant(product: product)
let sampleMerchantID = "12"

rezolveSession?.cartManager.createCartWithProduct(sampleCheckoutProduct, merchantId: sampleMerchantID) { (result: Result<CartDetails, RezolveError>) in
    switch result {
    case .success(let cart):
        {
            print(cart.id)
            print(cart.merchantId)

            // ...
        }

    case .failure(let error):
        // Handle error gracefully
    }
})
```

## Available Payment & Shipping options

Call `paymentOptionManager` to get **Payment & Shipping** options for the current **Merchant**. This tutorial assumes the consumer has chosen a form of **Credit Card** payment, and that the **Product** will be delivered to an **Address**.

> :information_source: You must repeat this SDK method if the user alters the product **Variant (size, colour, etc)**, changes Product **Quantity**, changes **Shipping** choice, or changes **Payment** option.

```swift
let sampleMerchantID = "12"
let sampleCartID = "1"

rezolveSession?.paymentOptionManager.getPaymentOptionsForCartWith(merchantId: sampleMerchantID, cartId: sampleCartID) { (result: Result<[PaymentOption], RezolveError>) in
    switch result {
    case .success(let options):
        {
            // For this example we will assume that the user chooses the first option. Instead, we should display all available options and provide the ability to choose from a User Interface.
            let paymentMethod  = options.first?.supportedPaymentMethods.first
            let shippingMethod = options.first?.supportedShippingMethods.first
        }

    case .failure(let error):
        // Error handling
    }
})
```

## Showing Payment Card choices

Use `walletManager.getAll` to list the available card choices. If the consumer wishes to buy, they will select a payment card to use, and provide confirmation of ordering intent.

We recommend using a "Slide to Buy" button to confirm purchase intent, while preserving the maximum ease of use.

```swift
rezolveSession?.walletManager.getAll { (result: Result<[PaymentCard], RezolveError>) in
    // Handle payment cards
}
```

## Creating a Checkout Bundle & Order

Once you have **Product** information, create a `CheckoutProduct` object. Then call the SDK's `CheckoutManagerV2.checkoutProduct` method to create an **Order** and get **Totals**. The response **Order** object includes an **Order ID**, **Order Total**, and **Price** breakdowns.

```swift
let sampleCartCheckoutBundle = CheckoutBundle(
    cartId: cartId,
    shippingMethod: deliveryMethod,
    merchantId: merchantId,
    optionId: optionId,
    paymentMethod: paymentMethod,
    paymentRequest: nil,
    phoneId: phoneId,
    location: userLocation
)

rezolveSession?.checkoutManager.checkout(bundle: sampleCartCheckoutBundle) { (result: Result<Price, Error>) in
    switch result {
    case .success(let order):
        {
            print(order.id)
            print(order.finalPrice)

            // ...
        }

    case .failure(let error):
        // Error handling
    }
})
```

## Finalising the Order & Buying

When the user confirms intent, pass the **Credit Card** choice and the entered **CVV** value to the `createPaymentRequest` method. This creates an encrypted `paymentRequest` object needed for **Checkout**.

In this tutorial, we assume the user has chosen **Credit Card** payment. Note that `paymentRequest` is actually optional here, and can be `null`. To determine if it's needed, please check selected `SupportedPaymentMethod`'s type.

Pass a `paymentRequest` object, `checkoutBundleV2` object, the `orderId`, and an interface or callback to the `buyProduct` method. The success response will an `OrderSummary` object. Note that this does not mean the order was confirmed, only that the request was successfully received.

```swift
let paymentCard = // RezolveSDK.PaymentCard
let cardCVV = "000" // Card CVV

let sampleCartCheckoutBundle = CheckoutBundle(
    cartId: cartId,
    shippingMethod: deliveryMethod,
    merchantId: merchantId,
    optionId: optionId,
    paymentMethod: paymentMethod,
    paymentRequest: PaymentRequest(paymentCard: paymentCard, cvv: cardCVV),
    phoneId: phoneId,
    location: userLocation
)

rezolveSession?.checkoutManager.buy(bundle: sampleCartCheckoutBundle) { (result: Result<CheckoutOrder, RezolveError>) in
    switch result {
    case .success(let order):
        {
            print(order.id)
            print(order.partnerId)
            print(order.partnerName)

            // ...
        }

    case .failure(let error):
        // Error handling
    }
})
```