# Folio for Mac

Folio is a calm, private place for your notes, docs and to-do lists. It runs entirely on your Mac: no account, no sign-up, and nothing is sent to the cloud.

## ⬇️ Download

**[Download the latest version →](https://github.com/guylyons/folio-releases/releases/latest)**

On that page, click the file ending in **`.dmg`** (for example `Folio-0.1.1-arm64.dmg`).

> **Which Macs work?** Macs with Apple silicon (M1, M2, M3, M4 or newer). To check, open the Apple menu  → **About This Mac** and look for "Chip: Apple M…".

## 🛠 Install (takes a minute)

1. **Open the `.dmg` file** you downloaded (it's probably in your Downloads folder).
2. **Drag the Folio icon onto the Applications folder** in the window that appears.
3. **Open Folio** from your Applications folder or Launchpad.

### "Apple could not verify Folio…"? That's expected the first time.

Folio is a small independent app and hasn't gone through Apple's paid review, so macOS asks you to confirm you trust it. You only do this once:

1. Click **Done** (or **OK**) on the warning.
2. Open **System Settings** → **Privacy & Security**.
3. Scroll down to the message about Folio and click **Open Anyway**.
4. Enter your Mac password if asked, then click **Open Anyway** again.

<details>
<summary>Still won't open? Try this.</summary>

Open the **Terminal** app, paste this line, press Return, then open Folio again:

```
xattr -dr com.apple.quarantine /Applications/Folio.app
```

</details>

## 🔄 Updates happen on their own

Folio checks for a new version when it opens and about once an hour while it's running. If there's one, it downloads in the background and you'll see a notification. **The update is installed the next time you quit Folio.** Just open it again and you're on the newest version.

You never have to download Folio again by hand.

## 📁 Where your notes live

Everything is saved on your Mac in **Documents → Folio**. Updating or reinstalling Folio never touches that folder.

**To back up your notes,** copy that folder somewhere safe, like an external drive or iCloud Drive.

## ❓ Questions

**Is it free?** Yes.

**Does it need the internet?** Only to check for updates. Everything else works offline.

**How do I uninstall it?** Drag **Folio** from Applications to the Trash. Your notes stay in **Documents → Folio** until you delete that folder yourself.

**Something isn't working?** [Open an issue](https://github.com/guylyons/folio-releases/issues) and describe what happened.
