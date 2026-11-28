Seeder 1.0.1: fixes from a full check of the app.

- Re-seeding a .torrent made elsewhere now finishes its file check reliably. Before, an early status update could be read as a failed check and report that the files didn't match.
- Removing a torrent no longer holds up the screen while a large copy is deleted, and its listing and images are removed with it.
- Cancel now stops copying into Seeder straight away, and the copy left by a cancelled or failed torrent is deleted instead of taking up space unseen.
- Two picked files with the same name are both kept ("photo.jpg" and "photo (2).jpg"). Before, one replaced the other.
- Backups now hold the .torrent files too, so torrents restored on a new phone can be seeded again.
- A save that fails once (for example while the phone's secure storage is busy) no longer stops later changes from being saved.
- Fill my login only fills in a saved password on the site's own pages, never on an advert or a page somewhere else.
- A listing is only detected as published once the upload form has been reached, so opening someone else's torrent page can't mark yours as published.
- Archive.org: a double tap can no longer start two uploads, and very long descriptions are shortened to fit.
- Watched folders: one scan runs at a time, a scan Android stops part-way carries on next time, and items that can't be read are reported in the notification.
- App lock: for a PIN set in this version, a wrong PIN is reported as soon as it is the PIN's length. Turning the phone no longer locks Seeder again, and Seeder's screens are hidden from Recents and screenshots while app lock is on.
- The widget's play button starts seeding when Seeder is off, instead of starting it paused.
- Files shared to Seeder while the Create screen is already open are now picked up.
- Publishing warns when seeding is paused or stopped for that torrent.
- Re-seeding without All files access says what to allow, instead of saying the files couldn't be found.
- The peers list on a torrent's page refreshes without holding up the screen.

Installs over the earlier version and keeps everything.
