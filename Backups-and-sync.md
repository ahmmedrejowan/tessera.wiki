# Backups and sync

Both are optional, and both are other people's programs that Tessera fetches only if you ask for
them. Neither sends anything anywhere by itself.

## Backups, with Kopia

Encrypted with your own password before anything leaves this computer.

**Where they can go**

- A folder, or an external drive
- A server you can reach over SSH
- S3-compatible storage (AWS, Backblaze B2, Cloudflare R2, Wasabi, MinIO)
- A cloud drive (Google Drive, OneDrive, Dropbox, Box, pCloud), through rclone

**Setting one up**: Settings, then Backups. Tessera fetches Kopia, asks where and for a password,
and makes the first backup. After that it backs up on a schedule you choose, and you can press
Back up now whenever.

**Restoring**: the welcome screen has "From a backup", and Settings has Restore. You pick a
snapshot and a fresh folder to restore into; an existing library is never written over.

**The password**. Keep it. Without it a backup is a pile of noise, and nobody, me included, can
open it for you. Tessera can keep it in your system keychain, and can write you a recovery kit: a
single page with the password and where the backup is, to print or put somewhere safe.

## Sync, with Syncthing

Directly between computers you have paired, over your own network. No middle server, nothing in
anyone's cloud.

- **Full**: the whole library, both ways.
- **The record only**: pack details, licences and collections, without the files. Useful for a
  laptop that does not have room for 200 GB of assets.

Pair two computers once (each shows a device id), then choose which libraries to sync and in which
mode. Syncing can carry on while Tessera is closed, if you let it.
