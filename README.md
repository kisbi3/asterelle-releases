<h1 align="center"><img src="images/logo.png" alt="Asterelle" width="420"></h1>

<p align="center"><b>AI와 함께 연구하는 앱입니다.</b> 질문을 하면 AI 연구원들이 계산하고, 다른 AI가 결론을 검토합니다.<br>
<b>Research with AI on your own computer.</b> AI researchers do the work, another AI checks every conclusion, you decide.</p>

<p align="center"><a href="#다운로드--download"><b>다운로드 · Download</b></a> &nbsp;·&nbsp; <a href="README.ko.md"><b>한국어 사용법</b></a> &nbsp;·&nbsp; <a href="#your-first-research">First research</a> &nbsp;·&nbsp; <a href="#phone-and-tablet">Phone</a></p>

![A conversation with the lead AI on the left; the figures and conclusions of the research on the right](images/5-results.png)

*The screens show made-up examples. The app is in Korean and English.*

## 다운로드 · Download

내 기기에 맞는 파일 **하나만** 받으세요. 이름을 누르면 최신 버전을 바로 받습니다. (You need only one file. Each link downloads the latest version.)

| 내 기기 · Device | 받을 파일 · File |
|---|---|
| Windows 10 / 11 (64-bit) | [**Asterelle-Setup.exe**](https://github.com/kisbi3/asterelle-releases/releases/latest/download/Asterelle-Setup.exe) |
| Mac, Apple chip (M1 or newer), macOS 12+ | [**Asterelle-macOS-arm64.zip**](https://github.com/kisbi3/asterelle-releases/releases/latest/download/Asterelle-macOS-arm64.zip) |
| Mac, Intel, macOS 12+ | [**Asterelle-macOS-x64.zip**](https://github.com/kisbi3/asterelle-releases/releases/latest/download/Asterelle-macOS-x64.zip) |
| Linux (Ubuntu 22.04+, x64) | [**Asterelle-linux-x64.tar.gz**](https://github.com/kisbi3/asterelle-releases/releases/latest/download/Asterelle-linux-x64.tar.gz) |
| Android 7.0+ | [**Asterelle-Android.apk**](https://github.com/kisbi3/asterelle-releases/releases/latest/download/Asterelle-Android.apk) |

[Releases](https://github.com/kisbi3/asterelle-releases/releases/latest)에 있는 다른 파일은 앱이 업데이트할 때 스스로 받는 것이니 받지 않아도 됩니다. (The app downloads the other files in Releases by itself when it updates.)

### Windows 10 / 11 (64-bit)

1. Download `Asterelle-Setup.exe`.
2. Run it and approve the administrator prompt. Asterelle is installed in `C:\Program Files\Asterelle`, with a Start menu entry and a desktop icon.
3. The app is not code-signed yet, so Windows SmartScreen may warn you. Choose "More info" and then "Run anyway".

To remove it, use Settings › Apps › Installed apps › Asterelle › Uninstall. Your research data is kept.

### macOS (12 or newer)

Which one is my Mac? Open the Apple menu › About This Mac. "Chip: Apple M…" needs `arm64`, "Processor: Intel" needs `x64`.

1. Download the zip and open it. Move `Asterelle.app` to the Applications folder.
2. Open Asterelle. Apple has not checked this app, so macOS says it was not opened. Click "Done", not "Move to Trash".
3. Open System Settings › Privacy & Security, scroll to "Security" and click "Open Anyway" next to Asterelle. Enter your Mac password. From then on it opens normally.

Each new version is opened by a test on a Mac with an Apple chip, but nobody has used it there for long yet. Please tell us if something does not work.

To remove it, restart the Mac and move Asterelle to the Trash without opening it. Your research data is kept (`Asterelle` in your home folder and `~/Library/Application Support/Asterelle`).

### Linux (Ubuntu 22.04 or newer, x64)

```sh
tar -xzf Asterelle-linux-x64.tar.gz
sh install.sh
```

On Ubuntu 24.04 the installer asks for your password once, to allow the app's sandbox. Asterelle is installed in `~/.local/share/asterelle-app` with a menu entry. To remove it, run `sh ~/.local/share/asterelle-app/uninstall.sh`. Your research data is kept.

## What it does

| | |
|---|---|
| **Divides the work** | You talk with one lead AI. It gives each question to an AI researcher, who calculates, draws and reports. Several work at the same time, also while the window is closed. |
| **Checks conclusions** | A fresh AI compares every conclusion with the files behind it before it counts. You can adopt, hold or withdraw any of them. |
| **Keeps everything in your folder** | Code, figures and reports are ordinary files on your computer, and Git keeps their history. What an AI needs for its task is sent to the AI company you connected. |
| **Uses the AI you already pay for** | ChatGPT, Claude, Google or Grok subscriptions, API keys, or a model on your own computer. |

### See a whole research at a glance

![The map: each question with its answer and a figure, from top to bottom](images/6-imported-map.png)

The map shows each question, the answer and the figure behind it. Earlier research with its AI conversations can be brought in as well.

### Make slides and documents from the results

![Slides beside the conversation: small pictures of all slides, one slide large, and the notes below](images/7-slides.png)

Ask the lead AI for slides. Change the words in place or ask the AI about the part you selected, present on the full screen, and save as PowerPoint or PDF. Markdown documents are saved as Word files with formulas you can edit there. Word and PowerPoint files you receive open in the app.

### Fill in a form without touching its format

![A thesis proposal form, empty on the left and filled in on the right; the table, fonts and logo are the same](images/8-form.png)

Put a Word or PowerPoint form into the research and tell the AI what to write. It fills in a copy and leaves the form itself as it is: table, fonts, logo and every printed word. What it does not know stays empty, and it asks you. Signatures and consents are left to you. A long answer can make its row taller.

## Your first research

You need a ChatGPT or Claude subscription, or a Google account for Antigravity. [Git](https://git-scm.com/downloads) is recommended: it keeps a record of every change to your research files.

1. **Connect an AI.** Settings (the gear at the bottom left) › AI accounts › Add account. Under "Sign in with a subscription you have", choose yours. The app installs what it needs and opens the sign-in. An API key works too, and is billed apart from a subscription.
2. **Make a research.** Press Research (the flask), then "New research project". Give it a name.
3. **Ask.** Say what you want to know, what to compare it with and what you want back. You can close the window; the work goes on while the computer is on.
4. **Look.** Map shows what was asked and what is known now; press a question to see who did the work. It can be searched and saved as a PDF or a picture. Results holds the figures and the conclusions. A conclusion that passed its review is adopted by the AI; read the report behind it, then adopt it yourself, hold it or withdraw it.

**Good to know:** pin the researches you open often, copy a table or a figure out of an answer, and let a message be sent later, for example when a usage limit ends.

By default the AI runs commands and edits files in the research folder without asking. To confirm each one, switch from Auto to Ask at the right of the message box.

## Bring in research you already have

In the menu (⋯) above the list of researches, choose "Import an existing research" and pick its folder. Asterelle copies the files you leave ticked and the AI conversations held in that folder; the original does not change. With the option to summarize the earlier research in stages on, an AI reads them and writes the past work on the map; the app first shows how many tokens that takes.

## Phone and tablet

### In the browser (iPhone, iPad, Android)

No app to install. The computer with the research and the phone must be in the same [Tailscale](https://tailscale.com/download) network.

1. Once per Tailscale network: press **Enable HTTPS** at the bottom of [its DNS page](https://login.tailscale.com/admin/dns). The computer's name then appears in the public certificate log; it still cannot be reached from outside your Tailscale.
2. In the computer app: Settings › Connections › the phone icon beside the computer › Open in a browser. On Linux a command has to run once: press "Open the terminal", then Enter and the computer's password.
3. Scan the QR with the phone's camera.

To run the Linux command yourself on a server connected over SSH (if the app shows a different one, use that):

```sh
sudo tailscale serve --bg --https=43140 "unix:$HOME/.local/share/asterelle-research-host/browser.sock"
```

### The Android app (7.0 or newer)

1. Download `Asterelle-Android.apk` on the phone.
2. Open it and allow installs from this source when Android asks.
3. On the computer, open Settings › Connections, choose "Connect a phone" in this computer's menu. Scan the QR with "Connect with QR" in the phone app. Both must be on the same Wi-Fi or in the same Tailscale network (Asterelle 0.0.258 or newer on the computer).

From version 0.0.254 on, the phone app finds new versions itself: Settings › App update. On Android 7.0 and 7.1.0, install a newer app the same way as the first one. Your settings are kept.

## Updates

Every app checks this page for new versions and asks before it updates.

From version 0.0.257 on, the computer app downloads only what changed, usually under 20 MB.

Coming from 0.0.253 or older:

- **Computer:** these versions do not find updates while they are connected to a remote computer. Disconnect once, then choose Settings › Check for updates.
- **Phone:** install `Asterelle-Android.apk` from the latest release once by hand.

`SHA256SUMS` lists the checksum of every file in a release.
