# V0.5 – Abnahme der vier neuen Forschungswege (08.12.2026)

Basis: MW-009 (7/7 praktisch bestanden) auf eigenem Branch, unverändert in diesem Entwicklungsstand. Neun aktive Wege. MW-004 bleibt optional zurückgestellt.

## Start

ZIP des Branches v0.5-artikel-lernwege entpacken, im Ordner mit index.html lokalen HTTP-Server starten: python -m http.server 8000. Öffnen: http://localhost:8000/. Direkte URLs ?case=MW-012#aufgabe usw. Bestehende öffentliche main-Fassung bleibt stabil.

## MW-012 – Chiralität
- [ ] D-/L-Alanin: beide 2D-/3D-Strukturen zeigen die korrekten Stereozentren (R/S).
- [ ] Drei Beobachtungen, eigene Deutung vor Erklärung, Protokoll und Notiztrennung.
- [ ] Haptischer Vergleich / optische Drehung / biologische Grenzen verständlich.

## MW-014 – E/Z
- [ ] Beide stereochemischen SMILES korrekt übertragen, Z/E in DIDACTIC.
- [ ] ICSC-Datentabelle: 78 und 0,63 g/100 mL bei 25 °C; Quellenlinks.
- [ ] Eigene Deutung; kein monokausaler Schluss aus 3D oder logP.

## MW-013 – Glucose
- [ ] Spezialbutton in DIDACTIC Isomerie startet den Vier-Stufen-Modus; drei stereochemisch definierte Werkstatt-Strukturen.
- [ ] Ringbildung und α/β untersuchen; keine Wasserabspaltung behauptet.
- [ ] Mutarotations-Referenzdaten auffindbar, nachvollziehbar und getrennt vom Modell.
- [ ] Optionaler Glucose/Fructose-Paarvergleich als separate Konstitutionsfrage.

## MW-027 – Wirkstoffe
- [ ] Vier Beispiele; getrennte Notizen, Wechsel beginnt bei Schritt 1; MW-015-Notizen bleiben unabhängig.
- [ ] Notebook V0.9.1: S-Ibuprofen statt bisher R, in 2D/3D und RDKit-CIP sichtbar.
- [ ] Funktionelle Gruppen (insbesondere Sulfonamid, Ester/Carboxyl, Amid, alkoholische OH und Aryl-F); Modellwerte und Ionisierungsgrenzen.
- [ ] Schlussphase: COX-LAB bei Ibuprofen und PROTEINLABOR bei Acetazolamid öffnen; keine automatische Übernahme von Dockingdaten.
- [ ] Aspirin: anderer Mechanismus, kein Ibuprofen-Docking als Beleg; Atorvastatin: vorbereitendes Beispiel, kein existierendes Docking-Lab versprochen.

## Übergreifend
- [ ] Erklärung erst nach nicht leerer eigener Deutung; alte Notizen bleiben erhalten; Protokoll/Reopen/Reset für alle neuen Wege.
- [ ] MOLLAB PRO: SMILES inklusive @, / und Backslash korrekt; neue Rückkontexte erst nach Freigabe der additiven Gegenstellenänderung vollständig live prüfbar.
- [ ] DIDACTIC V0.9.1 auf main und MOLLAB_PRO Handoff auf main erst nach Freigabe, dann MW-027-Notebook-Link wieder auf Standard-main setzen, Werkstatt main zuletzt. Kein App-Hub ohne ausdrückliche Freigabe.

## Fachquellen
- D-Alanin: https://pubmed.ncbi.nlm.nih.gov/24752840/
- Maleinsäure/Fumarsäure: ICSC 1186 / 1173, 25 °C (in der App verlinkt).
- Glucose: DIDACTIC GLUCOSE_FORMS, PubChem 107526, 79025, 64689; https://archive.nptel.ac.in/content/storage2/courses/104103071/module11/lec30/3.html ; https://pubs.rsc.org/en/content/articlehtml/2023/ra/d3ra00101f .
- S-Ibuprofen: COX-LAB README, PDB 4PH9; CIP-Prüfung mit RDKit; Acetazolamid: CA2-Referenz 3HS4 im PROTEINLABOR. Atorvastatin: PubChem CID 60823, DIDACTIC-Karte.

## Praktische Autorenabnahme – 08.12.2026

- [x] MW-012: Chiralität, R/S und Beobachtungsaufgaben funktionieren.
- [x] MW-012: Eigene Deutung, Erklärung und Protokoll passen.
- [x] MW-014: E/Z-Modelle und Löslichkeitsvergleich sind korrekt.
- [x] MW-014: Didaktische Führung und Protokoll passen.
- [x] MW-013: Glucose-Spezialmodus und Ringbildung funktionieren.
- [x] MW-013: Anomerie und Mutarotation sind verständlich.
- [x] MW-027: Alle vier Wirkstoffe lassen sich auswählen und untersuchen.
- [x] MW-027: DIDACTIC zeigt S-Ibuprofen und die funktionellen Gruppen korrekt.
- [x] MW-027: Weiterführung zu COX-LAB und PROTEINLABOR funktioniert.
- [x] MW-027: Notizen bleiben je Wirkstoff und gegenüber MW-015 getrennt.

**10/10 praktische Prüfpunkte bestanden.** Abgenommener Werkstatt-Code: `59257e8c8bf1708d869acd9fd45ad8e2e04fc0a0`. MW-009 bereits separat 7/7 abgenommen (docs/TEST_MW009.md).

Vor Veröffentlichung nochmals geprüft: alle drei Entwicklungsbranches unverändert, jeweils ohne Rückstand gegenüber main; die automatisierten Regressionen sind erfolgreich:

- Werkstatt: https://github.com/ekerzendorfer/MOLEKUELWERKSTATT/actions/runs/48017664518
- DIDACTIC V0.9.1: https://github.com/ekerzendorfer/MOL_LAB_DIDACTIC/actions/runs/48016991912
- MOLLAB PRO: https://github.com/ekerzendorfer/MOLLAB_PRO/actions/runs/48017839482

MOLLAB-PRO-Rücklinks für die vier neuen IDs sind automatisiert geprüft; ihre öffentliche Ende-zu-Ende-Prüfung bleibt bis zur gemeinsamen Veröffentlichung offen und war nicht Teil der zehn bestätigten Punkte. Freigabereihenfolge: DIDACTIC V0.9.1 und MOLLAB PRO, dann stabilen Notebook-Link in MW-027 setzen und Werkstatt V0.5 veröffentlichen. APP-HUB-Aufnahme erst nach ausdrücklicher Freigabe. Zusätzliche Lernwege und Funktionen bleiben zurückgestellt.

## Veröffentlichung 08.12.2026

Autor hat die Veröffentlichung ausdrücklich freigegeben. Nur Freigabebezeichnung und stabiler DIDACTIC-Link geändert; keine neue didaktische Funktion. Die öffentliche Pages-Quellkonfiguration ist separat zu prüfen.
