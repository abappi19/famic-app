# Privacy policy

Effective date: 29 December 2026

This policy is at https://famic.axonpack.dev/privacy.

Famic is run by axonpack, abappi2019@gmail.com ("we"). This page says what the app stores, where, and for how long. Questions or requests: axonpack, abappi2019@gmail.com.

## What we store

| Data | Where | Who can read it | How long |
|---|---|---|---|
| Account details (display name, sign-in identifier, role in the family) | Our server | You and the members of your family | Until you delete your account |
| Chat messages | Your devices. The server holds only encrypted text until the recipient's device collects it, then deletes it. | The people in the chat. We cannot read them. | On the server: until delivered. Undelivered messages are removed after 7 days. |
| Attachments (photos, voice notes, files) | Your devices. The server holds only an encrypted file until every recipient device has downloaded it. | The people in the chat. We cannot read them. | On the server: until every recipient device has downloaded it, and 30 days at most. On your device: a decrypted copy sits in a size-capped cache. |
| Encryption public keys (identity key, prekeys) | Our server | Other family members' apps, to start a chat | Until you delete your account or link a new device |
| Expenses and income (family and per member) | Our server | Members of your family, enforced by sign-in. These are not end-to-end encrypted, so the server operator can technically read them. | Until you delete the entry, your account or the family |
| Todos, requests (what was asked, and any amount) and shared lists | Our server | Same as expenses | Same as expenses |
| Push token and your notification choice for that device | Our server | Us, and the push service that delivers notifications | Until you log out, delete your account, or the token stops working |
| Phone number and when you verified it, if you choose to verify it | Our server | You and the members of your family | Until you remove the verification or delete your account |
| Backup key, if you use Drive backup: a random key that opens your backup file | Our server | Your signed-in devices. We can read the key, but the backup file is in your Drive, which we can't reach. | Until you delete your account |
| Basic technical logs (time, request path, status, IP address) | Our server | Us | 14 days |

## What we cannot see

- Message text and media. They are encrypted on your device. Keys never leave your devices.
- Your AI key. It stays on your own devices. Your phone sends it, end-to-end encrypted, to the browsers you link to it.
- Your Drive backup. We keep the key that opens it, but the file is in your Google Drive and we can't reach it.

## Push notifications

In Settings, under Notifications, you choose what a push may say on each device:

- Show content (the default): the push contains no message text, names or amounts. It only tells the app to wake up and fetch. The app decrypts the message and shows the notification on your device.
- Hide content: our server writes the notification itself, for example "Alice sent a photo". It contains the sender's display name and the kind of thing they sent, and Google's push service carries it to your device. The message itself stays encrypted.
- Off: nothing is pushed to that device.

For hide content to work, the app tells our server what kind of thing each message is, unencrypted: a message, photo, video, voice note, file, GIF, location, live location, poll, contact, reaction, edit, delete or receipt, and whether it went to the family chat. Nothing more. The server uses this to write the notification and doesn't store it. Google's push service sees that a notification was sent to your device, and when.

A family sharing request is the one exception. So your phone can answer it, our server always sends a silent wake push for a request, even when your notifications are off or set to hide content. It carries no content and shows nothing by itself: it only tells the app to wake and answer.

A browser you link to your phone gets pushes only after you turn notifications on there, in Settings or from the prompt after linking, and allow them when the browser asks. The same choice then applies to it. The push goes through Google's Firebase Cloud Messaging and then your browser's own push service (Google for Chrome, Mozilla for Firefox, Apple for Safari, Microsoft for Edge), which sees that a notification was sent to that browser, and when. With show content, a browser with no Famic tab open shows a plain "Famic: New message", because the message can only be decrypted inside the app; an open tab shows the message itself. Sharing requests are never pushed to a browser. Unlinking or signing out removes the browser's push registration.

## AI assistant

The assistant is optional. You enter your own API key for the provider you choose: Free AI (freeai.com), OpenRouter, OpenCode, OpenAI (ChatGPT), Google (Gemini), Hugging Face, or any other service you type in. Your requests go from your device straight to that provider, not through our server. They contain your prompt and any family data you let the assistant use. The provider's privacy policy then applies. Your phone also sends the provider, model and key to the browsers you link to it, end-to-end encrypted like a message, so our server can't read them and nobody else in your family gets them. We never see the key or the requests.

## Google Drive backup

Backup is optional. Your phone encrypts your chat history, settings and attachments with a random backup key, then uploads the file to the hidden app-data folder in your own Google Drive. The backup key is kept on our server with your account, and only your signed-in devices can fetch it. Google has the file but not the key. We have the key but can't reach your Drive. Neither of us can read the backup alone. To restore on a new phone, sign in to the same Famic account and connect the same Google account. When you delete your account we delete the key, and a backup left in your Drive can no longer be opened. You can turn backup off and delete the file from your Drive.

## Link previews

When you send a link, your phone asks our server to read the page's title, description and a small image, and puts them inside the encrypted message. Our server sees the address it fetches and your account. The people you send it to never contact the site. You can turn this off in Settings, then Privacy, and links then go as plain text.

## Location sharing

In chats, Famic reads your location only when you choose Location, and only to send it to the people in that chat. It travels inside the encrypted message, so our server cannot read it, and the app loads no map tiles, so no map service sees it either. A live share sends updates while the app is open until the time you chose or until you stop it. Opening a place in your maps app is your phone's choice of app and its own privacy policy.

## GIF search

If the server has GIF search turned on, the GIF button in a chat searches GIPHY or Tenor through our server. The provider sees our server and a hashed code that stands for your account, never your name, IP address or messages. The previews you scroll through load straight from the provider's servers, so they see your IP address then. A GIF you send is downloaded by your phone and sent like a photo, encrypted, so the people you send it to never contact the provider.

## Weather and prayer times

Both are off until you save a place on the weather screen. The city name you type is sent to Open-Meteo to find its coordinates. If you choose Use my location instead, your phone reads its location, rounds it to about a kilometre and keeps it on the phone. It reads it again when you open the weather screen. The coordinates of your saved places go to Open-Meteo for the weather. For prayer times, the coordinates of the place you pick go to Aladhan, with the calculation method, Asr method and high-latitude rule you chose. Your own minute adjustments and which prayers notify you stay on the phone. Both services also see your IP address. We don't send them anything else and they don't get your name or account.

## Crash reporting

Off unless you turn it on. Reports are scrubbed before they leave your device: no message text, names, amounts, keys or tokens. They include the app version, device model, Android version and the error trace. Reports go to Sentry, which keeps them for 30 days.

## Phone verification

Verifying your phone number is optional. It puts a check next to your name, and you still sign in with your username and password. Google's Firebase sends the SMS with the code, so Google gets your number. The app picks the code out of that SMS by itself and never asks to read your messages. Our server keeps the number and the time you verified it, and your family can see the number. You can remove it from your profile at any time.

## Who else gets data

- Google, through Firebase Cloud Messaging, to deliver notifications. Push goes only through it.
- Google, through Firebase Authentication, to send the code when you verify your phone number.
- Google, if you use Drive backup (used only for your own encrypted backup).
- Your AI provider, if you use the assistant.
- GIPHY or Tenor, for GIF search, only when you open the GIF picker.
- Open-Meteo, for weather, and Aladhan, for prayer times, only after you save a place.
- Cloudflare, which carries traffic to our server through a tunnel and hosts the web app.

We don't sell data, show ads or use analytics.

## Family sharing

Famic does not collect your phone's status in the background. A family member sees a reading only when they ask for it, and only if your setting allows them. They can ask for battery and last seen, device status (volume, ringer, network), connected devices, location, screen time, time on media, app totals and time per app.

For each person and each reading you choose one of three: answer on its own, ask you first, or decline. A spouse and parents can always see battery and last seen. You can also turn off reading time on media for the whole phone. For a child under 13, a parent sets this and consents for the child; until the child turns 13 the parent's choices apply, and after that the child's own do. Our server keeps how members are related (spouse, parent, child, sibling) and the word you picked for it, such as Wife or Dad, because the defaults follow it.

The request and the answer are ordinary encrypted chat messages: they show in your thread with that person, stay in your history and backup, and the server deletes them once delivered. Only the devices of the people you allow can read them. A reading is taken on your phone at the moment you answer and is never stored on our server. You can also share a reading without being asked, with one person or with the whole family chat; then everyone in that chat can read it.

To answer while the app is closed, the phone shows a brief notice that it is answering a request, then stops — there is no notice that stays up, and nothing runs in between. Deleting your account ends all of this.

## Android account and background sync

On Android, Famic adds an account to your phone's Settings → Accounts under your username. It holds only the username: no password and no token. About every 30 minutes, when Android allows it, the phone uses that account to check the server for messages a push missed, the same check a push starts. It collects nothing new and never reads or sends family sharing readings. You can turn the sync off there; removing the account signs Famic out on that phone.

## Family members and children

Everyone in your family can see the family's expenses and todos. Admins can see the member list and remove members. Children under 13 use Famic only inside a family run by a parent or guardian, who consents for them and manages their settings.

## Your choices and rights

- Export your expenses, todos and profile as JSON from Settings.
- Delete your account in the app or at https://famic.axonpack.dev/delete-account. Deletion is explained there.
- Ask us for a copy of your data, a correction, or deletion at axonpack, abappi2019@gmail.com. We answer within 30 days.

## Security

Messages use the X3DH key agreement and the double ratchet. Traffic uses TLS. Server data is on our own server, with the API and database behind a Cloudflare tunnel. Every night we back up the server database to our own server, and keep each backup for 14 days. The backups are not encrypted. They hold what the live database holds, so they contain no message text. Deleted data leaves them within 14 days. No system is perfectly safe. If we find a breach that affects you, we will tell you by email and in the app.

## Changes

If this policy changes in a way that matters, we will announce it in the app at least 30 days before it applies.
