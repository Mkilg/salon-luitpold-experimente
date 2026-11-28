# Schatzkiste

Eine Kiste, die erst aufgeht, wenn aufgeräumt ist. Du machst mit dem Handy ein Foto von einem Ort (Zimmer, Schreibtisch, Werkstatt, Auto …), Claude prüft es gegen die [Hausordnung](hausordnung.txt), und wenn alles passt, öffnet sich ein Bluetooth-Schloss. Wenn nicht, sagt dir der Aufräum-Tyrann genau, was noch rumliegt, und markiert die Stellen im Foto.

> Ein experimentelles, privates Bastelprojekt von Gregor Schmalzried. Kein Produkt, kein Projekt des BR oder der ARD, kein Support. Die Hinweise auf der [Startseite](../) gelten auch hier.

## Bevor du loslegst: Sicherheit

- **Schließ nichts Wichtiges ein.** Keine Medikamente, Schlüssel, Ausweise oder Geld. KI, Bluetooth und Batterie können versagen. Halt immer einen zweiten Weg zum Öffnen bereit (zum Beispiel die App des Schlossherstellers oder den Notschlüssel).
- **Die Seite hat kein Passwort.** Jede:r im selben WLAN kann sie öffnen, Prüfungen auslösen (die kosten dich Geld) und bei „bestanden“ die Kiste öffnen. Starte sie nur in deinem eigenen Heimnetz, nicht im Café oder Büro, und gib sie nie ins Internet frei.
- **Das Foto geht so, wie es ist, an Claude** (Anthropic). Es wird nicht geschwärzt. Fotografier keine Menschen, Briefe, Ausweise oder Bildschirme mit persönlichen Daten.
- **Was gespeichert wird:** das letzte Foto und Urteil in `~/.schatzkiste/` (für den Vergleich beim nächsten Foto) und alle Urteile in `verlauf.jsonl` in diesem Ordner. Lösch die Dateien, wenn du sie nicht mehr brauchst.
- **Die KI kann sich irren und lässt sich manchmal austricksen.** Das ist ein Spiel, kein Tresor.
- **Schriften von Google:** Die Tyrannen-Seite lädt ihre Schriften von Google Fonts. Dabei sieht Google die IP-Adresse des Handys. Die schlichte Seite (`/alt`) lädt nichts von außen.

## Was du brauchst

- Einen Mac oder Linux-Computer, der während des Spiels läuft, und ein Handy im selben WLAN.
- [uv](https://docs.astral.sh/uv/) (auf dem Mac: `brew install uv`). uv holt die passende Python-Version und die Bibliotheken von selbst.
- Einen eigenen Claude-API-Schlüssel von [console.anthropic.com](https://console.anthropic.com). Setz dort ein Ausgabenlimit.
- Nur wenn die Kiste wirklich aufgehen soll: eine Box mit einem **TTLock**-Bluetooth-Schloss, und der Computer muss nah genug dran stehen.

## Schritt für Schritt

**1. Schlüssel hinterlegen.** Leg im Home-Ordner eine Datei `~/.schatzkiste.env` an und schreib hinein:

```
ANTHROPIC_API_KEY=dein-schlüssel
```

Die Datei bleibt auf deinem Computer. Leg sie nie in diesen Ordner und lad sie nie hoch.

**2. Ohne Claude ausprobieren.** Im Terminal in diesem Ordner:

```sh
TEST_URTEIL=durchgefallen uv run app.py
```

Das Programm zeigt dir die Adresse (zum Beispiel `http://192.168.1.23:8000`). Öffne sie auf dem Handy, mach ein Foto und tipp auf „Vorlegen“. Claude wird dabei nicht gefragt, es kostet nichts. Beenden mit `Ctrl+C`.

**3. Mit Claude, aber ohne Schloss.**

```sh
uv run app.py
```

Jetzt urteilt Claude wirklich. Die Kiste tut nur so, als ginge sie auf („Testmodus“). Fotos kannst du auch ohne Handy prüfen lassen: `uv run app.py --foto zimmer.jpg`.

**4. Mit echtem Schloss.** Hol die Schlüssel für dein TTLock-Schloss mit dem Befehl `ttlock sync` aus dem Paket [ttlock-ble](https://pypi.org/project/ttlock-ble/) (siehe dessen Anleitung; die Schlüssel landen in `~/.ttlock/keys.json`). Dann schreib in `~/.schatzkiste.env` zusätzlich `SCHLOSS_MODUS=ble` und teste das Öffnen einmal ohne Foto:

```sh
uv run app.py --oeffnen
```

## Einstellungen

Alle Einstellungen kommen in `~/.schatzkiste.env`, eine pro Zeile.

| Einstellung | Standard | Was sie macht |
|---|---|---|
| `SCHLOSS_MODUS` | `dummy` | `dummy` = nur so tun, `ble` = Schloss per Bluetooth öffnen |
| `SCHLOSS` | leer | Welches Schloss, wenn du mehrere hast (Nummer, Name oder MAC aus `ttlock list`) |
| `PORT` | `8000` | Unter welchem Port die Seite läuft |
| `MODELL` | `claude-opus-5-5` | Welches Claude-Modell urteilt |
| `EFFORT` | `low` | Wie lange Claude nachdenkt: `low`, `medium` oder `high` |
| `SCHNELL` | `1` | Fast Mode: schnellere Antwort, aber **doppelter Preis**. `0` = aus, spart Geld |
| `PAUSE_SEK` | `0` | Mindestpause zwischen zwei Prüfungen in Sekunden, gegen Dauerfeuer |
| `VERGLEICH_STUNDEN` | `3` | Bis zu wie viele Stunden alte Fotos Claude zum Vergleich heranzieht |
| `TEST_URTEIL` | leer | `bestanden` oder `durchgefallen`: Claude überspringen, zum Testen |

## Anpassen

- **Die Regeln** stehen in [`hausordnung.txt`](hausordnung.txt). Schreib rein, was für dich „aufgeräumt“ heißt. Der Ton des Tyrannen steht in `app.py` unter `SYSTEM`.
- **Der Tyrann** ist eine Zeichnung (`figur.svg`). Du kannst ein eigenes Bild in den Ordner legen: `figur-frei.png` (freigestellt, mit durchsichtigem Hintergrund) oder `figur.webp` (ein quadratisches Foto, wird grob ausgeschnitten). Nimm nur Fotos von dir selbst oder von Menschen, die zugestimmt haben. Die Dateien werden von Git nicht hochgeladen.
- **Zwei Seiten:** `/` ist der Aufräum-Tyrann, `/alt` eine schlichte Seite ohne Effekte.

## Lizenz

[MIT-Lizenz](LICENSE), Gregor Schmalzried. Die Bibliotheken `anthropic` und `ttlock-ble` (MIT) stehen unter ihren eigenen Lizenzen.
