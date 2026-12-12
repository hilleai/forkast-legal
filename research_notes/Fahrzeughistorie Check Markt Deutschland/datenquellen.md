# Freie Datenquellen für Modell-Check und FIN-Decoder in Deutschland (Stand Dezember 2026)

**Methodische Einschränkung (wichtig für die Berichtsschreibung):** In dieser Session konnte WebFetch keine Primärseiten laden (kba.de, dat.de, tuev-verband.de waren nicht auflösbar; Netzwerkfreigabe fehlt). Alle Befunde stammen daher aus WebSearch-Zusammenfassungen, die auf die genannten Seiten verweisen, nicht aus selbst gelesenem Volltext. Lizenz-/AGB-Aussagen sind deshalb überall dort als "ungeprüft" oder "unklar" markiert, wo keine Primärquelle den Wortlaut belegt. Vor jeder produktiven Nutzung sind Nutzungsbedingungen direkt auf den Quellseiten zu lesen bzw. beim Herausgeber anzufragen.

---

## 1. KBA: Rückrufdatenbank, Bestands-/Neuzulassungsstatistik, Open Data

### Takeaway
Die KBA-Rückrufdatenbank ist öffentlich und kostenlos, kann aber nach KBA-eigener Aussage nicht per FIN abgefragt werden (keine FINs hinterlegt); sie liefert Rückrufe je Marke/Modell/Baujahr und seit der Neuauflage im März 2025 offenbar auch einen Download-Export. KBA-Statistiken stehen laut Sekundärquellen unter "Datenlizenz Deutschland – Namensnennung – 2.0" (kommerziell nutzbar mit Quellenangabe); ob die Rückrufdatenbank-Inhalte selbst unter dieser Lizenz stehen, ist ungeklärt.

### Cited Findings
**Rückrufdatenbank (RRDB)**
- Die KBA-Rückrufdatenbank erfasst sukzessive Maßnahmen seit 01.05.2004 und umfasst nicht alle Herstellermaßnahmen (nur solche mit Halteradressen-Nutzung bzw. europäisch meldepflichtige Mängel). — [KBA Rückrufdatenbank](https://www.kba.de/DE/Themen/Marktueberwachung/Rueckrufe/Rueckrufdatenbank/rueckrufdatenbank_inhalt.html); [Monsterdealz](https://www.monsterdealz.de/magazin/auto-rueckruf)
- Die überarbeitete Datenbank ging laut kfz-auskunft.de am 26. März 2025 online; Suche nach mehreren Modellen gleichzeitig, eigener Bereich für Rückrufe von Fahrzeugteilen und Zubehör. — [kfz-auskunft.de](https://www.kfz-auskunft.de/rueckruf/756.html); [mobiFlip](https://www.mobiflip.de/shortnews/kba-rueckrufdatenbank-wurde-optimiert/)
- Suchkriterien: Hersteller/Marke, Modell, optional Baujahr, Rückrufcode des Herstellers oder KBA-Referenznummer (z. B. "16265R" für den Mercedes-Radschrauben-Rückruf). Es gibt keine FIN-Suche. — [Monsterdealz](https://www.monsterdealz.de/magazin/auto-rueckruf); [auto motor und sport / Mercedes-Rückruf, zitiert via Suchergebnis](https://www.auto-motor-und-sport.de/verkehr/mercedes-rueckruf-radschrauben-koennen-sich-loesen/)
- Die Suchzusammenfassung zur KBA-Seite gibt als KBA-Hinweis wieder, der Datenbank sei nicht zu entnehmen, ob ein konkretes Fahrzeug betroffen ist, "da keine FIN hinterlegt sind". (Wortlaut nur aus Suchzusammenfassung, nicht im Volltext verifiziert.) — [KBA Rückrufdatenbank](https://www.kba.de/DE/Themen/Marktueberwachung/Rueckrufe/Rueckrufdatenbank/rueckrufdatenbank_inhalt.html); [KBA Rückrufe](https://www.kba.de/DE/Themen/Marktueberwachung/Rueckrufe/rueckrufe_node.html)
- vzbv-Gutachten bemängelt, dass eine Abfrage der Rückrufe per individueller FIN durch Verbraucher fehlt, und empfiehlt, sie zu ermöglichen. — [vzbv-Gutachten](https://www.vzbv.de/sites/default/files/cam_kba_gutachten_fahrzeugrueckrufe_0.pdf)
- Download: Laut Suchzusammenfassung zur KBA-Pressemitteilung 14/2025 gibt es eine Downloadmöglichkeit der gesamten Datenbank für eigene Auswertungen; Suchergebnisse seien als CSV/Excel exportierbar. In einem zweiten Suchlauf ließ sich das nicht unabhängig bestätigen. — [KBA Pressemitteilung 14/2025](https://www.kba.de/DE/Presse/Pressemitteilungen/Allgemein/2025/pm14_2025_optimierte_RDB.html) (Volltext nicht gelesen)
- Widerspruch: Ein kommerzieller Anbieter (carcheckervin.com) behauptet, die Prüfung gehe per FIN in der KBA-Datenbank; andere Quellen und der vzbv widersprechen. — [carcheckervin.com](https://www.carcheckervin.com/de/kba-rueckruf-fahrgestellnummer); dagegen [vzbv](https://www.vzbv.de/sites/default/files/cam_kba_gutachten_fahrzeugrueckrufe_0.pdf), [Ratgeber Bellemann](https://automobilsalon-bellemann.de/news/kba-rueckrufdatenbank-fahrgestellnummer/)
- Kennzahl: KBA ließ 2025 rund 1,78 Mio. Fahrzeuge zurückrufen; Rückrufaktionen auf Fünfjahreshoch. — [autohaus.de](https://www.autohaus.de/nachrichten/autohandel/bilanz-fuer-2025-kba-liess-rund-1-78-millionen-fahrzeuge-zurueckrufen-3884057); [autohaus.de](https://www.autohaus.de/nachrichten/autohandel/grafik-rueckrufaktionen-auf-fuenfjahreshoch-takata-macht-immer-noch-aerger-3886202)
- Der KBA-Kodex zur Durchführung von Rückrufaktionen (Stand April 2025) regelt Meldung/Ablauf; er nennt u. a. Nummer der Betriebserlaubnis/EG-Typgenehmigung als Identifikationsmerkmal. — [KBA Kodex PDF](https://www.kba.de/DE/Themen/Marktueberwachung/Rueckrufe/Kodex/kodex_pdf.pdf?__blob=publicationFile&v=2); [Noerr](https://www.noerr.com/en/insights/new-edition-of-the-vehicle-recall-code-published-by-the-german-federal-motor-transport-authority)
- KBA führt außerdem eine Seite "Produktwarnungen" (öffentliche Warnungen). — [KBA Produktwarnungen](https://www.kba.de/DE/Themen/Marktueberwachung/Rueckrufe/Produktwarnungen/produktwarnungen_node.html)

**Bestand/Neuzulassungen/Lizenz**
- Daten und Statistiken des KBA unterliegen laut KBA-Seite (Suchzusammenfassung, englische Seite) der "Datenlizenz Deutschland – Namensnennung – Version 2.0": kommerzielle und nichtkommerzielle Nutzung bei Quellenangabe erlaubt. — [KBA CoC-/Typdaten (EN)](https://www.kba.de/EN/Themen_en/Typgenehmigung_en/CoC_Daten_Fahrzeugtypdaten_en/CoC_Daten_Fahrzeugtypdaten_node_en.html)
- KBA-Bestandsveröffentlichungen: Gesamtentwicklung und Gliederung nach Fahrzeugart, Marke, Antriebsart, Kraftstoff, Emissionsklasse; als Jahresbericht, Tabellen und interaktive Online-Abfragen. Stadtportale (NRW/Bonn/Münster) verweisen auf KBA als zentrale Quelle. — [Open.NRW Bonn](https://ckan.open.nrw.de/dataset/bestandszahlen-fahrzeugzulassungen-kfz-bn); [Open.NRW Münster](https://ckan-open-nrw.nrw.de/dataset/fahrzeugbestand-regierungsbezirk-munster-2018-2024-ms)
- KBA veröffentlicht monatliche und jährliche Neuzulassungsstatistik nach Hersteller, Typ, Region (Sekundärquelle IHK Konstanz). — [IHK Konstanz](https://www.ihk.de/konstanz/standortpolitik/verkehrsnetze/hinweise-hilfen/verkehrsstatistiken-des-kraftfahrt-bundesamtes-4982584)
- KBA-Bestand zum 1.1.2026 liegt nach Marke vor (Zusammenfassung bei mobiFlip). — [mobiFlip](https://www.mobiflip.de/das-ist-der-aktuelle-fahrzeugbestand-in-deutschland/)
- Kommunale Open-Data-Beispiele nutzen "dl-by-de/2.0" (z. B. München Monatszahlen Erstzulassungen, CSV). — [opendata.muenchen.de](https://opendata.muenchen.de/dataset/monatszahlen-kfz-neuzulassungen/resource/838406bb-dc0d-4a28-b276-ee80123a3dfa)

### Inferences
- Für einen Modell-Check taugt die RRDB als modellbezogene Rückrufliste (Marke/Modell/Baujahr, Mangel, Abhilfe, KBA-Referenznummer) und ggf. per Export als eigene Datenbasis. Für eine FIN-genaue Aussage ("Dein Auto ist betroffen") ist sie ungeeignet; das geht nur über Herstellerportale.
- Die Lizenz der RRDB-Inhalte ist nicht belegt. Naheliegend ist "Datenlizenz Deutschland 2.0" wie bei den KBA-Statistiken, aber das muss auf der RRDB-Seite/im Impressum geprüft oder beim KBA erfragt werden. Bis dahin als **Lizenz unklar** behandeln.
- Mehr als Tabellen zu Bestand pro Marke/Modell/Baujahr (Nutzen: Seltenheit, Verbreitung, Gewichtung von Mängelstatistiken) ist aus KBA-Statistik nicht ableitbar; keine Halter- oder FIN-Daten.

### Gaps
- Exaktes Format, Schema, URL und Aktualisierungsrhythmus des RRDB-Downloads: nicht belegt (kba.de nicht abrufbar). Ebenso: ob eine API existiert (keine Hinweise darauf gefunden).
- Konkrete Tabellennamen/Spalten der KBA-Bestandstabellen (z. B. FZ-Reihen) und ob HSN/TSN-Spalten enthalten sind: nicht bestätigt.
- Ob die KBA-Datensätze auf Mobilithek/GovData unter dl-by-de 2.0 liegen: nicht belegt.

---

## 2. TÜV-Report, DEKRA-Report, ADAC-Pannenstatistik, ADAC Autodatenbank

### Takeaway
Der TÜV-Report (aktuell Ausgabe 2027, Nov. 2026) liefert modell- und altersklassenbezogene Quoten erheblicher Mängel, wird aber über Presse/AUTO BILD/Medien publiziert; eine offene Lizenz oder Datenschnittstelle ist nicht belegt. ADAC Pannenstatistik und Autodatenbank sind frei einsehbar, aber ohne belegte Weiterverwendungslizenz; DEKRA-Report-Daten wurden nicht gefunden. Alle drei sind für eine Datenübernahme als "Lizenz unklar" einzustufen; Zitieren einzelner Werte mit Quellenangabe ist der realistische Weg.

### Cited Findings
**TÜV-Report**
- TÜV-Report 2027 (Datenbasis: 9.651.543 Hauptuntersuchungen Juli 2025 bis Juni 2026): Mängelquote 20,9 % (erhebliche/gefährliche Mängel), 0,6 Punkte weniger als im Vorjahr (21,5 %); ca. 200 Modelle, darunter 26 reine Elektrofahrzeuge. — [AUTO BILD](https://www.autobild.de/artikel/tuev-report-2027-3188099-28910237.html); [ADAC](https://www.adac.de/news/tuev-report-2027/); [autohaus.de](https://www.autohaus.de/nachrichten/werkstatt/tuev-report-2027-edes-fuenfte-auto-faellt-bei-der-hu-durch-3937577)
- TÜV-Report 2027 Einzelwerte: Mazda CX-60 Gesamtsieger mit 2,3 %; Tesla Model Y letzter bei 2- bis 3-Jährigen mit 18,5 %. — [echo24](https://www.echo24.de/leben/verbraucher/tuev-report-2027-mazda-cx-60-siegt-jedes-auto-faellt-durch-zr-94597591.html); [motor1](https://de.motor1.com/news/815913/tuev-report-2027-tops-flops/)
- TÜV-Report 2026: 21,5 % bei ca. 9,5 Mio. HU; Mazda 2 mit 2,9 % bei 2- bis 3-Jährigen; Tesla Model Y 17,3 %; Modellzahl wird unterschiedlich genannt (ACE: 110 Modelle in der Altersklasse; ADAC: 216 Fahrzeugtypen insgesamt). — [ADAC TÜV-Report 2026](https://adac.de/news/tuev-report-2026/); [ACE](https://www.ace.de/news/news-2025/tuev-report-2025/)
- Altersklassen im Report: 2–3, 4–5, 6–7, 8–9, 10–11, 12–13 Jahre (Beispiel "Langzeitqualität" 10–11 Jahre: Mercedes 18,5 %, Audi 19,2 %, Toyota 22 %). — [ADAC TÜV-Report 2026](https://adac.de/news/tuev-report-2026/)
- Der TÜV-Report wird vom TÜV-Verband per Pressemitteilung (presseportal.de) und gemeinsam mit AUTO BILD / TÜV-Gesellschaften (z. B. TÜV Süd, TÜV Rheinland, TÜV Nord) publiziert. — [Presseportal TÜV-Verband](https://www.presseportal.de/nr/65031); [TÜV Rheinland](https://www.tuv.com/presse/de/meldungen/tuev_report_2026_de.html); [TÜV Süd](https://www.tuvsud.com/de-de/publikationen/tuev-report/maengelzwerge-und-fehlerriesen)
- Zu Lizenz/Zitierrecht/Datenbank-Nutzungsbedingungen des TÜV-Reports wurde in der Suche nichts gefunden; Suchergebnis empfiehlt Anfrage bei TÜV-Verband-Presse; Bilder könnten separat Rechten Dritter/der Mitglieder unterliegen (Hinweis des Suchwerkzeugs, keine Quelle). — [Presseportal TÜV-Verband](https://www.presseportal.de/nr/65031)

**DEKRA**
- Ein DEKRA-Gebrauchtwagenreport mit Mängelquoten pro Modell wurde nicht gefunden; Treffer betrafen nur eine DEKRA/Ipsos-Studie zu E-Auto-Akzeptanz. — [Suchergebnis AUTO BILD / autocolumn](https://www.autobild.de/artikel/die-besten-gebrauchten-28682825.html)

**ADAC**
- ADAC Pannenstatistik 2026: 158 Fahrzeugreihen von 27 Herstellern; Datenbasis sind Einsätze der Straßenwacht für ADAC-Mitglieder; jüngste berücksichtigte Fahrzeuge Zulassungsjahr 2023 (Hinweis zur Methodik stammt teils aus älteren Ausgaben). — [ADAC Pannenstatistik](https://www.adac.de/rund-ums-fahrzeug/unfall/adac-pannenstatistik/)
- Die Pannenkennziffern je Modell und Baujahr sind laut älterer Broschüre über die ADAC Autodatenbank abrufbar (auch per App); frühere Ausgaben liegen als PDF vor. — [ADAC Pannenstatistik 2020 PDF](https://assets.adac.de/image/upload/v1618933216/ADAC-eV/KOR/Text/PDF/Pannenstatistik_2020_m0cnee.pdf); [ADAC Pannenstatistik 2025 PDF](https://assets.adac.de/image/upload/v1744279730/ADAC-eV/KOR/Text/PDF/Pannenstatistik_2025_final_nrmvls.pdf)
- Nutzungsbedingungen für Autodatenbank/Pannenstatistik wurden nicht gefunden. Andere ADAC-Dienste (Notfallpass, Smart Connect) sind auf "persönliche, nicht kommerzielle Zwecke" beschränkt, Newsletter nur vollständig mit Genehmigung publizierbar. Das ist nur ein Hinweis auf ADACs übliche Haltung, nicht die Regel für die Autodatenbank. — [ADAC Notfallpass-Bedingungen](https://www.adac.de/-/media/pdf/mein-adac/notfallpass/nutzungsbedingungen-notfallpass.pdf); [ADAC Newsletter-Nutzungsbedingungen](https://www.adac.de/der-adac/newsletter/nutzungsbedingungen)

**Rechtlicher Rahmen für Übernahme**
- BGH (I ZR 159/10, "Automobil-Onlinebörse") stuft eine Online-Fahrzeugbörse als Datenbank nach § 87a UrhG ein; auch wiederholte automatisierte Entnahme einzeln unwesentlicher Teile kann in Summe einen wesentlichen Teil bilden. Ein Anteil von 10 % des Datenvolumens genügte in I ZR 196/08 nicht als wesentlicher Teil. — [BGH I ZR 159/10 (rewis.io)](https://rewis.io/urteile/urteil/rlw-21-06-2011-i-zr-15910/); [anwalt24](https://www.anwalt24.de/urteile/bgh/2011-06-22/i-zr-159_10)

### Inferences
- Systematisches Scrapen/Übernehmen ganzer TÜV-/ADAC-Modelltabellen birgt Risiko (Datenbankschutz §§ 87a ff. UrhG, ggf. AGB). Zitieren einzelner Kennzahlen mit Quelle, Stand und Altersklasse ist deutlich risikoärmer; für eine regelmäßige strukturierte Übernahme wäre eine schriftliche Lizenz/Freigabe von TÜV-Verband bzw. ADAC einzuholen. Bewertung vorbehaltlich Rechtsprüfung.
- TÜV-Report ist inhaltlich der wertvollste frei sichtbare Modell-Datensatz in Deutschland (HU-Durchfallquote nach Modell × Altersklasse, je Mängelkategorie); es gibt aber keine Hinweise auf eine offene maschinenlesbare Fassung. Für jede Modell-Seite wäre eine manuelle/halbautomatische Pflege nötig (jährlich im Spätherbst).
- Der Gegenentwurf zu CarVertical-/CleanVINs-artigen FIN-Daten: Modell-Aggregate (TÜV, ADAC, KBA) sind Modell-/Altersklassenwerte, keine fahrzeugindividuellen Daten.

### Gaps
- Offizielle Lizenz/AGB/Zitierregeln des TÜV-Reports (TÜV-Verband) und des ADAC-Pannenstatistik/Autodatenbank-Angebots: nicht gefunden; wegen fehlendem Fetch-Zugriff keine Primärlektüre. **Lizenz unklar.**
- DEKRA-Report: kein modellbezogener Mängelreport gefunden (DEKRA Gebrauchtwagenreport/Verkehrssicherheitsreport nicht verifiziert); Format/Lizenz unbekannt.
- Ob der TÜV-Verband oder TÜV-Gesellschaften die Daten (z. B. Excel/PDF) für Dritte bereitstellen, ist nicht belegt.

---

## 3. FIN-Decoder: Dekodierbares, offene Datensätze, Herstellerportale, kommerzielle APIs

### Takeaway
Aus der FIN lassen sich europaweit sicher nur WMI (Hersteller/Land), Modelljahr- und Werkscode-Position nach Norm ableiten; Modell, Motor, Ausstattung erfordern herstellerspezifische Tabellen, die in Europa nur kommerziell (DAT, Vincario u. a.) oder über Herstellerportale (nur kampagnenbezogen) verfügbar sind. NHTSA vPIC ist kostenlos, aber auf US-Marktfahrzeuge ausgerichtet; eine offene EU-Pendant-Datenbank wurde nicht gefunden.

### Cited Findings
**Struktur/WMI**
- Der WMI besteht aus den ersten drei Zeichen der FIN und identifiziert den Hersteller (nach ISO 3780, Vergabe über SAE International laut fahrzeugschein.de). Ein reiner WMI-Lookup reicht oft nicht für Modell-/Ausstattungsdaten. — [fahrzeugschein.de](https://www.fahrzeugschein.de/blog/artikel/vin-pruefen-kostenlos)
- vPIC bezeichnet WMIs als von SAE an Hersteller vergebene Codes; die WMI-Abfrage akzeptiert 3 Zeichen (Pos. 1–3) oder 6 Zeichen (Pos. 1–3 und 12–14). — [NHTSA vPIC About](https://vpic.nhtsa.dot.gov/about)

**NHTSA vPIC (US, kostenlos)**
- vPIC-API: kostenlos für die öffentliche Nutzung, ohne Registrierung; Ausgabe XML/CSV/JSON; Batch-Dekodierung (DecodeVINValuesBatch); Modelljahre ab 1981; fehlende Werte bedeuten "NHTSA hat keine Daten". — [vPIC API](https://vpic.nhtsa.dot.gov/api/); [vPIC FAQ](https://vpic.nhtsa.dot.gov/api/home/index/faq); [NHTSA-API-Wrapper](https://unpkg.com/browse/@shaggytools/nhtsa-api-wrapper@3.0.4/README.md)
- vPIC-Datenbasis stammt aus Hersteller-Einreichungen ("565 submittals"); Dekodierfehler treten auf, wenn der Hersteller nicht bei NHTSA für Verkauf/Import in den USA registriert ist. — [vPIC About](https://vpic.nhtsa.dot.gov/about); [vPIC Decoder](https://vpic.nhtsa.dot.gov/decoder/)
- Rate-Limits und eine explizite Lizenzaussage für die API wurden nicht gefunden (US-Bundesbehörden-Werke sind generell gemeinfrei, hier nur Annahme). — [vPIC FAQ](https://vpic.nhtsa.dot.gov/api/home/index/faq)

**Hersteller-Rückruf-/FIN-Checks (Deutschland)**
- VW: kampagnenbezogene FIN-Checks (Takata-Airbag, Erdgas-Rückrufe, Diesel-Maßnahme); kein allgemeiner "alle offenen Rückrufe"-Check gefunden. — [VW Takata](https://www.volkswagen.de/de/besitzer-und-service/ueber-ihr-auto/kundeninformationen/takata-recall/takata-airbag-produktsicherheitsrueckruf.html); [VW Erdgas](https://www.volkswagen.de/de/besitzer-und-service/ueber-ihr-auto/kundeninformationen/erdgas-rueckrufaktionen.html); [VW Diesel](https://www.volkswagen.de/de/besitzer-und-service/ueber-ihr-auto/kundeninformationen/informationen-zur-diesel-thematik.html)
- BMW: Abfrage-Tool mit 17-stelliger FIN laut BMW-Seite; Seite war beim Abruf zeitweise nicht verfügbar. — [BMW Rückrufe](https://www.bmw.de/Rueckrufe); [BMW Group Recall](https://www.bmwgroup.com/en/general/regulations/recall/recall-german.html)
- Mercedes-Benz: FIN-Prüfung auf mercedes-benz.de/rückruf, kostenlos; Diesel-Rückrufübersicht/FAQ auf group.mercedes-benz.com. — [familie.de](https://www.familie.de/familienleben/mercedes-warnt-autofahrer-wer-so-ein-auto-faehrt-schwebt-in-gefahr--01KTPE4SFDY8FR2924M866ZT3S); [Mercedes Rückruf-FAQ](https://group.mercedes-benz.com/technologie/diesel/rueckruf-faq.html)
- Opel: in den Suchen nichts gefunden.
- Nutzungsbedingungen (Zulässigkeit automatisierter Abfragen) dieser Herstellerportale: nicht belegt.

**Kommerzielle Decoder/Daten-APIs**
- Vincario (vindecoder.eu): VIN-Dekodierung 0,49 EUR (100 Abfragen) bis 0,22 EUR (5.000); 0,298 EUR bei 500, 0,249 EUR bei 1.000; darüber individuell; 20 kostenlose Abfragen; ungültige VINs nicht berechnet; Marktwert/Stolen-Check 1,99 EUR bis 0,90 EUR; Abo-Pläne 49 bis 1.099 USD/Monat (andere Vincario-Seite nennt 0,20–0,49 EUR je Dekodierung). Anbieter-Eigenangabe: 2.400+ Marken, 110+ Länder, 99,8 % Genauigkeit (nicht unabhängig geprüft). — [Vincario Pricing](https://vincario.com/blog/vin-decoder-api-pricing/); [apis.io Vincario Plans](https://apis.io/plans/vincario/vincario-plans-pricing/)
- Vincario-Vergleichsartikel behaupten schwache EU-Abdeckung bei US-Anbietern (CarAPI, Auto.dev, VinAudit); das ist Wettbewerber-Marketing, nicht unabhängig. — [Vincario Alternativen: CarAPI](https://vincario.com/blog/alternatives/carapi-vin-decoder-api/); [Auto.dev](https://vincario.com/blog/alternatives/autodev-api/)
- DAT: keine öffentliche Preisliste, Lizenzierung nur über Vertrieb; SilverDAT bietet "identifyVIN" (automatisierte herstellerübergreifende Fahrzeug-/Ausstattungsidentifikation per FIN) als kostenpflichtiges Zusatzmodul; AGB beschränken auf registrierte Nutzer. — [ki-syndikat DAT-Review](https://www.ki-syndikat.de/tools/dat/); [SilverDAT Bestellformular](https://dat.de/fileadmin/de/download/SilverDAT_Mietwagenspiegel_Bestellformular_2025.pdf); [DAT AGB](https://www.dat.de/unternehmen/rechtliches/termsandconditions/251001-en-de); [DAT VIN-Info](https://www.dat.de/fileadmin/media/sphinx/vininfo/de/vininfo.pdf)
- Einzelpreis "ab 1,85 EUR netto" je DAT-FIN-Abfrage: nur aus einem Ratgeberartikel, nicht von DAT bestätigt. — [fahrzeugschein.de](https://www.fahrzeugschein.de/blog/artikel/vin-pruefen-kostenlos)
- Zyla API Hub listet "Europe VIN Decoder"-APIs (Marke, Modell, Baujahr), Preis nicht klar, hohe Latenz; Apify-Aktoren dekodieren per NHTSA ab ca. 1 USD/1.000 Abrufe. — [Zyla Europe VIN Decoder](https://zylalabs.com/en/api-marketplace/data/europe%2Bvin%2Bdecoder%2Bapi/888); [Apify VIN API](https://apify.com/caulleonard/vin-api)
- Eurotax/Autodata, CarAPI (Preis), "Datamatics": in den Suchen nicht belegt.

**Rechtlich: FIN als Datum**
- EuGH C-319/22 (Scania, 9.11.2023): FIN ist nicht per se personenbezogen, wird es aber relativ gegenüber dem, der sie mit Halterdaten verknüpfen kann; Hersteller müssen unabhängigen Wirtschaftsakteuren FIN-Zugang (Art. 61 VO 2018/858) DSGVO-konform bereitstellen, einschließlich einer Datenbank mit Suche auch über andere Merkmale. — [EuGH-Pressemitteilung via Otto Schmidt](https://www.otto-schmidt.de/news/wirtschaftsrecht/bereitstellung-von-fahrzeug-identifizierungsnummern-dsgvo-konform-2023-11-10.html); [PwC Legal](https://legal.pwc.de/de/news/fachbeitraege/eugh-zur-fin-als-personenbezogenes-datum); [Bird & Bird](https://twobirds.com/en/insights/2023/global/decoding-data-ecjs-verdict-on-vehicle-identification-numbers-as-personal-data)

### Inferences
- Ein eigener deutscher FIN-Decoder kann ohne Lizenzkosten nur liefern: Hersteller/WMI-Land, Positionsstruktur, Modelljahr/Werk (Position 10/11 meist herstellerabhängig), Prüfziffer ggf. nur für US/Nordamerika relevant. Modell, Motorisierung, Ausstattung, Optionscodes erfordern herstellerspezifische Daten (Lizenz DAT/Vincario o. ä.) oder Herstellerportale.
- NHTSA vPIC taugt als Fallback für Fahrzeuge mit US-Marktbezug (z. B. US-Importe, Tesla-/Ford-/GM-Werke USA), aber nicht für typische EU-Fahrzeuge: Hersteller ohne US-Registrierung werden nicht dekodiert (belegt oben). Das ist eine Schlussfolgerung aus den belegten Fehlerbedingungen.
- Kostenrahmen: Eine Dekodierung über Vincario kostet im Kleinvolumen 0,2–0,5 EUR; DAT ist Vertriebsmodell. Bei 1.000 Abfragen/Monat läge Vincario bei ca. 250 EUR/Monat (Rechnung aus belegten Tarifstufen), bei kostenlosem Teaser mit WMI-Dekodierung entfielen die Kosten.
- Herstellerportale sind nur über Nutzereingabe der eigenen FIN gedacht; automatisierte Massenabfragen fremder FINs wären datenschutz- (FIN als personenbeziehbar) und AGB-seitig heikel. Eine Verlinkung/Deep-Link zu Herstellerchecks ist unproblematischer als eine Abfrage im Hintergrund.

### Gaps
- Kein offener Open-Source-WMI-Datensatz (GitHub etc.) per Suche gefunden: die Suche lieferte nur MAC-/OUI-Listen. Das Ergebnis der Suche ist negativ, aber nicht erschöpfend; zu prüfen: NHTSA vPIC-Datenbank-Download (WMI-Tabelle, Standalone-DB), Wikipedia/Wikidata-WMI-Liste (Lizenz CC BY-SA).
- EU-Typgenehmigungsdaten/EVDB: nicht gefunden; offen, ob die Hersteller-Datenbanken nach Art. 61 VO 2018/858 (RMI) nur für Wirtschaftsakteure zugänglich sind.
- Preis und Leistungsumfang von Eurotax/Autodata, CarAPI, "Datamatics": nicht gefunden. DAT-Preise nicht öffentlich. Opel-FIN-Check nicht gefunden.
- Nutzungsbedingungen von Vincario (Speicher-/Weiterverwendungsrechte der Ergebnisse) nicht geprüft.

---

## 4. HSN/TSN-Datenbanken: Quellen, Lizenz, Kosten

### Takeaway
Das KBA veröffentlicht die Herstellerschlüssel (HSN) und Typdaten (TSN) halbjährlich kostenfrei; andere Datenformate sind kostenpflichtiger Auftrag. Umfassende, gepflegte HSN/TSN-Datenbanken (Schwacke, DAT) sind kommerziell.

### Cited Findings
- KBA: Die Liste der Hersteller mit nationalen Herstellerschlüsselnummern (HSN) ist Bestandteil der CoC-/Typdaten-Veröffentlichungen; diese erscheinen halbjährlich je nach Fahrzeugklasse; der Download ist kostenlos, andere Datenformate werden nur als kostenpflichtige Auftragsarbeit auf Anfrage angeboten; Daten fallen unter Datenlizenz Deutschland – Namensnennung 2.0 (laut Suchzusammenfassung der englischen KBA-Seite). — [KBA CoC-data and vehicle type data](https://www.kba.de/EN/Themen_en/Typgenehmigung_en/CoC_Daten_Fahrzeugtypdaten_en/CoC_Daten_Fahrzeugtypdaten_node_en.html); [KBA Typdaten](https://www.kba.de/EN/Themen_en/Typgenehmigung_en/CoC_Daten_Fahrzeugtypdaten_en/Typdaten_en/Typdaten_node_en.html)
- Schwacke: Über Schwacke (DATEV-Shop-Paket) sind Bewertungen nach KBA-Nummer (HSN/TSN) möglich, mehr als 30.000 Fahrzeugtypen; Weboberfläche, keine API belegt; Schwacke-Lizenzvertrag liegt als PDF vor. — [DATEV Shop Schwacke](https://www.datev.de/web/de/datev-shop/wissensvermittlung/recherchedienst/fahrzeugbewertung-schwacke-comfort-10-user/); [Schwacke Licence Agreement](https://schwacke.de/wp-content/uploads/2026/02/DE_Schwacke_Licence-Agreement_v0524-01-1.pdf)
- Eine gezielte Suche nach einer HSN/TSN-Datenbank (CSV/API) lieferte keine Treffer.

### Inferences
- Der KBA-Typdaten-Download (halbjährlich) ist vermutlich die einzige kostenlose, amtliche, lizenzseitig klare HSN/TSN-Quelle; sie enthält Typmerkmale je Schlüsselnummer, aber Format, Umfang (Pkw/Krad/Nutzfahrzeuge) und Spalten konnten nicht geprüft werden. Wichtig als Brücke von Zulassungsbescheinigung (Felder 2.1/2.2 bzw. HSN/TSN) zu Modell/Motor/Leistung/Kraftstoff.
- Viele "HSN/TSN-Suche"-Webseiten (z. B. Versicherungsvergleiche) sind kommerzielle Aggregationen mit unklarer Weiterverwendbarkeit; hier nicht untersucht.

### Gaps
- Dateiformat, Umfang, Aktualitätsstand und Download-URLs der KBA-Typdaten: nicht verifiziert (kba.de nicht fetchbar).
- Kosten eines DAT-/Schwacke-Datenzugangs: nicht öffentlich (Vertrieb).
- Konkurrierende offene HSN/TSN-Listen auf GitHub/GovData: nicht gefunden.

---

## 5. Weitere nutzbare Quellen: EU Safety Gate, NHTSA/NMVTIS, Foren, Nutzerdaten

### Takeaway
Das EU Safety Gate enthält eine Kategorie Kraftfahrzeuge (2025: 399 Warnungen laut einem Rückruf-Tracker), eine offizielle API ist nicht belegt; NHTSA-Rückrufe/Beschwerden sind kostenlos per API verfügbar und für US-Importe nutzbar; NMVTIS und Foren-/Nutzerdaten wurden nicht belegt.

### Cited Findings
- EU Safety Gate (Schnellwarnsystem für gefährliche Non-Food-Verbraucherprodukte) führt Kraftfahrzeuge als Produktkategorie; ein Tracker zählt 399 Warnungen in der Kategorie Motor Vehicles für 2025. Drittanbieter-Scraper greifen auf ein öffentliches JSON-Feed zu (ohne Login/Key); offizielle API-Dokumentation und Lizenz wurden nicht gefunden. — [Apify Safety Gate Scraper](https://apify.com/studio-amba/safety-gate-scraper/api); [car-recalls.eu 2025](https://car-recalls.eu/2025-safety-gate-recalls-overall-table/)
- NHTSA Rückrufe und Beschwerden (ODI): öffentliche JSON-API / Data.gov-Datensätze, laut Drittwrappern ohne API-Key; Daten zu Rückrufen, Untersuchungen, Beschwerden, Herstellerkommunikation. Explizite Lizenzbedingungen nicht gefunden. — [Data.gov NHTSA Complaints API](https://catalog.data.gov/dataset/nhtsas-office-of-defects-investigation-odi-complaints-nhtsa-api); [Data.gov NHTSA Recalls API](https://catalog.data.gov/dataset/nhtsas-office-of-defects-investigation-odi-recalls-nhtsa-api-6e97f); [NHTSA Ressourcen](https://nhtsa.gov/resources-investigations-recalls)
- Vergleichsfälle: Kanada (Vehicle Recalls Database, JSON/XML-API auf open.canada.ca) und UK (Vehicle Recalls API-Dokumentation) bieten offene Rückruf-APIs. — [Open Canada](https://open.canada.ca/data/en/dataset/1ec92326-47ef-4110-b7ca-959fab03f96d); [UK Vehicle Recalls API](https://documentation.vehicle-recalls.api.gov.uk/recalls/vehicle-recalls-service/api-overview/)
- carVertical (kommerzieller Wettbewerber) wirbt mit über 900 bis 1000 Datenquellen in 40 bis 48 Ländern, Kilometerstand-Historie, Rückrufen (offen/geschlossen), Crashtests, Marktwert; Quellenzahlen schwanken zwischen Seiten. Preise nicht abgerufen. — [carVertical Datenquellen](https://www.carvertical.com/de/blog/carvertical-datenquellen); [carVertical Bericht-Inhalte](https://www.carvertical.com/de/help/uber-den-service/welche-informationen-konnen-im-carvertical-bericht-enthalten-sein)
- Foren-/Nutzerdaten: kein belegtes Ergebnis in dieser Recherche. Rechtsrahmen für Übernahme: siehe BGH § 87a UrhG oben.

### Inferences
- Safety Gate deckt Fahrzeuge nur marginal (Kfz-Rückrufe in der EU laufen primär über die Typgenehmigungsbehörden und das KBA); als Ergänzung für Zubehör/Teile und EU-weite Rückrufe nutzbar, nicht als Ersatz der RRDB.
- Für US-Importe (Tesla/Ford/GM/Jeep) sind NHTSA-Rückrufe/Beschwerden kostenlos nutzbar; auf EU-Modelle derselben Marke sind sie wegen abweichender Märkte/Rückrufe nicht 1:1 übertragbar.
- Eigene Nutzerdaten (Bewertungen, Fehlermeldungen, FIN-bezogene Berichte) sind der einzige Weg zu einem dem US-Beschwerdesystem vergleichbaren Beschwerde-Datensatz; sie erfordern Rechtsgrundlage (DSGVO, FIN relativ personenbezogen laut EuGH), Moderation und kritische Masse.

### Gaps
- NMVTIS (US) und deren Zugang/Kosten sowie Nutzbarkeit in Deutschland: nicht recherchiert.
- Safety Gate: offizielle API-Dokumentation/Lizenz nicht gefunden.
- Foren (Motor-Talk etc.) Nutzungsbedingungen/Lizenz: nicht recherchiert.
- NHTSA-Lizenzstatement: nicht belegt.
- Eurostat/EU-Typgenehmigungs-Datenbank (z. B. EU "Type-approval" Informationen, EVDB): nicht gefunden.

---

## 6. Datenlücke gegenüber den USA und möglicher Inhalt eines deutschen CleanVINs-Pendants

### Takeaway
In den USA sind VIN-Dekodierung (vPIC), Rückrufe und Beschwerden (NHTSA) kostenlos, per API und fahrzeug- bzw. modellbezogen verfügbar. In Deutschland fehlen eine offene FIN-Dekodierung, eine offene FIN-genaue Rückrufabfrage und ein öffentliches Beschwerdeverzeichnis; verfügbar sind modell-/typbezogene Aggregate (KBA-RRDB, KBA-Typdaten, TÜV, ADAC).

### Cited Findings
- US: vPIC kostenlos ohne Registrierung (XML/CSV/JSON, Batch). — [vPIC API](https://vpic.nhtsa.dot.gov/api/)
- US: Beschwerden und Rückrufe als offene API/Data.gov-Datensätze. — [Data.gov NHTSA Complaints](https://catalog.data.gov/dataset/nhtsas-office-of-defects-investigation-odi-complaints-nhtsa-api)
- DE: KBA-RRDB ohne FIN-Abfrage; vzbv fordert FIN-Abfrage. — [vzbv](https://www.vzbv.de/sites/default/files/cam_kba_gutachten_fahrzeugrueckrufe_0.pdf)
- DE: FIN-genaue Checks nur bei Herstellern (VW kampagnenweise, BMW, Mercedes). — siehe Abschnitt 3.
- DE: FIN-Dekodierung mit Ausstattung nur kommerziell (DAT, Vincario). — siehe Abschnitt 3.

### Inferences
(Eigene Synthese, nicht aus Quellen zitiert; zu "CleanVINs" wurde keine Primärquelle recherchiert, es wird als US-Beispiel für kostenlose Fahrzeug-Seiten je VIN auf Basis öffentlicher NHTSA-Daten verstanden.)

Möglicher Inhalt pro Seite eines deutschen Pendants (Modell-/FIN-Check), nach Datenlage:
- **Kostenlos, sicher nutzbar:** WMI/Hersteller/Herkunftsland, Struktur der FIN, Plausibilitätsprüfung der Länge (17 Zeichen); KBA-Bestandsdaten pro Marke/Modell (Datenlizenz DL-DE-BY-2.0); KBA-HSN/TSN-Typdaten (Download halbjährlich, laut KBA-Seite unter DL-DE-BY-2.0; zu verifizieren); modellbezogene KBA-Rückrufe (Marke/Modell/Baujahr, Mangel, Abhilfe, KBA-Referenznummer) nach Klärung der RRDB-Lizenz; Deep-Links zu den Herstellerchecks (VW, BMW, Mercedes) und zur KBA-RRDB; für US-Fahrzeuge NHTSA-Dekodierung und Rückrufe.
- **Nur mit Zitierrecht oder Freigabe:** TÜV-Mängelquote nach Modell/Altersklasse (jährlich Nov.), ADAC-Pannenstatistik; Zitat einzelner Werte mit Quelle plausibel, Datenübernahme als Tabelle rechtlich unklar.
- **Nur kommerziell (Kosten):** Modell/Motor/Ausstattung per FIN (Vincario ca. 0,22 bis 0,49 EUR je Abfrage, DAT per Vertrag), Kilometerstand-/Schadenhistorie (nur kommerzielle Anbieter wie carVertical; Quelle: Anbieterangaben).
- **Nicht verfügbar:** FIN-genaue Rückrufstatus-Auskunft über alle Hersteller in einem Aufruf; offenes Beschwerderegister (Pendant zu NHTSA-Complaints); Unfall-/Schadenhistorie; Kilometerstände (HU-Daten sind nicht öffentlich); Halterdaten.
- Die Lücke ist am größten bei (1) FIN-genauer Dekodierung für EU-Fahrzeuge, (2) FIN-genauem Rückrufstatus, (3) einem öffentlichen Beschwerdeverzeichnis; sie ist klein bei modellbezogenen Rückrufen, Bestand und Typdaten.
- Strategisch: Ein deutsches Modell-Check-Produkt kann mit Gratisdaten pro Modell (Rückrufe, Bestand, TÜV-/ADAC-Kennzahlen als Zitate, eigene Nutzerbewertungen) starten; die FIN-Ebene wäre zunächst WMI-Dekodierung plus Verlinkung, später Vincario/DAT als kostenpflichtiges Add-on.

### Gaps
- Keine Primärquelle zu CleanVINs-Inhalten recherchiert; Vergleich beruht auf Annahme.
- Keine Quelle zu Umfang öffentlich verfügbarer EU-Daten wie EU-Typgenehmigung/EVDB.
- Rechtsprüfung (UrhG § 87a, DSGVO/FIN, AGB der Herstellerportale, Lizenz RRDB/TÜV/ADAC) nicht durch Juristen verifiziert.
