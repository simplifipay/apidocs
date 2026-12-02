# Biometrics with the SimpliFi SDK (optional)

Biometrics let your users confirm it's them with Face ID or their fingerprint instead of typing their MPIN. It works in both the KYC SDK and the card dashboard SDK.

You don't have to support it. If you skip this page, the SDK simply uses the MPIN.

## How it works

SimpliFi shows the screens. **Your app handles the fingerprint / Face ID part**, because only a native app can use the phone's biometrics.

It works like a lock and key:

1. **First time (enrollment):** your app creates a secure key on the phone, protected by the user's Face ID / fingerprint, and gives SimpliFi the *public* part of it.
2. **Every time after (verification):** SimpliFi sends a one-time code. Your app asks for Face ID / fingerprint, signs the code with the key, and sends the result back. SimpliFi checks it and lets the user in.

The private key never leaves the phone, and SimpliFi never sees the user's fingerprint or face.

## What you need to do

### 1. Tell the SDK biometrics are available

Add these two fields to the config you already send to the SDK:

```json
"deviceId": "8f2c6c1e-4d1b-4c4e-9a63-1f0e2b7d5a90",
"biometricSupported": "true"
```

- `deviceId`: an ID you generate once per app install and keep (for example a UUID saved in secure storage). Use the same value every time the app opens.
- `biometricSupported`: send `"true"` only if the phone has Face ID / fingerprint set up.

### 2. Answer "create a key"

When the user turns on biometrics, the SDK sends:

```json
{ "source": "simplifi-sdk", "eventName": "SDK_BIOMETRIC_ENROLL_KEY_REQUEST", "requestId": "…" }
```

Create the key and reply with its public part:

```json
{ "source": "simplifi-parent", "eventName": "SDK_BIOMETRIC_ENROLL_KEY_RESULT", "requestId": "…", "publicKey": "MFkwEwYH…" }
```

### 3. Answer "sign this code"

Whenever the user needs to confirm, the SDK sends:

```json
{ "source": "simplifi-sdk", "eventName": "SDK_BIOMETRIC_SIGN_REQUEST", "jti": "…", "challenge": "q83vEjRW…" }
```

Show Face ID / fingerprint, sign the `challenge` with the key, and reply:

```json
{ "source": "simplifi-parent", "eventName": "SDK_BIOMETRIC_SIGN_RESULT", "jti": "…", "signature": "MEUCIQ…" }
```

### If something goes wrong

If the user cancels or anything fails, reply with `"error"` instead of `"publicKey"` / `"signature"`, for example `"error": "CANCELLED"`. The user can try again or use their MPIN. Always reply within 15 seconds.

## For your mobile developers

The key and signature must use these standard settings. iOS and Android support them out of the box.

| Item | Setting |
|---|---|
| Key type | Elliptic curve **P-256** (also called secp256r1 / prime256v1) |
| Where the key lives | iOS: Secure Enclave. Android: Android Keystore. Protected by biometrics. |
| `publicKey` | The public key in standard **X.509 (SPKI)** format, base64 encoded |
| What to sign | The `challenge` after base64-decoding it |
| Signature | **SHA256withECDSA**, standard DER format, base64 encoded |

Platform notes:

- **iOS:** create the key with `SecKeyCreateRandomKey` in the Secure Enclave, sign with `SecKeyCreateSignature` using `.ecdsaSignatureMessageX962SHA256`. iOS exports the public key without the X.509 header, so add the standard 26-byte P-256 header before base64 encoding. Add `NSFaceIDUsageDescription` to `Info.plist`.
- **Android:** create the key with `KeyPairGenerator` in `AndroidKeyStore` with `setUserAuthenticationRequired(true)`, and sign with `Signature("SHA256withECDSA")` inside a `BiometricPrompt`. `publicKey.encoded` is already in X.509 format.
- **Flutter:** do the above in native code behind a `MethodChannel`, and forward the two SDK messages to it.

SimpliFi can share sample iOS, Android and Flutter code on request.
