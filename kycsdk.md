The KYC SDK runs identity verification (provider: Mawarid) and the account security setup inside your app. You load one SimpliFi page, send it a config message, and listen for the result. All screens are built and hosted by SimpliFi.

**SDK URL:** `https://{env}-virtualcard.simplifipay.com/simplifi-sdk/`

## What the user sees

```
Review details → ID scan + selfie (provider) → Processing → Create MPIN → Biometrics (optional) → Done
```

| Step | What happens |
|---|---|
| Review details | The user confirms name, email and phone and taps **Start verification**. |
| ID scan + selfie | The provider's page. Inside a WebView the SDK page is redirected to it; on the web it opens in a popup. |
| Processing | The SDK waits for the verification result. |
| Create MPIN | Required. Users without an MPIN create and confirm a 6-digit MPIN. Users who already have one skip this step. |
| Biometrics | Optional. Offered only when your app enables it (see [Biometrics](#biometrics-optional)). The user can skip it. |
| Done | Final screen. The user closes the SDK from here. |

No OTP is sent during this flow.

## Before you start

- The user exists (created with **Create a User**) with their first and last name and a phone number. A user whose KYC is already approved gets `FAILURE` with `errorCode` `50002`.
- Your backend can mint an **SDK token** for the user (next section).
- SimpliFi has registered the provider callback for your environment. Ask your SimpliFi contact if you are setting up a new environment.

## Get an SDK token

Your backend mints the SDK token for the customer (never in the app):

1. [Login to generate JWT token](apidog://link/endpoint/43566162)
2. [Login to generate SDK Admin JWT token](apidog://link/endpoint/43566163), using the token from step 1 and the customer's `userUuid`

The SDK token is valid for **5 minutes**, so your app must also answer token refresh requests (see [Token refresh](#token-refresh)).

## Quick start

1. Load the SDK URL in a WebView (append `?platform=webview`) or in an iframe.
2. Wait for the `SIMPLIFI_SDK_READY` message.
3. Reply with `SIMPLIFI_SDK_CONFIG`, containing the SDK token, the user ID and `action: "initiate_kyc"`.
4. Answer every `SDK_REQUEST_FRESH_TOKEN` with a newly minted token.
5. Read `SDK_FLOW_RESULT` for the outcome. On `SUCCESS`, keep the SDK open until the user closes it.

> **`action` is always `initiate_kyc`** for this SDK.

Never send the config before `SIMPLIFI_SDK_READY`; the message is lost.

## Config message

```json
{
  "source": "simplifi-parent",
  "eventName": "SIMPLIFI_SDK_CONFIG",
  "payload": {
    "token": "SDK_TOKEN",
    "userId": "USER_UUID",
    "action": "initiate_kyc"
  }
}
```

### Required fields

| Field | Description |
|---|---|
| `token` | The SDK token minted by your backend for this user. |
| `userId` | The user's 36-character UUID. Must match the token's user. |
| `action` | Always `initiate_kyc`. |

### Optional fields

| Field | Example | Description |
|---|---|---|
| `primaryColor` | `#0F172A` | Buttons and highlights. |
| `onPrimaryColor` | `#FFFFFF` | Text and icons on primary buttons. Picked automatically if omitted. |
| `accentColor` | `#2563EB` | Accent colour. |
| `backgroundColor` | `#FFFFFF` | Page background. |
| `textColor` | `#0F172A` | Main text colour. |
| `borderRadius` | `12px` | Corner radius of buttons and cards. |
| `companyName` | `Acme` | Your brand name shown in the SDK. |
| `fontUrl` | `https://assets.example.com/brand.woff2` | Your brand font. See [Custom font](#custom-font). |
| `fontFamily` | `Mulish` | Fallback font: `Mulish` (default), `System` or `Arial`. |
| `deviceId` | `<stable per-install id>` | Required for biometrics. |
| `biometricSupported` | `"true"` | Required for biometrics. A string, not a boolean. |
| `returnUrl` | `https://host.example.com/kyc/return` | Web only. Where to land if the popup is blocked and the full-page return fails. |

### Custom font

- `fontUrl` must be a direct **HTTPS** link to a font file (WOFF2 recommended). The font server must allow the SDK origin through CORS.
- One file is loaded and used for all SDK text. Bold text uses the same file.
- Until the font loads, or if it fails, the SDK uses `fontFamily`, so the screens always render.
- The font stays the same after the user returns from the provider.
- The provider's own ID-scan page is styled by the provider and does not use your font.

## Messages

Every message is a JSON object. Messages from the SDK have `source: "simplifi-sdk"`; messages you send must have `source: "simplifi-parent"`.

### SDK → your app

| eventName | Fields | Meaning |
|---|---|---|
| `SIMPLIFI_SDK_READY` | | SDK loaded. Send the config now. |
| `SIMPLIFI_SDK_CONFIG_ACK` | `message` | Config accepted. Hide your loader. |
| `SIMPLIFI_SDK_CONFIG_ERROR` | `message`, `errorCode` | Config rejected (`INVALID_SDK_CONFIG`). Check the payload. |
| `SDK_FLOW_RESULT` | `flow`, `status`, `message`, `errorCode?`, `httpStatus?` | Verification result. See below. |
| `SDK_REQUEST_FRESH_TOKEN` | `requestId` | Token expired. Reply with a new one. |
| `SDK_BIOMETRIC_ENROLL_KEY_REQUEST` | `requestId` | Biometrics only. Generate a key pair. |
| `SDK_BIOMETRIC_SIGN_REQUEST` | `jti`, `challenge` | Biometrics only. Sign the challenge. |
| `SIMPLIFI_SDK_ERROR` | `message`, `errorCode` | Unexpected SDK error. Log it and offer a reload. |

### Your app → SDK

| eventName | Fields | Reply to |
|---|---|---|
| `SIMPLIFI_SDK_CONFIG` | `payload` | `SIMPLIFI_SDK_READY` |
| `SDK_FRESH_TOKEN_RESULT` | `requestId`, `token` or `error` | `SDK_REQUEST_FRESH_TOKEN` |
| `SDK_BIOMETRIC_ENROLL_KEY_RESULT` | `requestId`, `publicKey` or `error` | `SDK_BIOMETRIC_ENROLL_KEY_REQUEST` |
| `SDK_BIOMETRIC_SIGN_RESULT` | `jti`, `signature` or `error` | `SDK_BIOMETRIC_SIGN_REQUEST` |

Reply within **15 seconds**, using the same `requestId` or `jti`. After that the SDK treats the request as failed.

## Result

```json
{
  "source": "simplifi-sdk",
  "eventName": "SDK_FLOW_RESULT",
  "flow": "INITIATE_KYC",
  "status": "SUCCESS",
  "action": "initiate_kyc",
  "userID": "USER_UUID",
  "message": "Your identity has been verified.",
  "timestamp": "2026-12-01T12:00:00.000Z"
}
```

| status | Meaning |
|---|---|
| `SUCCESS` | Identity verified. Sent **before** the MPIN step. |
| `FAILURE` | Verification could not start or complete. `errorCode` and `httpStatus` are included when available. |

**Do not close the SDK on `SUCCESS`.** The user still has to create an MPIN. There is no separate "finished" event: let the user close the SDK from the final screen. Closing on `SUCCESS` leaves a verified user without an MPIN.

**Next step on your backend:** once KYC is approved, call **Request account opening** (`POST /v1/accounts/{userUuid}`) to open the user's account. The result arrives through the **Account Provisioned** webhook (`CONSUMER_ACCOUNT_PROVISIONED`); when it succeeds, you can issue cards to the user.

## Token refresh

```json
// SDK → your app
{ "source": "simplifi-sdk", "eventName": "SDK_REQUEST_FRESH_TOKEN", "requestId": "…" }

// your app → SDK
{ "source": "simplifi-parent", "eventName": "SDK_FRESH_TOKEN_RESULT", "requestId": "…", "token": "NEW_SDK_TOKEN" }
```

Mint the new token on your backend for the **same user** and reply within 15 seconds. A token for a different user is rejected. If you cannot mint one, send `"error"` instead of `"token"`.

An MPIN saved before the token expired is not asked for again.

## Flutter (WebView) integration

```yaml
dependencies:
  webview_flutter: ^4.0.0
```

```dart
final sdkUrl = 'https://{env}-virtualcard.simplifipay.com/simplifi-sdk/';
final sdkOrigin = Uri.parse(sdkUrl).origin;
late final WebViewController controller;
bool configSent = false;

void initSdk() {
  controller = WebViewController()
    ..setJavaScriptMode(JavaScriptMode.unrestricted)
    ..addJavaScriptChannel('SimplifiSDKChannel', onMessageReceived: onSdkMessage)
    ..setNavigationDelegate(NavigationDelegate(
      // Re-inject after every page load: the provider redirect reloads the page.
      onPageFinished: (_) => controller.runJavaScript('''
        window.addEventListener("message", function (e) {
          if (e.origin !== "$sdkOrigin") return;
          try {
            SimplifiSDKChannel.postMessage(typeof e.data === "string" ? e.data : JSON.stringify(e.data));
          } catch (err) {}
        });
      '''),
    ))
    ..loadRequest(Uri.parse('$sdkUrl?platform=webview'));
}

Future<void> postToSdk(Map<String, dynamic> message) =>
    controller.runJavaScript('window.postMessage(${jsonEncode({'source': 'simplifi-parent', ...message})}, "$sdkOrigin");');

Future<void> onSdkMessage(JavaScriptMessage message) async {
  final data = jsonDecode(message.message) as Map<String, dynamic>;
  if (data['source'] != 'simplifi-sdk') return;

  switch (data['eventName']) {
    case 'SIMPLIFI_SDK_READY':
      if (configSent) return;
      configSent = true;
      await postToSdk({
        'eventName': 'SIMPLIFI_SDK_CONFIG',
        'payload': {
          'token': await backend.mintSdkToken(userId), // minted on your backend
          'userId': userId,
          'action': 'initiate_kyc',
        },
      });
    case 'SDK_REQUEST_FRESH_TOKEN':
      await postToSdk({
        'eventName': 'SDK_FRESH_TOKEN_RESULT',
        'requestId': data['requestId'],
        'token': await backend.mintSdkToken(userId),
      });
    case 'SDK_FLOW_RESULT':
      // data['status'] is SUCCESS or FAILURE. On SUCCESS keep the WebView open.
      break;
    case 'SIMPLIFI_SDK_CONFIG_ERROR':
    case 'SIMPLIFI_SDK_ERROR':
      // Show an error state and log data['errorCode'] / data['message'].
      break;
  }
}
```

WebView checklist:

- `?platform=webview` is required in a WebView. Without it the SDK sends no events (`SIMPLIFI_SDK_READY`, results, token refresh) to your app.
- Register the `SimplifiSDKChannel` channel and re-inject the listener on **every** page load.
- Don't intercept or block navigation to the provider or back to the SDK. If your WebView restricts origins, allow the SDK origin and the provider's host.
- Don't clear cookies or storage for this WebView during the flow.
- Android: declare `CAMERA` and `INTERNET`, grant the WebView's camera permission request, and support the file chooser, or the ID scan and upload buttons won't work.

## Web (iframe) integration

```html
<iframe id="simplifi-sdk" style="width: 100%; height: 600px; border: none;" allow="clipboard-write"></iframe>
```

```js
const sdkUrl = 'https://{env}-virtualcard.simplifipay.com/simplifi-sdk/';
const sdkOrigin = new URL(sdkUrl).origin;
const frame = document.getElementById('simplifi-sdk');
const send = (message) => frame.contentWindow.postMessage({ source: 'simplifi-parent', ...message }, sdkOrigin);
frame.src = sdkUrl;

window.addEventListener('message', async (e) => {
  if (e.origin !== sdkOrigin) return;
  const data = typeof e.data === 'string' ? JSON.parse(e.data) : e.data;
  if (data?.source !== 'simplifi-sdk') return;

  if (data.eventName === 'SIMPLIFI_SDK_READY') {
    send({ eventName: 'SIMPLIFI_SDK_CONFIG', payload: { token: await mintSdkToken(userId), userId, action: 'initiate_kyc' } });
  }
  if (data.eventName === 'SDK_REQUEST_FRESH_TOKEN') {
    send({ eventName: 'SDK_FRESH_TOKEN_RESULT', requestId: data.requestId, token: await mintSdkToken(userId) });
  }
  if (data.eventName === 'SDK_FLOW_RESULT') {
    console.log(data.status, data.message); // keep the iframe open on SUCCESS
  }
});
```

- The provider opens in a popup started by the user's tap, so browsers allow it. If it is blocked anyway, the SDK redirects the whole frame and comes back on its own (or to `returnUrl`).
- If the user closes the popup early, the SDK shows a retry screen.

## Biometrics (optional)

After the MPIN step the SDK can offer Face ID / fingerprint. It only does so when your config includes `deviceId` and `biometricSupported: "true"` and your app answers the two biometric messages. Without them the step is skipped and everything else works the same.

How to set it up is explained in **Biometrics with the SimpliFi SDK**. The same setup works for the card dashboard SDK.

## Security

- Mint SDK tokens only on your backend. Never ship client credentials in the app.
- Always pass the SDK origin as `targetOrigin` to `postMessage`, never `"*"`.
- Check `e.origin` (web) and `source` on every incoming message.
- Never log the token.
- Load the SDK only in a WebView you control.
