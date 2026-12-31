<div align="center">

<img src="lina-icon.png" width="128" alt="Lina"/>

# Lina

[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md) · [🇪🇸 Español](README.es.md) · **🇩🇪 Deutsch**

Ein natives SIP-Softphone für macOS: klar, schnell, privat.

[**⬇︎ Lina.dmg herunterladen**](https://github.com/Titi257/lina/releases/latest/download/Lina.dmg)

</div>

---

Telefonieren Sie auf Ihrem Mac mit jedem SIP-Anbieter oder jeder Telefonanlage (Asterisk, FreePBX, 3CX, OVH und andere). Universelle App (Intel und Apple Silicon). Die Oberfläche ist in neun Sprachen verfügbar (Deutsch, Englisch, Französisch, Spanisch, Italienisch, brasilianisches Portugiesisch, Niederländisch, Türkisch und Russisch), je nach Sprache Ihres Mac oder nach Ihrer Wahl in den Einstellungen von Lina.

- **Anrufe, die einfach funktionieren:** Halten, unbetreute und betreute Weiterleitung, Dreierkonferenz, Anklopfen mit Wechsel per Klick, DTMF-Tastenfeld, Mailbox-Anzeige, klare Gründe bei fehlgeschlagenen Anrufen (besetzt, unbekannte Nummer).
- **Lina nimmt für Sie ab (Lina Pro):** Sie fragt unbekannte Anrufer nach dem Namen und dem Grund des Anrufs, dann klingelt Ihr Mac mit der Antwort auf dem Bildschirm (macOS 26, Apple Chip). Wenn Sie nicht abnehmen, nimmt sie auch eine Nachricht entgegen.
- **Live-Transkription (Lina Pro):** Das Gespräch erscheint während des Anrufs als Text auf dem Bildschirm, auf Ihrem Mac erstellt (macOS 26, Apple Chip).
- **Kein Echo über Lautsprecher:** Sprechen Sie ohne Headset, die andere Person hört sich nicht selbst.
- **Klicken zum Anrufen:** Nummern im Browser, im CRM oder in Kontakte (Links `tel:`, `callto:`, `sip:`) rufen über Lina an.
- **Ausgehende Anrufe im Griff:** nur bestimmte Vorwahlen zulassen oder einzelne sperren (Sonderrufnummern, Ausland); Notrufnummern gehen immer durch.
- **Unerwünschte Anrufe gestoppt:** Sperrliste für Nummern und Vorwahlen, Anrufe ohne Rufnummer auf Wunsch abgelehnt, Werbe- und Sonderrufnummern anhand der öffentlichen Nummernpläne gekennzeichnet, Kurzbefehl zum Ablehnen, ohne die Arbeit zu verlassen.
- **Eine Leitung, die sagt, warum sie scheitert:** Der Verbindungsassistent prüft die Serveradresse, die Antwort des Servers und Ihre Anmeldung und sagt Ihnen, was zu ändern ist. Einrichtungsanleitungen für viele Anbieter und Telefonanlagen finden Sie auf der [Website](https://lina-softphone.com/de).
- **Textnachrichten** zwischen SIP-Benutzern desselben Anbieters oder derselben Anlage (SIP MESSAGE) und HD-Sprache mit G.722 und Opus.
- **Überprüfbare Sicherheit:** Signalisierung über TLS und Sprache über SRTP, mit einer ehrlichen Anzeige, die „verschlüsselt“ nur dann zeigt, wenn der Ton es wirklich ist. Optional gibt es Ende-zu-Ende-Verschlüsselung (ZRTP) mit einem Schlüssel, den Ihr Anbieter nicht hat, wenn die Gegenseite Lina, Linphone oder ein anderes Programm mit ZRTP nutzt und Ihre Telefonanlage oder Ihr Anbieter die Sprache weiterleitet, ohne sie zu öffnen.
- **Für den Mac gemacht:** Steuerung über die Menüleiste, Mitteilungen mit Annehmen / Ablehnen, „Nicht stören“, ein globaler Kurzbefehl (⌃⌥Leertaste) zum Annehmen oder Auflegen, automatische Updates.
- **Privat:** kein Benutzerkonto, keine Telemetrie. Passwörter bleiben im macOS-Schlüsselbund, alles andere bleibt auf Ihrem Mac.

### Kostenlos und Pro

Die kostenlose Version ist zeitlich unbegrenzt und unterstützt einen SIP-Account. Jede neue Installation enthält **14 Tage Lina Pro**.

**Lina Pro, 29 € pro Benutzer, Einmalkauf** (Updates der gekauften Hauptversion inklusive):
Anrufaufnahme, Namen, Fotos und Listen aus den Kontakten des Mac, mehrere SIP-Accounts, betreute Weiterleitung, Dreierkonferenz, Transkription aufgenommener Anrufe auf Ihrem Mac, überwachte Nebenstellen (BLF) mit Anrufübernahme, bis zu 30 Anrufe gleichzeitig, CRM-Eintrag bei jedem Anruf, Anrufe in HubSpot oder Pipedrive eingetragen, von der Organisation vorgegebene Zielliste (MDM), Verlauf der letzten 50.000 Anrufe mit CSV-Export, Anrufstatistiken, Erreichbarkeitszeiten, Anrufnotizen und Rückrufe, automatische Anrufaufnahme, eine Zusammenfassung jedes aufgenommenen Anrufs, auf Ihrem Mac erstellt (macOS 26 oder neuer), ein Team-Verzeichnis aus einer gemeinsamen Datei und das Verzeichnis Ihres Unternehmens (LDAP, Active Directory).

[Lina Pro kaufen](https://lina-softphone.com/de#acheter)

## Voraussetzungen

- macOS 14 (Sonoma) oder neuer, Intel oder Apple Silicon.
- Ein SIP-Account bei einem Anbieter oder einer Telefonanlage.

## Installation

1. Laden Sie **`Lina.dmg`** aus dem [neuesten Release](https://github.com/Titi257/lina/releases/latest) herunter.
2. Öffnen Sie die Datei und ziehen Sie **Lina** in den Ordner **Programme**.
3. Öffnen Sie Lina und fügen Sie Ihren SIP-Account unter **Accounts** hinzu.

Oder mit [Homebrew](https://brew.sh):

```sh
brew install --cask titi257/tap/lina
```

## Links

- Website: [lina-softphone.com/de](https://lina-softphone.com/de)
- Datenschutzerklärung: [lina-softphone.com/de/confidentialite](https://lina-softphone.com/de/confidentialite)
- Lizenzvertrag: [EULA.md](EULA.md) (Französisch), [deutsche Fassung](https://lina-softphone.com/de/licence)
- Support: contact@kevin-boileux.com

Dieses Repository dient nur der Verteilung der App. Lina ist proprietäre Software von KB Digital Services LLC.
