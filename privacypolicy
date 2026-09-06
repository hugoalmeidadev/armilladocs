Privacy Policy for armilla
Last updated: 6 September 2026

armilla (app.armilla.armilla) is a personal finance app that runs entirely on your phone.

armilla collects no personal data, and sends nothing anywhere. There is no account to create, no server to sign in to, and no analytics. This is not a promise about intent — the app is built without permission to use the network at all, so it could not send your data even if a component tried to.

What armilla stores
Everything you enter — accounts, transactions, categories, budgets, assets, investments, reminders and their attachments — is stored in a database file in armilla's private storage on your device. Android keeps that storage isolated from other apps.

That database is encrypted with SQLCipher. The key is derived from the PIN you choose when you first set the app up, using Argon2id. armilla does not store your PIN, and cannot recover it or the data if you forget it.

If you turn on biometric unlock, the key is held in the Android Keystore and released after your fingerprint or face is verified by the system. armilla never receives your biometric data; Android only tells it whether verification succeeded. Your PIN always remains available as a fallback.

None of this leaves your device unless you choose to export it.

Permissions, and what each is for
Permission	Why armilla asks
USE_BIOMETRIC, USE_FINGERPRINT	To offer fingerprint or face unlock instead of typing your PIN. Optional.
POST_NOTIFICATIONS	To show reminders you have set. Asked for only when you turn reminders on; the app works without it.
VIBRATE	So a reminder can buzz rather than appear silently.
RECEIVE_BOOT_COMPLETED	To restore your scheduled reminders after the phone restarts. Without it they would be silently lost.
armilla does not request the INTERNET permission. You can verify this yourself: any APK analyser, or Android's own app info screen, will list the permissions above and no network access.

Backups and exports
You can export an encrypted backup of your data. When you do:

The backup is encrypted with AES-GCM under a passphrase you choose, which is separate from your PIN and is not stored anywhere by the app.
armilla hands the file to Android's share sheet, and you decide where it goes — another app, cloud storage, a computer, or a file on the device.
Once you send a backup somewhere, this policy no longer governs it. It is then subject to the privacy practices of wherever you put it. If you save a backup to a cloud service, that service holds the file. It is encrypted, and without your passphrase it is unreadable — but it is out of armilla's hands, and losing the passphrase means losing the backup.

Reminders
Reminders are scheduled by Android on your device. The text of a pending reminder is held by the system's notification scheduler, which is private to armilla but sits outside the encrypted database — this is how Android is able to show a reminder while the app is locked. armilla therefore keeps reminder wording deliberately non-specific, and reminder text is the one part of your data not protected by your PIN.

What armilla does not do
No analytics, telemetry or usage tracking.
No crash or diagnostic reporting.
No advertising, and no advertising identifiers.
No third-party SDKs that collect data.
No selling or sharing of data, because none is collected.
No profiling, and no automated decisions about you.
Google Play
If you install armilla from Google Play, Google collects information about the installation itself — such as the fact of the download and, where you have enabled it in your device settings, crash reports. That collection is Google's, governed by Google's Privacy Policy, and happens whether or not you ever open the app. armilla receives none of it.

Children
armilla is not directed at children and knowingly collects no data from anyone, of any age.

Your data, your control
Because everything stays on your device, there is no request to make of anyone to see, export or erase your data:

See it — it is all in the app.
Export it — Settings, then Backup & restore.
Erase it — uninstalling armilla removes the encrypted database and the key material with it. This is permanent. Export a backup first if you want to keep anything.
Changes to this policy
If this policy changes, the date at the top changes with it. Because armilla cannot reach the network, it cannot notify you in-app; the current version will always be at the address this policy is published from.

Contact
Questions about this policy: hugo.mpt.almeida@gmail.com
