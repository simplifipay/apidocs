<Steps>
  <Step title="Customer Sign-Up">
      The customer signs up through the **SuperChat mobile application**.
  </Step>

  <Step title="Create User Profile">
SuperChat will call the [Create a User](apidog://link/endpoint/43566166) provided by SimpliFi to create the customer profile. Once the user is successfully created, the user status will be set to **Pending KYC**.
  </Step>
  <Step title="KYC Verification">
SuperChat will use the SimpliFi KYC SDK to perform the user KYC (see **SimpliFi KYC SDK Integration Guide**). The customer scans their ID and takes a selfie, and then creates their 6-digit MPIN inside the SDK. Once KYC is approved, the customer's status will be updated to **Active**.
  </Step>
  <Step title="Account (VIBAN) Opening">
Once KYC is approved, SuperChat's backend calls [Request account opening](apidog://link/endpoint/43947143). This is asynchronous: SimpliFi opens a dedicated VIBAN for the customer, together with the customer's wallet, and notifies SuperChat through the [Account Provisioned webhook](apidog://link/endpoint/43947144) (`CONSUMER_ACCOUNT_PROVISIONED`).

The VIBAN is uniquely associated with the customer and is used by the customer to transfer funds into their account.
  </Step>
  <Step title="Funding the Wallet">
The customer transfers funds to their dedicated VIBAN. Once the funds are received, the amount is credited to the customer's wallet.

The wallet holds the customer's whole balance. **All of the customer's cards spend directly from this one wallet balance**; cards do not have separate balances, and there is no need to move money from the wallet to a card.
  </Step>
  <Step title="Card Issuance">
After the Account Provisioned webhook arrives with `requestStatus` = `SUCCESS`, SuperChat calls **Create a Card**, specifying whether the customer needs a virtual or a physical card.

**Physical cards** are activated by the customer inside the card dashboard SDK. **Virtual cards** are activated by SuperChat's backend with **Activate a Virtual Card**; until then, the card dashboard asks the customer to contact support.
  </Step>
  <Step title="Card Usage">
The customer views their balance and cards, reveals card details, changes the PIN (physical cards) and sees transactions in the card dashboard SDK (see **SimpliFi WebSDK Integration Guide**). Card authorizations are approved against the shared wallet balance.
  </Step>
</Steps>

## End-to-End Flow

SuperChat App → Create User API → KYC SDK (ID scan, selfie, MPIN) → KYC Approved → Request Account Opening API → Account Provisioned webhook → Dedicated VIBAN + Wallet → Customer funds VIBAN → Wallet balance → Create Card → Card spending from the wallet

The wallet is the single source of funds: every card the customer holds spends from the same wallet balance.
