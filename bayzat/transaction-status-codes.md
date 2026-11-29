---

# Transaction status codes and how to resolve declines

Every transaction webhook carries three fields that describe the outcome:

| Field                          | Meaning                                                    |
| ------------------------------ | ---------------------------------------------------------- |
| `transactionStatus`            | `Approve` or `Decline`.                                    |
| `transactionStatusCode`        | A short code for the outcome.                              |
| `transactionStatusDescription` | A readable description of the outcome.                     |

An approved authorisation has `transactionStatus` `Approve`, `transactionStatusCode` `00` and `transactionStatusDescription` `Auth Approved`. This page lists the codes you can receive when a transaction is declined, why each can happen, and what you can do about it.

In the Transactions API v1 responses the same code and description appear as `statusCode` and `statusCodeDescription`.

A few codes (`12`, `13` and `14`) are shared by more than one description. Read the code together with the description.

If you need to contact support, include the `transactionUuid` of the transaction.

---

## Declined transactions

| Code  | Description | Why it can happen | What you can do |
| ----- | ----------- | ----------------- | --------------- |
| `05`  | Card is not active | The card was issued but has not been activated yet. | Activate the card (physical cards use the activation OTP). If this is the card's first transaction, perform it as a 3-D Secure transaction. |
| `06`  | Maximum amount for contactless transaction is exceeded : NFC_LIMIT_BREACH | The contactless amount is above the contactless limit. | Insert the card and enter the PIN instead of tapping, or pay a smaller amount. |
| `12`  | Invalid Transaction : INTL_NA | The merchant is outside the card's country and international payments are turned off. | Turn on international payments in the card controls, then retry. |
| `12`  | Invalid transaction | The merchant sent a transaction type that is not supported. | This type of payment isn't supported. Try paying a different way at the merchant, or contact support. |
| `13`  | Invalid amount | The amount is zero, negative or in an invalid format. | Check the amount is above zero and correctly formatted, then retry. |
| `13`  | Invalid Transaction : MOTO_NOT_ALLOWED | The merchant took the order by mail or phone, which this card does not allow. | This card can't be used for mail or phone orders. Pay with a card that allows it. |
| `14`  | Invalid Transaction : RP_NOT_ALLOWED | The payment is a recurring one, and this card does not allow recurring payments. | This card can't be used for recurring payments. Pay with a card that allows it. |
| `17`  | Invalid Transaction : DCC_NA | The terminal offered currency conversion, which this card does not allow. | Pay in the merchant's local currency by declining currency conversion at the terminal. |
| `20`  | Card not active : LOCKED | The card was locked by a user or admin, or automatically, for example by receipt compliance. | Unlock the card with Manage Card Status (set it back to `ACTIVATED`). If the lock came from receipt compliance, upload the missing receipts and use the receipt-compliance unblock. |
| `21`  | Card not active : BLOCKED | The card was blocked after being reported lost, stolen or compromised, or an admin or risk rule blocked it. | A blocked card can't be unblocked by you. Reissue a replacement card or contact support. |
| `24`  | Card not active : REPLACED | The card was replaced and the old one no longer works. | Use the replacement card. |
| `25`  | Card not active : DORMANT | The card has been unused for long enough to be marked dormant. | Contact support to reactivate the card. |
| `27`  | Card not active : STOLEN | The card was reported stolen. | Reissue a new card. |
| `28`  | Card not active : LOST | The card was reported lost. | Reissue a new card. |
| `30`  | Card not active : FRAUD | The card was flagged for fraud. | Contact support. Do not retry the payment. |
| `31`  | Pin retry attempts exceeded | The wrong PIN was entered more times than allowed. | Reset the PIN with the change-PIN OTP flow. If the card is blocked, contact support. |
| `32`  | MCC is not allowed | The merchant's business category is restricted for this card. | Use another card. If this merchant type should be allowed, contact support. |
| `33`  | Security Credentials Failed : CVV2_FAIL | The security code entered does not match the card. | Re-enter the security code. Fetch the card details again if unsure. |
| `45`  | Daily Transaction Limit for this transaction type exceeded | Spend today has reached the card's daily limit, or a transaction limit was reached and reported as daily. | Wait for the daily limit to reset, or raise the card limit. |
| `47`  | Monthly Transaction Limit for this transaction type exceeded | Spend this month has reached the card's monthly limit. | Wait for the monthly reset, or raise the card limit. |
| `51`  | Insufficient funds | The wallet balance cannot cover the amount plus any fees. Cards are funded from the wallet at the time of payment, so the wallet debit failed. | The wallet has insufficient funds. Top up the wallet, then retry. |
| `54`  | Expired card | The card is past its expiry date. | Check the expiry date entered. If the card has expired, reissue it. |
| `55`  | Invalid PIN | The PIN entered is wrong. | Re-enter the PIN. After repeated failures, reset it with the change-PIN flow. |
| `58`  | Error | An unexpected error occurred while processing the transaction. | Retry in a few minutes. If it persists, contact support. |
| `60`  | Transaction not allowed without 2FA | The payment needed extra verification (3-D Secure or OTP) and none was completed. | Complete the extra verification at checkout and retry. |
| `61`  | CAVV validation failed | The 3-D Secure authentication data was missing, wrong or already used, or the issuer's validation step returned an error. | Retry the online payment and complete the 3-D Secure step. If it keeps failing, try another merchant or contact support. |
| `99`  | Txn Declined | The decline reason could not be identified, or an unexpected error occurred. | Retry once. If it repeats, contact support. |
| `100` | Invalid card | The card number is not recognised. | Check the card number entered. If it is correct, contact support. |
| `101` | Invalid card range | The card number is not in a card range that is configured. | Something went wrong at the processor's end. Contact support. |
| `102` | Inactive card range | The card range exists but is switched off. | Something went wrong at the processor's end. Contact support. |
| `103` | BIN not configured | The card's BIN is not set up. | Something went wrong at the processor's end. Contact support. |
| `104` | Invalid card status | The card is in a status that does not allow this transaction. | Check the card status and activate or unlock the card as needed. If it looks normal, contact support. |
| `105` | Card closed | The card was permanently closed. | Request a new card. |
| `106` | Damaged card | The card is marked as damaged. | Reissue the card. |
| `107` | POS not allowed | In-store payments are turned off for this card. | Turn on in-store (POS) payments in the card controls, then retry. |
| `108` | NFC not allowed | Contactless payments are turned off for this card. | Turn on contactless in the card controls, then retry. |
| `109` | ATM not allowed | ATM transactions are turned off for this card. | Turn on ATM transactions in the card controls, then retry. |
| `110` | ECOM not allowed | Online payments are turned off for this card. | Turn on online (e-commerce) payments in the card controls, then retry. |
| `111` | Domestic not allowed | Domestic payments are turned off for this card. | Check the card controls to see whether any of them are open or closed. |
| `112` | Merchant not allowed | This merchant is restricted by a merchant-specific rule. | Use another card. If this merchant should be allowed, contact support. |
| `113` | VSC not allowed | A restriction on this transaction type applies. | Something went wrong at the processor's end. Contact support. |
| `114` | Fallback not allowed | The terminal fell back to a magnetic swipe when the chip failed, which is not allowed. | Pay with chip or contactless instead of swiping. |
| `115` | Tokenized not allowed | The payment came from a digital wallet version of the card, which is not allowed. | Pay with the card details directly instead of a digital wallet. |
| `116` | NFC limit exceeded without PIN | The contactless amount is above the limit for payments without a PIN. | Enter the PIN or insert the card. |
| `117` | NFC without PIN not allowed | Contactless payments without a PIN are not allowed on this card. | Pay with chip and PIN instead of contactless. |
| `118` | NFC with PIN not allowed | Contactless payments with a PIN are not allowed on this card. | Pay with chip instead of contactless. |
| `119` | Security Credentials Failed : CVV1_FAIL | The card's magnetic-stripe security value could not be verified. | Something went wrong at the processor's end. Contact support. |
| `120` | EMV validation failed | The chip's cryptogram could not be validated. | Something went wrong at the processor's end. Contact support. |
| `121` | Standing instruction validation failed | The standing-instruction or recurring-payment check failed. | Something went wrong at the processor's end. Contact support. |
| `122` | HSM PARes failed | The issuer could not verify the 3-D Secure response. | Retry the online payment and complete the 3-D Secure step. If it keeps failing, try another merchant or contact support. |
| `123` | Duplicate transaction | A transaction with the same reference was already processed. | Check whether the first attempt succeeded before retrying. |
| `124` | Invalid Track2 | The card data read from the stripe or chip is malformed. | Something went wrong at the processor's end. Contact support. |
| `125` | Invalid billing currency | The billing currency is not valid for this card. | Something went wrong at the processor's end. Contact support. |
| `126` | PIN not set | The merchant's payment provider did not send the PIN verification data, or the card PIN really is not set. | Retry the payment, as the PIN may already be set. If it declines again, contact support. If the PIN is genuinely not set, set it. |
| `127` | Super PIN expired | The one-time PIN passed its validity period. | Request a new one-time PIN. |
| `128` | Token limit exceeded | The card has reached the maximum number of digital wallet versions. | Remove an unused digital wallet version of the card, or contact support. |
| `129` | OTP validation failed | The one-time code entered does not match, or has expired. | Re-enter the code, or request a new one. |
| `130` | Transaction not allowed by rule | A configured transaction rule blocked this payment. | Review the card controls and limits. Contact support to learn which rule applied. |
| `131` | Reversal already processed | The original transaction was already fully reversed. | Nothing to do. The reversal has already been processed. |
| `132` | SOR & RISK check is applicable only for CUSTOMER entity | A risk check ran for a card type it does not apply to. | Something went wrong at the processor's end. Contact support. |
| `133` | Entity configuration not present | The card's entity has no configuration. | Something went wrong at the processor's end. Contact support. |
| `134` | Invalid entity name | The entity name sent is not valid. | Something went wrong at the processor's end. Contact support. |
| `135` | Invalid Entity ID | The entity ID sent is not valid. | Something went wrong at the processor's end. Contact support. |
| `136` | Kit operation not exist | There is no such operation for this card kit. | Something went wrong at the processor's end. Contact support. |
| `137` | Kit not found | No card kit matches the card reference. | Something went wrong at the processor's end. Contact support. |
| `138` | Kit entity mapping not found | The card kit is not linked to an entity. | Something went wrong at the processor's end. Contact support. |
| `139` | Pre-authorization not allowed | The hold (pre-authorization) request was rejected by the issuer, the card network or the merchant setup. Typical causes: the card, cardholder or merchant terminal is not permitted for this transaction type; the card has too little available balance for the hold, or is expired or restricted; or a fraud or policy rule declined it. | Check the card is active, in date and has enough balance for the hold, then retry. If it still fails, pay the merchant a different way (for example a normal charge instead of a hold) or contact support. |
| `140` | Invalid expiry date | The expiry date entered at checkout does not match the card's, or the merchant sent it in the wrong format. | Re-enter the expiry date exactly as shown on the card. Fetch the card details again if unsure. |
| `141` | Transaction restricted by MCC, transaction type, merchant or country | The merchant category, transaction type, merchant or country is blocked by the card's controls or program rules. | Review the card controls. If this merchant, category or country should be allowed, contact support. Otherwise use another card. |
| `142` | Pin retry attempts exceeded : CARD_BLOCKED | The wrong PIN was entered more times than allowed and the card was blocked as a result. | The card is blocked after too many wrong PINs. Contact support to unblock it, or reissue a replacement card. |
| `COF` | Invalid Transaction : COF_NOT_ALLOWED | The merchant charged saved card details (card on file) and this card does not allow that. | Enter the card details manually instead of using a saved card. If it still fails, contact support. |
