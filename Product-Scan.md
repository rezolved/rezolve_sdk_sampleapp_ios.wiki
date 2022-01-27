The premise of **Shoppable Ads** is to capture an image scan (usually an advertisement) using the **Scan Manager**, resolve it into a product URL, fetch the product info, and enable purchase via saved account information.

In the **Instant Buy** flow, we purchase the product immediately, without first adding it to the cart.

## Capture image and get product
First, initialise `scanManager`, and enable the scan screen using `session.startVideoScan()`, and capture a watermarked image. The `scanManager` recognises the encoded product data, and extracts `merchantId`, `catalogId`, and `productId` from the image, automatically calling `getProduct`.

```swift
guard let scanManager = rezolveSession?.getScanManager() else {
    return
}

scanManager.productResultDelegate = self
try? scanManager.startVideoScan(scanCameraView: self.view as! ScanCameraView, rectOfInterest: .frame)

extension ViewController: ProductDelegate {

    func onStartRecognizeImage() {
        // Suggestion: Show an interstitial loader
    }

    func onFinishRecognizeImage() {
        // Suggestion: Hide loader
    }

    func onCategoryResult(merchantId: String, category: RezolveCategory) {
        // See "Mall" section "3. If the consumer clicks a subcategory, call `getProductsAndCategories`"
    }

    func onCategoryProductsResult(merchantId: String, category: RezolveCategory, productsPage: PageResult<DisplayProduct>) {
        // See "Mall" section "3. If the consumer clicks a subcategory, call `getProductsAndCategories`"
    }

    func onProductResult(product: Product) {
        // See "Mall" section "4. If the consumer clicks a Product, call `getProduct`"
    }

    func onError(error: String) {
        // Error handling
    }
}
```