One of the most engaging features of **Rezolve Inside™ SDK** is transforming plain advertisements into **Shoppable Ads**. The user can now use Rezolve to scan an advertisement that is enriched with Rezolve's watermark, in order to get presented with one of the following:
- [x] Merchant landing page
- [x] Subcategories
- [x] Promoted Product
- [x] Interactive Act or Promotion
- [x] Website

## Prerequisites
You will need to add the `NSCameraUsageDescription` permission into the `Info.plist` file of your application. A typical explanation of why your Rezolve-enabled application is asking for this permission would be `Allow camera usage for scanning visual engagements`. Feel free to add more detail to it, if conditions demand it.

## Invoking the ScanManager
Create a designated `ViewController` to handle the **Camera Scan** integration. Initialise `scanManager`, and enable the scan screen using `session.startVideoScan()`.

```swift
guard let scanManager = rezolveSession?.getScanManager() else {
    return
}

scanManager.productResultDelegate = self
try? scanManager.startVideoScan(scanCameraView: self.view as! ScanCameraView, rectOfInterest: .frame)
```

When an image is scanned, the delegation methods of `ProductScan` will contain all information regarding the engagement that was resolved.

```swift
extension ViewController: ProductDelegate {

    func onStartRecognizeImage() {
        // Suggestion: Show an interstitial loader
    }

    func onFinishRecognizeImage() {
        // Suggestion: Hide loader
    }

    func onProductResult(product: Product) {
        // The user has scanned an image that resolved into a `Product`
    }

    func onCategoryResult(merchantId: String, category: Rezolve.Category) {
        // The user has scanned an image that resolved into a `Rezolve.Category`
    }

    func onSspEngagementResult(engagement: ResolverEngagement) {
        // The user has scanned an image that resolved into a `ResolverEngagement`
    }

    func onError(error: String) {
        // Error handling
    }

    func onCategoryProductsResult(merchantId: String, category: Category, productsPage: PageResult<DisplayProduct>) {
        //The user has scanned an image that resolved into RezolveSDK.PageResult<RezolveSDK.DisplayProduct>
    }
    
    func onInactiveEngagement(payload: RezolveCustomPayload) {
        // Called when eangagement is inactive 
    }
}
```

## Handling Scan results

After the delegation methods have received their designated data objects, refer to the following documentation sections for more information:
- Learn how to present a `Product`
- Present a `Rezolve.Category`
- Handle the contents of `ResolverEngagement`