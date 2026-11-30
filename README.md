# Live-Folge Salon Luitpold: Experimente

> **Experimentelle, private Projekte.**
> Alles hier sind Bastel- und Lernprojekte, die ihre Autor:innen in ihrer Freizeit gebaut haben. Es ist **kein Produkt** und **keine Steuer-, Rechts- oder Finanzberatung**. Es ist **kein Projekt des BR, der ARD oder eines ihrer Sender**: Alle haben als Privatpersonen mitgemacht. Es gibt keinen Support und keine Garantie, dass etwas funktioniert oder stimmt. Du nutzt alles auf eigene Verantwortung.

Zum Teilen von Quitschquatsch aus unserer Live-Podcastfolge im Salon Luitpold in München. Die Experimente zeigen, was man mit KI und ein bisschen Mut selbst bauen kann. Such dir eins aus:

| Projekt | Was es macht | Ausprobieren |
|---|---|---|
| [**FRITS**](frits/) | Ein Spiel gegen den Papierkram: Aus Notizen, Mails und Fotos werden Rechnungen. Namen und Adressen werden auf deinem Gerät geschwärzt, bevor eine KI den Text sieht. Von Marie Kilg. | [Im Browser](https://mkilg.github.io/FRITS/) · [Mini-Kurs „Erst schwärzen, dann fragen“](https://mkilg.github.io/FRITS/mini/) · [alles zu FRITS](frits/) |
| [**Schatzkiste**](schatzkiste/) | Eine Kiste mit Bluetooth-Schloss, die erst aufgeht, wenn Claude auf einem Foto sieht, dass aufgeräumt ist. Mit einem strengen Aufräum-Tyrannen als Webseite. Von Gregor Schmalzried. | Zum Nachbauen, braucht einen Computer, einen Claude-Schlüssel und (wenn sie wirklich aufgehen soll) ein TTLock-Schloss: [Anleitung](schatzkiste/) |
| [**Matheproblem**](Matheproblem/) | Zwei kurze Videos („Sieben Ringe“) über die Heesch-Zahl, ein Rätsel aus der Welt der Kacheln, und ein Experiment, bei dem mehrere KIs gemeinsam daran arbeiten. Von Fritz Espenlaub. | [Videos ansehen](Matheproblem/) |

## So findest du dich zurecht

```
salon-luitpold-experimente/
├── README.md        ← diese Seite: Überblick und Hinweise für alle Projekte
├── frits/           ← Wegweiser zu FRITS (FRITS selbst lebt in seinem eigenen Repository)
├── schatzkiste/     ← die Schatzkiste: Programm, Webseiten, Hausordnung und Anleitung
└── Matheproblem/    ← zwei Videos „Sieben Ringe“
```

Jedes Projekt hat in seinem Ordner eine eigene Anleitung. Fang dort an.

## Was für alle Projekte gilt

- **KI nur mit deinem eigenen Schlüssel.** Es gibt keinen gemeinsamen Server und kein Konto bei uns. Wenn ein Projekt eine KI fragt (Claude, OpenAI und so weiter), dann mit deinem eigenen Schlüssel bei dem Anbieter, den du wählst. Das kostet dich dort Geld, meist ein paar Cent pro Anfrage. Schau beim Anbieter nach, und setz dir dort ein Ausgabenlimit.
- **Was du an eine KI schickst, verlässt dein Gerät.** Schick keine Daten von anderen Menschen, keine Ausweise, Kontoauszüge oder Gesundheitsdaten, wenn du nicht sicher bist, dass das in Ordnung ist. FRITS schwärzt vorher, die Schatzkiste nicht: Dort geht das Foto so, wie es ist, an Claude.
- **Schlüssel gehören nie ins Internet.** Leg deinen API-Schlüssel nie in einen Ordner, den du auf GitHub hochlädst, und schick ihn niemandem.
- **Die KI kann sich irren.** Prüf alles, was sie dir sagt, vor allem Zahlen, die ans Finanzamt gehen.
- **Fehler gefunden?** Schreib ein [Issue](../../issues), bitte ohne echte Namen, Adressen, Fotos oder Kontonummern.

*In English: Experiments from the live episode at Salon Luitpold. These are experimental private hobby projects by their authors. They are not products, not tax, legal or financial advice, and not projects of BR, ARD or any of its broadcasters. No support, no warranty; use at your own risk. AI features always use your own API key with the provider you choose, and anything you send to an AI leaves your device.*

## Lizenzen

- **FRITS:** [MIT-Lizenz](https://github.com/Mkilg/FRITS/blob/main/LICENSE), Details im [FRITS-Repository](https://github.com/Mkilg/FRITS#lizenzen).
- **Schatzkiste:** [MIT-Lizenz](schatzkiste/LICENSE), Gregor Schmalzried.
- **Matheproblem:** Die Videos sind von Fritz Espenlaub. Bitte nicht ohne Nachfrage weiterverwenden.
- **Diese Übersicht:** [MIT-Lizenz](LICENSE), Marie Kilg.

Die Programme benutzen fremde Bibliotheken (zum Beispiel `anthropic` und `ttlock-ble`), die unter ihren eigenen Lizenzen stehen und beim Installieren aus dem Internet geladen werden.
