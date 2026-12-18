Your recipes live on your server, so deleting the app or changing phones loses nothing: install it, connect to the same server and sign in, and everything comes back (settings such as units too). Backups are for the other risks: a mistake, or the server's disk dying.

## Export my recipes (everyone)

Settings → **Export my recipes**: one file (`dishstash-recipes-<date>.zip`) with all your recipes, their photos, your folders, your grocery lists and your settings. Switch on **Include videos** for the saved videos too (a much bigger file). The phone's browser downloads it; keep it somewhere safe, such as Google Drive.

Settings → **Import recipes** loads such a file back, on this server or another one: the browser opens a page, you pick the file, and it says what was added. Recipes you already have (the same link, or the same title and ingredients) are skipped, so importing twice doesn't double anything. Folders and grocery lists with the same name are merged.

The download and upload links work for 15 minutes; tap the button again for a new one.

## Server backups (admin)

Settings → **Backups**.

- **Every night** after 3 am (server time) the server copies its database: every account, recipe, folder, list, plan and setting. The last 7 are kept, plus one taken before every restore.
- **With cloud storage connected** ([Storage](Storage)), each copy goes to the bucket too (in `backups/`, counted toward your limit), so a dead disk loses nothing.
- **Back up now** makes a copy straight away.
- Tap a backup to **Restore** it (the server goes back to how it was then; what changed since is lost, and the state before is backed up first, so you can undo it) or to **Download** it to the phone.
- **Restore from a file**: pick a backup you downloaded (`dishstash-….db`). Everything on the server is replaced by it.

Photos and videos are files, not part of these backups: keep them in cloud storage, or keep the server's data folder (and `/videos`) on a disk that is backed up. Backups are also in the server's data folder, under `backups/`.

## If the server's disk dies

1. Install the server again ([Install the server](Install-the-server)) and make an account.
2. Connect the same cloud storage in Settings → Storage.
3. Settings → Backups lists the copies in the bucket. Restore the newest one; sign in again with your old account.

Without cloud storage, restore from a backup you downloaded (**Restore from a file**), and import people's exports if they made any.
