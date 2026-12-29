# Permissions

Famic asks for each permission when you first use the feature that needs it, except notifications. You can turn any of them off in Android's settings; the feature that needs it then stops working and the rest keeps going.

| Permission | What it is used for |
| --- | --- |
| Notifications | New messages, requests and reminders. Famic needs this one to run, and shows a screen until it is allowed. Control what shows in Settings, Notifications |
| Camera | Scanning the QR code that links another device. Nothing is recorded or saved |
| Microphone | Recording a voice message, only while you hold the record button |
| Contacts (read) | Sharing a contact in a chat. Famic opens the contact list and reads only the one you pick |
| Location (while using the app) | Sharing your location in a chat, or answering a family member's request for it |
| Location (all the time) | Answering a family member's location request while the app is closed. Famic asks for it only when you set location to Auto for someone |
| Usage access | Screen time and app usage readings for a family member who asks. Android sends you to its Settings screen to turn it on. Off by default |
| Foreground service | A short service, with a visible notification, that answers a request while the app is in the background. It stops when it has answered |
| Fingerprint and biometrics | The optional app lock |
| Run at start-up | Lets reminders and scheduled backups continue after the phone restarts |
| Sync settings | Shows Famic under your accounts in Android's Settings |
| Network state | Knowing when you are offline, so messages wait and go out later |

Famic also blocks these permissions even if a library asks for them: reading and writing shared storage, drawing over other apps, and writing contacts.

Readings such as location, battery and screen time are taken only when you answer a request or choose Share now, and each person you share with has a switch (Auto, Ask me or Off) for each reading. See the [privacy policy](PRIVACY.md) for what the server keeps.
