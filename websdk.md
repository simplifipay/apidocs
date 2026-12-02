The WebSDK shows the card holder's cards and sensitive card data (card number, CVV, PIN) inside your app. The screens are served from SimpliFi so card data never touches your app or servers (PCI-DSS).

**SDK URL:** `https://{env}-virtualcard.simplifipay.com/simplifi-sdk/`

## What the user sees

```
Sign in (MPIN / OTP / biometrics) → Dashboard → Card details · Change PIN · Transactions · Activate card
```

| Screen | What it does |
|---|---|
| Sign in | The user confirms it's them with their MPIN, an OTP, or biometrics if your app enabled them. |
| Dashboard | Wallet balance and the user's cards. All cards share the same wallet balance. |
| Card details | Card number, expiry and CVV, revealed on request. |
| Change PIN | Physical cards only. |
| Transactions | Recent activity for the selected card. |
| Activate card | Shown for a physical card that is not active yet. |

## Get an SDK token

Same token as the KYC SDK. Your backend mints it for the customer (never in the app):

1. [Login to generate JWT token](apidog://link/endpoint/43566162)
2. [Login to generate SDK Admin JWT token](apidog://link/endpoint/43566163), using the token from step 1 and the customer's `userUuid`

The SDK token is valid for **5 minutes**, so your app must also answer token refresh requests (see [Token refresh](#token-refresh)).

## Quick start

1. Load the SDK URL in a WebView (append `?platform=webview`) or in an iframe.
2. Wait for the `SIMPLIFI_SDK_READY` message.
3. Reply with `SIMPLIFI_SDK_CONFIG`, containing the SDK token, the user ID and `action: "card_dashboard"`.
4. Answer every `SDK_REQUEST_FRESH_TOKEN` with a newly minted token.

> **`action` is always `card_dashboard`** for this SDK.

Never send the config before `SIMPLIFI_SDK_READY`; the message is lost.

## Config message

```json
{
  "source": "simplifi-parent",
  "eventName": "SIMPLIFI_SDK_CONFIG",
  "payload": {
    "token": "SDK_TOKEN",
    "userId": "USER_UUID",
    "action": "card_dashboard"
  }
}
```

### Required fields

| Field | Description |
|---|---|
| `token` | The SDK token minted by your backend for this user. |
| `userId` | The user's 36-character UUID. Must match the token's user. |
| `action` | Always `card_dashboard`. |

### Optional fields

| Field | Example | Description |
|---|---|---|
| `cardId` | `<card uuid>` | Card to open the dashboard on. Without it the dashboard opens on the user's first card. |
| `primaryColor` | `#0F172A` | Buttons and highlights. |
| `onPrimaryColor` | `#FFFFFF` | Text and icons on primary buttons. Picked automatically if omitted. |
| `accentColor` | `#2563EB` | Accent colour. |
| `backgroundColor` | `#FFFFFF` | Page background. |
| `textColor` | `#0F172A` | Main text colour. |
| `borderRadius` | `12px` | Corner radius of buttons and cards. |
| `companyName` | `Acme` | Your brand name, shown on the card tiles. |
| `fontUrl` | `https://assets.example.com/brand.woff2` | Your brand font. See [Custom font](#custom-font). |
| `fontFamily` | `Mulish` | Fallback font: `Mulish` (default), `System` or `Arial`. |
| `deviceId` | `<stable per-install id>` | Required for biometrics. |
| `biometricSupported` | `"true"` | Required for biometrics. A string, not a boolean. |

### Custom font

- `fontUrl` must be a direct **HTTPS** link to a font file (WOFF2 recommended). The font server must allow the SDK origin through CORS.
- One file is loaded and used for all SDK text. Bold text uses the same file.
- Until the font loads, or if it fails, the SDK uses `fontFamily`, so the screens always render.

## Messages

Every message is a JSON object. Messages from the SDK have `source: "simplifi-sdk"`; messages you send must have `source: "simplifi-parent"`.

### SDK → your app

| eventName | Fields | Meaning |
|---|---|---|
| `SIMPLIFI_SDK_READY` | | SDK loaded. Send the config now. |
| `SIMPLIFI_SDK_CONFIG_ACK` | `message` | Config accepted. Hide your loader. |
| `SIMPLIFI_SDK_CONFIG_ERROR` | `message`, `errorCode` | Config rejected (`INVALID_SDK_CONFIG`). Check the payload. |
| `SDK_FLOW_RESULT` | `flow`, `status`, `message`, `errorCode?` | `flow` is `CARD_DASHBOARD`. `SUCCESS` is sent when the user has signed in. |
| `SDK_REQUEST_FRESH_TOKEN` | `requestId` | Session expired. Reply with a new token. |
| `SDK_BIOMETRIC_ENROLL_KEY_REQUEST` | `requestId` | Biometrics only. Generate a key pair. |
| `SDK_BIOMETRIC_SIGN_REQUEST` | `jti`, `challenge` | Biometrics only. Sign the challenge. |
| `SIMPLIFI_SDK_ERROR` | `message`, `errorCode` | Unexpected SDK error. Log it and offer a reload. |
| `SIMPLIFI_SDK_RESIZE` | `height` | Web iframe only: content height changed. WebViews can ignore it. |

### Your app → SDK

| eventName | Fields | Reply to |
|---|---|---|
| `SIMPLIFI_SDK_CONFIG` | `payload` | `SIMPLIFI_SDK_READY` |
| `SDK_FRESH_TOKEN_RESULT` | `requestId`, `token` or `error` | `SDK_REQUEST_FRESH_TOKEN` |
| `SDK_BIOMETRIC_ENROLL_KEY_RESULT` | `requestId`, `publicKey` or `error` | `SDK_BIOMETRIC_ENROLL_KEY_REQUEST` |
| `SDK_BIOMETRIC_SIGN_RESULT` | `jti`, `signature` or `error` | `SDK_BIOMETRIC_SIGN_REQUEST` |

Reply within **15 seconds**, using the same `requestId` or `jti`. After that the SDK treats the request as failed.

## Token refresh

```json
// SDK → your app
{ "source": "simplifi-sdk", "eventName": "SDK_REQUEST_FRESH_TOKEN", "requestId": "…" }

// your app → SDK
{ "source": "simplifi-parent", "eventName": "SDK_FRESH_TOKEN_RESULT", "requestId": "…", "token": "NEW_SDK_TOKEN" }
```

Mint the new token on your backend for the **same user** and reply within 15 seconds. A token for a different user is rejected. If you cannot mint one, send `"error"` instead of `"token"`.

A signed-in session lasts 15 minutes, and the SDK locks after 10 minutes without activity.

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
      // Re-inject after every page load.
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
          'action': 'card_dashboard',
        },
      });
    case 'SDK_REQUEST_FRESH_TOKEN':
      await postToSdk({
        'eventName': 'SDK_FRESH_TOKEN_RESULT',
        'requestId': data['requestId'],
        'token': await backend.mintSdkToken(userId),
      });
    case 'SDK_FLOW_RESULT':
      // data['flow'], data['status'] (SUCCESS / FAILURE), data['message'].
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
- The SDK handles its own screens and back navigation. Your app's back button should close the WebView, not step through SDK screens.

## Web (iframe) integration

```html
<iframe id="simplifi-sdk" style="width: 100%; height: 700px; border: none;" allow="clipboard-write"></iframe>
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
    send({ eventName: 'SIMPLIFI_SDK_CONFIG', payload: { token: await mintSdkToken(userId), userId, action: 'card_dashboard' } });
  }
  if (data.eventName === 'SDK_REQUEST_FRESH_TOKEN') {
    send({ eventName: 'SDK_FRESH_TOKEN_RESULT', requestId: data.requestId, token: await mintSdkToken(userId) });
  }
  if (data.eventName === 'SIMPLIFI_SDK_RESIZE') {
    frame.style.height = `${data.height}px`;
  }
});
```

## Biometrics (optional)

The dashboard can let the user sign in with Face ID / fingerprint. It only does so when your config includes `deviceId` and `biometricSupported: "true"` and your app answers the two biometric messages. Without them the user signs in with their MPIN or an OTP.

How to set it up is explained in **Biometrics with the SimpliFi SDK**. The same setup works for the KYC SDK.

## Security

- Mint SDK tokens only on your backend. Never ship client credentials in the app.
- Always pass the SDK origin as `targetOrigin` to `postMessage`, never `"*"`.
- Check `e.origin` (web) and `source` on every incoming message.
- Never log the token.
- Load the SDK only in a WebView you control.
