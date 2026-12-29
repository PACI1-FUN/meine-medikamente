# Medikamenten-App «Meine Medikamente»: Projektstand

Stand: Sonntag, 27. Dezember 2026 (V35, Version 1798393199-792c)

- App (Artifact): https://claude.ai/artifact/5NN6JMoVJPLNV4kvovGouL
- Live-Version: V35 (1798393199-792c), DAYEZO-Design
- Quellcode: `medikamente-app/index.html` in den Projektdateien, Sicherungen `index_vNN_2026-12-20.html`
- GitHub (öffentlich, ohne Open-Source-Lizenz, «Alle Rechte vorbehalten»): https://github.com/PACI1-FUN/meine-medikamente (Branch main). Testseite fürs iPhone: https://paci1-fun.github.io/meine-medikamente/ Lokaler Test: ZIP herunterladen, `index.html` im Browser öffnen. Ausserhalb von Claude funktionieren Foto-Auslesen, Online-Suche und Wechselwirkungsprüfung nicht; Daten bleiben im Browser.

## DAYEZO-Design (ab V32)
- App-Farbe Amber #D97724 nur bei aktivem Tab, «+»-Button und fälligen Ablaufdaten. Schrift Fredoka (Titel) und Nunito (Text). Startet hell, Darstellung im Profil wählbar (Hell, Dunkel, wie das Gerät).
- Erststart: DAYEZO-Splash, Willkommen-Screen («Los geht’s» / «Mit Beispiel ansehen»).
- Übersicht: Begrüssung mit Vorname, Kopfkarte mit Ablaufstatus und Ring, Einrichtungskarten (1 von 2), Karten mit Kachel, Statuszeile und Kreis, Beispiel-Karte «Ausblenden».
- Tabs: Übersicht, Ablauf, Archiv, Profil. «+» öffnet Foto · Aus Liste · Selbst eingeben. Erfolgskarte «Alles aktuell!» im Tab Ablauf.
- App-Icon (Kapsel) in Hell, Dunkel, Getönt: Ordner icon/ (SVG, 1024-PNG, apple-touch-icon), Poster icon/poster.png.

## Funktionen (aktueller Stand, ab V30: kein Medizinprodukt)
1. Kennzeichnung «Kein Medizinprodukt» im Kopf, im Fusstext und zuoberst in der Hilfe.
2. Eine Person, kein Alter, kein Geschlecht. Freiwilliger Vorname im Reiter «Profil», nur für die Begrüssung («Hallo …»); anonyme Nutzung möglich («Anonym nutzen»). Alte Profile mit mehreren Personen und Jahrgängen werden beim Laden durch das neue, leere Profil ersetzt.
3. Geschlechtsneutrale Körpergrafik mit Zahl je Körperteil; Rubriken rechts: Augen, Nase, Ohren, «Mund, Hals & Zähne», «Schmerzen, Fieber, Grippe & Infekte», «Haut – äusserlich anwendbar». Zuordnung nur zur Übersicht.
4. Keine medizinischen Hinweise: keine Warnhinweise, keine Empfehlungen, keine Dosierung, keine Hinweise nach Alter, keine Alters-/Geschlechtsprüfung, keine Wechselwirkungsprüfung. Die KI-Abfragen verlangen nur noch Name, Wirkstoffe, Form, Art, Anwendungsbereich und Wirkungsweise laut Packungsbeilage.
5. Herkunft der Angaben in jeder Detailansicht (Feld herkunft: foto, liste, manuell, online, ki, beispiel) plus Links zu den Quellen und Satz «Massgebend ist der Beipackzettel».
6. Erfassen: Foto (pro Erfassung ein Medikament: bis 2 Fotos der Packung, optional Beipackzettel-Seiten und Verfalldatum), Auswahlliste (übernimmt nur Name, Form, Wirkstoff), manuell; Packungen mit eigenem Verfalldatum oder ohne Datum; Rubrik «Kein Medikament». Keine Online-Suche nach Beipackzetteln.
8. Ablaufdaten ein-/ausblendbar, Kalender-Erinnerung (.ics). Archiv. Hilfe. Responsive.

## Verlauf
- V1: Körperansicht Mann/Frau, Detailansicht, Kamera und manuelle Eingabe, Design nach Screenshot
- V2/V3: drittes Foto Verfalldatum, Datumsfeld, Ablaufliste
- V4: mehrere Wirkstoffe, Lasche Kind, Filter nach Mann/Frau/Kind

- V6: Mann/Frau/Kind mit Jahrgang und einzeln an- und abwählbar; Zeilen auf 2 Zeilen gekürzt (Name + Form/Art); Packungsfoto genügt, Beipackzettel wird online nachgeschlagen (mit Quellen); optional mehrere Beipackzettel-Seiten; Auswahlliste mit Verfalldatum-Eingabe; Hinweise nach Alter; Warnung bei Wechselwirkungen und doppelten Wirkstoffen
- V7: Personen mit optionalem Vornamen, beliebig viele Kinder («Personen bearbeiten»); mehrere Packungen pro Medikament mit eigenem Verfalldatum; Archivieren, Wiederherstellen und Löschen; «Haut» und «Ganzer Körper» nur, wenn ein Medikament sie nutzt; «Ganzer Körper» definiert als Mittel ohne bestimmtes Körperteil (Fieber, wechselnde Schmerzen, Allergien, Vitamine/Mineralstoffe)
- V9: Reiter unten (Übersicht, Personen, Archiv); oben nur noch Namen zum An- und Abwählen; Erläuterung erscheint erst beim Antippen eines Medikaments, sonst Kacheln und Ablaufdaten; Regel: «Ganzer Körper» nur bei Fieber, Schmerzen, Allergien, Vitaminen/Mineralstoffen, Nieren/Blase immer unter «Unterleib & Blase»; Ablaufdaten als Kalenderdatei (.ics) mit Erinnerung 30 Tage vorher und am Ablauftag
- V10: Medikamente erscheinen nur bei Personen, für deren Geschlecht und Alter sie geeignet sind; Nieren-/Blasenmittel nur unter Unterleib; Körperbereiche werden aus dem Anwendungsbereich ergänzt (z. B. Kopfschmerzen = Kopf) und auf der Grafik beschriftet; Schrift Figtree, kräftigeres Blau; Status und Eignung als Text statt Knöpfe
- V11: Mittel für den ganzen Körper erscheinen nicht mehr in der Grafik, sondern in einer eigenen Liste daneben; mehrere Packungen per Foto (auf einem Foto oder nacheinander), Erkennung pro Medikament mit Verfalldaten je Packung, Übernahme aller auf einmal, bestehende Medikamente bekommen die neuen Packungen dazu
- V12: Knöpfe «+ Weitere Packung fotografieren» und «Aus Fotos wählen», Zähler der Fotos, Auslesen in Portionen je nach Bildlimit, «Speichern und nächstes erfassen»
- V13: Foto mit mehreren Packungen: höhere Auflösung, ganzes Foto plus 4 vergrösserte Ausschnitte, stärkeres Modell, Packungen werden zuerst gezählt; Liste der erkannten Medikamente erscheint immer
- V14: «Alle Packungen auslesen» direkt unter dem Foto; nach «Einzeln prüfen» und Speichern zurück zur Liste der erkannten Medikamente (gespeicherte mit Häkchen); Wechselwirkungs-Warnungen mit × ausblenden und wieder einblenden
- V15: Anzeige und Bereich «Haut» entfernt; Crèmes und Salben werden dem Körperteil zugeordnet, an dem sie aufgetragen werden
- V16: Rubrik «Kein Medikament» (Nahrungsergänzung, Pflegeprodukte, Medizinprodukte); wird beim Foto erkannt (Swissmedic-Zulassungsnummer als Hinweis), im Formular wählbar, nicht in der Körpergrafik, aber in Ablaufdaten und Wechselwirkungen
- V17: Rubrik «Kein Medikament» lässt sich aus- und einblenden (Einstellung wird gemerkt)

- V18: Zwei Rubriken neben der Grafik: «Schmerzen, Fieber, Grippe & Infekte» (ersetzt «Ganzer Körper») und «Haut – äusserlich anwendbar» (Crèmes, Salben, Gels, Pflaster). Automatische, ausschliessliche Zuordnung; Nieren/Blase bleibt Unterleib.

- V19: Die beiden Rubriken stehen rechts der Grafik nur als Name mit Anzahl (wie Brust/Bauch). Ein Klick zeigt die Medikamente in der Liste.

- V20: Alters- und Geschlechtsprüfung (eligOf): Erwachsenen-Wirkstoffe wie Statine, Blutdruck- und Blutverdünner, Prostata- und Hormonmittel bekommen mindestens ab 18 Jahren; ab 12 Jahren nie bei Kindern; Kinder ohne Jahrgang gelten als unter 12. Prüfung beim Speichern mit Hinweis, gilt auch für bereits erfasste Medikamente.

- V21: Häkchen «Ohne Verfalldatum erfassen» im Formular (Feld ohneVerfall). Blendet die Datumsfelder aus, keine Nachfrage, kein Eintrag «Bitte nachtragen» in der Ablaufliste.

- V22: Button «Beipackzettel prüfen» (Übersicht, für alle) und in der Detailansicht (einzeln). Online-Suche pro Medikament, übernimmt neue Angaben, zeigt Änderungen. Nicht gefunden: Hinweis «Bitte manuell prüfen und Beipackzettel konsultieren» (Felder geprueft, pruefOk). Mit simulierter Suche getestet.

- V23: Rubriken Augen, Nase, Ohren, Mund & Zähne rechts der Grafik (ORG, orgOf). Vorrang vor Haut und Schmerzen; Schmerz-/Fiebertabletten zählen nur über Form oder Name (z. B. Ohrentropfen), nicht über Aufzählungen wie «Zahn- und Ohrenschmerzen».

- V24: «Manuell geprüft, Hinweis ausblenden» übersteuert die Prüfaufforderung (Feld manuell). Hals in «Mund, Hals & Zähne» aufgenommen (alte Region hals wird zu mund, Hals in der Grafik zeigt diese Rubrik). Wechselwirkungen werden automatisch geprüft, Meldung «Noch nicht geprüft» entfernt; Knopf «Jetzt prüfen» nur noch nach einem Fehler. Beipackzettel-Prüfung ohne Änderungen löst keine neue Wechselwirkungsprüfung aus.

- V25: Beispieltexte (Platzhalter) im Formular in feiner, kursiver, hellerer Schrift (Figtree 300 italic).

- V26: Roter Wechselwirkungs-Punkt verschwindet nach dem ersten Öffnen des Medikaments (med.wxSeen, erscheint bei neuer Warnung wieder). Ablaufdaten ein-/ausblendbar (med.expZu). Weggeklickte Warnungen mit stabilem Schlüssel (ohne Änderungszeitpunkt), bleiben auch nach Beipackzettel-Prüfung und Synchronisation weg und erscheinen nicht mehr in der Detailansicht.

- V27: Button «Hilfe» oben rechts. Hilfe beginnt mit dem Warnhinweis, dann Zweck der App und aufklappbare Abschnitte: Erfassen, Körpergrafik und Zuordnung, Personen, Detailansicht, Wechselwirkungen, Ablaufdaten, Datenschutz.

- V28: Körpergrafik, Rubriken und Bereichslisten zeigen nur Medikamente der Person, deren Figur gewählt ist (figP). Vorher zählten alle oben gewählten Personen. Hilfe-Button höher.

- V29: Responsive geprüft (320, 375, 768, 1280 px, kein seitliches Scrollen). Hilfe-Button auf Handys über dem Titel (keine Überlappung). Unter 350 px stehen die Rubriken als Reihe unter der Grafik.

- GitHub: privates Repository PACI1-FUN/meine-medikamente angelegt, App V29, README, LICENSE (alle Rechte vorbehalten) und Projektstand hochgeladen. Lokaler Test auf dem Mac erfolgreich.

- V30: Umbau zu «kein Medizinprodukt»: eine Person mit freiwilligem Vornamen, neutraler Körper, alle Warn-, Dosierungs-, Alters- und Wechselwirkungsfunktionen entfernt, Herkunft der Angaben überall sichtbar, Hilfe neu. Fehler in «Beipackzettel prüfen» (seit V24) behoben.

- V31: Mehrere Medikamente pro Foto und Online-Suche/-Abgleich der Beipackzettel entfernt. Beipackzettel wird fotografiert oder selbst eingegeben (Herkunft «Foto des Beipackzettels»). Fähigkeit Websuche abgemeldet. GitHub-Repository öffentlich, Testseite über GitHub Pages.
- V32: Umsetzung im DAYEZO-Design (siehe oben). Funktionen unverändert.
- 24.12.2026: Dachmarke von SIMPX in DAYEZO umbenannt (Splash, Willkommen, «Mehr», Design-Vorlage). Funktionen unverändert.

- V33 (25.12.2026): Strichcode-Scan bei «Packung». Liest auf dem Gerät EAN-13 und DataMatrix, übernimmt die 5-stellige Swissmedic-Zulassungsnummer aus der GTIN (7680 + Nummer + 3 Stellen + Prüfziffer) und, falls im DataMatrix enthalten, das Verfalldatum. Neues Feld «Swissmedic-Zulassungsnummer» (Feld zulassung), Herkunft «code», Hilfetext ergänzt. Die Datei des Lesers liegt neben `index.html` (seit V34 `zxing-wasm-3.1.8.js`). Funktioniert auch ausserhalb von Claude.

- V34 (25.12.2026): Stärkerer Strichcode-Leser (zxing-wasm), erkennt auch schiefe und leicht unscharfe Codes, schneller. Ohne KI zeigt die App beim Foto nur noch, was dort möglich ist (Strichcode).
- V35 (27.12.2026): Karte «Hilfe» unter «Mehr», direkt vor «Darstellung». Sie öffnet dieselbe Hilfe wie der Knopf oben rechts.
- V36 (29.12.2026): Sprachauswahl (DE, EN, FR, IT) beim ersten Start und unter «Mehr», DAYEZO-Eintrag am Ende von «Mehr». Übersetzt sind nur diese Teile und der Name der App (Skript `DZ`, Speicher `med.sprache`), der übrige Inhalt ist deutsch. Die Claude-Version ist noch V35.

## Offen / nicht getestet
- Strichcode-Scan: mit erzeugten Fotos getestet, noch nicht mit echten Packungen.
- Kamera, Auslesen, Online-Nachschlagen, Beipackzettel-Prüfung und Wechselwirkungsprüfung wurden noch nicht mit echten Daten am Handy getestet.
- Für ein kommerzielles Produkt: eigener Server mit KI-Zugang nötig. Die Einstufung als «kein Medizinprodukt» (Zweckbestimmung, Swissmedic/EU-MDR) und der Datenschutz (Gesundheitsdaten) sollten trotzdem fachlich bestätigt werden.
