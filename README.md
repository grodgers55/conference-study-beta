# Conference Study: beta

Conference Study is an offline Mac app for studying conference message outlines:
- notes under each outline point, with the referenced verses beside them;
- highlights everywhere;
- recordings and transcripts matched to the outline;
- the Ministry Library, for looking up what a point quotes or any topic.

Everything works without the internet except Ministry Library look-ups.

This page is for beta testers. It holds the downloads and the instructions; the app's source code isn't here.

## Download

**[Download the latest version](../../releases/latest)**: open the release, then click the `.dmg` file under **Assets**.

**To hear about new versions**, click **Watch › Custom › Releases** at the top of this page (needs a free GitHub account).
Or check back here.

Requires macOS 12 or later, on Apple Silicon or Intel Macs.

## Conference outlines

Ready-made conference outlines you can add to your Library: **[Conference outlines](../../releases/tag/outlines)**.
Download a `.csoutline` file. Then, in the app's Library, click **Import outline › Open shared outline…**, pick the file, and click **Add to Library**.

Available now: *The Believers (2)*, December Semiannual Training (2026), 12 messages.

## Install

1. Open the `Conference-Study-<version>.dmg` file you downloaded.
2. Drag **Conference Study** into your **Applications** folder. Always install it there: running it straight from the disk image or from Downloads causes problems.
3. Eject the disk image.
4. Open **Conference Study** from Applications.

### The first time you open it, macOS will stop it

The beta isn't registered with Apple yet, so macOS says it can't check the app for malicious software. To allow it:

1. Click **Done** (or **OK**) on the message.
2. Open **System Settings › Privacy & Security** and scroll down to **Security**.
3. Next to "Conference Study was blocked…", click **Open Anyway**, then confirm with your password or Touch ID.

The button appears for about an hour after you tried to open the app. If you don't see it, open the app again and come back.

You need to do this once for each version you install from a disk image.

### Permissions

The app may ask for access to your **Documents** folder (where it keeps your conferences), and, if you use them, the
microphone or speech recognition. These requests can come back after you install a new version. That's expected during the beta.

## Preloaded conferences

The first time you open the app, your Library already has two conferences in it:
- **The 2026 Thanksgiving conference**, *The Overcoming Life as Portrayed in Song of Songs*: all six messages, with Message One's recording and transcript. Use it to try notes, verses, highlights and audio.
- **The Believers (2)**, the December 2026 Semiannual Training outline: all 12 messages.

They're yours to write in. To remove one, use its **⋯** menu in the Library and choose **Move to Trash**. It won't come
back, even when you install a new version.

## Installing a new version

1. Quit Conference Study.
2. Download the new DMG, open it, and drag the app into Applications, choosing **Replace**.
3. Open it, allowing it in Privacy & Security again if asked.

**Your conferences, notes and highlights are not inside the app.** They're in `Documents › Conference Study`, so
replacing the app doesn't touch them.

Automatic updates inside the app are coming in a later version. After you install that version once, new versions will
be offered in the app.

## Your data

- Conferences: `Documents › Conference Study › <conference name>`. Each folder holds `session.json` (your outline, notes and highlights), plus any recordings, transcripts and photos.
- To make a backup at any time, copy the `Conference Study` folder somewhere safe.
- **Before going back to an older version** of the app, copy your `Conference Study` folder first.

## If something goes wrong

- **The app won't open after installing a new version:** install the previous version from [all releases](../../releases), and tell us which version failed.
- **Something looks wrong in a conference:** don't delete anything. Quit the app, copy the conference's folder, and tell us what you did just before.
- **To report a problem**, please include:
  - the version (**Conference Study › About Conference Study**);
  - your macOS version;
  - what you expected, and what happened.
