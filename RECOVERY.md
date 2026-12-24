# When an update goes wrong

How to get back to a working app with everything you wrote. For testers, and for whoever is helping them.

**First: don't delete anything.** Installing, replacing or removing the app never touches your conferences. They're in
`Documents › Conference Study`, not inside the app.

## Bringing a conference back

*From version 0.5.0.* The app copies everything the first time a new version opens, and each conference once a day, before
its first change.

1. Open **Settings › Backups**.
2. Click **Open…** beside the backup you want, then **Add to Library** beside the conference.

It's added as a separate copy, such as "Song of Songs (backup, Dec 23)". Nothing you have now is replaced, so you can
compare the two and delete the one you don't need.

**If your Mac is lost or broken,** those backups are gone with it. **Save a Backup File…** on the same page puts all your
conferences in one file. Keep it on a USB stick, in iCloud Drive or on another Mac, and open it with **Open a Backup File…**.

## "A backup couldn't be made before using this version"

You can read everything, but not change it, so nothing can be lost. The message says why; most often the disk is full.

- Free some space, then click **Try again**.
- **Continue without a backup** lets you go on. Copy your `Conference Study` folder somewhere safe first. The app tries again the next time it opens.

## "Something in this conference couldn't be brought into this version"

The new version didn't read the conference whole, so it won't save over it. Its file is as it was. Click **Report a
Problem**, and go back to the version that worked (below) until there's a fix.

## Where the backups are

You need this only if the app won't open. In Finder choose **Go › Go to Folder…** and paste:

```
~/Library/Application Support/com.conferencestudy.app/backups
```

| Folder | What's in it |
|---|---|
| `updates/<date> before <version>/` | Everything as it was when that version first opened: `conferences` holds each conference's whole folder, and `app` the Bible text, unfinished imports and settings. Kept until you move it to the Trash. |
| `daily/<conference folder>/` | `2026-12-23.json` and so on: that conference's notes before its first change that day. Kept for 30 days, then one a month. |
| `conferences/<conference folder>/` | `session-format-1.json` and so on: that conference as it was before a newer version first saved it in a new format. `session-unreadable.json`: a damaged file, kept before it was replaced. |
| `bibles/` | `bibles-format-0.db` and so on: the Bible text, with any versions you imported, before it was updated. |

Versions up to 0.4.1 made only the last two kinds.

## The new version won't open, or doesn't work

1. Quit Conference Study.
2. Copy `Documents › Conference Study` somewhere safe.
3. Open the DMG of the version that worked. Every version stays on the
   [download page](https://github.com/grodgers55/conference-study-beta/releases).
4. Drag **Conference Study** into **Applications** and choose **Replace**.
5. Open it. macOS may ask you to allow it again in **System Settings › Privacy & Security**.
6. Tell us which version failed, and what you saw.

## "Read only. This conference was saved by a newer version…"

A newer version saved that conference in a format this one doesn't know. You can read all of it, but this version won't
change it, because it could lose what it doesn't understand. Install the newest version to go on working in it.

Version 0.3.0 and earlier don't have this protection. Copy your `Conference Study` folder before going back to one of them.

## "The Bible text couldn't be opened"

Your conferences, notes and highlights aren't affected.

- **Try again** tries once more. **Continue without verses** opens your conferences without the Bible text.
- If the message says the text "has been put back as it was", the update failed and your earlier copy is in place again.
- If it keeps happening, go back to the version that worked (above) and tell us what the message said.

## Going back to a backup of a conference in Finder

Use **Settings › Backups** if the app opens (above). This is only needed if the conference itself is wrong after an update. Anything you wrote after the update isn't in the backup.

1. Quit Conference Study.
2. In `Documents › Conference Study › <conference>`, rename `session.json` to `session-after-update.json`. Keep it.
3. Copy the backup (such as `daily/<conference>/2026-12-23.json`) into that folder, and rename the copy to `session.json`.
4. Open the app.

## Going back to a backup of the Bible text

Needed only if you imported a Bible version of your own and it's missing. The built-in text can always be loaded again.

1. Quit Conference Study.
2. In `~/Library/Application Support/com.conferencestudy.app`, move `bibles.db`, and `bibles.db-wal` and `bibles.db-shm`
   if they're there, to a new folder on your Desktop. Keep them.
3. Copy the backup (such as `bibles-format-0.db`) into that folder, and rename the copy to `bibles.db`.
4. Open the app.
