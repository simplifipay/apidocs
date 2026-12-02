Create and onboard your customers through SimpliFi, then give them access to their cards through the Web SDK. The journey starts with registration and identity verification, followed by account opening and card issuance.

## Customer journey

| Step | What happens | Where |
|---|---|---|
| **01** | Create the customer | API (your backend) |
| **02** | Verify their identity | Web SDK |
| **03** | Open their account | API (your backend) |
| **04** | Issue their cards | API (your backend) |
| **05** | Manage cards | Web SDK |

Your backend handles registration, account opening and card issuance. Customers complete identity verification and manage their cards in the Web SDK. Full request parameters are in the API reference.

---

## 01 Create your customer

`POST /v1/user`

Register the customer with their first name, last name, date of birth, email, phone number and address. Set `userDetail.roleName` to `CUSTOMER`.

Mawarid uses the customer's first and last name during identity verification and checks them against their Emirates ID. Enter the names and date of birth **exactly as shown on the Emirates ID** to avoid verification mismatches.

Provide the email and phone number as separate contact entries, using a phone number that can receive OTPs. Save the returned `uuid` as the customer's `userUuid`; it identifies the customer throughout onboarding.

> **Continue when** the `CARD_HOLDER_CREATION` webhook reports `requestStatus: "SUCCESS"` for this customer.

---

## 02 Verify their identity

Open the Web SDK with the customer's `userUuid` and `action: "initiate_kyc"`. Full details are in **SimpliFi KYC SDK Integration Guide**.

**Token:** your backend mints a customer-scoped **SDK Admin token** with [Login to generate JWT token](apidog://link/endpoint/43566162) and then [Login to generate SDK Admin JWT token](apidog://link/endpoint/43566163). It is valid for 5 minutes; answer the SDK's `SDK_REQUEST_FRESH_TOKEN` message with a new one.

| SDK setting | Value |
|---|---|
| `token` | Customer-scoped SDK Admin token |
| `userId` | Customer's `userUuid` |
| `action` | `initiate_kyc` |

The SDK guides the customer through reviewing their details, scanning their Emirates ID and taking a selfie with Mawarid, and then shows the result. After approval the customer creates their **MPIN** (required), and can turn on biometrics if your app supports them. The MPIN protects access to the SDK and is separate from the card PIN.

<Frame caption="Review details">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388894/image-preview" alt="Review details" width="280" />
</Frame>
<Frame caption="Scan Emirates ID with Mawarid">
  <!-- Image embedded in Apidog (base64), not stored in this repo -->
</Frame>
<Frame caption="Identity verified, create MPIN">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388895/image-preview" alt="Identity verified, create MPIN" width="280" />
</Frame>
<Frame caption="Optional biometrics">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388896/image-preview" alt="Optional biometrics" width="280" />
</Frame>
<Frame caption="Setup complete">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388897/image-preview" alt="Setup complete" width="280" />
</Frame>

> **Continue when** the SDK sends `SDK_FLOW_RESULT` with `status: "SUCCESS"`. Keep the SDK open so the customer can finish setting up their MPIN.

---

## 03 Open their account

`POST /v1/accounts/{userUuid}`

Send the request with no body. Mawarid opens the customer's account and issues their IBAN, while SimpliFi prepares the account for card issuance.

A `202 Accepted` response means the request is being processed. Your app can show "Setting up your account" while it waits for the result.

> **Continue when** the `CONSUMER_ACCOUNT_PROVISIONED` webhook (**Account Provisioned webhook**) reports `requestStatus: "SUCCESS"` for this customer and currency:

```json
{
  "requestUuid": "<your-request-uuid>",
  "requestStatus": "SUCCESS",
  "eventType": "CONSUMER_ACCOUNT_PROVISIONED",
  "eventPayload": {
    "userUuid": "<customer-user-uuid>",
    "currency": "AED"
  }
}
```

If the webhook reports `FAILURE`, use its top-level `errorCode` and `errorMessage` to investigate before continuing.

---

## 04 Issue their cards

`POST /v1/card`

Once the account is ready, request a virtual or physical card for the customer:

```json
{
  "userUuid": "<customer-user-uuid>",
  "currency": "AED",
  "instrument": "VIRTUAL"
}
```

Use `PHYSICAL` for a physical card. SimpliFi selects the card program automatically and applies Super Startup's configured card limits. Save the returned card `uuid` to track the issuance.

> **Continue when** the `CARD_ISSUANCE` webhook reports `requestStatus: "SUCCESS"` for the card. You can then open the dashboard, or request another card with the same API within your configured limits.

**Activating cards:** a new card starts in `ISSUED` status. Customers activate **physical** cards themselves in the card dashboard. **Virtual** cards are activated by your backend with **Activate a Virtual Card**; until then the dashboard asks the customer to contact support.

---

## 05 Manage cards in the Web SDK

After issuance, open the card dashboard for the customer with a fresh customer-scoped SDK Admin token. Full details are in **SimpliFi WebSDK Integration Guide**.

| SDK setting | Value |
|---|---|
| `token` | Customer-scoped SDK Admin token |
| `userId` | Customer's `userUuid` |
| `action` | `card_dashboard` |

The dashboard brings the customer's cards together in one place. Customers confirm it's them with biometrics, their MPIN or a one-time password, and can then:

- browse their cards and select a virtual or physical card
- view card details
- review transactions for the selected card
- set or change their card PIN (physical cards)
- activate a physical card when it is ready

<Frame caption="Open the card dashboard from your app">
  <!-- Image embedded in Apidog (base64), not stored in this repo -->
</Frame>
<Frame caption="Confirm with MPIN or biometrics">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388898/image-preview" alt="Confirm with MPIN or biometrics" width="280" />
</Frame>
<Frame caption="Card dashboard">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388899/image-preview" alt="Card dashboard" width="280" />
</Frame>
<Frame caption="Virtual card awaiting activation">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388900/image-preview" alt="Virtual card awaiting activation" width="280" />
</Frame>
<Frame caption="Card details">
  <img src="https://api.apidog.com/api/v1/projects/1379561/resources/388901/image-preview" alt="Card details" width="280" />
</Frame>

*Screenshots show the SimpliFi SDK with sample data and the default theme; it follows the colours and font you configure. The Mawarid page and your app's home screen are examples.*

