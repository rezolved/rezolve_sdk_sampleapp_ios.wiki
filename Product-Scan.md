One of the most engaging features of **Rezolve Inside™ SDK** is transforming plain advertisements into **Shoppable Ads**. The user can now use Rezolve to scan an advertisement that has is enriched with Rezolve's watermark, in order to get presented with one of the following:
- [x] Merchant landing page
- [x] Subcategories
- [x] Promoted Product
- [x] Interactive Act or Promotion
- [x] Website

## Invoking the ScanManager
First, initialise `scanManager`, and enable the scan screen using `session.startVideoScan()`, and capture a watermarked image. Then `scanManager` recognises the encoded product data, and extracts `merchantId`, `catalogId`, and `productId` from the image, automatically calling `getProduct`.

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