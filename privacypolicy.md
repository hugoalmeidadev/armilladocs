# Armilla Privacy Policy

Last updated 26 November 2026

This policy covers Armilla, the Android personal finance app (`app.armilla.armilla`). Armilla’s developer is responsible for the processing described here and can be reached at [hugo.mpt.almeida@gmail.com](mailto:hugo.mpt.almeida@gmail.com).

## Your private ledger

You can use Armilla’s private ledger without creating an online account. Accounts, transactions, balances, budgets, investments, assets, Payables & Receivables, and their attachments stay in the app’s private storage on your device. Signing in does not upload or sync the ledger. Receipt scanning recognises text on your device. Armilla does not send your receipts to a remote scanning service.

Armilla encrypts its ledger database with SQLCipher. Your PIN helps protect the database key and is separate from your optional online account password. If you enable biometric unlock, Android verifies your fingerprint or face and controls access to the key through Android Keystore. Armilla does not receive your biometric data. The developer cannot recover your private ledger or PIN.

## Optional online account

If you create an online Armilla account, Google Firebase Authentication processes your email address, account identifier, sign-in method, verification status, and credentials needed for sign-in. Google sign-in may also supply your Google profile name and photo URL. Firebase uses technical information such as your IP address to operate and secure authentication and prevent abuse. Google can process authentication data in the United States. [Firebase privacy and security](https://firebase.google.com/support/privacy)

We use this information to provide and secure the online services you choose, including sign-in, email verification, and password reset. The account record is kept while your account exists. Google’s service logs follow its own retention schedules. See [Delete your online account](#delete-your-online-account) for deletion options.

## Shared Groups

Where the pilot is available, joining or creating a Shared Group is optional. The group name, membership and display names, invite information, expenses you choose to publish, and repayment records are stored in Google Cloud Firestore. A shared expense can include its label, date, amount, currency, payer, and members’ shares. Members can see their group’s shared history. The original Entry ID, payment account, private notes, Tags, and attachments stay in your local ledger.

This information is used to operate the group, calculate balances, manage invites and access, and record repayments. If you delete your online account, we remove your group access, account links, and group display name. Shared expense and repayment history can remain for the other members, with the participant shown as **Former member**. Expense labels you previously shared can remain in that history. A separate deletion marker is retained for security to prevent old sessions from regaining access.

## Usage analytics

**Share usage analytics** is off by default. You can enable or disable it under **Settings → Usage analytics**, with or without an online account. We use it with your consent to understand which features are used and improve Armilla. Switching it off stops future collection and resets the Analytics data stored by the app on your device. Earlier data already sent follows the Analytics retention settings for the property. Those settings apply to event-level data, and aggregated reports can retain historical statistics. [Google Analytics data retention](https://support.google.com/analytics/answer/7667196)

When enabled, Armilla sends fixed events such as feature visits, setup milestones, and use of receipt scanning, backups, and CSV import. These events contain no ledger details, amounts, receipt contents, exported files, search text, or email address. Google Analytics for Firebase can also collect standard information such as app and Android versions, device model, approximate location from network information, sessions, a per-installation identifier, and Google Play purchase events. Armilla disables advertising ID collection and automatic screen reporting. We do not sell personal data or use it for advertising. [Firebase Analytics data collection](https://support.google.com/firebase/answer/6318039) · [Automatically collected events](https://support.google.com/analytics/answer/9234069)

## Exchange rates and market prices

- **Automatic exchange rates.** If enabled, your device fetches rates directly from Frankfurter. It requests the same currency list for all users, with no account identifier or ledger data. The provider receives the network information needed to serve the request, including your IP address. You can turn off downloads in Exchange Rates and keep using saved and manual rates. [Frankfurter](https://frankfurter.dev/)
- **Market prices.** If you connect your own EODHD API key in a supported build, Armilla stores it in your local ledger database. Requests go directly to EODHD and include your key, a market search term or listing symbol, and a date range when needed. Armilla does not send your holdings, quantities, or transactions to EODHD. You can disconnect it in Settings. [EODHD privacy policy](https://eodhd.com/financial-apis/privacy-policy)

## Android access, reminders, and Google Play

- **Contacts.** With your permission, Armilla can read Android Contacts so you can choose a contact and link it to a Person in your ledger. Identity details you choose to copy stay in Armilla’s local storage. If you add an Armilla shortcut through your contacts app, it carries an internal reference without balances or other financial details. Your contacts app can sync that shortcut according to its own settings.
- **Biometrics and notifications.** Armilla uses Android’s biometric prompt if you enable it. Android also schedules reminders and can restore them after a restart or vibrate for them. Pending notification text can sit outside the encrypted ledger so it can appear while the app is locked. You can turn reminders off in Armilla or Android settings.
- **Network access and billing.** Supported builds use Internet access for the online features described above. Armilla checks connectivity for Play purchase verification. Google Play handles purchases, subscriptions, and payment details. Armilla receives purchase and entitlement information needed to enable or restore paid access. Google Play also handles its own installation and diagnostics data. [Google Privacy Policy](https://policies.google.com/privacy)
- **Feedback.** Contact Armilla opens an email draft in your email app. If you send it, we receive your email address, message, any rating you include, and the app and Android versions when available. We use and keep correspondence as needed to respond, handle your request, or meet legal obligations.

## Backups and exports

Armilla can create encrypted backups protected by a separate passphrase. Transaction CSV exports can be plain text or passphrase-protected. Armilla saves or shares the file where you choose. If you send a file to another app or cloud storage service, that service’s privacy practices apply. Keep the passphrase safe if you need to restore a protected file.

## Delete your online account

**In Armilla:** Open **Settings → Online account → Delete online account** and confirm your identity.

**Without the app:** [Email a request to delete your Armilla account](mailto:hugo.mpt.almeida@gmail.com?subject=Delete%20my%20Armilla%20account). Include the email address linked to the account. We may ask you to verify that you own it. Please leave out passwords, PINs, backup passphrases, and financial records.

Deleting the online account removes the Armilla sign-in record and associated account links. See Shared Groups above for the shared history and security information that can remain. Your private ledger, exported files, and Google Play subscription are managed separately. Use **Settings → Delete all data** to erase the ledger on your device, or uninstall Armilla. Save a backup first if you want to keep your data. Manage any subscription through Google Play.

## Privacy rights and contact

Depending on the law that applies, you may have the right to access, correct, erase, or receive a copy of your personal data, restrict or object to processing, or withdraw consent. To exercise your rights or ask a question, contact [hugo.mpt.almeida@gmail.com](mailto:hugo.mpt.almeida@gmail.com). You can also complain to your local data protection authority. In Portugal, this is the [Comissão Nacional de Proteção de Dados (CNPD)](https://www.cnpd.pt/cidadaos/participacoes/).

Armilla is not directed at children below the minimum age applicable in their country. If you believe a child has supplied personal data contrary to these requirements, contact us so we can review it.

The date at the top identifies the latest version of this policy.
