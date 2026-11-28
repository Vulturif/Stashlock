# Stash-Lock

An encrypted vault for your pictures and videos that only opens when a time
window allows it. You decide the rules: Friday evenings only, nothing at all
until a date, a few minutes a day, or windows you have to earn. Once a rule is
set, loosening it takes a day to come into effect; tightening it happens at
once. A browser extension keeps the adult sites locked by the same rules.

Made for chastity and denial play, and for anyone who wants their own
"horny time" to be something they plan rather than something that happens.
Everything runs on your PC, offline if you like.

> ⚠️ **18+ only.** Stash-Lock is made for adult content and blocks adult
> websites.

---

## What's in the download

Stash-Lock comes in three pieces. Only the first one is required.

| | What it is | Do you need it? |
|---|---|---|
| **`StashLock.exe`** | The app: the vault, the viewer, the rules, credit, the log. | **Yes.** |
| **`StashLockHost.exe`** | A small helper your browser starts to ask whether the vault is open right now. You never start it yourself and it has no window. | Only for the browser block. Keep it **in the same folder as `StashLock.exe`**. |
| **The browser extension** (`Stash-Lock-extension.zip`) | Blocks the adult sites in Chrome, Edge, Brave, Opera and Vivaldi while the vault is locked. See [The browser block](#the-browser-block). | Optional, and it doesn't install itself. |
| **`StashLock.apk`** | The same vault for an Android phone. See [On Android](#on-android). | Only on the phone. |

Just want the vault? `StashLock.exe` is enough. Want the browsers locked too?
Put all three in one folder and follow [Setting up the extension](#setting-up-the-extension).

---

## First start

Double-click `StashLock.exe`.

The first time, Windows will warn you about it. That's because the file isn't
code-signed, not because anything is wrong with it: click **More info → Run
anyway**. The single-file app unpacks itself on every start, so give it a few
seconds.

It then asks where the vault should live. That folder holds the encrypted
copies of everything you import, so pick a drive with room. You can also pick
a vault you made before, for example after moving to a new PC.

![The recovery code, shown once at setup](screenshots/recovery-code.png)

Next comes your **recovery code**. Write it down or print it, and give it to
your keyholder if you have one. It opens the vault at once, whatever the
rules say, and every use goes into the log. **Without it, the vault is lost**
if Windows is ever reinstalled or you move to another PC, because the normal
key is tied to your Windows account. Stash-Lock never stores the code, so it
asks you to type it back before it lets you go on.

Last, one question: whether it may send anonymous usage statistics. No is a
fine answer. See [Usage statistics](#usage-statistics).

---

## The main window

![The main window with a window open, numbered](screenshots/main.png)

| # | What | What it does |
|---|---|---|
| 1 | **Status** | **LOCKED**, **LOCKED · MAY OPEN**, or **OPEN** with the tier and a countdown. The line under it says why: when the next window comes, until when this one lasts, or that you're out of credit. |
| 2 | **Credit** | Your balance in minutes. See [Credit](#credit). |
| 3 | **Open window / Close window** | Opens the vault for the tier you picked next to it, if the rules allow one now, and closes it again. Closing early never costs anything extra. |
| 4 | **Import folder…** | Encrypts a folder into the vault. Works at any time, even while it's locked. See [Importing](#importing). |
| 5 | **The stripe** | The state at a glance: green open, cyan may open, pink locked, yellow emergency. |
| 6 | **Tabs** | Vault, [Rules](#rules), [Credits](#credit), [Block](#the-browser-block), [Log](#the-log). |
| 7 | **Folder filter** | Shows only what came from one imported folder. |
| 8 | **Gallery** | Everything the open window's tier allows. Double-click or press Enter to view. Right-click to change an item's tier or delete it from the vault. |

While the vault is locked, the gallery isn't there at all, only how many
files are inside:

![The main window while locked](screenshots/locked.png)

When a window ends, because its time is up, the credit has run out, a rule
was tightened or the PC's clock jumped, the viewer closes, the gallery goes
away and the key is dropped from memory again.

---

## Importing

**Import folder…** takes a folder and everything under it. Pictures (`.jpg`,
`.png`, `.gif`, `.webp`, `.bmp`) and videos (`.mp4`, `.mkv`, `.webm`, `.mov`,
`.avi`, `.wmv`, `.m4v`) go in; anything else is skipped and counted.

- **Tier** for the whole folder: **Teaser**, **Normal** or **Hard**. Rules can
  limit a window to a tier, and credit can cost more for the higher ones.
  You can change any item's tier later, from the right-click menu.
- **Delete the originals?** Only if you say so, and only for files whose
  encrypted copy was read back and checked first. That can't be undone.

Importing doesn't need the vault to be open: new files are encrypted with the
vault's public key, which can lock but not unlock. So you can stash something
away in the middle of a lockdown.

---

## Viewing

![The built-in viewer](screenshots/viewer.png)

The viewer shows pictures (animated GIFs included) and plays videos straight
from the encrypted files. Nothing decrypted is ever written to disk: pictures
are decrypted into memory, videos piece by piece as they play, so seeking
works and long videos need no more memory than short ones.

| Key | |
|---|---|
| `←` `→` | Previous, next |
| `Space` | Play, pause |
| `F` | Fullscreen |
| `Esc` | Close the viewer |

Click anywhere on the timeline to jump there. While the vault is open,
Windows' taskbar preview and Alt+Tab show the Stash-Lock icon instead of a
picture of the window.

---

## Rules

![The Rules tab](screenshots/rules.png)

A window only opens when **every** rule allows it. You edit a draft on the
right and **Apply** it; what's in effect is on the left.

| Rule | Example | What it does |
|---|---|---|
| **Time window** | Fri and Sat, 20:00–23:00, up to Hard | When a window may be open, and up to which tier. All your time windows together are the schedule: each one is another chance, not another condition. Times past midnight work. |
| **Timer lock** | Locked until 1 December, plus up to 2 days at random | Nothing opens until then. The random extra is drawn once, when you add it, and can stay secret until the base time has passed. |
| **Credit cost** | Teaser 0.5×, Normal 1×, Hard 2× | An open window spends credit every minute, at its tier's rate, and closes at zero. See [Credit](#credit). |
| **Daily cap** | 3 minutes a day, Teaser only | "Bites": at most that many window minutes per day, and only up to that tier. Resets at midnight. |

![Adding a time window](screenshots/time-window.png)

### The cooling-off period

So that a moment of weakness can't undo a week of resolve:

- **Tightening takes effect at once.** A narrower window, a longer timer, a
  higher price, a lower cap, more blocked sites.
- **Loosening waits.** Anything that allows more is shown as *Loosening
  requested* and applies after the cooling-off period (24 hours to start
  with). Until then you can withdraw it. Shortening the cooling-off period
  itself is loosening too.
- There is only ever one pending change. A new one replaces it, and
  tightening anything drops it.

---

## Credit

![The Credits tab](screenshots/credits.png)

With a **Credit cost** rule, windows have to be earned. The balance is in
minutes; an open window uses it up at its tier's rate, and what you don't use
because you closed early stays yours. A PC that sleeps with a window open
pays nothing for the sleep.

**Earning:**

| | |
|---|---|
| **Locked days** | Every full 24 hours under a timer lock pays the amount you set, also while Stash-Lock was closed. |
| **Edges** | **+1 EDGE**, with a daily limit if you like. |
| **Tasks** | Your own list: daily ones, and one-off ones that disappear once done. |
| **By hand** | **Credit minutes…** waits the cooling-off period like any loosening, and can be withdrawn until then. **Take away minutes…** applies at once. |

Edges and tasks work on trust: one click is all it takes. Every click is in
the ledger and in the log.

**What earns credit** (bottom right) is part of the rules: paying less
applies at once, paying more waits the cooling-off period.

Every booking goes into the **ledger**. It is chained like the log, so a
booking removed from the middle shows, and the balance is kept a second time
in Stash-Lock's encrypted settings: change one without the other and the
lower balance wins, which is noted in the log.

---

## The browser block

![The Block tab](screenshots/block.png)

While the vault is locked, the extension blocks the listed sites in your
browsers: the page shows the browser's own "blocked" notice, and tabs already
open on one are reloaded into it. When a window opens, the sites open with
it; when it ends, they lock again.

- **The built-in list** covers about 80 of the big adult sites. Add your own
  under **Blocked sites**; subdomains are included. Adding applies at once,
  removing waits the cooling-off period.
- **It fails closed.** If the extension can't reach Stash-Lock's helper, or
  what it reads doesn't check out, the sites stay blocked. If Stash-Lock
  crashes with a window open, the browsers lock again within five minutes.
- **It's watched.** The **Browsers** list shows, per browser, when its
  extension last checked in. One that goes quiet while its browser is
  running (removed, switched off, or a profile without it) is written to the
  log.

### Setting up the extension

1. **Put everything in one folder** where it can stay: `StashLock.exe`,
   `StashLockHost.exe`, and the `extension` folder from
   `Stash-Lock-extension.zip`. The browser reads that folder where it lies, so
   moving or deleting it later takes the extension with it.
2. **Start Stash-Lock once.** That tells the browsers where the helper is.
   Moved the folder later? Start it once more.
3. **Open the browser's extensions page**: `chrome://extensions`,
   `edge://extensions`, `brave://extensions`, `opera://extensions` or
   `vivaldi://extensions`.
4. **Switch on Developer mode**, then click **Load unpacked** and pick the
   `extension` folder itself.
5. Back in Stash-Lock, the browser shows up under **Browsers** as
   *protected* within half a minute.

The extension's button shows whether it's locked or open. It only ever looks
at tab addresses, to find tabs on blocked sites, and only ever talks to the
helper on your own PC.

### Harder to get around

Both need administrator rights, so Windows asks once when you switch them on
or off, and both are optional:

- **Hosts file.** Blocks the same sites for every program on the PC, kept in
  line with the vault every minute by a scheduled task. Browsers that use
  secure DNS (DNS-over-HTTPS) don't ask the hosts file, which is why this adds
  to the extension rather than replacing it.
- **Browser policies.** Switches off incognito/InPrivate, guest mode and new
  profiles in Chrome, Edge and Brave: the three ways to a browser window
  without the extension.

If either disappears without Stash-Lock, that goes into the log.

---

## The log

![The Log tab](screenshots/log.png)

Everything that matters is written down: every window opened and closed, every
rule change, every credit booking and click, every use of the recovery code,
and every trick Stash-Lock noticed. Each entry carries a fingerprint of the
one before it, so an entry taken out of the middle shows as *The log has been
tampered with*. The log never contains file names.

---

## Fair play

Stash-Lock adds friction and honesty, not a fortress. The key sits on your
own PC, so someone with enough time and know-how can get at it. What
Stash-Lock does is make that hard and make it visible:

| If you… | Then… |
|---|---|
| **turn the clock back** | Stash-Lock keeps its own time and won't open anything until the PC's clock is right again. Logged. |
| **turn the clock forward** | An open window closes, and when online Stash-Lock checks the time against vulturif.com. Logged. |
| **delete the rules file** | Everything stays locked for one cooling-off period, then starts over. Logged. |
| **put back an older copy of it** | Noticed and treated the same. Logged. |
| **edit the ledger** | The lower balance wins. Logged. |
| **remove the extension** | Noticed while the browser runs. Logged. |
| **use the recovery code** | Everything opens at once. Always logged. |

### Emergencies

**Vault → Emergency: recovery code…** opens the vault at once with the code
from setup, whatever the rules say, and stays open until you close it. On a
new PC it also binds the vault to this Windows account again. During an
emergency window, **Vault → Export everything…** writes all files back out in
the clear.

---

## Updates

Each time it starts, Stash-Lock asks vulturif.com whether a newer version is
out. If there is one, it tells you what changed and asks whether to download
it; the new version is what starts next time. Nothing is downloaded until you
say yes, and if it fails, the version you have keeps working.

**Supporters get new versions about three weeks early.** Paste your supporter
key under **Help → Supporter key…**; the update question then says when
everyone else gets the version you're offered. The same key works in
Goonwall and Leashware, renews by itself while your support lasts, and
nothing is ever switched off when it lapses.

The browser extension can't be updated this way: when a release changes it,
its notes say so, and you replace the `extension` folder and click the reload
arrow on the browser's extensions page.

---

## What's stored, and where

**The vault folder** (the one you picked at setup):

- `vault.json`: the vault's public key, and its private key twice, once
  encrypted with your Windows account and once with the recovery code.
- `files\`: one encrypted file per item (AES-256-GCM, in segments).
- `stash.db`: the index, the log and the ledger. Names, folders, tiers and
  thumbnails in the index are encrypted too; what stays readable is how many
  items there are and when each was added.

**`%APPDATA%\Stash-Lock`** (paste that into the Explorer address bar):

- `settings.dat` and `state.dat`: your settings, the rules, the credit in
  flight. Encrypted with Windows DPAPI: other accounts on the PC, and anyone
  who copies them to another computer, get unreadable data.
- `gate\`: what the browser helper reads, signed so that it can't be edited
  into "open".
- `license.dat`: your supporter key, if you entered one.

The vault key is only in memory while a window is open.

---

## Privacy

Stash-Lock never sends anything about what's in your vault: no files, no
names, no thumbnails, no counts. Online it makes these requests:

- **The update check** at start: which version is newest. With a supporter
  key, the key goes along so early versions can be offered.
- **The time check** at start: the time vulturif.com says it is, to catch a
  wrong PC clock.
- **Usage statistics**, only if you said yes, below.
- **Error reports**, only when you press Send, below.

The browser extension talks to nothing but the helper on your own PC.

### Usage statistics

Off unless you said yes at the first start; **Help → Send anonymous usage
statistics** changes your answer any time. With it on, Stash-Lock sends
vulturif.com a few counts every few minutes: that it was started, that a
window was opened and at which tier, that a folder was imported, that the
recovery code was used. Plus the version and "Windows 10" or "Windows 11".
Never a file, a name, a rule, a time, an amount, or anything that tells you
apart from anyone else; there is no account and no ID.

### Error reports

**Help → Report a problem…** lets you tell the developer what went wrong.
You write what happened, can add a contact, and see the technical details in
full before anything is sent. Nothing leaves until you press **Send**. A
report never contains content or file names from the vault.

---

## If something goes wrong

| | |
|---|---|
| **"The PC's clock is behind"** | Windows' clock is earlier than a time Stash-Lock has already seen. Set it right (Settings → Time → Sync now) and it opens again. |
| **"Out of credit"** | A credit cost rule is set and the balance is zero. Earn some on the Credits tab, or ask your keyholder. |
| **"The key cannot be opened on this PC"** | A new PC, a new Windows, or another account. Open the vault once with **Vault → Emergency: recovery code…**; that binds it to this account again. |
| **Everything is locked for a day after a start** | The rules file was missing or older than the vault expected. That is the tamper protection; it opens by itself after the cooling-off period. |
| **The sites are blocked although a window is open** | The extension checks every half minute; give it a moment. If it stays blocked, open the extension's popup: it says whether the helper answered. Usually Stash-Lock has to be started once after moving its folder. |
| **A browser shows as QUIET** | Its extension hasn't checked in for a few minutes while the browser runs: switched off, removed, or a profile without it. Load it again in that browser. |
| **A video won't play** | Its format isn't one Windows and the built-in decoders handle. The file stays in the vault. |
| **An update failed** | Nothing was replaced. Download `StashLock.exe` and `StashLockHost.exe` again from vulturif.com and put them over the old ones. |
| **Something else broke** | **Help → Report a problem…** |

---

## On Android

`StashLock.apk` is Stash-Lock for Android 10 and newer: its own vault on the
phone, with the same rules, cooling-off period, credit, log and recovery code
as on the PC. It is not in the Play Store, which does not take apps made for
adult content, so it is installed by hand:

1. Open `StashLock.apk` on the phone. Android asks whether your browser or
   file app may install apps; allow it for this once.
2. Start Stash-Lock and make a vault. Write the recovery code down, as on the
   PC: without it, a vault is lost with the phone.

What is different on the phone:

- **The vault lives inside the app.** Uninstalling the app deletes it. Use
  **Backup…** on the vault tab now and then: it copies the vault, still
  encrypted, into a folder you choose (Android does not allow Download
  itself, so make one, for example `Download/Stash-Lock`, or use a memory
  card). A quiet line on the vault tab reminds you when the last backup is
  old; the Rules tab sets how old.
- **Restore from backup** on first start brings a backup back, after a
  reinstall or on a new phone, with its recovery code. The rules don't travel
  with it, so everything stays locked for a day, as after a lost rules file
  on the PC. A backup also opens in the PC app with the same code.
- **Getting files back out, unencrypted:** during an emergency window (the
  recovery code), **Export everything…** on the vault tab writes them all
  into a folder you choose, in the folders they came from, and a long press
  on a file offers **Export this file…**. Both go into the log, as on the PC.
- **The vault locks whenever the app leaves the screen.** A window keeps
  running, and coming back opens the vault again; an emergency window
  closes. Time away from the app costs no credit.
- **No screenshots** of Stash-Lock, and no picture of it in the recent-apps
  list.
- **Import** a whole folder (and delete the originals, if you like), pick
  photos and videos, or use **Share → Stash-Lock** from another app. The
  photo picker hands over no real file names, so those come in numbered.
- **The browser block** is on the Block tab: a VPN that only answers name
  lookups, so the listed sites don't load in any browser while no window is
  open (the same list as the extension, plus your own). Android asks once
  whether Stash-Lock may run a VPN; turning on "Always-on VPN" for it in
  Android's VPN settings makes it start with the phone. Switching it off
  goes into the log. "Private DNS" set to a provider, or a browser with its
  own secure DNS, gets past it, and the Block tab says so for Private DNS.
- **Updates** come from vulturif.com, signed like the PC's. The vault tab
  says when one is out; Android asks once whether Stash-Lock may install it.

---

## Support

Stash-Lock is free, with no ads and no account. If it has been good to you, a
coffee is always appreciated: [ko-fi.com/vulturif](https://ko-fi.com/vulturif).
It's also under **Help → Support Stash-Lock (Ko-fi)**.
