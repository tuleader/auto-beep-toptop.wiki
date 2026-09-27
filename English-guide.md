# English guide

🇻🇳 This wiki's full detail lives in Vietnamese: [[Cài đặt]] · [[Hướng dẫn sử dụng]] · [[Câu hỏi thường gặp]] · [[Điều khoản sử dụng]]. This page condenses Install, Usage, and FAQ into one English page so English readers don't need a translator for the basics. When in doubt, the Vietnamese pages and the app's own Vietnamese terms are the ones with legal and technical authority.

---

## Install

**Requirements**

| | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
| RAM | 8 GB | 16 GB+ (each parallel browser window costs 300–500 MB) |
| Free disk | ≈1 GB for the app + about 300 MB per account | A few hundred MB extra for each account you add (a browser profile measured ~290 MB per account) |
| Network | A stable Internet connection | A static proxy per account |
| Other | No need to install Chrome (Beep Browser is bundled). To use your machine's Google Chrome instead, it must already be installed. |

**Steps**

1. Go to the [latest release](https://github.com/tuleader/auto-beep-toptop/releases/latest) and download **`AutoBeepTopTop-Setup-<version>.exe`** (~213 MB).
2. Run the downloaded file. Windows SmartScreen may warn because the installer isn't code-signed: click **More info → Run anyway**.
3. Pick an install folder (default `%LOCALAPPDATA%\Programs\Auto Beep TopTop`); no admin rights needed. The installer adds Desktop and Start Menu shortcuts.
4. Open **Auto Beep TopTop**. On first launch the app shows the **Terms of use**: scroll to the bottom, tick both boxes, click **Agree** (or **Đồng ý** if the UI is still in Vietnamese — switch to English any time from Settings or the VI | EN toggle in the sidebar). Clicking *Disagree* closes the app.
5. Go to **Settings** and check the *Using: Beep Browser v148…* line and the **Captcha: N solves left** chip at the bottom of the sidebar. If the chip says *no key yet* or *out of solves*, see the FAQ below.

**Where the data lives**

Everything is stored under `%APPDATA%\AutoBeepTopTop` (quick link: **Settings → app's data folder**):

| Folder / file | Contents |
|---|---|
| `auto-beep-toptop.sqlite` | accounts, proxies, settings, Beep log |
| `profiles\<account>` | each account's own browser profile (cookies, cache, login session). Deleting an account in the app deletes this profile permanently |
| `diagnostics\` | screenshot + HTML captured when a step fails (login, no comment box, captcha…) — attach these when reporting a bug |

Nothing is sent to the author. Uninstalling the app does **not** delete this folder — you remove it yourself if you want to.

**Upgrading**: download the new installer and run it over the old install; your data is kept. If a new version ships new terms (a different version number), the app shows them again and asks you to accept before you continue. The current terms are always viewable via the *Terms* link at the bottom of the sidebar.

**Uninstalling**: Windows *Settings → Apps → Auto Beep TopTop → Uninstall*, or run `Uninstall Auto Beep TopTop.exe` inside the install folder.

---

## Using the app

Suggested order: **Static proxies → Accounts → Beep**. Settings only needs attention if you want to switch browsers, change the thread count, or enter your own captcha token.

### 1. Static proxies

**Add proxies**: click *Add proxies*, paste one per line. Accepted formats:

```
103.1.2.3:8080
103.1.2.4:8080:user:pass
user:pass:103.1.2.5:3128
socks5://45.1.1.1:1080
socks5://user:pass@45.1.1.1:1080
```

No type given falls back to the *Default type* dropdown (HTTP). Duplicate proxies (same type/host/port/user/pass) are skipped, and the count is reported.

**Check proxies**: select rows → *Check proxies*. The app connects through the proxy itself, 10 at a time, up to 10 seconds each, one retry. Results:

| Status | Meaning |
|---|---|
| **Live** | the exit IP was read through the proxy; country, city, and latency included |
| **Die** | the proxy actively refused the connection (refused, wrong credentials…) |
| **Not checked / unchanged** | unreadable (timeout, IP lookup service busy) — the app does **not** guess |

The *Accounts using it* column shows how many accounts use a proxy. Deleting a proxy unassigns it from those accounts (the app asks first).

### 2. Accounts

**Add accounts**: click *Add accounts*, paste one per line in this order:

```
username|password|2fa|email|pass_email|cookie|proxy
```

- Trailing fields can be left blank. Minimal example: `nick1|password`.
- `2fa`: the TOTP secret key (with or without spaces, either works).
- `email` + `pass_email`: the mailbox that receives verification codes. The app reads the code itself for **mail.tm** mailboxes (and mail.tm's domains); for any other mailbox, it asks you to type the code by hand (see section 4).
- `cookie`: JSON cookies exported from a browser, or `a=1; sessionid=…` style.
- `proxy`: same formats as section 1; the app adds it to the proxy pool and assigns it.
- Pasting an existing username again **updates** its non-blank fields — no duplicate is created.

**Check accounts**: select rows → *Check accounts*. Each account opens its own browser window, through its own proxy, loads its cookie, opens TikTok, and waits for the page to settle before concluding:

| Status | Meaning |
|---|---|
| **Live** | logged in; the freshest cookie is saved |
| **Die** | the cookie is dead and a password login didn't succeed |
| **Needs verification** | TikTok is asking for OTP/2FA/captcha and it isn't done yet |
| **Not checked** | the status couldn't be read (network/proxy) — the app leaves it as-is |

**Update info**: select exactly one account → *Update info* (or double-click the row) to change password, email, email password, 2FA code, or note. Only one account can be edited at a time — the button is disabled when more than one row is selected.

**Assign proxy**: select accounts → *Assign proxy* → pick a mode: *one proxy per account*, *round robin*, *one proxy for N accounts*, or *random*. The red *Remove proxy* button unassigns the proxy from the selected accounts.

**Accounts without a proxy** still run, on your machine's real IP: the app asks for confirmation and recommends **no more than 10** accounts like that on one IP. A proxy currently *Die* is refused.

**Open browser**: opens that account's window for you to use by hand (log in, check notifications…). It closes when you close the app.

**Export**: copies the selected rows to the clipboard in the same format used for import, for backup or moving to another machine.

### 3. Beep (automated commenting)

**Pick targets**
- **Beep by UID**: one TikTok UID per line (`tiktok.official` or `@tiktok.official`). The app opens the profile, picks a random **non-pinned** video, skips videos with comments off, Beeps, closes the video, and moves to the next one. The *Each UID gets … to … videos* field controls how many videos per UID.
- **Beep by video**: one link per line, `https://www.tiktok.com/@user/video/…`.
- *Don't re-Beep a video already Beeped*: based on each account's history across every run.

**Beep accounts**: tick the accounts that will run. Only accounts with a proxy can be selected; accounts with no proxy, or a dead one, don't appear in the pick list.

**Beep style**
- Adds a random happy or angry emoji at the end of the comment (optional).
- *Automatically tag the video owner*: adds `@uid` at the start (UID mode only).
- *Watch the video / like before Beeping*: optional real engagement before commenting.
- *Pick comment*: random or in order (round robin). To have sent comments leave the bank, turn on *Automatically remove sent comments from the bank* under Advanced (off by default; always on in *Beep relentlessly*).

**Content**: paste the comment bank, **one comment per line**, or *Load from .txt file* (UTF-8). Vietnamese diacritics and emoji are both typed with real keystrokes.

**Advanced**
- *Only run accounts that have a proxy* (on by default): accounts without a proxy are **skipped with a notice**. Turn it off and those accounts run on the machine's real IP — keep that to a handful of accounts.
- Automatic captcha solving and automatically stopping a locked account are always on.
- *Automatically stop when captcha can't be solved*: one unsolved captcha stops the whole run.

**Timing**
- Two run modes: **Beep mercilessly** (… to … comments per video, then move on) or **Beep relentlessly** (loops until the comment bank runs out).
- *Beep every … to … seconds*: a random pause between comments.

**Running**
- **START BEEPING**: the app asks for confirmation, then opens N windows (N = *Threads* in Settings), tiled on screen.
- **STOP**: finishes the current step, then closes the browsers.

**Reading results**: the bottom table shows each account's current phase (opening browser, checking session, logging in, **waiting for your code · countdown**, Beeping, closing), **Sent / tried**, the latest video, and any error.

> A comment counts as **sent** when TikTok confirms it received it. If TikTok refuses it, it's an **error**; if TikTok doesn't answer, it's logged as **unclear** (counted neither as sent nor as an error). The app does **not** check whether the comment is publicly visible — TikTok may hide some accounts' comments from other people.

### 4. When TikTok asks for a verification code

If login hits an email OTP, 2FA, or a verification screen the app can't read automatically:
1. The app shows *Verification code needed: \<account\>* and **keeps that browser window open**.
2. You type the code directly into that window.
3. The app waits up to **2 minutes** (ending early as soon as it sees you're logged in), then continues. If time runs out, the account is marked *Needs verification* — run it again later.

For **mail.tm** mailboxes (and mail.tm's domains), the app reads the code itself — nothing for you to do.

### 5. Settings

| Field | Meaning |
|---|---|
| **Browser** | *Bundled Beep Browser* (default, a separate profile per account) or *your machine's Google Chrome*. |
| Timezone | only applies to Beep Browser; should match your proxies' location (`Asia/Ho_Chi_Minh`). |
| chrome.exe path | only fill in to force a specific file. |
| Threads | how many windows run at once. 3–5 is reasonable on a 16 GB machine. |
| Wait between opening two Chromes | seconds paused between opening two browser windows. |
| **Backup captcha token** | the app uses the author's package first; when it runs out or expires, the app tells you and switches to the omocaptcha token you paste here. *Check* shows solves left and the expiry date for both. |

### 6. Supporting the author

The **Support the author** button in the sidebar opens a banner explaining that the current build is a beta and a contribution is a small push toward finishing the official release, along with a VietQR code (TPBank · TA NGOC TU · 0066 6777 888, note `Moi cafe Auto Beep Toptop` pre-filled) and how many solves are left on the author's captcha package (informational only, not the reason to give). Support is voluntary, with no perk attached.

---

## FAQ

**The Captcha chip says "out of solves — token needed".**
The author's captcha package has run out or expired. Two options: (1) go to *Settings → Backup token*, paste your omocaptcha API key, click *Check*; or (2) wait for the author to top up the default package.

**An account says "Not checked" even after clicking Check.**
The app couldn't reach TikTok through the proxy (proxy error, timeout), so it draws **no conclusion** about the account. Check the proxy on the Static proxies tab, then run the check again.

**A proxy is both Live and "unknown".**
"Unknown" means the IP-lookup service didn't answer in time; the app leaves the previous status alone. Check again in a few minutes.

**"Sent / tried" shows more tried than sent.**
A comment only counts as **sent** when TikTok confirms it received it. The difference is comments TikTok refused (error) or didn't answer (*unclear*) — usually the video has comments off, the account is restricted, or the network/proxy is flaky. The log records the reason for each comment; screenshots of failed steps are in `%APPDATA%\AutoBeepTopTop\diagnostics`.

**The app says "sent" but other people don't see my comment.**
"Sent" means TikTok confirmed it received the comment; the app does **not** check public visibility. Usually TikTok is **hiding that account's comments from everyone else** (only the account itself sees them). Check by opening the video with a different account or a private window. To reduce it: use accounts with real activity history, clean proxies, non-repetitive and not overly promotional content, and a slower Beep pace.

**The browser window shows "Chrome is being controlled by automated test software"?**
Beep Browser doesn't show that banner. If you chose your machine's Google Chrome and see it, switch back to Beep Browser in Settings.

**How many accounts can I run without a proxy?**
It works, but they all share your machine's IP. The app recommends **at most 10**; beyond that it still lets you run after you confirm, at your own risk.

**My account uses Hotmail/Gmail — does the app read the OTP itself?**
No. The app only reads codes from mail.tm mailboxes. For any other mailbox, it asks you to type the code within 2 minutes.

**Does the app send my data anywhere?**
No. Your data stays on your machine. The only outbound connections are TikTok (through the browser), your own proxies, the captcha service (only the challenge image is sent), a temporary mailbox service (if you use one), and an IP-lookup service when you click to check a proxy. Details in [[Điều khoản sử dụng]] (Vietnamese; the binding version).

**I uninstalled and reinstalled — is my data still there?**
Yes — `%APPDATA%\AutoBeepTopTop` isn't deleted on uninstall.

**I need help.**
Message the author on Facebook: https://www.facebook.com/100017717225379 — include a screenshot and the log text (Beep tab, the dark panel at the bottom).

**Reporting a bug.**
To help the author find the bug quickly, send (via Facebook above or by opening an [Issue](https://github.com/tuleader/auto-beep-toptop/issues)):
1. The log: click the **Copy log** button and paste it into your message.
2. The file `%APPDATA%\AutoBeepTopTop\fatal.log` (if present — the app writes it on a serious error).
3. The newest few images in `%APPDATA%\AutoBeepTopTop\diagnostics` (sort by date modified).

Look them over before sending: the log and screenshots may contain your TikTok account names.
