<div align="center">

<img src="lina-icon.png" width="128" alt="Lina"/>

# Lina

**🇬🇧 English** · [🇫🇷 Français](README.fr.md) · [🇪🇸 Español](README.es.md) · [🇩🇪 Deutsch](README.de.md)

A native SIP softphone for macOS: clear, fast, private.

[**⬇︎ Download Lina.dmg**](https://github.com/Titi257/lina/releases/latest/download/Lina.dmg)

</div>

---

Make and receive calls on your Mac with any SIP provider or PBX (Asterisk, FreePBX, 3CX, OVH, and others). Universal app (Intel and Apple Silicon). The interface is in eleven languages (English, French, Spanish, German, Italian, Brazilian Portuguese, Dutch, Turkish, Russian, Polish and Ukrainian), following your Mac's language or the one you pick in Lina's Settings.

- **Calls that just work:** hold, blind and attended transfer, three-way conference, call waiting with one click to switch lines, DTMF keypad, voicemail indicator, clear reasons when a call fails (busy, unknown number).
- **Lina answers for you (Lina Pro):** she asks unknown callers for their name and the reason for their call, then your Mac rings with the answer on screen (macOS 26, Apple silicon). She also takes a message when you do not answer.
- **Live transcription (Lina Pro):** the conversation is written on screen during the call, on your Mac (macOS 26, Apple silicon).
- **No echo on loudspeakers:** talk without a headset, the other person does not hear their own voice.
- **Click to call:** numbers in your browser, CRM or Contacts (`tel:`, `callto:`, `sip:` links) call through Lina.
- **Outgoing calls under control:** allow only some prefixes, or block some (premium-rate numbers, international calls); emergency numbers always go through.
- **Unwanted calls stopped:** a block list for numbers and prefixes, calls with no caller ID declined on request, sales and premium-rate numbers labelled from the public numbering plans, a shortcut to decline without leaving your work.
- **A line that says why it fails:** the connection assistant checks the server address, its answer and your sign-in, and tells you what to change. Setup guides for many providers and PBXs are on the [website](https://lina-softphone.com/en).
- **Text messages** between SIP users of the same provider or PBX (SIP MESSAGE), and HD voice with G.722 and Opus.
- **Security you can check:** TLS signaling and SRTP audio, with an honest badge that says « encrypted » only when the audio really is. Optional end-to-end encryption (ZRTP) with a key your provider does not have, when the other person uses Lina, Linphone or another ZRTP app and your PBX or provider passes the voice on without opening it.
- **Built for the Mac:** menu bar control, notifications with Answer / Decline, Do Not Disturb, a global shortcut (⌃⌥Space) to answer or hang up, automatic updates.
- **Private:** no account, no telemetry. Passwords stay in the macOS Keychain, everything else stays on your Mac.

### Free and Pro

The free version has no time limit and runs one SIP account. Every new install includes **14 days of Lina Pro**.

**Lina Pro, €29 per user, one-time purchase** (updates for the purchased major version included):
call recording, names, photos and lists from your Mac Contacts, multiple SIP accounts, attended transfer, three-way conference, transcripts of recorded calls written on your Mac, monitored extensions (BLF) with call pickup, up to 30 calls at once, the CRM record at each call, calls logged in HubSpot or Pipedrive, a destination list enforced by your organisation (MDM), history of the last 50,000 calls with CSV export, call statistics, availability hours, call notes and callbacks, automatic call recording, a summary of each recorded call written on your Mac (macOS 26 or later), a team directory shared from a file, and your company directory (LDAP, Active Directory).

[Buy Lina Pro](https://lina-softphone.com/en#acheter)

## Requirements

- macOS 14 (Sonoma) or later, Intel or Apple Silicon.
- A SIP account from a provider or a PBX.

## Install

1. Download **`Lina.dmg`** from the [latest release](https://github.com/Titi257/lina/releases/latest).
2. Open it and drag **Lina** into **Applications**.
3. Open Lina, then add your SIP account in **Accounts**.

Or with [Homebrew](https://brew.sh):

```sh
brew install --cask titi257/tap/lina
```

## Links

- Website: [lina-softphone.com/en](https://lina-softphone.com/en)
- Privacy policy: [lina-softphone.com/en/confidentialite](https://lina-softphone.com/en/confidentialite)
- License agreement: [EULA.md](EULA.md) (French), [English version](https://lina-softphone.com/en/licence)
- Support: contact@kevin-boileux.com

This repository only distributes the app. Lina is proprietary software by KB Digital Services LLC.
