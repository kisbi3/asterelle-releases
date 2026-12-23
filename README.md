# Asterelle

> **휴대폰·태블릿의 브라우저로 열기 · Open it in the browser of a phone or tablet (0.0.265+)**
>
> 앱 설치 없이 Safari나 Chrome에서 엽니다. 아이폰, 아이패드, 안드로이드 모두 됩니다. 연구가 있는 컴퓨터와 휴대폰이 같은 Tailscale에 있어야 합니다. (No app to install; works on iPhone, iPad and Android. The computer with the research and the phone must be in the same Tailscale network.)
>
> 1. **HTTPS 켜기, 한 번만.** [Tailscale 관리 화면의 DNS](https://login.tailscale.com/admin/dns)에서 맨 아래의 **Enable HTTPS**를 누릅니다. (Once per Tailscale network: press **Enable HTTPS** at the bottom of its DNS page. The computer's name then appears in the public certificate log; it still cannot be reached from outside your Tailscale.)
> 2. **연결 창 열기.** 컴퓨터 앱의 **설정 → 연결**에서 컴퓨터 옆의 **휴대폰 아이콘 → 브라우저로 열기**를 누릅니다. (Settings › Connections › the phone icon beside the computer › Open in a browser.)
>
>    **Linux는 처음 한 번만** 명령이 필요합니다. **터미널 열기**를 누르고 Enter와 컴퓨터 암호를 넣으세요. (On Linux a command has to run once: Open the terminal, then Enter and the computer's password. Windows and Mac need none.) 직접 실행할 때의 명령 (the command, if you run it yourself):
>
>    ```sh
>    sudo tailscale serve --bg --https=43140 "unix:$HOME/.local/share/asterelle-research-host/browser.sock"
>    ```
>
>    창에 나오는 명령이 이것과 다르면 그 명령을 쓰세요. (If the app shows a different command, use that one.)
> 3. **QR 찍기.** 창의 QR을 휴대폰 카메라로 찍습니다. (Scan the QR in the window with the phone's camera.)

**[한국어 시작 안내](README.ko.md)**: 설치부터 첫 연구까지 그림과 함께 설명합니다.

Asterelle is a desktop app for running research with AI assistants on your own computer.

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

The Mac app is new. It was tried on an Intel Mac; the version for Apple chips has not been tried on a real Mac yet. Please tell us if it does not open.

To remove it, restart the Mac and move Asterelle to the Trash without opening it. Your research data is kept (`Asterelle` in your home folder and `~/Library/Application Support/Asterelle`).

### Linux (Ubuntu 22.04 or newer, x64)

```sh
tar -xzf Asterelle-linux-x64.tar.gz
sh install.sh
```

On Ubuntu 24.04 the installer asks for your password once, to allow the app's sandbox. Asterelle is installed in `~/.local/share/asterelle-app` with a menu entry. To remove it, run `sh ~/.local/share/asterelle-app/uninstall.sh`. Your research data is kept.

### Android (7.0 or newer)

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
