# Conference Study: beta

Conference Study is an offline Mac app for studying conference message outlines:
- notes under each outline point, with the referenced verses beside them;
- highlights everywhere;
- recordings and transcripts matched to the outline;
- the Life-Study, to read and search without the internet;
- the Ministry Library, for looking up what a point quotes or any topic;
- the official MinistryBooks.org website beside your notes;
- the Greek words behind New Testament verses;
- a place for your enjoyment, and the hymns for each message;
- your conferences in Claude or ChatGPT, if you choose to turn that on;
- a copy to read on your iPhone or iPad.

Everything works without the internet, except looking something up in the Ministry Library, reading MinistryBooks.org, getting the hymns, importing from LSMwebcast.com, checking for updates and sending a report.

This page is for beta testers. It holds the downloads and the instructions; the app's source code isn't here.

## Download

**[Download the latest version](../../releases/latest)**: open the release, then click the `.dmg` file under **Assets**.

**From version 0.4.0, the app tells you about new versions itself.** If you have an older one, install the latest by hand once.
To get an email about each new version too, click **Watch › Custom › Releases** at the top of this page (needs a free GitHub account).

**Did the app open to a blank white window?** Versions 0.2.0 to 0.4.0 did that on macOS 15.3 and older. Version 0.4.1 fixes it.
The app can't update itself while the window is blank, so download the latest version here and install it by hand. If it still stays white, write to
conferencestudyapp@gmail.com with your macOS version.

Made for macOS 12 or later, on Apple Silicon or Intel Macs. We haven't been able to try it on macOS 12 or 13, so if you have one, tell us how it goes.

## Conference outlines

Ready-made conference outlines you can add to your Library: **[Conference outlines](../../releases/tag/outlines)**.
Download a `.csoutline` file. Then, in the app's Library, click **Import outline › Open shared outline…**, pick the file, and click **Add to Library**.

Available now: *The Believers (2)*, December Semiannual Training (2026), 12 messages.

## Install

1. Open the `Conference-Study-<version>.dmg` file you downloaded.
2. In the window that opens, drag **Conference Study** onto the **Applications** folder beside it. Always install it there: running it straight from the disk image or from Downloads causes problems.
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
microphone or speech recognition. macOS asks once more after you install a new version. That's expected during the beta.
If the app seems to be waiting, look for that message: it may be behind another window. If you clicked **Don't Allow** by mistake, turn it on in **System Settings › Privacy & Security › Files & Folders**.

## Preloaded conferences

The first time you open the app, your Library already has a conference in it: **The Believers (2)**, the December 2026
Semiannual Training outline, all 12 messages.

It's yours to write in. To remove it, use its **⋯** menu in the Library and choose **Move to Trash**. It won't come
back, even when you install a new version.

Versions before 0.5.1 also came with the 2026 Thanksgiving conference. If you have it, it stays in your Library with
your notes, highlights and its audio.

## MinistryBooks.org (from version 0.4.1)

The MinistryBooks.org panel (the globe, last of the panel icons, or **View › Panels › MinistryBooks.org**) shows the official website. If you sign in there, that's between
you and the site: the app never sees your password. References you save with a point stay readable offline.
**Search MinistryBooks.org for this point** sends the site a few short phrases from that point. The same item in a verse's menu sends the verse's reference. Each only when you click it.

- **If a search finds little**, click another phrase under the search box, or type your own words. The app picks phrases by simple rules, and some points need a different one.
- **A saved reference opens the book**, not the exact page. The site doesn't offer page links that keep working, so note the message and page yourself.
- **If the site looks too big**, click **−** in the bar above it (from version 0.5.0). The app remembers the size.
- **⌘F and Print** work on your conference, not on the website.
- **On macOS 12 and 13**, you'll need to sign in to the site again each time you open the app.

## Importing outlines (from version 0.8.0)

- **Several PDFs or photos at once:** hold **⌘** as you click them, or drop them on the Library together. A PDF for each message becomes one conference.
- **From LSMwebcast.com:** in the Library, open the **Import outline** menu, choose **Import from LSMwebcast.com…** and paste a conference page's URL. Its English outlines come in with each message's date, speaker and hymns.
- **Message details** (on the **Overview**, and while you import) has every message's title, date, speaker and hymns in one window. To fill it in, drop a screenshot or a PDF of the table, or paste the table. You can also paste a conference page's URL from LSMwebcast.com and click **Read**: the page opens in a window, and when you can see its table, click **Use this page**. You check what would change first, and what you already have stays unless you choose otherwise.
- **Key statements** can be added on the Overview from a PDF, a screenshot, a photo or pasted text.
- **Look an import over before you save it.** Everything read from a file can have mistakes, a photo most of all.

## Opening a conference (from version 0.9.0)

- **Click a conference** in the Library to open its Overview, which lists its messages.
- **Continue**, on the card or beside a conference, takes you back to your last place.
- **The arrow** beside a conference shows its messages. Click one to go straight to it.

## Recordings and transcripts (from version 0.9.0)

- **Add several recordings at once:** on the **Overview**, choose the files or drop them on the list of messages. They're matched by the message number in their names. Check the list, then add them.
- **Transcribing needs macOS 26 or newer.** It happens on your Mac, three messages at a time, and you can keep studying. A transcript is made by a computer, so it can have mistakes.
- **Search a transcript** with the search icon at the top of the **Transcript** panel. **Search everywhere** (**⇧⌘F**) finds what was said in all your conferences.

## To-dos (from version 0.8.0)

**To-dos**, under Favorites in the Library, has the to-dos of every conference. Tick, edit or delete them there, or click one to go to its point. The panel beside a message has the ones in that message or that conference.

## Speaker, hymns, sections and Enjoyment (from version 0.5.0)

- **Speaker and hymns** go under a message's Scripture Reading. For hymns, type numbers (`1152 392`) or a first line. Click a tag to read the hymn beside your notes. Right-click it for its page on songbase.life, a link of your own, or to remove it.
- **The hymns download once**, the first time you use them (about 4 MB, from songbase.life). If you're not online, the app says so and downloads them when you are. After that they work without the internet.
- **Your own sections:** click **+ Add a section** below the Conclusion and type. Click its name to change it.
- **Study questions** can be tagged to the points they're about: click **Tag points**, then the points. To untag one, click the **✕** on its tag, or right-click the point and choose **Untag Q1**.
- **Enjoyment** (the heart) has a page for each message and one for the whole conference. Type **@** to tag a point or a verse.

## Life-Study (from version 0.7.0)

Open the **Life-Study** panel from its icon (the letters **LS**), or **View › Panels › Life-Study**. It works without the internet. The first time takes a few seconds.

- **Read:** choose a book, then a message. The words are exactly the printed ones, misprints too.
- **Search** in one box: words, a verse (`John 1:14`), or a book and message number (`John 3`). **Exact match** finds a phrase.
- **For this point** lists messages on the point's verses and on its words. Take out words that don't matter.
- **In your notes:** drag a paragraph, or select words and right-click. The quote keeps its words and its source. Click the source to open the message.
- **Some charts are missing**, mostly in Ezekiel and Mark, because they aren't in the files the app was made from.

## Verses, hymns and AI tools (from version 0.6.0)

- **Drag the panel icons** (from version 0.7.0) up or down to put them in your own order. To hide panels you don't use, go to **Settings › General › Panel icons**. Nothing in them is deleted.
- **A highlighted verse** (from version 0.7.0) is highlighted only in the message where you did it.
- **Drag a verse** from the Verses panel into a notes box, or drop it on a point to put it in that point's notes. In the **Bible panel**, drag the verse's number. Point at the number to pin, tag or copy the verse.
- **A hymn or a chapter named in a point or a note is a link.** Click "Hymn 392" or "Jeremiah 2" to open it beside your notes.
- **Outlines you already have are read again once**, so a reference like "2:13" goes to the book its point names. References you set yourself stay as they are.
- **Copy for AI** (in the **⋯** menu, or when you right-click a message or a point) copies it as text to paste into Claude, ChatGPT or another AI tool.
- **Settings › AI Tools** lets the Claude and ChatGPT Mac apps read the conferences you tick. It's off until you turn it on, and they can't change anything. What they read goes to their company, and that can include your notes, so choose what to include. Turning it off removes the copy they read from.
- **If you move the app to another folder**, add it to Claude or ChatGPT again.

## Greek words (from version 0.5.0)

Open the **Word study** panel (the **α** icon, or **View › Panels › Word study**). At the top are the Greek words of the point's New Testament verses, each over its meaning there.

1. **Click a word** to study it below: its sound, meaning, full dictionary entry, footnotes on it, and every other place it appears. The arrow keys move between words.
2. **Choose another point** and the words at the top change. The word you're studying stays until you click another.
3. **The pin** keeps the word with the point you're on. Click it there to open the word again.

For a quick look without the panel, choose **Greek** on the line under a verse, or **Greek words** in the verse's menu, and click a word. **Study this word** opens the panel.

- **It needs no internet.** The one exception is **Search the Ministry Library** in the panel, which looks the word up only when you click it.
- **Old Testament verses don't have it yet.**
- **Footnotes are matched by their English word**, so some are missed. **All footnotes at these verses** has them all. Very common words, such as "the", have no footnotes section.
- **Words in [brackets]** aren't in every Greek edition.

## A copy for your iPhone or iPad (from version 0.4.1)

Take a conference with you to read on your phone or iPad, for example when you stand up to speak. The copy works
without the internet.

1. Open a conference and choose **File › Send to iPhone or iPad…**. It's also in the **⋯** menu, and in the conference's own menu in the Library.
2. It starts on the message you have open. Choose **Whole conference** to send all of it.
3. Choose the kind of file:
   - **Web page:** tap a verse and it slides up. Tap the bar at the top for the contents and the text size.
   - **Book:** opens in Apple Books. Tap a verse for a pop-up. It stays in your Books library, so it's easier to find again.
   - **For an older iPhone or iPad, choose the book.** The web page is made for iOS 18.3 or newer. From iOS 17 it works, but close a verse with its **Close** button. Before iOS 17, verses can't open with a tap, so they're listed at the end of the page. To see your version, look in the device's **Settings › General › About**.
4. Click **AirDrop…** and choose your device. Wi-Fi and Bluetooth need to be on for both. Or click **Save File…** and send it another way.

To find the web page again, open the **Files** app and look in **Recents**, or in **Browse › Downloads**. If you
can't see it there, search for the conference's name.

- **It's only for reading.** What you do on the phone doesn't come back to the Mac, and the copy doesn't update by itself. After changing your notes, send a new copy.
- **Your notes are in the file**, with your highlights, comments, study questions and answers, and to-dos. Keep that in mind before you send it to someone else. To share an outline without your notes, use **Share…** instead.

## Updates (from version 0.4.0)

When there's a new version, a line at the bottom of the window says so. Click **Install** to download it, then
**Restart now**, or let it install when you quit. Nothing is installed without a click, and your work is saved first.
**Later** asks again tomorrow; **Skip this version** doesn't mention it again.

- To look yourself: **Conference Study › Check for Updates…**
- To turn off the automatic check: **Settings › Updates**.
- If an update can't be installed, install the version by hand, as below.

## Installing a new version by hand

1. Quit Conference Study.
2. Download the new DMG, open it, and drag the app onto the Applications folder in its window, choosing **Replace**.
3. Open it, allowing it in Privacy & Security again if asked.

**Your conferences, notes and highlights are not inside the app.** They're in `Documents › Conference Study`, so
replacing the app doesn't touch them.

## Your data

- Conferences: `Documents › Conference Study › <conference name>`. Each folder holds `session.json` (your outline, notes and highlights), plus any recordings, transcripts and photos.
- **Backups are made for you** (from version 0.5.0): of everything, the first time a new version opens, and of each conference once a day, before its first change. Find them in **Settings › Backups**. Opening one adds a separate copy and never replaces what you have.
- Those backups are on the same Mac. **Save a Backup File…**, on the same page, puts all your conferences in one file to keep somewhere else.
- **Before going back to an older version** of the app, copy your `Conference Study` folder first. If you were importing several PDFs at once, finish that first: versions before 0.8.0 keep only the first PDF.
- If a newer version saved a conference in a format your version doesn't know, it opens **read only**. Install the newest version to change it.

## If something goes wrong

- **The window stays white and empty:** versions 0.2.0 to 0.4.0 do this on macOS 15.3 and older. Install 0.4.1 or later by hand. Updating macOS to 15.4 or later also fixes it.
- **The app won't open after installing a new version:** install the previous version from [all releases](../../releases), and tell us which version failed. The full steps, and where the app keeps backups, are in [When an update goes wrong](RECOVERY.md).
- **Something looks wrong in a conference:** don't delete anything. Quit the app, copy the conference's folder, and tell us what you did just before.
- **To report a problem**, choose **Help › Report a Problem…** (from version 0.4.1), say what happened, add screenshots if they help, and click **Send**. The app and macOS versions go along. Nothing is taken from your conferences, but a screenshot can show your notes, so look it over first.
- **To suggest something**, choose **Help › Suggest a Feature…**.
- **If the app won't open, or a report can't be sent**, write to conferencestudyapp@gmail.com. Say which version of the app and of macOS you have.
