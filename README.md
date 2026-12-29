<p align="center">
  <img src="docs/screenshots/home-light.png" alt="Famic home screen" width="240">
</p>

<h1 align="center">Famic</h1>

<p align="center">
  A private app for one family: an encrypted chat, shared money, todo lists and an assistant.
</p>

<p align="center">
  <a href="https://github.com/abappi19/famic-app/releases/latest/download/famic.apk"><img alt="Download for Android" src="https://img.shields.io/badge/Download%20for%20Android-APK-3DDC84?style=for-the-badge&logo=android&logoColor=white"></a>
  &nbsp;
  <a href="https://famic.axonpack.dev"><img alt="Use on the web" src="https://img.shields.io/badge/Use%20on%20the%20web-famic.axonpack.dev-475A82?style=for-the-badge"></a>
</p>

Famic is for the people you live with. Your family talks in a chat only the family can read, keeps track of who paid for what, shares shopping lists and chores, and can ask each other where they are or how much battery is left. It runs on Android and in a browser, and it talks to a server that stores only encrypted messages.

This repository holds the Android releases, the issue tracker and the public docs. The app's source code is private.

## Screenshots

| Home | Weather and prayer times | Prayer times |
| :--: | :--: | :--: |
| <img src="docs/screenshots/home-light.png" width="220" alt="Home"> | <img src="docs/screenshots/weather-prayer-light.png" width="220" alt="Weather and prayer cards"> | <img src="docs/screenshots/prayer-times-light.png" width="220" alt="Prayer times"> |

| Money | Dark theme | A sheet in dark |
| :--: | :--: | :--: |
| <img src="docs/screenshots/money-light.png" width="220" alt="Money"> | <img src="docs/screenshots/home-dark.png" width="220" alt="Home in dark"> | <img src="docs/screenshots/sheet-dark.png" width="220" alt="New poll sheet in dark"> |

## What it does

### Chat

- A family thread and one-to-one threads, end-to-end encrypted with the Signal protocol (X3DH and the double ratchet)
- Replies, reactions, editing, deleting for everyone, forwarding and search through every message
- Photos, videos, files and voice notes up to 25 MB, encrypted like messages
- Polls, contact cards, GIFs, shared location (once or live), and link previews fetched on the sender's phone
- Sent, delivered and read ticks, typing lines, and a busy or away dot on a person's face
- Messages written offline are sent when the network returns
- Compare a safety number or QR code with someone in person to check their keys

### Family

- Start a family or join one with a single-use invite code or link. An admin lets you in
- Roles for admins, members and child accounts
- Ask a family member for a reading: battery, last seen, device status, location, screen time or app usage. Each person decides, reading by reading and person by person, whether Famic answers on its own (Auto), asks them first (Ask me), or declines (Off)
- Share a reading unprompted with Share now. Readings are taken only when someone answers or shares, never in the background

### Money

- Who paid, who it was for, equal or custom splits, categories and notes
- Income as well as spending, budgets, repeating entries and other currencies
- Who owes whom, worked out as the fewest payments
- Ask one person for money in the chat, and mark it paid when it is
- Export a month as a CSV file

### Todos

- Family and personal lists, and shopping lists
- Assign a task, set a due date, get a reminder on the day, and repeat it daily, weekly or monthly

### Home

- Faces of the family, weather for a city you pick, and prayer times with Sehri and Iftar if you switch them on. Nothing is looked up until you choose a city

### Assistant

- Ask questions about your family's data. It runs on a model downloaded to the phone, or through a provider you pick with your own API key (OpenRouter, OpenAI, Gemini, Hugging Face and others). The key stays in the phone's secure storage

### Backup, devices and the web

- Encrypted backup of your message history to your own Google Drive, daily, weekly or on demand
- Link another device by scanning a QR code, and see, rename or remove your devices
- Use Famic in a browser at [famic.axonpack.dev](https://famic.axonpack.dev). The browser has no sign-in: it works only after a signed-in phone scans its QR code, and it clears itself if that phone is removed or inactive for 14 days
- Push notifications that show who wrote and what they said. The phone decrypts them, so the push service never sees the text
- Light and dark themes, an optional PIN or fingerprint lock, and a switch that blocks screenshots

## Privacy and security

- Messages are encrypted on the sender's device, once for each of the family's devices. The server holds only ciphertext and deletes each copy as soon as the device collects it. Anything not collected is deleted after seven days
- The server can see who sent a message to which device, when, and how large it was. It cannot read the content
- Private keys stay in the phone's Keystore, or in sealed browser storage on the web
- Backups are encrypted on the device with a key derived from your password. If you forget the password, nobody can open the backup, including us
- Expenses and todos are stored on the server as ordinary rows, protected by sign-in and family membership. They are not end-to-end encrypted like messages

The full texts are at [Privacy policy](https://famic.axonpack.dev/privacy), [Terms](https://famic.axonpack.dev/terms) and [Delete your account](https://famic.axonpack.dev/delete-account). Copies are in this repository: [PRIVACY.md](PRIVACY.md), [TERMS.md](TERMS.md), [ACCOUNT-DELETION.md](ACCOUNT-DELETION.md). The permissions the app asks for, and why, are listed in [docs/permissions.md](docs/permissions.md).

## Install

1. Open the [latest release](https://github.com/abappi19/famic-app/releases/latest) on your phone, or tap the download button above, and download `famic.apk`.
2. Open the file. Android asks you to allow installs from your browser or file manager. Allow it for that app. Famic is not on the Play Store, so this step is expected.
3. Open Famic and create an account or join your family with an invite.

Famic needs Android only. There is no iOS app.

### Updates

- Famic downloads and installs updates itself. When a newer version is out, the app tells you and asks to update. You don't open a link or find a file.
- Most releases change only the app's JavaScript. They reach your phone over the air the next time the app opens, with no new APK. Those are marked "OTA update, no new APK" on the releases page.
- If your phone has a build from before in-app updates, install the latest APK from this page by hand once. After that, Famic updates itself.
- Release notes for every version are on the [releases page](https://github.com/abappi19/famic-app/releases). There is no separate changelog file.

## FAQ

**Is Famic on the Play Store?**
No, and it won't be. APKs come from this repository.

**Can the server read our messages?**
No. It stores ciphertext and has no key that opens it.

**What happens if I lose my phone?**
Set up Famic on the new phone and restore the backup from your Google Drive. The restored history shows, and the family sees the new phone as a new device. Remove the old phone from Settings on another device.

**Do I need a Google account?**
Only for the Drive backup. Chat, money and todos work without it.

**Does the assistant send our data anywhere?**
Only if you pick a cloud provider and give it your own key. A downloaded on-phone model sends nothing.

**Why do I see "New message" instead of the text?**
Android sometimes won't start the app in the background to decrypt a notification. Open the app and the text shows.

**Where do I report a bug or ask for a feature?**
In [Issues](https://github.com/abappi19/famic-app/issues/new/choose), or write to abappi2019@gmail.com.

## Roadmap

Family centers are next: a server you host for a larger group, in the way a Discord server hosts a community. When they ship, the source code for the family center will be published in this repository. The rest of the app stays closed source. See [docs/self-hosting.md](docs/self-hosting.md).

## Support

Email abappi2019@gmail.com. Security problems: see [SECURITY.md](SECURITY.md). Please follow the [code of conduct](CODE_OF_CONDUCT.md) in issues.

## Licence

Famic is proprietary software, free to download and use, with all rights reserved. The source code is not public. The full text is in [LICENSE](LICENSE). The open-source packages inside the app, and their licences, are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
