# DeskBridge

**Two Windows PCs. One keyboard and mouse.**

[Download & try for 30 days](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=english_launch) | [日本語](README.md)

DeskBridge shares your keyboard, mouse and clipboard between Windows PCs on the same local network. Keep a work laptop and personal desktop side by side, or switch between your main PC and a second machine without changing input devices.

Copy a meeting time from a note on your laptop, then paste it into your desktop calendar without switching keyboards. [Watch the 22-second illustrated demo with English subtitles](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=meeting_demo#demo).

Try it free for 30 days without a card. Get IT approval before using a work PC. The app supports English; checkout, terms and the contact form are in Japanese.

![DeskBridge in English: actual Flow view showing two connected PCs](https://deskhero.jp/deskbridge/assets/deskbridge-flow-en.png)

Actual v1.0.160 screenshot with the English interface. The current official-site download is v1.0.174; the screenshot is not from that version.

## What it does

- Switch PCs at a screen edge or with a shortcut. Requiring Ctrl while switching is an optional setting.
- Share text and images via the clipboard. Home also transfers files and folders.
- Arrange PC cards to match your displays.
- Choose Japanese, English, Korean or Chinese in the app.

This is **same-LAN input sharing**, with optional remote viewing by double-clicking a PC card. UAC consent screens still require direct input on the PC showing the prompt. It does not provide access over the internet.

Version 1.0.174: When Flow requires Ctrl, moving to the screen edge after releasing Ctrl should no longer switch PCs. We also addressed repeated disconnects caused by mouse movements waiting to be sent on a busy network. Remote view now prioritizes the newest frame and targets up to 30 fps. Actual performance depends on your PCs and network. **Use the same edition of 1.0.174 on every PC.** Both edition builds, 350 automated tests and 175 UI and communication checks passed. Actual two-PC operation and an overwrite/install/UAC/restart cycle were not tested. These are unsigned downloads; Windows warnings and protection blocks can remain. Keep protection enabled. [Release notes](https://deskhero.jp/deskbridge/en/#release-update).

## Download

| | Home | Work Lite |
| --- | --- | --- |
| Intended use | Trusted home LAN | IT-approved workplace testing |
| Administrator privileges | Required | ZIP app: not required; EXE installation: required |
| Mouse, keyboard, text and images | Yes | Yes |
| File and folder transfer | Yes | No |

**Not sure which edition to choose?** [See Home vs Work Lite with actual screenshots](https://note.com/hal_mei/n/n90bb7be20117). This free guide is by DeskHero, the developer and seller; screenshots are from v1.0.160, not the current release. It covers the ZIP/EXE permission difference and a short test before buying. The app and product page support English; checkout, terms and the contact form are currently Japanese.

### Download v1.0.174 for Windows

Install the same edition of v1.0.174 on both PCs. The links below download from DeskHero; [GitHub Releases](https://github.com/mazikomaple-del/DeskBridge/releases/tag/v1.0.174) provides the same files. No account or card is needed for the 30-day trial. If upgrading from a version below 1.0.169, pair the PCs again.

| Edition | ZIP package | EXE installer |
| --- | --- | --- |
| Home | [Download Home ZIP (75 MB)](https://deskhero.jp/deskbridge/api/download.php?edition=home&format=zip&lang=en&source=github) | [Download Home installer (54 MB)](https://deskhero.jp/deskbridge/api/download.php?edition=home&format=exe&lang=en&source=github) |
| Work Lite | [Download Work Lite ZIP (75 MB)](https://deskhero.jp/deskbridge/api/download.php?edition=work&format=zip&lang=en&source=github) | [Download Work Lite installer (54 MB)](https://deskhero.jp/deskbridge/api/download.php?edition=work&format=exe&lang=en&source=github) |

File sizes are rounded up in decimal MB. Windows 10 / 11, 64-bit only. [Official release notes](https://deskhero.jp/deskbridge/en/#release-update) | [SHA-256 checksums for the official downloads](https://deskhero.jp/deskbridge/download/SHA256SUMS.txt).

For the ZIP package, extract it and run `DeskBridge.App.exe`. For the installer, complete setup and open DeskBridge. Select English in App settings. Use the same connection group and verify the other PC and matching code before accepting a pairing prompt.

[Get the Windows download](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=english_launch#work)

**Before installing:** Home is for trusted private networks, not public Wi-Fi or sensitive environments. Work Lite does not bypass company restrictions; get IT approval first. Downloads are currently unsigned and may trigger Windows warnings. Verify the source and checksums; do not disable security protections to run the software.

### Alternative Home download: Vector

[Get the Home 1.0.173 ZIP from Vector](https://www.vector.co.jp/download/file/winnt/net/fh793402.html) (previous version, Japanese download page). The app files match the official Home 1.0.173 package; this ZIP adds three documents, including Japanese and English setup notes. Its archive hash differs from the official-site ZIP, so use the Vector-specific SHA-256 below. For Work Lite, use DeskHero or GitHub Releases above.

The same 30-day trial applies, with no card required. The app has an English interface; checkout, terms and the contact form are Japanese. This is still an unsigned app: downloading through Vector does not remove Windows warnings or Smart App Control blocks. Keep protection enabled.

Vector Home 1.0.173 ZIP SHA-256:

```text
77332afd157dd1bb4afae86f0541fb71bdca46e0336efd2e02e21a95407fa7ba
```

## First connection: from two PCs to one mouse

[Choose the main PC and learn how to return](https://deskhero.jp/deskbridge/en/#main-pc-control). Start shared input from the PC connected to your preferred keyboard and mouse. A secondary PC's own mouse cannot control the main PC. The guide covers the Flow setting, return edge and switching shortcut.

Start with a simple test: copy a short sentence from your desktop into Notepad on the laptop beside it.

1. **Choose your main PC.** Use the PC with your usual keyboard and mouse attached. Both PCs still need their own screens.
2. **Run DeskBridge on both PCs.** Use the same edition (Home with Home, or Work Lite with Work Lite) on the same trusted LAN. Select English in App settings. For a company PC, get IT approval before installing.
3. **Pair the PCs.** Check that both PCs use the same connection group. On your main PC, click the other PC's card once in Flow and choose **Set up connection**. Check the PC names and compare the six digits on both screens. Only approve a request you started. If everything matches, select **Approve and connect** on the other PC. [See the steps from pairing to moving the mouse back](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=pairing_steps#first-connection).
4. **Match your desk in Flow.** Once the other PC shows **Connected**, select your main PC's card and choose **Set as main PC**. Place the second PC's card to the right, left, above or below it to match your desk.
5. **Switch and paste.** Enable clipboard sharing on both PCs. Copy a harmless sentence with Ctrl+C, move to the screen edge toward the other PC, click its Notepad window, wait for clipboard sharing, then press Ctrl+V. If the Ctrl-only edge setting is enabled, hold Ctrl while crossing the edge and release it after switching.

**Need to return?** While controlling the other PC, press Pause or Ctrl+Alt+Backspace to return control locally. If sharing is paused, check Game mode and the input/clipboard sharing settings. Test text first; file and folder transfer is Home-only. Do not use passwords or confidential work material for the test.

**PC visible, but the mouse will not switch?** Check the connection to that PC, the Flow card direction, your Ctrl requirement, Game mode and keyboard/mouse sharing. A visible card is not proof of a completed connection. [Open the English troubleshooting guide and actual screenshot](https://note.com/hal_mei/n/nab13bd82e2e4#06b1b3c1-9fc4-47d6-a2ec-6ad824810b7b). This free bilingual note is from the developer and seller, not an independent review; the English section starts at the link. Its screenshot was captured in v1.0.160, not the current release. It does not guarantee a fix on every setup.

**Two people on the same home network?** Give each person's set of PCs a different connection group. A group helps keep discovery separate; still verify the PC and matching code before pairing. Each person needs their own license after the trial.

[Choose your edition and try for 30 days, no card required](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=first_connection_20260915#work). The app supports English; checkout, legal terms and the contact form are currently in Japanese.

## Software KVM, extra monitor, or hardware switch?

A work laptop beside a personal desktop can look like a dual-monitor setup, but the two computers still run their own apps. Choose by what you want to share:

- **Two Windows PCs, each with its own screen and apps:** this is DeskBridge's everyday input-sharing use case. Run the same edition on both PCs on the same trusted LAN, then use one keyboard and mouse to switch between them. Get IT approval before installing on a company PC.
- **One PC connected to two monitors:** you do not need a PC-sharing app just to move between those screens. Windows has an **Extend** display option for this. See [Microsoft's multiple-monitor guide](https://support.microsoft.com/en-us/windows/hardware/display-graphics/how-to-use-multiple-monitors-in-windows).
- **Two PCs sharing one physical monitor's video input:** a hardware KVM switches video and input devices. Check the required connections and supported resolution/refresh rate before choosing hardware; see this [example manufacturer's KVM datasheet (PDF)](https://media.startech.com/cms/pdfs/p2ad122-kvm-switch_datasheet.pdf). DeskBridge does not switch a monitor's HDMI or DisplayPort input.

DeskBridge's optional remote viewing shows the other PC's screen over the LAN. It does not turn that PC into an extended Windows display, and it does not provide internet access to a PC left at the office. This is a guide to different setups, not a speed or reliability comparison with hardware.

For the two-PC setup, [choose Home or Work Lite and try it for 30 days without a card](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=setup_fit_20260925#work). Test switching both ways and pasting harmless text before purchasing. The trial does not automatically start billing. The app and product page support English; checkout, legal terms and the contact form are currently in Japanese.

## Trial and pricing

Try for **30 days without a card**. The trial does not automatically turn into a paid subscription. Continued use requires a license after the trial ends.

**Do I need to install a separate Pro app?** No. Keep the edition you tried, Home or Work Lite. Pro is the paid license that lets you keep using it after the trial. It does not add file or folder transfer to Work Lite.

**Do I need two licenses for a laptop and a desktop?** One license covers both if you manage them and use them yourself. On each PC, open **License**, enter your key in **License key** and select **Apply license** while online. [Check prices and renewal terms in English](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=trial_license#pricing). Checkout, legal terms and the contact form are in Japanese. You pay in Japanese yen.

Before buying, use the no-card trial to test switching to the other PC and back, and copying harmless text. A paid license does not remove Windows warnings or Smart App Control blocks. Keep security protections enabled and confirm that the app works on your PCs first.

| Plan | Price in Japanese yen |
| --- | --- |
| Monthly | Approximately US$3.18 / month; billed at 490 yen, auto-renewing |
| Annual | Approximately US$32.28 / year; billed at 4,980 yen, auto-renewing |
| Permanent | Approximately US$63.51; billed at 9,800 yen, one payment |

One license covers up to 4 PCs managed by the same user. Separate users, including family members, need separate licenses. Subscriptions can be canceled; access continues until the paid period ends. Trial, license and update checks require internet access.

USD amounts are estimates, not fixed dollar prices. They use the [ECB reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html) for September 8, 2026 (EUR 1 = USD 1.1614 = JPY 179.20). Checkout charges Japanese yen; your provider's exchange rate and fees determine the final dollar amount.

The purchase page, legal terms and contact form are currently in Japanese. Check compatibility during the free trial before purchasing. [Read the English purchase and license-key guide](https://deskhero.jp/deskbridge/en/#purchase-help) for the Japanese plan labels, order checks, applying your key on each PC, and where to manage a subscription or request a missing key. This is navigation help, not a translation of the contract or a guarantee that your payment method is supported.

[English product & download page](https://deskhero.jp/deskbridge/en/?utm_source=github&utm_medium=readme&utm_campaign=english_launch) | [Pricing](https://deskhero.jp/deskbridge/en/#pricing) | [Support](https://deskhero.jp/deskbridge/contact/) | [Privacy](https://deskhero.jp/deskbridge/privacy/)

[Product facts, English screenshot and review downloads for editors](MEDIA-KIT.md)

Published by the developer and seller, DeskHero. This repository distributes release binaries and product information; it is not an open-source code repository.

[Need help during the trial? English form-label guide and a short problem-report checklist](SUPPORT.md)
