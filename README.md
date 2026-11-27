# WeUpload

**A Mac app for WeTransfer, built for big files.** Uploads and downloads pick up where they left off, and every uploaded file is checksum-verified.

### [⬇ Download WeUpload 1.0](https://github.com/spooneta/weupload-app/releases/latest)

macOS 15 or newer, on Apple silicon or Intel. Free.

![WeUpload](screenshots/send.png)

## Why WeUpload instead of the browser

- **It never starts over.** If your connection drops, or you quit or restart your Mac, the transfer continues from where it stopped.
- **Every file is verified.** When an upload finishes, each file's checksum (CRC32) is compared with the copy on WeTransfer, so a corrupted file is caught.
- **Requests in one place.** Send a request link, get notified when files arrive, and grab everything with **Download All**.
- **Resumable downloads.** Paste any WeTransfer link; big downloads survive dropped connections too.
- **Edit after sending.** Change the title, message, expiry or password, add or remove files, or add recipients.
- **Made for long transfers.** Your Mac stays awake while transferring, and you can pause, resume or cap the upload speed.

| | |
|---|---|
| ![Activity](screenshots/activity.png) | ![Transfers](screenshots/transfers.png) |
| ![Requests](screenshots/requests.png) | ![Downloads](screenshots/downloads.png) |

## Get started

1. Download **WeUpload-1.0.0.zip** from the [latest release](https://github.com/spooneta/weupload-app/releases/latest), unzip it and drag **WeUpload** into **Applications**.
2. Open it. The first time, macOS says it can't verify the developer. Go to **System Settings → Privacy & Security → Open Anyway**.
3. Click **SIGN IN TO WETRANSFER**. Use your WeTransfer account, or just your email address: WeTransfer emails you a code.

Got a request link from us (`https://we.tl/r-…`)? Choose **SEND → REQUEST**, paste the link and drop your files. The one-page **Sending files to Take5** guide on the release page walks you through it.

---

Made by [Take5 Digital](https://take5digital.ca). WeUpload is an independent app. It isn't affiliated with or endorsed by WeTransfer, and it works with your own WeTransfer account. *Screenshots use sample data.*
