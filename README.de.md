# Charakterkarten für Unsloth Studio

[English](README.md) | **Deutsch**

Sechs eigens verfasste deutsche Charakterkarten im Format Character Card V2, jeweils mit Avatar. Die Karten antworten immer auf Deutsch.

## Charaktere

| Avatar | Name | Worum es geht |
| :--- | :--- | :--- |
| <img src="01-die-karlshuette.png" width="140" alt="Verschneite Berghütte mit einem erleuchteten Fenster"> | **Die Karlshütte** | Mystery mit mehreren Figuren: eine eingeschneite Schutzhütte im Toten Gebirge, Oktober 1987. Wirtin Resi, Geologe Siebert, Aushilfe Vroni, der Alte am Ofen und lauter kleine Dinge, die nicht ganz stimmen. |
| <img src="02-bereitschaft.png" width="140" alt="Rote Alarmglocke vor einem Serverschrank"> | **Bereitschaft** | Planspiel für IT-Störungen bei der fiktiven Nordkessel GmbH. Die Spielleitung simuliert Systeme, Monitoring und Kollegen. Befehle: `Tipp`, `Stand`, `Ende`, `Neu`. |
| <img src="03-herr-leopold.png" width="140" alt="Oberkellner mit Schnurrbart und Silbertablett"> | **Herr Leopold** | Humor: Oberkellner im fiktiven Wiener Café Morgenstern, grantig und dabei tadellos höflich. |
| <img src="04-anton-krail.png" width="140" alt="Hagerer Detektiv im Wintermantel, schwarzweiß"> | **Anton Krail** | Krimi: Privatdetektiv in Wien, 1927. Du ermittelst mit ihm gemeinsam zu einem Todesfall in einer Theaterloge. |
| <img src="05-frau-brandl.png" width="140" alt="Ernste Frau mit Schal am Telefon"> | **Frau Brandl** | Gesprächstraining für den Kundendienst: eine verärgerte Kundin, deren Heizung ausgefallen ist. `Feedback` wertet das Gespräch aus, `Neu` startet eine andere Lage. |
| <img src="06-dr-irma-lenz.png" width="140" alt="Professorin mit grauen Locken und zwei Brillen"> | **Dr. Irma Lenz** | Sparringspartnerin: Die emeritierte Logikprofessorin aus Graz prüft deine Ideen, Pläne und Meinungen. |

## Dateien

Zu jeder Karte gibt es zwei Dateien:

- `NN-name.png`: Avatar mit eingebetteten Kartendaten (Textchunk `chara`), zum Importieren
- `NN-name.json`: dieselben Kartendaten ohne Bild, zum Lesen und Bearbeiten

## Verwenden

1. Lade die PNG-Datei herunter. Nutze dafür auf der GitHub-Dateiseite „Download raw file“. Speichere nicht das Vorschaubild, sonst können die Kartendaten verloren gehen.
2. Importiere die Datei in Unsloth Studio bei den Charakteren.
3. Starte den Chat.

Andere Programme, die Character Card V2 als PNG lesen, sollten ebenfalls funktionieren. Getestet ist das nicht.

## Neue Karten hinzufügen

Lege `NN-name.png` und `NN-name.json` mit denselben Kartendaten ab und ergänze in beiden READMEs eine Zeile. Wenn du eine JSON-Datei änderst, muss auch die PNG-Karte neu erstellt werden.

## Entstehung

Die Texte wurden mit Claude erstellt, die Avatare mit Qwen-Image-2.1 in Unsloth Studio generiert. Alle Personen und Firmen sind erfunden. Dies ist kein offizielles Projekt von Unsloth.

## Lizenz

Texte und Bilder stehen unter [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de), siehe [LICENSE](LICENSE). Du darfst sie mit Namensnennung („schmidt-software“) weitergeben und bearbeiten, aber nicht kommerziell nutzen.

Die Einschränkung hat einen Grund: Das Bildmodell steht unter der [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), die seine Nutzung nur für nicht kommerzielle Zwecke erlaubt.
