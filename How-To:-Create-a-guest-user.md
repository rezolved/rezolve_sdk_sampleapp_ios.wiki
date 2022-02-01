In some applications, it's useful to have a guest User object to pass around even before the (human) user has registered or logged in. Normally, you want this guest user to persist as long as the session persists.

## The registration of the guest

Our approach is to create a guest user object in the database and store its data in session.

Result will be an object `GuestUser` in case of success, or an error if it failed.

```swift
struct GuestUser: Codable {
    let username: String
    let email: String?
    let phone: String?
    let sdkEntity: String
    let sdkPartner: String
}

func guestRegister(success: @escaping (String) -> Void, error: @escaping (Error) -> Void) {
        let headers = [
            "x-rezolve-partner-apikey": REZOLVE_API_KEY
        ]
        
        let request = Alamofire.request(
            "...register/guest...",
            method: .post,
            parameters: [:],
            encoding: JSONEncoding.default,
            headers: headers
        )
        
        request.responseJSON { response in
            guard response.result.isSuccess else {
                error(.failedRegistrationResponse)
                return
            }
            
            guard
                let data = response.data,
                let guestUserInfo = try? JSONDecoder().decode(GuestUser.self, from: data) else {
                error(.failedRegistrationDataDecoding)
                return
            }
            success(guestUserInfo.sdkEntity)
        }
    }
```

## The Log in of the guest

When (and if) the guest registers, we log in the guest user. We need the **sdkEntity** from the previous query.

Result will be an object `GuestUser` in case of success, or an error if it failed.

```swift
struct GuestUser: Codable {
    let username: String
    let email: String?
    let phone: String?
    let sdkEntity: String
    let sdkPartner: String
}

struct GuestUserCredentials: Codable {
    let entityId: String
    let deviceId: String
}

func guestLogin(entityId: String, success: @escaping (GuestUser) -> Void, error: @escaping (Error) -> Void) {
        var data: [String: String]? {
            if let data = try? JSONEncoder().encode(
                    GuestUserCredentials(
                        entityId: entityId,
                        deviceId: Device().id
                    )
            ) {
                return try? JSONSerialization.jsonObject(with: data, options: []) as? [String: String]
            }
            return nil
        }
        
        let headers = [
            "x-rezolve-partner-apikey": REZOLVE_API_KEY
        ]
        
        let request = Alamofire.request(
            "...login/guest...",
            method: .post,
            parameters: data,
            encoding: JSONEncoding.default,
            headers: headers
        )
        
        request.responseJSON { response in
            guard response.result.isSuccess else {
                error(.failedLoginResponse)
                return
            }
            guard
                let data = response.data,
                let guestUserInfo = try? JSONDecoder().decode(GuestUser.self, from: data) else {
                error(.failedLoginDataDecoding)
                return
            }
            
            // Auth information 
            let jwt = response.response?.allHeaderFields["Authorization"] as? String
            let refreshToken = response.response?.allHeaderFields["Refresh-Token"] as? String

            success(guestUserInfo)
        }
    }
```

## Pairing a guest with a logged-in user.

To connect a guest to a logged-in user, we need to send information to the API such as the device ID number. Guests can also create their own accounts by registering themselves on the special page. The action steps will be the same in this case.

```swift
func signIn(successCallback: @escaping (String?, String?) -> Void, errorCallback: @escaping (Error?, Int?) -> Void) {
   let data: [String: String] = {
        return [
            "username": "user",
            "password": "password",
            "deviceId": Device().id
        ]
    }()
        
    let headers = [
        "x-rezolve-partner-apikey": REZOLVE_API_KEY
    ]

    let request = Alamofire.request(.../credentials/login...,
        method: .post,
        parameters: data,
        encoding: JSONEncoding.default,
        headers: headers)
        
    request.responseJSON { requestResult in
        if(requestResult.response?.statusCode == 200) {
            // Auth information 
            let jwt = response.response?.allHeaderFields["Authorization"] as? String
            let refreshToken = response.response?.allHeaderFields["Refresh-Token"] as? String

            if let json = requestResult.result.value as? [String: Any] {
                let entityId: String? = json["sdkEntity"] as? String
                let partnerId: String? = json["sdkPartner"] as? String
                successCallback(entityId, partnerId)
            }
        } else {
           errorCallback(requestResult.error, requestResult.response?.statusCode)
        }
    }
}
```