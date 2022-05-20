## Overview[](#overview)
**Rezolve** is utilizing a **server-to-server JWT authentication system**, conformant with the [RFC7519](https://tools.ietf.org/html/rfc7519) standard. If you are not familar with **JSON Web Tokens**, the site [JWT.io](https://jwt.io/) provides an excellent primer on the use of **JWTs**, as well as links to various **JWT libraries** you can utilize.

**Rezolve** expects the primary authentication of users will happen outside the **SDK**. Thus, exactly how you implement authentication in your app will depend on your existing auth system. In the server-to-server realm, however, there is only one instance in which your authentication server must interact with the Rezolve server. After that, whether or not the SDK can talk to Rezolve depends on supplying a **valid JWT** to the SDK.

When the **Partner** creates a new user on their auth server, or wishes to associate an existing user with Rezolve for the first time, the partner must generate the **Registration JWT**, and then **POST** it to the `/api/v1/authentication/register` endpoint. The Rezolve server will validate the JWT, create a new user, create the user's public/private key pair, and return to you the **Rezolve EntityId**.

When a user logs in to your auth system, generate a new Login JWT and supply to `CreateSession` in the SDK. As long as the JWT is valid, the SDK can talk to Rezolve. A method is suggested below for smoothly handling JWT timeouts without interrupting the SDK session.

Take a look at the following diagram in order to understang the sequence of the login/registration logic: [JWT Flow Chart](https://docs.rezolve.com/docs/android/images/wsd-jwt-flow.png)

## Terminology[](#terminology)
| Term | Definition |
| :--- | :--- |
| **partner_id** | A **numerical ID** you are assigned by **Rezolve**. Usually a 2-4 digit integer. |
| **partner_api_key** | The **API Key** you are assigned by **Rezolve**. 36 characters including dashes. |
| **partner_auth_key** | The **Auth Key** you are assigned by **Rezolve**. This plays the role of the **JWT Secret**. The **partner_auth_key** is typically a ~90 character hash. |
| **JWT token** | A **JSON Web Token**, consisting of a header, payload, and signature. The header and signature are signed with the **parther_auth_key**, above. It is used as a bearer token when communicating with the **Rezolve** server. |
| **accessToken** | In the **iOS** and **Android** code samples, the `accessToken` is the **JWT Token** you generated. |
| **deviceId** | An ID that is randomly generated upon app install and stored. This id is placed in both the JWT payload and x-header sent by the SDK. The Rezolve server checks that these values match to deter request origin spoofing. All calls except Registration calls require this. |

## Create the Registration JWT[](#jwt-registration)
> :information_source: For testing via cURL or Postman without a server-side JWT library, you can use [https://jwt.io/#debugger](https://jwt.io/#debugger) to generate valid JWT tokens.
> 
> Use [https://www.epochconverter.com/](https://www.epochconverter.com/) to generate the token expiration in Epoch time.
> 
> [Click here for screenshots showing registration using jwt.io and Postman.](https://docs.rezolve.com/docs/android/images/postman-example.zip)

### Requirements[](#requirements)
You must possess:
| Field | Description | Example |
| :--- | :--- | :--- |
| **partner_id** | The **numerical ID** you are assigned by Rezolve | 317 |
| **partner_api_key** | The **API Key** you are assigned by Rezolve | a1b2c3d4-e5f6-g7h8-i9j0-a1b2c3d4e5f6 |
| **partner_auth_key** | The **Auth Key** you are assigned by Rezolve | qwer+4ty ... JYG6XavJg== (approx 90 characters) |