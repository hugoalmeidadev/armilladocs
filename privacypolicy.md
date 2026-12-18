# Armilla Privacy Policy

Last updated 18 December 2026

This policy covers Armilla for Android (`app.armilla.armilla`) and device sync with Armilla Desktop for Windows. Armilla’s developer is responsible for the processing described here and can be reached at [hugo.mpt.almeida@gmail.com](mailto:hugo.mpt.almeida@gmail.com).

## Your private ledger

You can use Armilla’s private ledger without creating an online account. Accounts, transactions, balances, budgets, investments, assets, Payables & Receivables, and their attachments stay in the app’s private storage on your device. Signing in leaves the private ledger on your device. When you use an online feature, such as device sync, household sharing, bank sync or a company report lookup, the information described below leaves your device for that feature. Receipt scanning recognises text on your device. Armilla does not send your receipts to a remote scanning service.

Armilla encrypts its ledger database with SQLCipher. Your PIN helps protect the database key and is separate from your optional online account password. If you enable biometric unlock, Android verifies your fingerprint or face and controls access to the key through Android Keystore. Armilla does not receive your biometric data. The developer cannot recover your private ledger or PIN.

## Optional online account

If you create an online Armilla account, Google Firebase Authentication processes your email address, account identifier, sign-in method, verification status, and credentials needed for sign-in. Google sign-in may also supply your Google profile name and photo URL. Firebase uses technical information such as your IP address to operate and secure authentication and prevent abuse. Google can process authentication data in the United States. [Firebase privacy and security](https://firebase.google.com/support/privacy)

We use this information to provide and secure the online services you choose, including sign-in, email verification, and password reset. Your Armilla @handle, account ID, and a hash of your email address can be stored in Cloud Firestore so Armilla can reserve your handle and associate it with the correct account. We keep this sign-in and handle information while your account exists. Google’s service logs follow Google’s retention schedules. Firestore stores the collaboration and referral records described below in Belgium. See [Delete your online account](#delete-your-online-account) for deletion options.

## Optional device sync

On supported versions, you can pair one Android phone with one Windows PC in **Settings → Device sync**. Both devices use the same encrypted backup as a starting point. Keep the backup, its passphrase and the pairing code private. Wi-Fi and USB transfer encrypted changes directly between the devices while both ledgers are open. Local sync works without an online account.

**Cloud sync with Armilla Connected** is off by default. If you enable it, your devices can exchange changes at different times. Each device syncs while Armilla is open, online and unlocked. With automatic sync enabled, it checks on return to the app, after edits and periodically while in use. You can also sync manually.

**What travels between devices.** Eligible Cash In, Cash Out and transfer changes include edits and deletions. The encrypted content can include amounts, currencies, dates, descriptions, notes, account, category, Party and Tag references, and identifiers used to match changes or resolve conflicts. Device sync excludes the backup file and attachments. Only the paired devices hold the keys to read these changes. Neither your PIN nor your backup passphrase is sent to the sync service.

**Optional labels.** If you enable **Send categories, parties and tags** on a device, the encrypted changes can include the categories and parent categories, Party names and types, and Tags needed for those Entries. This lets the other device add missing records. The option excludes contact links, photos and Party notes. Turning it off affects future messages. An encrypted message already in transit can still arrive.

**What the service processes.** To verify access, the phone sends Armilla’s service on Cloudflare a Firebase sign-in token and, where applicable, a Google Play purchase token. The PC uses a separate credential for this pairing. To route changes and prevent duplicate deliveries, the service stores encrypted changes, a pseudonymous pairing identifier, hashes of the account ID and PC credential, delivery identifiers, sender device type and expiry times. Network requests also expose technical information such as IP addresses, timing and message size. The service cannot read the encrypted Entries.

**Retention and controls.** The active queue removes each encrypted packet when the receiving device confirms it saved the changes or after seven days, whichever comes first. The sending device can resend outstanding changes after expiry. Pairing metadata expires 30 days after activation or the last renewal. Cloudflare’s [point-in-time recovery](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) can retain earlier encrypted content and metadata in recovery history for up to 30 additional days.

Pausing automatic sync or signing out on the phone can leave changes waiting for delivery. To revoke access for both devices and clear the active queue, use **Settings → Device sync → Cloud → Disconnect cloud sync** while online. Forgetting the pairing only on an offline device cannot withdraw a pending delivery. Deleting your online data or online account also clears the active cloud pairing and queue. These actions leave Entries already saved on either device in place.

## Connections and shared balances

Connections are optional. If you enable discovery by @handle, signed-in users can find your exact handle and send a connection request. Armilla stores the account IDs, handle, and request status needed to manage that connection.

**Email matching.** You decide whether other users can find you by email. For people who opt in, the Firestore directory stores a hash of the email address and the associated account ID. Armilla can check an individually linked contact or, if you enable **Find friends from Contacts** and grant Android Contacts access, check email addresses in your contacts when you open a person picker.

For these checks, Armilla sends a hash of each email address it checks to the directory. Someone who already knows an email address can match it to its hash. This feature keeps the original addresses, contact names, phone numbers and photos on your device. Armilla can temporarily keep matches in memory and saves only the people you select to your ledger. You can turn off matching in **Settings → Online account** and revoke Contacts access in Android settings.

When you choose to share a payable, receivable or payment, Firestore stores the parties’ account IDs, the sender’s @handle or verified email, the direction, amount, currency, date, and confirmation status. The other participant can see the shared details and respond. Other participants do not receive your categories, private notes, local payment accounts or private ledger through this feature. Optional shared activity alerts check for updates in the background. The Android alert itself contains no names or amounts.

**Entry confirmations.** When you select a connected Person for a Cash In or Cash Out, **Send for confirmation** is on by default. You can turn it off before saving. If you send the request, Firestore records both account IDs, the sender’s handle, amount, currency, direction, date and confirmation status. The other person can decline, link an existing Entry or record a corresponding Entry. Armilla keeps the local Entry IDs, payment accounts, categories, descriptions, Tags and attachments out of this request.

## Shared Groups

Where this feature is available, joining or creating a Shared Group is optional. Firestore stores the group name, membership, display names, invitations, expenses you choose to publish, and repayment records. A shared expense can include its label, date, amount, currency, payer, and members’ shares. Group members can see their group’s shared history. Armilla excludes the original Entry ID, payment account, private notes, Tags and attachments from the shared Group record.

**Fewer payments.** If you propose a settlement plan, Firestore records the group members involved, the expenses covered, the currency, proposed transfers, amounts, member decisions and repayment confirmations. Members can review the plan. It takes effect when all active members approve it. Armilla records payments you report or confirm. It does not move money between bank accounts.

We use this information to operate groups, manage invitations and access, calculate shared balances, and record repayments. If you delete your online data or account, we remove your group access, account links, and group display name. Shared expense labels, settlement plans and repayment history can remain for other members to maintain their records. Your participant name is shown as **Former member**.

## Household finance

You can manage a household on your device. If you invite someone or join an online household, Armilla uses Cloud Firestore to manage access and keep shared information in sync. It stores the household name, account and member IDs, display names, roles, and invitation details. Invitees can see the household name and who invited them. Invitations expire after 24 hours.

**What members can see.** When you share a household account, members can see its name, currency, opening balance, ownership rules and shares, and the history made available for that account. You review and confirm the sync in Armilla. It can include cleared movements from the date shown in the review, including who paid and who benefited, and later corrections. Shared records can include the date, time, amount, transaction type, member attribution, and amounts used to calculate household income and spending. Armilla uses references specific to the shared account to match records and avoid duplicates. Private descriptions, payees, categories, original bank references, and receipt images are excluded from this sync.

**Splitting costs.** You can include a purchase paid from a personal account when working out who owes whom. If you choose to send a settlement request, the recipient receives the shared balance details described above. Splitting a receipt by item in a household or group calculates member shares on your device. The receipt image and item breakdown stay on your device when you share those amounts.

The household owner can also share a plan with a currency, spending limit, goal names, targets, amounts allocated, deadlines, and planned contributions by member. Current members, including people who join later, can see the shared plan and shared account history. Joining a household does not give others access to your entire private ledger.

**Optional personal net worth.** In **Household → Overview → Shared net worth totals**, you can review how much of your personal net worth is already counted through linked household accounts. If you choose to share the remainder, Armilla saves that amount, its currency and the date in Cloud Firestore under your household membership. Current members can see it and include it in the household total. This avoids counting the same money twice. The snapshot excludes your private account names, holdings and transactions. Members who know your other balances may be able to infer your total net worth.

You can update or withdraw your snapshot on the same screen. Firestore keeps the latest snapshot until you replace or withdraw it, the household membership changes or the set of shared accounts changes. Either kind of change clears all members’ snapshots. Deleting your online data or account removes your membership and clears these snapshots too. Withdrawal cannot remove copies other members have already saved.

**Leaving and deletion.** Leaving or deleting your online data or account removes your membership, display name, and account link. The household retains shared account records and past contributions for remaining members. Stopping online sharing for an account removes that account and its history from the household online. If you are the last member, you must stop sharing all household accounts before leaving or completing deletion. Removing access cannot erase records already saved in another member’s own ledger.

## Referrals

If you use referrals, Firestore stores the invitation code, the associated Armilla account IDs, signup and activation dates, and reward counts. When a new user signs up with a code and verifies their email, Armilla records the claim and credits the inviter. The signup link is removed after the reward is credited. An activated reward is also cached on the device so it can work offline.

We delete your active referral code, credits, and any unfinished referral signup when you delete your online data or account. We retain a hash of the verified email address with a claim marker to prevent the same email from earning a repeat reward, including if the account is recreated. The marker contains no ledger information and currently has no automatic expiry.

## Usage analytics

**Share usage analytics** is off by default. You can enable or disable it under **Settings → Online account → Share usage analytics**, with or without an online account. We use it with your consent to understand which features are used and improve Armilla. Switching it off stops future collection and resets the Analytics data stored by the app on your device. Earlier data already sent follows the Analytics retention settings for the property. Those settings apply to event-level data, and aggregated reports can retain historical statistics. [Google Analytics data retention](https://support.google.com/analytics/answer/7667196)

When enabled, Armilla sends fixed events such as feature visits, setup milestones, and use of receipt scanning, backups, and CSV import. These events contain no ledger details, amounts, receipt contents, exported files, search text, or email address. Google Analytics for Firebase can also collect standard information such as app and Android versions, device model, approximate location from network information, sessions, a per-installation identifier, and Google Play purchase events. Armilla disables advertising ID collection and automatic screen reporting. We do not sell personal data or use it for advertising. [Firebase Analytics data collection](https://support.google.com/firebase/answer/6318039) · [Automatically collected events](https://support.google.com/analytics/answer/9234069)

## Optional bank sync

Bank sync is an optional, read-only feature of Armilla Connected. You choose a supported bank and authorise access with that bank. Armilla uses [YAXI](https://yaxi.tech/) to retrieve account details, booked balances and recent transactions. You can refresh manually.

**Automatic refresh.** On versions that offer it, automatic refresh is off by default. To enable it for a particular account, open **Accounts → Bank connections**, select the account, turn on **Automatic refresh** and approve recurring read access with your bank. Android then checks for transactions roughly once a day when a network connection is available, even while Armilla is closed or your ledger is locked. If the bank requires your approval again, automatic checks pause until you reconnect.

**What leaves your phone.** For both manual and automatic requests, Armilla sends your sign-in token and, where applicable, a Google Play purchase token to Armilla’s services hosted on Cloudflare to verify your account and subscription with Firebase and Google Play. A request for transactions also sends the selected account’s full IBAN, currency and requested start date so the service can sign the read-only request. The service excludes the IBAN from its usage records. To enforce monthly limits, it stores a hash of your Armilla user ID, the month and a request count. It clears older months when it next reserves a request in a new month.

**Bank access and diagnostics.** You sign in with your bank. YAXI processes banking data in an isolated computing environment and returns the results to your device. During bank sync, Armilla’s billing and bank sync services do not receive your bank login credentials, balances or transaction history. YAXI creates a temporary encrypted diagnostic archive for each call. It may contain personal data. Sharing an archive with YAXI for support requires your informed consent. YAXI deletes shared archives when the issue is resolved or within 14 days, whichever comes first. See [YAXI’s diagnostic documentation](https://docs.yaxi.tech/diagnostics.html).

**What stays on your phone.** The encrypted ledger keeps the bank name and ID, an account identifier derived from the IBAN and currency, the last four characters of the IBAN, the linked Armilla account and your review progress. The full IBAN used for refresh is kept in a device-only record. With automatic refresh enabled, Armilla also keeps the bank’s reusable authorisation, subscription proof where applicable, and transactions awaiting review in private storage encrypted with a key protected by Android Keystore. Armilla excludes these records and the full IBAN used for refresh from backups. To add downloaded transactions to your ledger, unlock Armilla, select **Review downloaded transactions** and confirm the Entries you want to save.

**Stopping automatic refresh.** Turn off **Automatic refresh** for the account to stop scheduled checks and remove the saved authorisation and subscription proof used for them. Transactions already downloaded remain available for review. Unlinking the account removes the saved link and its pending downloads. Signing out of Armilla or erasing the ledger also clears the saved authorisation and pending downloads. Entries you already imported remain in your ledger when you unlink or sign out. To revoke the authorisation at your bank, use the bank’s access settings or contact the bank.

## Exchange rates and market prices

- **Automatic exchange rates.** If enabled, your device fetches rates directly from Frankfurter. It requests the same currency list for all users, with no account identifier or ledger data. The provider receives the network information needed to serve the request, including your IP address. You can turn off downloads in Exchange Rates and keep using saved and manual rates. [Frankfurter](https://frankfurter.dev/)
- **Market prices.** If you connect your own EODHD API key in a supported build, Armilla stores it in your local ledger database. Requests go directly to EODHD and include your key, a market search term or listing symbol, and a date range when needed. Armilla does not send your holdings, quantities, or transactions to EODHD. You can disconnect it in Settings. [EODHD privacy policy](https://eodhd.com/financial-apis/privacy-policy)

## Company reports and financial calendar

**Directory and calendar.** You can search the company and security directory on your device. When Armilla refreshes its calendar or announcement archive, it downloads the same public files for everyone from Armilla’s service on Cloudflare. Cloudflare receives the network information needed to serve the files, including your IP address. Armilla matches companies on your device. The download does not identify your portfolio, the companies you follow or your directory searches.

**Direct lookups.** If you use **Company reports**, your device can contact the source you select. Armilla searches the SEC ticker list on your device. Looking up a specific SEC company or its figures sends its public identifier (CIK) to the US Securities and Exchange Commission. An XBRL search sends the company name or identifier (LEI) you submit to XBRL International. Fetching filings or figures can also send the company identifier or the path to a particular report. Use only public company information in the search field.

**Updates and storage.** If you enable **Check daily on unlock** with Armilla Connected, the app can use the linked company identifier to check for new filings when you unlock the ledger, up to once a day per eligible company. You can turn this off or unlink the company in **Company reports**. Armilla saves links, recent filing details, read status and downloaded figures in your encrypted ledger. Unlinking the last security for a company removes its cached figures.

The source receives your IP address and can infer your interest in a company from these requests. Armilla sends no ledger IDs, holding quantities or transaction amounts to these sources. The sources manage their own request logs and retention. See the [SEC privacy notice](https://www.sec.gov/about/privacy-information) and [XBRL International privacy policy](https://www.xbrl.org/the-consortium/about/legal/privacy-policy/). Opening an original report or investor website in your browser connects you to the site you choose.

## Android access, reminders, and Google Play

- **Contacts.** With your permission, Armilla can read Android Contacts so you can choose a contact and link it to a Person in your ledger. For optional email matching, see [Connections and shared balances](#connections-and-shared-balances). If you add an Armilla shortcut through your contacts app, it carries an internal reference without balances or other financial details. Your contacts app can sync that shortcut according to its own settings.
- **Biometrics and notifications.** Armilla uses Android’s biometric prompt if you enable it. Android also schedules reminders and can restore them after a restart or vibrate for them. Pending notification text can sit outside the encrypted ledger so it can appear while the app is locked. You can turn reminders off in Armilla or Android settings.
- **Network access and billing.** Supported builds use Internet access for the online features described above. Armilla checks connectivity for Play purchase verification. Google Play handles purchases, subscriptions, and payment details. Armilla receives purchase and entitlement information needed to enable or restore paid access. Google Play also handles its own installation and diagnostics data. [Google Privacy Policy](https://policies.google.com/privacy)
- **Feedback.** Contact Armilla opens an email draft in your email app. If you send it, we receive your email address, message, any rating you include, and the app and Android versions when available. We use and keep correspondence as needed to respond, handle your request, or meet legal obligations.

## Google Play Integrity checks

To detect abuse, Armilla may request a Google Play Integrity check when verifying an Armilla Connected purchase or retrieving bank accounts, balances, or transactions. These checks run independently of usage analytics. Using your private ledger offline does not trigger a check.

Armilla sends Google Play a cryptographic hash calculated from your account ID and the specific request. The hash lets Armilla check that the response belongs to that request without putting the raw account ID, purchase token, or bank details in the hash field. Google Play also processes app details such as the package, version, and signing certificate, Play licence status, and device security information including attestation certificates and tokens. Google says this data is encrypted and deleted after a fixed retention period. See [Google Play Integrity data practices](https://developer.android.com/google/play/integrity/terms).

Armilla’s service on Cloudflare sends the integrity token to Google for verification. Armilla may log the request category and a general result, such as whether Google recognised the app version. Armilla keeps no per-user integrity history and sends no verdict to usage analytics. These checks are for monitoring only. Armilla does not deny access based on the result, a missing token, a rooted device, or your choice of operating system.

## Backups and exports

Armilla can create encrypted backups protected by a separate passphrase. Transaction CSV exports can be plain text or passphrase-protected. Armilla saves or shares the file where you choose. If you send a file to another app or cloud storage service, that service’s privacy practices apply. Keep the passphrase safe if you need to restore a protected file.

**Sharing an Entry outside Armilla.** When you use Android’s share menu, the app you choose can receive an image, text and a link containing the Entry summary. Depending on the Entry, this can include its type, date, time, amounts, title and Party. The link encodes the summary without encrypting it. Anyone with the link can read the included details and forward them. Check the preview before sharing. Privacy mode hides amounts and account names in the shared copy. The recipient’s copy is independent of your ledger. Editing or deleting the Entry later cannot recall a shared copy.

## Delete your online account

**In Armilla:** Open **Settings → Online account → Delete account and online data** and confirm your identity. This removes your Armilla sign-in, @handle, connections, discovery settings, shared balance records, invitations, and referral codes and rewards. It also removes any shared Entry requests, your household membership, your shared net worth snapshot and the [cloud sync pairing and pending deliveries](#optional-device-sync). Shared Group and household history and the referral claim marker can remain as described above.

**Without the app:** [Email a request to delete your Armilla account](mailto:hugo.mpt.almeida@gmail.com?subject=Delete%20my%20Armilla%20account). Include the email address linked to the account. We may ask you to verify that you own it. Please leave out passwords, PINs, backup passphrases, and financial records.

### Delete online data and keep your account

Open **Settings → Online account → Delete online data** and confirm your identity. This clears your [cloud sync pairing and pending deliveries](#optional-device-sync), removes the online collaboration and referral data listed above, and leaves shared groups and households. The same retention limits and last-member requirements apply. Your sign-in and @handle remain available. You can also [email a request to delete your online data](mailto:hugo.mpt.almeida@gmail.com?subject=Delete%20my%20Armilla%20online%20data) and specify that you want to keep the account.

Armilla retains a technical record of an online data reset to prevent old devices from re-uploading deleted requests. On full account deletion, it retains a deletion record to prevent old sessions from resuming access. These records currently have no automatic expiry.

Your private ledger, exported files, and Google Play subscription are managed separately. Use **Settings → Delete all data** to erase the ledger on your device, or uninstall Armilla. Save a backup first if you want to keep your data. Manage any subscription through Google Play.

## Privacy rights and contact

Depending on the law that applies, you may have the right to access, correct, erase, or receive a copy of your personal data, restrict or object to processing, or withdraw consent. To exercise your rights or ask a question, contact [hugo.mpt.almeida@gmail.com](mailto:hugo.mpt.almeida@gmail.com). You can also complain to your local data protection authority. In Portugal, this is the [Comissão Nacional de Proteção de Dados (CNPD)](https://www.cnpd.pt/cidadaos/participacoes/).

Armilla is not directed at children below the minimum age applicable in their country. If you believe a child has supplied personal data contrary to these requirements, contact us so we can review it.

The date at the top identifies this policy revision.
