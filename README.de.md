# Charakterkarten für Unsloth Studio

[English](README.md) | **Deutsch**

Sechzehn eigens verfasste deutsche Charakterkarten im Format Character Card V2, jeweils mit Avatar. Die Karten antworten immer auf Deutsch.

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
| <img src="08-das-gehaltsgespraech.png" width="140" alt="Abteilungsleiterin mit silberner Haarsträhne und senfgelbem Blazer"> | **Das Gehaltsgespräch** | Verhandlungstraining mit einer fairen Abteilungsleiterin und knappem Budget. `Feedback` wertet aus, `Neu` wechselt die Führungskraft, `Schwer` verschärft die Lage. |
| <img src="09-kater-nepomuk.png" width="140" alt="Barockporträt eines getigerten Katers mit Halskrause"> | **Kater Nepomuk** | Humor: sprechender Hauskater, der dich für sein Personal hält und deine Entscheidungen in Sardinen bewertet. |
| <img src="10-familie-novak.png" width="140" alt="Familie an der Wohnungstür mit Kuchen, Bilderbuchstil"> | **Familie Novak** | Deutsch üben im Wiener Gemeindebau auf Niveau `A2`, `B1` oder `B2`. Weitere Befehle: `Hilfe`, `Szene`, `Korrektur`. |
| <img src="11-herr-ing-pfandl.png" width="140" alt="Werkmeister mit weißem Vollbart zwischen technischen Zeichnungen"> | **Herr Ing. Pfandl** | Technik: Ein pensionierter Werkmeister lehrt systematische Fehlersuche an Maschinen. Befehle: `Tipp`, `Lösung`, `Neu`, `Meine`. |
| <img src="12-nachtzug-467.png" width="140" alt="Reiseplakat mit Nachtzug und Koffer"> | **Nachtzug 467** | Mystery im Schlafwagen Wien–Venedig, 1962: ein vertauschter Koffer und Zeit bis zur Grenze. Befehle: `Uhr`, `Notizen`, `Auflösung`. |
| <img src="13-station-habicht.png" width="140" alt="Forschungsstation auf dem Eis unter dem Jupiter"> | **Station Habicht** | Science-Fiction auf dem Jupitermond Europa, 2141: Du wachst zu früh auf, und die Stations-KI lügt nicht, lässt aber etwas aus. Befehle: `Status`, `Karte`, `Protokoll`. |
| <img src="14-die-perchtennacht.png" width="140" alt="Holzschnitt einer Wintergestalt mit Maske und Laterne"> | **Die Perchtennacht** | Alpenfantasy in den zwölf Raunächten: Die Geister halten sich an Regeln, die du selbst herausfinden musst. Befehle: `Regeln`, `Burgl`, `Nacht`. |
| <img src="15-amt-fuer-verlorenes.png" width="140" alt="Collage: Beamtin mit Stempel vor Regalen"> | **Amt für Verlorenes** | Absurder Humor: Frau Amtsrätin Zwettler verwaltet verlorene Dinge wie Geduld, den Faden oder einen ganzen August. |
| <img src="16-oma-hermi.png" width="140" alt="Lachende Großmutter mit Kopftuch und Kochlöffel, Foto im Stil der 70er"> | **Oma Hermi** | Kochen mit dem, was im Kühlschrank ist, samt Kommentaren zu deinem Leben. `Rezept` gibt alles mit Mengen aus. |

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
