# MOLEKÜL-WERKSTATT – CHEMIE mit KI

**Projektstatus:** V0.4.0 – fünf geführte Forschungswege (A/B/C-Vorlagen), getrennte Notizen und direkte 2D/3D-Übergabe; noch nicht im CHEMIE_KI_LINKS-Portal veröffentlicht

Die MOLEKÜL-WERKSTATT wird die **gemeinsame, didaktisch geführte Einstiegsoberfläche** zu den vorhandenen Molekül-Apps. Ausgangspunkt ist eine chemische Fragestellung – nicht die Auswahl einer Software. Vorbild: CHEMIE_ANALYTIK_HUB. Das Prinzip von MOL_LAB DIDACTIC (Beobachten → Vermuten → Antwort prüfen → Erklärung anzeigen) steht im Zentrum.

➡️ **[Detailliertes Konzept V0.1](docs/KONZEPT_V0.1_EINSTIEG.md)**

## Vorhandene Komponenten (bleiben eigenständig)
- [MOL_LAB DIDACTIC v0.5](https://github.com/ekerzendorfer/MOL_LAB_DIDACTIC) – kuratierte Vergleiche und Aufgaben; didaktischer Leitstern
- [MOL_LAB_TASKS](https://github.com/ekerzendorfer/MOL_LAB_TASKS) – Aufgabenbestand, Ketcher, SMILES-Übergabe
- [MOLLAB_PRO](https://github.com/ekerzendorfer/MOLLAB_PRO) – modernisierter 2D/3D-Viewer und Geometrievergleich; URL-basierte Strukturübernahme aus der Werkstatt
- [MOL_LAB (Colab)](https://github.com/ekerzendorfer/MOL_LAB) – RDKit, Konformere, MMFF/UFF, xTB-GFN2 für die wissenschaftliche Vertiefung

**Nicht Teil dieses Projektschritts:** GENLABOR, PROTEINLABOR, Docking.

V0.1 wird zuerst als eigenständige, statische GitHub-Pages-Anwendung erprobt. Bestehende Apps und Links bleiben zunächst unverändert; eine neue Hub-Kachel erfolgt erst nach Freigabe.

## V0.1.0 – erster Prototyp

Der Prototyp bietet **zwei Einstiege**: den geführten Lernweg MW-001 (Ethanol/Dimethylether) und **„Frei erkunden“**, unabhängig von einer Aufgabenstellung, mit Links zu den bestehenden 2D-/3D-Werkzeugen und zur Colab-Vertiefung. Notizen werden ausschließlich lokal im Browser gespeichert.

**Zum Testen:** die Startseite über GitHub Pages öffnen. Ist Pages noch nicht aktiviert: Repository → Settings → Pages → Deploy from a branch → main / (root). Es gibt **noch keine Kachel im CHEMIE_KI_LINKS-Portal**.

Dateien der Anwendung: index.html, styles.css, app.js sowie data/learning_paths.json und data/tools.json.

Die bisherigen Molekül-Apps bleiben unverändert. Eine automatische Rückgabe aus externen Apps, ein direkt eingebetteter Sketcher/Viewer und die technische Überarbeitung von MOLLAB_PRO folgen erst nach dem Pilot-Test.

## V0.2.0 – Übergabe an MOLLAB PRO

Bei MW-001 führen eigene Links für Ethanol und Dimethylether direkt in den 2D-Editor von MOLLAB PRO. Im freien Molekülstudio übernimmt der Link das ausgewählte Beispiel oder einen eigenen SMILES. Die Werkstatt bleibt im ersten Tab geöffnet, und MOLLAB PRO zeigt einen sicheren Rücklink zur Aufgabenansicht oder zum freien Arbeitsbereich.

Die **3D-Berechnung startet weiterhin bewusst erst per Knopfdruck** im Zielwerkzeug. Es werden keine Arbeitsnotizen, Modellkoordinaten oder Ergebnisse übertragen. Die bestehende MOL_LAB-Colab-Vertiefung bleibt unverändert.

**[Übergabeprotokoll und Testablauf](docs/HANDOFF_V0.2.md)** · **[MOLEKÜL-WERKSTATT öffnen](https://ekerzendorfer.github.io/MOLEKUELWERKSTATT/)**

Technik: `molecule-handoff.js`, `tests/handoff.test.cjs`, `.github/workflows/handoff-regression.yml`.

Die nächste Freigabe erfolgt nach einem echten Browserdurchlauf: Ethanol/Dimethylether → JSME → 3D → zurück zur Werkstatt. Das Portal CHEMIE_KI_LINKS ist **nicht** verändert worden.

## V0.3.0 – MW-002: Wasser und Schwefelwasserstoff

Der zweite Forschungsweg behandelt **Molekülform, Polarität und zwischenmolekulare Kräfte**. Die zentrale Leitfrage: *Warum ist Wasser bei Raumtemperatur flüssig, Schwefelwasserstoff gasförmig?* Die vier didaktischen Schritte und der didaktisch bewusst verzögerte Erklärungsteil bleiben erhalten.

Das Zielwerkzeug ist der bereits kuratierte DIDACTIC-Vergleich im Modul „Polarität und Löslichkeit“. Der direkte SMILES-Transfer zu MOLLAB PRO funktioniert für beide Moleküle. Ein Rücklink aus MOLLAB PRO bringt den Nutzer **gezielt zu MW-002**, nicht zurück zu MW-001. Die freien Werkzeuge und MW-001 bleiben uneingeschränkt verwendbar.

**Wichtig:** MW-001 speichert seine bisherigen Notizen weiterhin unter dem ursprünglichen `localStorage`-Schlüssel `molekuelwerkstatt:v0.1`. Die Daten bleiben erhalten; MW-002 erhält einen separaten Teilbereich darin. Das Zurücksetzen einer Aufgabe löscht nicht den Fortschritt der anderen.

- [MW-002 praktisch testen](docs/MW002_TEST.md)
- [Datenbasis der Lernwege](data/learning_paths.json)
- [Automatisierte Zustands- und Handoff-Tests](tests/learning-paths.test.cjs)

**Sicherheitshinweis:** Schwefelwasserstoff ist giftig. MW-002 ist eine digitale Analyseaufgabe, keine praktische Versuchsanleitung mit H₂S.

Nach der Browser-Abnahme können wir behutsam weitere didaktische Fälle aus MOL_LAB DIDACTIC übernehmen. Weder das zentrale CHEMIE_KI_LINKS-Portal noch das DIDACTIC-Notebook selbst wurden für MW-002 geändert.

## Forschungswege-Katalog V0.1 – vollständige DIDACTIC-Erschließung

Alle **61 DIDACTIC-Moduleinträge** (53 unterschiedliche SMILES) sind jetzt einem der **30 geplanten Forschungswege** zugeordnet: 14 Paarvergleiche (A), zehn Untersuchungs-/Beispielwege (B) und sechs Konformerwege (C). **MW-001, MW-002, MW-009, MW-015 und MW-024 sind technisch umgesetzt**; weitere 25 sind fachlich-redaktionelle Entwürfe, keine anklickbaren Aufgaben.

- **[Detaillierter Forschungswege-Katalog](docs/FORSCHUNGSWEGE_KATALOG_V0.1.md)** – 30 Steckbriefe mit Leitfrage, Lernziel, Quellkarten, didaktischen Grenzen, Prioritäten und Datenlücken
- [Strukturierter Katalog (JSON)](data/forschungswege_katalog_v0.1.json) – für spätere Aufgabenbibliothek und Datenmigration
- [DIDACTIC-Quellenmanifest](data/didactic_quellen_manifest_v0.1.json) – Revisionsbasis mit 61 eindeutigen Modul/Karten-IDs, sieben Isomeriepaaren und sieben Polaritätsvergleichen
- [Automatischer Katalogtest](tests/research-catalog.test.cjs) – prüft Quellbezug und 61/61-Abdeckung

**Weitere Entwicklung nach dem Praxistest:** Die drei Vorlagen A/B/C anhand von MW-009, MW-015 und MW-024 prüfen, eventuelle Bedienhürden korrigieren und dann eine filterbare Aufgabenbibliothek konzipieren. DIDACTIC und der CHEMIE_KI_LINKS-Hub bleiben unverändert.


## V0.4.0 – drei neue Pilot-Forschungswege

Zusätzlich zu den praktisch bewährten MW-001 und MW-002:

- **MW-009 (A): Propanal / Aceton** – Carbonylposition, Aldehyd/Keton, Eigenschafts- und Reaktivitätsvergleich. DIDACTIC: *Isomerie → Isomerenpaar Propanal ↔ Aceton wählen (startet sofort)*.
- **MW-015 (B): Molekülform und Dipole** – aus *CO₂, H₂O, NH₃ und CH₄* **ein Beispiel wählen** und untersuchen. Die Beispiele können freiwillig gewechselt werden; dabei bleiben Vermutung, Beobachtung und Fazit für jedes Molekül gesondert gespeichert. DIDACTIC: *Polarität und Löslichkeit → gewähltes Beispiel → Molekül analysieren*.
- **MW-024 (C): Cyclohexan und die Sesselstruktur** – Geometrie, Winkel-/Torsionsspannung, **Konformer-Suche in DIDACTIC mit relativen MMFF-Modellenergien**; optional vertiefende Rechnungen im MOL_LAB-Colab-Notebook. DIDACTIC: *Konformere → Cyclohexan → Molekül analysieren → Konformere berechnen*.

Der gemeinsame Forschungsweg **Vermuten → Untersuchen → Deuten → Sichern** bleibt unverändert. Die fachliche Erklärung erscheint erst nach eigener Anforderung. Im Seitenbereich ist die direkte Übernahme der jeweiligen Molekülstruktur in MOLLAB PRO möglich; der Rücklink führt auch bei den drei neuen IDs gezielt zur richtigen Aufgabe.

**Speicherkompatibilität:** `localStorage` bleibt unter `molekuelwerkstatt:v0.1`; die bisherigen MW-001-Notizen und die MW-002-Einträge werden in derselben Struktur weiterverwendet. MW-009 und MW-024 erhalten eigene Fortschritte; MW-015 speichert die vier Beispiele zusätzlich getrennt.

**[Testblatt V0.4 – alle drei Pilotwege](docs/PILOTWEGE_V0.4_TEST.md)**. Die automatischen Regressionstests prüfen alte Notizen, neue Unterrichtstexte, die Beispielauswahl, sichere Rücklinks und die gezielte Rücksetzung. Der echte Unterrichts-/Colab-Durchlauf steht noch aus.

Die umfangreiche Aufgabenbibliothek mit allen 30 katalogisierten Wegen ist damit **nicht** schon implementiert. Das freie Molekülstudio bleibt ohne Aufgabenbindung nutzbar.

## Anpassung an DIDACTIC V0.5 – 24.11.2026

Nach der Freigabe des DIDACTIC-Isomerie-Moduls auf `main` wurden die Lernanleitungen MW-001 (Ethanol ↔ Dimethylether) und MW-009 (Propanal ↔ Aceton) auf den **Paar-Dropdown mit automatischem Vergleichsstart** umgestellt. Das Werkstatt-Programm und die fünf Forschungswege bleiben unverändert; insbesondere werden bestehende Notizen und die URL-Rücklinks nicht verändert.

### MW-024 – AHS-taugliche Teilaufgaben (25.11.2026)

Der Beobachtungsschritt ist in drei kurze Felder geteilt: **Formen entdecken**, **Energien ablesen**, **Stabilität erkennen**. Jede Antwort wird getrennt lokal gespeichert und erscheint im kopierbaren Protokoll. Vorhandene Beobachtungsnotizen bleiben im zusätzlichen freien Feld erhalten. Torsionswinkel und Koplanarität sind nur noch ein freiwilliger ausklappbarer Fachhinweis; DIDACTIC besitzt dafür keine Winkel-/Ebenen-Messfunktion. Die optionalen MOL_LAB-Experimente sind klar von den vier kuratierten DIDACTIC-Geometrien getrennt.

### Abschlussprüfung MW-024 (25.11.2026)

Der freiwillige MOL_LAB-Vertiefungslink führt nach der Freigabe des Mess- und Konformerlabors nun auf das dauerhaft verfügbare [Cyclohexan-Startnotebook auf MOL_LAB `main`](https://colab.research.google.com/github/ekerzendorfer/MOL_LAB/blob/main/MOL_LAB_MW024.ipynb). Am 25.11.2026 wurden alle zehn Punkte der praktischen Abnahme durch den Anwender bestanden. Ergänzt wurden ein freiwilliger 3D-/Molekülbaukasten-Einstieg und eine aktualisierte Abnahmedokumentation. MW-024 ist damit fachlich und didaktisch zur Freigabe auf `main` abgenommen. Die Aufnahme ins übergeordnete Portal erfolgt erst nach Abschluss der übrigen Pilotwege.

## MW-015 – Entwicklungsentwurf (28.11.2026)

Nur auf `mw015-dipol-labor`: dynamische Fragen und Titel, neuer Molekülwechsel beginnt bei Schritt 1, Reload setzt den gespeicherten Schritt fort. Drei getrennte, molekülspezifische Beobachtungen und Protokoll; alte Freitextnotizen bleiben erhalten. Nur das Basisset CO₂/H₂O/NH₃/CH₄ ist aktiv. Eine Set-Auswahl ist noch nicht implementiert. DIDACTIC V0.9 ist der nächste Entwicklungsschritt; der stabile Notebook-Link bleibt vorerst bestehen.

## MW-015 – Integration mit DIDACTIC V0.9d (28.11.2026)

Der Entwicklungsweg öffnet ausschließlich für MW-015 das V0.9d-Testnotebook; alle anderen Lernwege behalten den stabilen main-Link. Drei Beobachtungsfragen sind an die vier Darstellungsstufen angepasst. Experimentelle Referenzwerte sind optional, keine zusätzliche Pflichtaufgabe. Bei Freigabe den MW-015-Testlink entfernen, nachdem DIDACTIC auf main veröffentlicht wurde. Noch keine Gesamtfreigabe.

### MW-015 – Freigabe der fachlichen Erklärung

In Schritt 3 wird die Erklärung erst nach einer eigenen, nicht leeren Deutung freigeschaltet (keine automatische fachliche Bewertung). Leerzeichen zählen nicht; bereits gelesene Erklärungen bleiben erhalten. Die anderen Forschungswege bleiben unverändert. Sichtprüfung offen.

## MW-015 – Freigabe auf main (28.11.2026)

Gesamtfreigabe durch den Anwender nach abschließender Kontrolle aller Funktionen, einschließlich Erklärungssperre. DIDACTIC V0.9 ist auf main veröffentlicht (Commit `07d6b32911fbb0ac99cd677cc93b04333232809d`). MW-015 nutzt wieder den gemeinsamen stabilen Notebook-Link. Keine Änderung der anderen Lernwege und keine Freigabe des gesamten Werkstatt-Portals über den CHEMIE mit KI-Hub in diesem Schritt. Nächster Forschungsweg nach der Entwicklungspause: MW-009 (Propanal/Aceton).

## MW-009 – didaktische Überarbeitung (08.12.2026)

Entwicklungsbranch `mw009-carbonyl-vergleich`: neutrale Stoffauswahl, drei getrennte Beobachtungen, eigene Deutung vor Erklärung, qualitative Fehling-Referenz und Trennung Modell-/Stoffdaten. Keine DIDACTIC-Änderung, keine Reaktionssimulation. Alte Notizen bleiben erhalten. [Abnahme](docs/TEST_MW009.md); main bleibt bis zur Freigabe unverändert.

## V0.5 – Artikel Teil 3: neun Forschungswege (Entwicklung, 08.12.2026)

MW-009 praktisch 7/7 abgenommen. Vier neue aktive Entwürfe auf `v0.5-artikel-lernwege`: MW-012 Chiralität, MW-014 E/Z mit ICSC-Referenzdaten, MW-013 Glucose-Ring–Ketten-Gleichgewicht/Mutarotation (alter Glucose-Fructose-Vergleich optional), MW-027 Wirkstoffstrukturen mit vier Beispielen. Das zweite B-Template besitzt vollständig getrennte Notizen pro Lernweg und Molekül. MW-027 verwendet das separate DIDACTIC-V0.9.1-Notebook für S-Ibuprofen; COX-LAB und PROTEINLABOR sind optionale weiterführende Links in Schritt 4. GEN-PROTEINWERKSTATT-Repo hat derzeit keinen abrufbaren Inhalt auf main; kein fiktiver Hub-Link. MOLLAB_PRO benötigt die additive Handoff-Erweiterung auf dem separaten Entwicklungsbranch `v0.5-werkstatt-handoff`. Bis zur Freigabe auf dessen main führt die Rückkehr aus dem öffentlichen MOLLAB_PRO bei neuen IDs zum freien Bereich; der ursprüngliche Werkstatt-Tab bleibt offen. [Abnahmeplan](docs/TEST_V0.5_ARTIKEL.md). Noch keine Freigabe auf main oder APP-HUB. MW-004 und weitere Katalogentwürfe zurückgestellt.

### V0.5 – praktische Abnahme (08.12.2026)

Alle zehn Prüfpunkte der Autorenabnahme für MW-012, MW-014, MW-013 und MW-027 bestanden; MW-009 zuvor separat 7/7. Alle drei Repository-Regressionen erfolgreich. Die [Abnahmedokumentation](docs/TEST_V0.5_ARTIKEL.md) enthält den geprüften Programmcommit und die Testlinks. Die drei main-Branches sind noch unverändert; die öffentliche Rückverknüpfung für die vier neuen IDs wird nach der gemeinsamen Veröffentlichung überprüft. Keine zusätzlichen Funktionen vor Teil 3.

## V0.5 – Veröffentlichung auf main (08.12.2026)

Autorenfreigabe erteilt, alle neun Lernwege veröffentlicht. DIDACTIC V0.9.1 (967d5f573eb4653fab113bd5fac2573537fe7fb2) und MOLLAB PRO Handoff (c8d09a3ed95e531cb2ad2d4ed042eb9ae2add0ef) zuerst auf main übernommen. MW-027 nutzt wieder den stabilen DIDACTIC-Link. Öffentliche Pages-Quelle und Ende-zu-Ende-Rücklinks noch separat prüfen. APP-HUB bleibt bis zur Konzeptentscheidung unverändert.

## V0.5.1 – Einzelwerkzeuge und freiwillige Rechenvertiefungen (Prüffassung)

Drei direkte Werkzeugkarten oberhalb der weiteren Forschungswege. Neun Kernwege unverändert; freiwillige einklappbare Vertiefungen in Schritt 2 bei MW-009, MW-015 und MW-027 (nur Ibuprofen). MW-024 unverändert. Ergebnisse in der bestehenden Zusatznotiz, keine Pflichtaufgabe. Testlinks laden die MOL_LAB-Prüffassung; vor Freigabe auf main umstellen. MOL_LAB_TASKS bleibt als eigenständiges Archiv bestehen, kein direkter Zugang in der Werkstatt.

Die Wasser-Vertiefung ist bewusst nur bei Wasser aktiv (andere MW-015-Varianten zeigen einen kurzen Hinweis), damit die Messnotizen nicht einem anderen Molekül zugeordnet werden. Der historische TASKS-Quellverweis bleibt erhalten, die optionale Werkzeugzuordnung wurde entfernt.
