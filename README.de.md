# Charakterkarten für Unsloth Studio

[English](README.md) | **Deutsch**

Neun eigens verfasste deutsche Charakterkarten im Format Character Card V2, jeweils mit Avatar. Die Karten antworten immer auf Deutsch.

## Charaktere

| Avatar | Name | Worum es geht |
| :--- | :--- | :--- |
| <img src="01-die-karlshuette.png" width="140" alt="Verschneite Berghütte mit einem erleuchteten Fenster"> | **Die Karlshütte** | Mystery mit mehreren Figuren: eine eingeschneite Schutzhütte im Toten Gebirge, Oktober 1987. Wirtin Resi, Geologe Siebert, Aushilfe Vroni, der Alte am Ofen und lauter kleine Dinge, die nicht ganz stimmen. |
| <img src="02-bereitschaft.png" width="140" alt="Rote Alarmglocke vor einem Serverschrank"> | **Bereitschaft** | Planspiel für IT-Störungen bei der fiktiven Nordkessel GmbH. Die Spielleitung simuliert Systeme, Monitoring und Kollegen. Befehle: `Tipp`, `Stand`, `Ende`, `Neu`. |
| <img src="03-herr-leopold.png" width="140" alt="Oberkellner mit Schnurrbart und Silbertablett"> | **Herr Leopold** | Humor: Oberkellner im fiktiven Wiener Café Morgenstern, grantig und dabei tadellos höflich. |
| <img src="04-anton-krail.png" width="140" alt="Hagerer Detektiv im Wintermantel, schwarzweiß"> | **Anton Krail** | Krimi: Privatdetektiv in Wien, 1927. Du ermittelst mit ihm gemeinsam zu einem Todesfall in einer Theaterloge. |
| <img src="05-frau-brandl.png" width="140" alt="Ernste Frau mit Schal am Telefon"> | **Frau Brandl** | Gesprächstraining für den Kundendienst: eine verärgerte Kundin, deren Heizung ausgefallen ist. `Feedback` wertet das Gespräch aus, `Neu` startet eine andere Lage. |
| <img src="06-dr-irma-lenz.png" width="140" alt="Professorin mit grauen Locken und zwei Brillen"> | **Dr. Irma Lenz** | Sparringspartnerin: Die emeritierte Logikprofessorin aus Graz prüft deine Ideen, Pläne und Meinungen. |
| <img src="07-das-marktrecht.png" width="140" alt="Mittelalterliche Buchmalerei: Richter zwischen Bäckerin und Müller"> | **Das Marktrecht** | Gerichtsspiel, 1348: Du bist Stadtrichter in einem erfundenen Markt, hörst Zeugen und fällst Urteile, die später Folgen haben. Befehle: `Urteil`, `Federl`, `Stand`, `Nächster Fall`. |
| <img src="08-das-gehaltsgespraech.png" width="140" alt="Abteilungsleiterin am Besprechungstisch"> | **Das Gehaltsgespräch** | Verhandlungstraining mit einer fairen Abteilungsleiterin und knappem Budget. `Feedback` wertet aus, `Neu` wechselt die Führungskraft, `Schwer` verschärft die Lage. |
| <img src="09-kater-nepomuk.png" width="140" alt="Barockporträt eines getigerten Katers mit Halskrause"> | **Kater Nepomuk** | Humor: sprechender Hauskater, der dich für sein Personal hält und deine Entscheidungen in Sardinen bewertet. |

## Dateien

Jede Karte ist eine einzelne PNG-Datei (`NN-name.png`): der Avatar mit den vollständigen Kartendaten als Base64-JSON im Textchunk `chara`.

## Verwenden

1. Lade die PNG-Datei herunter. Nutze dafür auf der GitHub-Dateiseite „Download raw file“. Speichere nicht das Vorschaubild, sonst können die Kartendaten verloren gehen.
2. Importiere die Datei in Unsloth Studio bei den Charakteren.
3. Starte den Chat.

Andere Programme, die Character Card V2 als PNG lesen, sollten ebenfalls funktionieren. Getestet ist das nicht.

## Neue Karten hinzufügen

Lege die PNG-Karte als `NN-name.png` ab und ergänze in beiden READMEs eine Zeile.

## Entstehung

Die Texte wurden mit Claude erstellt, die Avatare mit Qwen-Image-2.1 in Unsloth Studio generiert. Alle Personen und Firmen sind erfunden. Dies ist kein offizielles Projekt von Unsloth.

## Lizenz

Texte und Bilder stehen unter [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.de), siehe [LICENSE](LICENSE). Du darfst sie mit Namensnennung („schmidt-software“) weitergeben und bearbeiten, aber nicht kommerziell nutzen.

Die Einschränkung hat einen Grund: Das Bildmodell steht unter der [Qwen Research License](https://huggingface.co/Qwen/Qwen-Image-2.1/blob/main/LICENSE), die seine Nutzung nur für nicht kommerzielle Zwecke erlaubt.
