# Macropad-Studio <a href='https://ko-fi.com/christianjameswatkins' target='_blank'><img height='35' align='right' style='border:0px;height:46px;' src='https://storage.ko-fi.com/cdn/kofi1.png?v1' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

A browser-based configurator for the cheap **3-key + 1-knob USB macropads** sold on AliExpress and Amazon (USB ID `1189:8890`). No drivers, no installer, no Windows-only software: open one HTML file in Chrome or Edge, click **Connect**, and reprogram the pad.

<p align="center">
  <img src="docs/images/macropad.png" alt="The 3-key, 1-knob macropad this tool is made for" width="420">
</p>

![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)

These pads ship with a configuration program that only runs on Windows, has a dated interface, offers a short list of keys (no F13 to F24), and has no real macro editing. The pad itself is perfectly capable, so this project talks to it directly from the browser using WebHID  and gives it a proper editor.

## Features

- **Keys and short macros:** up to 5 steps per control, each with any combination of left/right Ctrl, Shift, Alt and Win.
- **Every key you need:** letters, digits, symbols, function keys **F1 to F24**, navigation, keypad, and a **custom hex code** option for anything else.
- **Symbols as their own entries:** `=` and `+`, `;` and `:`, `!` to `)` and so on are separate choices (the shifted ones add Shift for you).
- **Type text:** enter a few characters and the editor turns them into steps.
- **Record:** press a key on your real keyboard to fill a step.
- **Media keys:** play/pause, next, previous, mute, volume up and down.
- **Mouse actions:** left, middle and right click, wheel up and down, optionally with Ctrl, Shift, Alt or Win held (for example Ctrl + wheel to zoom).
- **Knob:** turn left, turn right and press are each programmable.
- **Lights:** off, light a key while it is pressed, or a fast glow across the keys.
- **Backup:** save your whole setup to a JSON file and load it again.
- **Private:** everything runs locally in your browser. Nothing is uploaded.

## Quick start

1. Plug in the pad.
2. Open `index.html` in **Chrome or Edge**
3. Click **Connect pad**. In the chooser that appears, **select every entry for the pad** (Ctrl-click) and press Connect.
4. Click a key or knob action in the pad drawing, edit it on the right, then click **Write ... to pad**. Or edit everything and press **Write everything to pad**.

##  GitHub Pages

This tool is also available on [GitHub Pages](https://cj0206.github.io/Macropad-Studio/)

<p align="center">
  <img src="docs/images/macropad-studio.png" alt="Macropad Studio web interface" width="840">
</p>

## Is this my pad?

This tool is for pads that identify as USB **vendor `1189`, product `8890`**. To check:

| System | Where to look |
|---|---|
| Windows | Device Manager, open the device's Properties, Details tab, Hardware Ids |
| macOS | System Information, USB |
| Linux | `lsusb` |

The pad shown above reports itself as a composite device with four HID interfaces (keyboard, a configuration interface, media keys and mouse).

Pads with other product IDs (such as `8840` or `8842`) may use a different protocol and are **not** supported.

If you would like to test compatibility of other IDs please ensure to update the vendor and device ID in `index.html`, there are several places this will need to be updated. If your device works please submit an issue or pull request.

## How it works

```
 Browser (WebHID)                           Macropad
 ┌──────────────┐   64-byte output reports  ┌──────────────────────┐
 │ Macropad     │ ────────────────────────► │ configuration        │
 │ Studio       │   (one per step, then a   │ interface (USB HID)  │
 │ index.html   │    "save" packet)         │        │             │
 └──────────────┘                           │        ▼             │
                                            │ pad's own memory     │
                                            └──────────────────────┘
```

The pad exposes several USB HID interfaces. Windows and Chrome protect the keyboard and mouse ones, but one extra interface accepts configuration commands. The page finds it, then sends small 64-byte packets describing what each key, knob action and light mode should do, followed by a packet that tells the pad to save them. After that the pad works on its own, with no software running.

The full packet layout is in [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Limits (please read)

These come from the pad's built-in firmware, not from this tool:

- **5 steps per control.** Typed text is therefore limited to 5 characters.
- **No real delay setting.** "Add pause" inserts a blank step; its length is set by the firmware.
- **One layer.**
- **No reading back.** The pad has no command for reporting what it has stored. The page keeps its own copy in your browser, and you can export it to a file.
- **Three light modes, no colour control**, even though each key has an RGB LED. The lights only work while the pad is connected over USB.
- **Chromium browsers only.** WebHID is available in Chrome, Edge and Opera. Firefox and Safari don't support it.

## Troubleshooting

**"No writable interface was exposed."** In Chrome's device chooser, select *every* entry listed for the pad (Ctrl-click) before pressing Connect. If it still fails, open **Connection log** at the bottom of the page and include it in an issue.

**Connect does nothing, or Chrome refuses the request.** WebHID needs a secure context and a top-level page. Open the file directly or from GitHub Pages, not inside an embedded frame.

**Buttons write but nothing changes.** Check **Connection log** to confirm packets were sent, then try unplugging and replugging the pad and pressing the key again.

**Something odd happened after an experiment.** Press **Write everything to pad** to rewrite every control from your saved setup.

## Safety

This tool does **not** flash firmware. It only writes the key and light settings that the pad stores for itself, using the same kind of messages the pad's own configuration software sends, so it is not expected to damage the pad. No guarantees are given. If you ever want the original behaviour back, rewrite the pad with this tool or with the software that came with it.

## Project layout

```
index.html          The whole app (HTML, CSS and JavaScript in one file)
docs/PROTOCOL.md    Packet-level description of how the pad is configured
docs/images/        Pictures used in this README
LICENSE             MIT
```

There is no build step and no dependencies.

## Status and contributing

Developed and tested against **one unit** (`1189:8890`) on Windows 11 with Chrome. Reports from other units, operating systems and browsers are very welcome.

## Related projects

- [ch57x-keyboard-tool](https://github.com/kriomant/ch57x-keyboard-tool): a command-line tool for similar macropads.

## Credits and disclaimer

The packet format was worked out by analysing the configuration software supplied with the pad, for the purpose of interoperability. This project is not affiliated with or endorsed by any manufacturer or seller of the hardware.
