# VPN2Home für Fire TV

Dieser Skill begleitet dich vom Gerätecheck bis zur ersten Aufnahme, die du unterwegs abspielst. Er prüft mit dir, ob dein Fire TV und dein Router zusammenpassen, erklärt den lokalen Import eines eigenen WireGuard-Profils und hilft dir, Verbindungsfehler von Problemen mit der Wiedergabe zu unterscheiden.

Du brauchst einen kompatiblen Fire TV mit Fire OS, einen von außen erreichbaren VPN-Server zuhause und für Aufnahmen eine passende Wiedergabe-App. Die Einrichtung erfolgt auf deinen Geräten. Bei Vega OS hilft der Skill, die Grenzen des Geräts zu erkennen.

## Ausprobieren

In Claude Code ab Version 2.1.275 kannst du das Plugin aus diesem Repository installieren.

```text
/plugin install vpn2home --marketplace Waly-de/vpn2home-skills
```

Mit der [skills-CLI](https://www.skills.sh/docs/cli) kannst du das Paket vor der Installation auflisten.

```sh
npx skills add Waly-de/vpn2home-skills --list
npx skills add Waly-de/vpn2home-skills --skill vpn2home
```

Alternativ kannst du den [Skill direkt lesen](skills/vpn2home/SKILL.md) oder die [Anleitung im Browser](https://vpn2home.walber.de/agents/) öffnen.

## Drei Fragen für den Einstieg

- „Ich habe einen Fire TV Stick 4K Max und eine FRITZ!Box 7590. Wie bereite ich den Zugriff auf meine Aufnahmen vor der Reise vor?“
- „Mein Handy öffnet die Importseite auf dem Fernseher nicht. Was soll ich prüfen?“
- „VPN2Home meldet, dass das Heimnetz antwortet. Wie erreiche ich meinen Receiver, wenn Kodi ihn nicht findet?“

## Datenschutz und Rückmeldungen

Das Paket enthält eine Textanleitung. Es führt keine Skripte oder Hintergrunddienste aus. Lass Kennwörter, QR-Codes, Konfigurationsdateien und Schlüssel auf deinen Geräten.

Nach einem Test oder bei einem konkreten Problem kann dein Assistent einmal Feedback anbieten. Er zeigt dir vorab die Daten und das Ziel. Nur mit deinem ausdrücklichen Ja darf er, sofern sein Client das erlaubt, einmal feste Kategorien per HTTPS an `https://vpn2home.walber.de/agents/feedback.php` senden. Das [Datenschema](https://vpn2home.walber.de/agents/feedback.json) und die verlinkten Hilfeseiten sind öffentlich abrufbar. Beim Aufruf gelten die üblichen Serverprotokolle. Du kannst alle Anleitungen ohne Rückmeldung verwenden.

[Datenschutz](https://vpn2home.walber.de/datenschutz/#feedback) · [Hilfe](https://vpn2home.walber.de/hilfe/) · [Sicherheit und Kontakt](SECURITY.md)

## English

Use this skill to connect a Fire TV running Fire OS to your home router, import a dedicated WireGuard profile locally and test playback over a mobile hotspot. The package contains instructions only. Keep all credentials, profiles, QR codes and keys on your devices. The app has separate licensing and requires a one-time unlock after the trial.

If the client supports it, the assistant may offer optional feedback once after a test or a concrete blocker. Only after you approve the exact data and destination may it send a single HTTPS request with fixed choices to the endpoint above. No automatic reports. The linked setup pages and feedback schema are optional references.

[English guide](https://vpn2home.walber.de/en/agents/) · [Privacy](https://vpn2home.walber.de/en/privacy/#feedback)

## Lizenz

Die [MIT-Lizenz](LICENSE) gilt für den Skill, die Dokumentation und die Plugin-Manifeste. Das VPN2Home-Logo dient der Kennzeichnung des Plugins und bleibt davon ausgenommen. Die separate Fire-TV-App hat eigene Nutzungsbedingungen. VPN2Home ist ein unabhängiges Projekt von Markus Walber. WireGuard ist eine eingetragene Marke von Jason A. Donenfeld.
