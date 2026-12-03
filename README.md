![Rowel — Local-first Secrets Manager](docs/banner.svg)

<div align="center">

**Keep every password, passkey, card, ID, SSH key, `.env` file and more in one encrypted vault on your own devices. No account, no server, no subscription.**

</div>

<img width="1012" alt="Rowel lock screen — vault sealed, master password prompt with Touch ID" src="docs/screenshots/lock-screen.png">

<div align="center">
Free and open source, because basic personal security should be. Runs on macOS, Windows, Linux and iOS. Sync is optional and goes through your own cloud, which only ever stores ciphertext.
</div>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **macOS Universal** | [Rowel_universal.dmg](../../releases) | Open DMG → drag to Applications |
| **Windows x64** | [Rowel_x64-setup.exe](../../releases) | Run installer → launch Rowel |
| **Linux x64** | [Rowel-Linux-x64.run](../../releases) | `chmod +x` → run installer |

These names have no version in them, so they always resolve to the newest
release — from the next release onwards. Until that one is out, take the
versioned installer from the releases page;
it stays there alongside the version-free copy either way.

On desktop, Rowel updates itself after that, and it only installs updates whose signature checks out.

## Get started

1. **Open Rowel** and choose **Start fresh**. If you already use Rowel on another device, pick **Continue with a cloud account** instead. On desktop you can also choose **Restore from a backup file** (`.rowel`).
2. **Choose a master password** and type it a second time. On supported devices you can then turn on Touch ID, Face ID or Windows Hello.
3. **Bring your items in:** go to Settings → Import and drop in an export from your old password manager or browser. Or add your first login, card or SSH key by hand.
4. **Optional:** connect Google Drive or Dropbox in Settings to keep your devices in sync. iCloud is offered too on iPhone, and on Mac builds whose signature carries Apple's iCloud entitlement.

## Why I'm building this

I believe basic personal security should be available to everyone, for free. Nobody should have to pay a monthly subscription just to keep their passwords and secrets encrypted and safe.

So Rowel is free and open source for personal and family use, and it will stay that way. No trial, no locked "premium" vault, no account.

Down the road there may be a paid option for professional teams that need extra features. That's how the project can keep going, and it will never take anything away from the free app.

- Alex

## Why Rowel

1. **No account, no backend.** Your vault is encrypted files on your own disk, and it works fully offline. There's nothing to sign up for and no server that could be breached.
2. **Built for developers.** SSH keys (with fingerprint randomart, and Ed25519 keys generated in the app), API keys with environment and scopes, and whole `.env` files are their own item types, not notes you've pasted in.
3. **Switch in a few clicks.** Move in from Apple Passwords (iCloud Keychain), 1Password, LastPass, Bitwarden, KeePass (CSV export), Enpass, Chrome, Safari or any FIDO CXF export. Point Rowel at your export and it brings your items over, with a report for anything it couldn't import.
4. **Bring your own cloud.** Each lockbox syncs to your Google Drive, Dropbox or iCloud as one encrypted file, and Rowel can only reach its own app-scoped storage there. Edits from different devices merge item by item on their own: there are no conflict dialogs, and when two devices change the same item, the newer edit wins.
5. **Encrypted even while open.** The vault is encrypted on disk, and each item is sealed a second time inside it. The list and search work without unsealing anything, and the app's interface gets an item's secrets only when you open that item.
6. **Lockboxes.** One vault, one master password, divided into lockboxes such as Personal, Work or Clients. Each lockbox is kept in its own encrypted file and can sync to its own cloud account.
7. **Private sharing by link.** Share one item through an encrypted link that expires in 24 hours and can be revoked. The key lives only in the link. Sharing works from a lockbox synced to Google Drive, and the recipient opens the link in Rowel.
8. **Scan to fill.** Take a photo of a card or passport and Rowel reads it on your device to fill in the fields. Nothing gets uploaded. Available on macOS, Windows and iOS.
9. **Releases you can verify.** Every installer comes with proof of how it was built, the macOS app is signed and notarized, and updates install only if their signature checks out. Windows and Linux installers aren't code-signed yet, so check those with their build provenance. See [Verifying a release](#verifying-a-release).

<img width="1012" alt="Rowel credit card view — card list and masked card details" src="docs/screenshots/card-view.png">

### And all the essentials

- Logins, credit cards, identities and documents, secure notes, and file attachments
- Passkeys and TOTP codes, plus a password and passphrase generator
- Vault Health: strength scoring, reused-password checks, and an optional private breach check that never sends your password
- Browser autofill and passkeys for Chrome, Edge, Brave, Vivaldi and Firefox, plus Safari on macOS. Passkeys are on by default from extension 0.1.1; an earlier install turns them on in the extension's options
- iOS AutoFill for passwords and passkeys, unlocked with Face ID (passkeys need iOS 17 or later)
- Agents: Claude Code, Codex, Cursor and agentic browsers use your logins and API keys through grants you approve, with a readable audit log in Vault Health. The agent itself never receives the value; a command you approve to run with a key does, so approve only command lines you would run yourself
- Touch ID, Face ID or Windows Hello unlock
- Locks itself when you're inactive and clears copied secrets from the clipboard
- Export to CSV, FIDO CXF, or Bitwarden-compatible JSON, plus encrypted backups
- Move to a new device by signing in to your cloud account, or on desktop by restoring a backup file
- Master-password changes are crash-safe, and an interrupted one rolls back
- Auto-updates on desktop, 10 languages, command palette

## How it works & security

Your vault is everything your master password opens. Each lockbox in it is an encrypted SQLite database (SQLCipher) on your own device, and each item is sealed again inside it in an application-level AEAD layer. No backend holds your secrets. All cryptography lives in the Rust core, and the app's UI never sees your master key. Sync uploads each lockbox to your cloud as one encrypted file.

## License

The apps are free software under the GNU General Public License v3.0:
the desktop and iOS apps (`src/`, `src-tauri/src/`), the browser extension
(`extension/`, a fork of the GPL KeePassXC-Browser) and everything else in this
repository not listed below.

The Rust library crates under `src-tauri/crates/` (`rowel-core`,
`rowel-broker`, `rowel-autofill`) are licensed under
either the MIT License or the
Apache License, Version 2.0, at your
option, so that any program can link them. Each crate carries both license
files and names them in its `Cargo.toml`.

Contributions are accepted under the license of the part they touch, with a
Developer Certificate of Origin sign-off.
