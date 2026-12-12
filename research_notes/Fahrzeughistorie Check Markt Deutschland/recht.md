# Rechtliche Rahmenbedingungen: deutsches Webprodukt rund um FIN und Gebrauchtwagen-Checks (Stand Dezember 2026)

**Hinweis:** Recherchenotizen, keine Rechtsberatung. Methodische Einschränkung: WebFetch war in dieser Sitzung für fast alle Hosts gesperrt (gesetze-im-internet.de, curia.europa.eu, bundestag.de, pwc, osborneclarke, dr-datenschutz u. a. nicht auflösbar). Alle Angaben stützen sich deshalb auf Suchergebnis-Zusammenfassungen (WebSearch), nicht auf Volltexte. Aktenzeichen und Randnummern sind vor jeder Verwendung im Volltext zu prüfen (EUR-Lex, dejure.org, gesetze-bayern.de). Wo eine Aussage nur aus allgemeinem Wissen stammt und nicht belegt werden konnte, steht sie unter "Inferences" oder "Gaps".

## 1. Ist die FIN ein personenbezogenes Datum nach DSGVO? (EuGH C-319/22, Behördenmeinungen, Folgen für Logs/Analytics/Cookies)

### Takeaway
Nach EuGH (Urteil vom 09.11.2023, C-319/22, Gesamtverband Autoteile-Handel/Scania) ist die FIN für sich genommen kein personenbezogenes Datum, sie wird es aber, wenn der jeweilige Verarbeiter vernünftigerweise über Mittel verfügt, sie einer identifizierbaren natürlichen Person (Halter) zuzuordnen. Der Maßstab ist relativ (je Verarbeiter), die Praxis bleibt unsicher; ein Tool, das FIN zusammen mit Nutzerdaten (IP, Konto, Zahlung) speichert, sollte vorsorglich DSGVO-konform arbeiten.

### Cited Findings
- Der EuGH entschied am 09.11.2023 in C-319/22 (Vorlage des LG Köln; Gesamtverband Autoteile-Handel gegen Scania CV AB); die FIN allein ist kein personenbezogenes Datum, wird es aber, wenn sie zusammen mit Halterangaben (z. B. in der Zulassungsbescheinigung) auf eine natürliche Person bezogen werden kann — [Suchzusammenfassung zu EuGH-Pressemitteilung Nr. 168/23 und Kommentierungen](https://curia.europa.eu/jcms/jcms/p1_4183610), [PwC](https://blogs.pwc.de/de/steuern-und-recht/article/240682/eugh-zur-fin-als-personenbezogenes-datum/)
- Maßstab: Personenbezug liegt vor, wenn der Zugriffsberechtigte vernünftigerweise über Mittel verfügt, den Halter zu identifizieren (Anknüpfung an Breyer, C-582/14); der Personenbezug ist für die Stelle zu prüfen, die die Nummer verarbeitet, d. h. für Unternehmen A kann die FIN personenbezogen sein, für B nicht — [digitalisierungsrecht.eu](https://digitalisierungsrecht.eu/eugh-was-sind-personenbezogene-daten/), [Bayerischer Landesbeauftragter für den Datenschutz, Newsletter 09/2023](https://www.datenschutz-bayern.de/newsletter/PiB_2023_09_DE.pdf)
- Randnummern laut Sekundärquellen: Rn. 46 (FIN allein nicht personenbezogen), Rn. 49 (mittelbarer Personenbezug u. a. auch für Hersteller, die die FIN an Wirtschaftsakteure weitergeben, die sie zuordnen können). Der genaue Wortlaut wurde nicht im Volltext geprüft — [Suchzusammenfassung EUR-Lex/CURIA](https://eur-lex.europa.eu/legal-content/de/TXT/?uri=CELEX%3A62022CJ0319), [Bayerischer LfD](https://www.datenschutz-bayern.de/newsletter/PiB_2023_09_DE.pdf)
- Offene Rechtsunsicherheit: PwC weist darauf hin, dass im Einzelfall auch künftig erhebliche Unsicherheit besteht, ob personenbezogene Daten vorliegen; der Gerichtshof erwähne nur beiläufig, dass die FIN für den Hersteller mittelbar personenbezogen sein kann — [PwC](https://blogs.pwc.de/de/steuern-und-recht/article/240682/eugh-zur-fin-als-personenbezogenes-datum/)
- Das EuG hatte zuvor eine EDSB-Entscheidung, die von einem absoluten Personenbezug ausging, für nichtig erklärt (T-557/20) — [Bayerischer LfD, Newsletter 09/2023](https://www.datenschutz-bayern.de/newsletter/PiB_2023_09_DE.pdf) (Einordnung nur über Sekundärquelle; die Fundstelle bezieht sich auf EDSB/SRB-Konstellation, vor Verwendung prüfen)
- Rechtmäßigkeit der Weitergabe: Die Herstellerpflicht aus Art. 61 VO (EU) 2018/858 zur Bereitstellung der FIN an unabhängige Wirtschaftsakteure kann eine rechtliche Verpflichtung im Sinne von Art. 6 Abs. 1 lit. c DSGVO sein; die DSGVO steht dem nicht entgegen — [Bayerischer LfD](https://www.datenschutz-bayern.de/newsletter/PiB_2023_09_DE.pdf), [Otto Schmidt](https://www.otto-schmidt.de/news/wirtschaftsrecht/bereitstellung-von-fahrzeug-identifizierungsnummern-dsgvo-konform-2023-11-10.html)
- Carfax Europe argumentiert, die FIN werde in Deutschland (nach Carfax unter Berufung auf StVG §§ 38 ff. und § 45) als personenbezogen behandelt, was Gebrauchtwagenhistorien erschwere, und fordert eine Gesetzesänderung; Carfax betont, es beziehe Informationen auf Fahrzeuge, nicht auf Personen. Interessenvertretung, keine neutrale Rechtsauskunft — [Carfax Europe](https://www.carfax.eu/de/presse/daten-die-schuetzen), [autohaus.de](https://www.autohaus.de/nachrichten/autohandel/gebrauchtwagenverkauf-datensammler-carfax-fordert-mehr-transparenz-2920750)
- Carvertical zeigt in Berichten die vollständige FIN aus Datenschutzgründen nur unter Bedingungen, weil Berichte geteilt werden können — [carVertical Hilfe](https://www.carvertical.com/at/help/uber-den-service/why-cant-i-see-the-full-vin-number-in-the-report)
- Zu Cookies/Tracking (relevant für Analytics im Tool): § 25 TDDDG verlangt Einwilligung für nicht unbedingt erforderliche Speicher-/Zugriffsvorgänge; Reichweitenmessung/Analyse gilt in der Praxis als einwilligungsbedürftig; die sächsische Aufsicht hat in einer Orientierung vom 30.01.2026 für Google Analytics die Einwilligung betont; Bußgeld laut Fachquelle bis 300.000 EUR; die DSK-Orientierungshilfe Digitale Dienste ist die maßgebliche Aufsichtsquelle — [Sächsischer Datenschutzbeauftragter, 30.01.2026](https://www.datenschutz.sachsen.de/download/20260130_Cookies_und_Drittanbieter_in_Websites_und_Apps_datenschutzkonform_einbinden.pdf), [DSK OH Digitale Dienste](https://datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf), [e-recht24 zum TDDDG](https://www.e-recht24.de/datenschutz/12834-tdddg.html)
- Reformvorhaben: Zum "Digital Omnibus" (Cookie-Einwilligung) hat laut Heuking-Beitrag vom 23.10.2026 der Rat am 21.10.2026 seine Position festgelegt; noch nicht geltendes Recht — [Heuking](https://www.heuking.de/de/news-events/newsletter-fachbeitraege/artikel/cookie-einwilligung-nach-dem-digital-omnibus-geplante-aenderungen-und-technische-umsetzung.html)

### Inferences
- Für ein Tool ohne Zugriff auf Halterdaten ist die FIN für den Betreiber eher nicht ohne Weiteres personenbezogen; sobald FIN mit Kontodaten, E-Mail, IP-Adresse, Zahlungsdaten oder Nutzerhistorie (wer fragt welche FIN ab) verknüpft gespeichert wird, ist die Verknüpfung zu einer natürlichen Person (hier: dem Nutzer, evtl. auch dem Eigentum des Nutzers an der FIN) realistisch. Die Praxis-Empfehlung wäre, FIN in Logs/Analytics wie Personenbezug zu behandeln (Minimierung, Hashing, keine Weitergabe an Analytics-Tools, kurze Speicherfristen, Auftragsverarbeitung, Eintrag im Verarbeitungsverzeichnis).
- Eine FIN, die ein Nutzer zu einem Inserat eingibt, das einem Privatverkäufer gehört, ist über das Inserat (Telefonnummer, Ort, Name) potenziell dem Verkäufer zuordenbar; das spricht für Vorsicht beim Speichern von FIN zusammen mit Inserats-URL/Verkäuferdaten.
- Cookies/Analytics: Alles, was FIN in URLs oder Referrer-Daten an Drittanbieter (Analytics, Affiliate-Partner) übermittelt, vermeiden (FIN nicht in URL-Parametern).

### Gaps
- Keine ausdrückliche Stellungnahme der DSK oder einer Landesdatenschutzbehörde speziell zur FIN bei Fahrzeughistorien-Anbietern gefunden (nur Bayerischer LfD-Newsletter zum EuGH-Urteil).
- Volltext des Urteils (Rn. 46-49) und deutsche Kommentarmeinungen (z. B. Dr. Datenschutz, Loschelder) konnten nicht abgerufen werden.
- Keine Entscheidung eines deutschen Gerichts nach 2023 gefunden, die die FIN-Rechtsprechung auf Fahrzeughistorien-Dienste anwendet.

## 2. Halterauskunft nach § 39 StVG: Berechtigte, berechtigtes Interesse, Käufer und Historienanbieter

### Takeaway
Die einfache Halterauskunft (§ 39 Abs. 1 StVG) setzt voraus, dass der Antragsteller die Daten zur Geltendmachung, Sicherung oder Vollstreckung von Rechtsansprüchen im Straßenverkehr braucht; reine Neugier oder allgemeines Kaufinteresse genügen nicht. Ein Käufer oder ein kommerzieller Historienanbieter hat nach den gefundenen Quellen keinen klaren Anspruch auf Halterdaten. Das Produkt sollte nicht auf Halterauskunft aufbauen.

### Cited Findings
- Nach der Darstellung des Wissenschaftlichen Dienstes des Bundestags (WD 7 - 080/22) setzt § 39 Abs. 1 StVG voraus, dass die Daten zur Verfolgung oder Abwehr von Rechtsansprüchen im Zusammenhang mit der Teilnahme am Straßenverkehr benötigt werden; nach Abs. 2 müssen die Daten für den Zweck erforderlich sein und dürfen nicht anders oder nur mit unverhältnismäßigem Aufwand zu erlangen sein; Gebühr laut Dokument 5,10 EUR pro Fahrzeug — [Bundestag WD 7 080 22](https://www.bundestag.de/resource/blob/920104/WD-7-080-22-pdf.pdf) (Suchzusammenfassung; Volltext nicht abgerufen)
- Praxisbeispiel Berlin: berechtigtes Interesse im Zusammenhang mit dem Straßenverkehr ist nachzuweisen, etwa nach einem Verkehrsunfall zur Ermittlung der Haftpflichtversicherung; Antrag online, persönlich oder schriftlich möglich — [service.berlin.de](https://service.berlin.de/dienstleistung/121491/pdf/)
- Eine dem Empfänger unbekannte FIN kann durch eine einfache Registerauskunft nicht abgefragt werden; die FIN ist nur über die erweiterte Registerauskunft abrufbar — [Bundestag WD 7 080 22](https://www.bundestag.de/resource/blob/920104/WD-7-080-22-pdf.pdf) (Suchzusammenfassung)
- Nur der Halter erhält eine Selbstauskunft vom KBA (gebührenfrei); kommerzielle Berichte seien dagegen mit der FIN für jeden erhältlich — [kfz-gutachtenzentrale.de](https://kfz-gutachtenzentrale.de/tipps-ratgeber/tipps-fuer-autofahrer/so-pruefen-sie-die-fahrzeughistorie-tipps-fuer-kaeufer-und-verkaeufer/) (Ratgeberseite, nicht-primär)
- carVertical stellt in einem Ratgeber klar, dass Halterdaten nicht aus Neugier abgefragt werden dürfen, und dass Historienberichte den aktuellen Halter ohnehin nicht nennen — [carVertical Blog](https://www.carvertical.com/de/blog/fahrzeughalter-ermitteln-rechtslage-und-gruende)
- Zur Analogie "Kaufinteresse reicht nicht": Im Grundbuchrecht begründet bloßes Kaufinteresse nach herrschender Meinung allenfalls bei laufenden Kaufverhandlungen ein berechtigtes Interesse (OLG München, Beschluss vom 18.02.2026, 34 Wx 36/26 e). Das betrifft § 12 GBO und ist nur eine Analogie, nicht § 39 StVG — [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-BECKRS-B-2026-N-1941?all=False), [Otto Schmidt](https://www.otto-schmidt.de/news/zivil-und-zivilverfahrensrecht/berechtigtes-interesse-des-kaufinteressenten-oder-schutz-der-eigentumerkontaktdaten-2026-03-02.html)
- Carfax Europe behauptet, die deutsche Rechtslage (aus Datenschutzgründen) mache den legalen Austausch von Verlaufsdaten schwierig; deshalb hat Carfax keinen Zugriff auf historische Ereignisse eines Fahrzeugs, das Deutschland nie verlassen hat (Aussage des Sprechers Marcel Rotzoll laut Fachpresse) — [autohaus.de](https://www.autohaus.de/nachrichten/autohandel/gebrauchtwagenverkauf-datensammler-carfax-fordert-mehr-transparenz-2920750), [autoservicepraxis.de](https://www.autoservicepraxis.de/nachrichten/kfz-werkstatt/fahrzeughistorie-betruegereien-den-naehrboden-entziehen-3224098)

### Inferences
- Ein Webprodukt sollte keine Halterdaten abfragen oder versprechen; die Zulassungsstelle prüft den Einzelfall, ein Massen- oder Vorratsabruf für Kaufinteressenten ist von § 39 StVG nicht gedeckt. (Eigene Einordnung aus den Fundstellen; nicht durch Rechtsprechung zu Kaufinteressenten belegt.)
- Wer FIN-basierte Fahrzeugdaten (technische Daten, Rückrufe) ohne Halterbezug anbietet, bewegt sich außerhalb von § 39 StVG.
- Automatisierter Abruf nach § 39a/§ 36 StVG (Abruf im automatisierten Verfahren, Großkunden) ist eigene Regelungsmaterie mit Zulassungs- und Zweckbindungsvoraussetzungen und für ein Startup kaum erreichbar. Dies ergibt sich nur aus dem Treffer zu § 39a StVG (gesetze-im-internet.de/stvg/__39a.html), nicht inhaltlich geprüft.

### Gaps
- Gesetzeswortlaut § 39 StVG konnte nicht abgerufen werden (Host gesperrt); Details zu Abs. 3 (Auskunft ohne Glaubhaftmachung für bestimmte Zwecke) fehlen.
- Keine Rechtsprechung gefunden, die ein berechtigtes Interesse von Gebrauchtwagen-Kaufinteressenten oder Historienanbietern nach § 39 StVG behandelt.
- Rolle des KBA gegenüber Dritten (kein KBA-Auskunftsrecht für Käufer) nicht abschließend belegt.

## 3. Historiendaten von Carfax, carVertical, DAT: Quellen und Streitpunkte (Abmahnungen, Klagen, Verbraucherschutz, UWG)

### Takeaway
Anbieter in Deutschland arbeiten mit Partnerdaten (Behörden, Importe/Auslandsdaten, Flotten, teils Werkstatt/Versicherung). Deutsche Werkstatt- und Versicherungsdaten sind laut Carfax datenschutzrechtlich schwer zugänglich. Konkrete Gerichtsverfahren oder Abmahnungen gegen Carfax, carVertical oder DAT wurden nicht gefunden.

### Cited Findings
- Carfax sammelt nach Fachpresse in den USA Daten bei Behörden, Miet- und Flottenfirmen, Versicherungen, Überwachungsorganisationen, Händlern und Werkstätten; in Deutschland sei der legale Austausch laut Sprecher nicht möglich, Carfax strebt laut Autoservicepraxis seit Langem eine Zusammenarbeit mit TÜV SÜD an — [autoservicepraxis.de](https://www.autoservicepraxis.de/nachrichten/kfz-werkstatt/fahrzeughistorie-betruegereien-den-naehrboden-entziehen-3224098), [autohaus.de](https://www.autohaus.de/nachrichten/autohandel/gebrauchtwagenverkauf-datensammler-carfax-fordert-mehr-transparenz-2920750)
- Carfax Europe startete mit deutschsprachigen Gebrauchtwagenhistorien (v. a. Auslandsdaten) — [autohaus.de](https://www.autohaus.de/nachrichten/autohandel/carfax-europe-erstmals-mit-deutschsprachigen-gw-historien-2882945), [kfz-betrieb](https://www.kfz-betrieb.vogel.de/nur-bei-importen-wertvoll-a-1082035/)
- carVertical-Berichte beruhen auf Partnerdatenbanken; nicht alle Unfälle/Reparaturen werden gemeldet und fehlen dann; laut carVertical-AGB gibt der Bericht die Historie im Umfang der zum Erstellungszeitpunkt verfügbaren Daten wieder, Ungenauigkeiten können gemeldet werden — [carVertical AGB (CH)](https://www.carvertical.com/ch/terms-and-conditions), [carVertical Hilfe Schäden](https://www.carvertical.com/de/help/features/damage)
- Hersteller berufen sich bei Bereitstellung FIN-bezogener Daten an Werkstätten/Versicherer auf berechtigtes Interesse (Art. 6 Abs. 1 lit. f DSGVO) und Vertragsbindung (VW, Audi); das sind Hersteller-Datenschutzhinweise, keine Aussage zu Drittanbieter-Historien — [Audi Datenschutz Werkstattaufenthalt](https://www.audi.de/de/rechtliches/datenschutz/datenschutz-werkstattaufenthalt/), [VW Datenschutz](https://www.datenschutz.volkswagen.de/download/get-document-content/de-DE/sales-service-marketing-Germany)
- UWG-Rahmen: Irreführungsverbot §§ 5, 5a UWG; Verbände (Wettbewerbszentrale, Verbraucherzentralen) sind nach § 8 UWG anspruchsberechtigt (LG Stuttgart, Urteil vom 03.02.2026, 34 O 63/25 KfH, bestätigt Klagebefugnis einer Verbraucherzentrale nach § 8 UWG und Erstattung berechtigter Abmahnkosten) — [LG Stuttgart (vzbv-PDF)](https://www.verbraucherzentrale.de/sites/default/files/2026-02/landgericht-stuttgart_urteil-vom-03.02.2026-az.-34_o_63_25-kfh.pdf), [Wettbewerbszentrale](https://www.wettbewerbszentrale.de/wp-content/uploads/2025/10/DAR_2025491_Ottofuelling_Fallrechtspraxis_.pdf)
- Suchen nach carVertical, Verbraucherzentrale, Abmahnung/Klage/UWG ergaben keinen Treffer zu einer Entscheidung gegen carVertical, Carfax oder DAT (Ergebnisse waren nur allgemeine UWG-Verfahren).

### Inferences
- Werbeaussagen ("unfallfrei", "Tacho geprüft", "alle Daten") eines Historien-Tools sind besonders irreführungsanfällig (§ 5 UWG), wenn Datenlücken nicht transparent gemacht werden (siehe die Grenzen der Partnerdaten bei carVertical). Daraus folgt, dass eine Abdeckungsangabe und ein deutlicher Hinweis auf Lücken geboten sind.
- Keine belegte Auskunft zur DAT; die DAT als Gutachtenanbieter bezieht Daten aus eigenen Quellen (nicht belegt).

### Gaps
- Keine Abmahnungen/Klagen gegen die genannten Anbieter gefunden; dies ist ein Negativbefund der Websuche, kein Beleg, dass es keine gibt.
- Keine Verbraucherzentrale-Stellungnahme zu Historienanbietern gefunden.
- DAT-Datenquellen und -Rechtsstreitigkeiten nicht recherchiert.
- Rechtsgrundlage (Art. 6 DSGVO) der Anbieter für Verarbeitung von Vorbesitzer-/Halterdaten konnte nicht belegt werden.

## 4. Pflichten für das Produkt selbst (Impressum, DSGVO/TDDDG, Haftung, Affiliate-Kennzeichnung, KBA/TÜV-Daten, Urheber-/Datenbankschutz)

### Takeaway
Pflichten: Impressum (DDG), Datenschutzerklärung, Einwilligung nach § 25 TDDDG für nicht notwendiges Tracking, deutliche Werbekennzeichnung bei Affiliate-Links (§ 5a Abs. 4 UWG; Rechtsprechung verlangt Kennzeichnung schon im Teaser), Haftungsfragen vorsichtig formulieren. Zu KBA/TÜV-Daten und Datenbankrecht fanden sich wenige belegte Details.

### Cited Findings
- Affiliate-Kennzeichnung: OLG München, Urteil vom 30.10.2025, 29 U 2633/24 e, bestätigt LG München I, Urteil vom 09.07.2024, 1 HK O 12576/23: Ein Presseunternehmen muss Artikelvorschau/Teaser mit Affiliate-Link als Werbung kennzeichnen (§ 5a Abs. 4 UWG) — [OLG München](https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-GRURRS-B-2025-N-38058?all=False), [LG München I](https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-BECKRS-B-2024-N-18753?all=False), [beck-aktuell](https://www.beck-aktuell.de/heute-im-recht/rechtsprechung/lg-muenchen-ihko1257623-teaser-werbetexte-kennzeichnung-2024-07-31)
- LG Berlin II, Urteil vom 02.08.2024, 102 O 27/24: Hinweise/Symbole wie ein Einkaufswagen-Symbol genügen nicht; das Argument, Nutzer wüssten ohnehin um Affiliate-Finanzierung, wurde nicht akzeptiert — [IT-Recht Kanzlei](https://www.it-recht-kanzlei.de/lgberlin-affiliate-einkaufswagen.html)
- LG Bayreuth, Urteil vom 11.02.2025, 1 HK O 30/24: Wer Produkte bewirbt und dafür Provision erhält, handelt zu kommerziellem Zweck, der kenntlich zu machen ist — [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-BECKRS-B-2025-N-44513?all=False)
- Eine Kanzleiseite berichtet, der BGH (06.02.2014, I ZR 2/11) habe Bezeichnungen wie "Affiliate-Link"/"sponsored by" nicht ausreichen lassen; verlangt sei "Anzeige"/"Werbung" am Link. Aktenzeichen und Aussage nicht geprüft; wegen des Aktenzeichens Vorsicht — [IT-Recht Kanzlei](https://www.it-recht-kanzlei.de/affiliate-links-korrekte-kennzeichnung.html)
- Cookies/Tracking: siehe Frage 1 (§ 25 TDDDG, DSK OH Digitale Dienste, Sächsische Aufsicht 30.01.2026) — [DSK OH Digitale Dienste](https://datenschutzkonferenz-online.de/media/oh/OH_Digitale_Dienste.pdf)
- Haftung: carVertical beschränkt sich in den AGB auf "verfügbare Daten zum Zeitpunkt der Erstellung" und bietet Meldung von Ungenauigkeiten — [carVertical AGB (CH)](https://www.carvertical.com/ch/terms-and-conditions). Zur Verkäuferhaftung bei falschen Unfallangaben: OLG Köln, 09.04.2025, 11 U 20/24 (pauschale Klauseln "möglicherweise Unfälle" genügen nicht); LG München II, 08.01.2026, 1 O 2082/25 (Beschränkung auf eigene Besitzzeit keine Garantie) — [ra-kotz.de](https://www.ra-kotz.de/rueckabwicklung-gebrauchtwagenkaufvertrag-verschweigen-mittelschwerer-unfallschaden.htm), [web.de](https://web.de/magazin/auto/gebrauchtwagen-urteil-privater-verkaeufer-haftet-falschangaben-32674046) (Sekundärquellen)
- Zu "Unwahre Angaben/Kilometerstand-Rubrik": BGH, Entscheidung zu falscher Suchrubrik beim Pkw-Verkauf, nicht irreführend — [LTO](https://www.lto.de/recht/nachrichten/n/bgh-pkw-verkauf-in-falscher-suchrubrik-nicht-irrefuehrend) (nur Treffer, nicht gelesen)
- Datenbankschutz allgemein siehe Frage 6.

### Inferences
- Impressum: Als Telemedium mit geschäftsmäßigem Angebot ist ein Impressum nach § 5 DDG (seit 2024 Nachfolger des TMG) nötig. Das stützt sich auf allgemeines Wissen; die Recherche brachte hierzu keinen Treffer (siehe Gaps).
- Affiliate: Kennzeichnung "Anzeige"/"Werbung" sichtbar bei jedem Affiliate-Link/Teaser, nicht nur in einer Fußnote; zusätzlich neutrale Darstellung, wenn Vergleichsergebnisse durch Provision beeinflusst sind (§ 5b UWG / Ranking-Transparenz - nicht recherchiert).
- Haftung: Disclaimer ("ohne Gewähr") begrenzt Haftung gegenüber Verbrauchern nur eingeschränkt (AGB-Recht, § 309 Nr. 7 BGB gilt für Vorsatz/grobe Fahrlässigkeit und Körper-/Gesundheitsschäden); aus allgemeinem Wissen, nicht recherchiert. Klar bleiben: Produkt liefert Hinweise, keinen Gutachten-Ersatz.

### Gaps
- Kein Treffer zu § 5 DDG/Impressumspflicht (Suche lieferte nur TDDDG).
- Nutzung von KBA-/TÜV-Daten: Keine Recherche-Treffer zu Lizenzbedingungen, Open-Data-Status, Urheber-/Datenbankschutz von KBA-Statistiken oder TÜV-Report-Daten (TÜV-Report ist urheberrechtlich geschützte Publikation; nicht belegt).
- Keine Quelle zur Haftung eines Historien-Anbieters gegenüber Nutzern bei fehlerhaften Berichten (keine Entscheidung gefunden).
- Art. 13/14 DSGVO-Pflichtangaben nicht recherchiert.

## 5. "FIN beim Verkäufer anfragen": Darf der Verkäufer verweigern? Verbraucherzentrale/ADAC/Rechtsprechung, Privatverkäufer

### Takeaway
Es wurde keine Rechtsnorm oder Entscheidung gefunden, die Verkäufer verpflichtet, die FIN vor Vertragsschluss oder Besichtigung herauszugeben; Ratgeber behandeln die Weigerung als Warnsignal, nicht als Rechtsverstoß. Privatverkäufer sind keine Verbraucherschutz-Adressaten im Sinne des Gewährleistungsrechts wie Händler.

### Cited Findings
- Ratgeber (carVertical, eigenes Interesse): Wer nichts zu verbergen hat, nennt die FIN; Zögern ist ein Warnsignal; vor Besichtigung nach FIN fragen — [carVertical Blog](https://www.carvertical.com/de/blog/deutsche-vertrauen-gebrauchtwagenverkaeufern-ohne-pruefung)
- ADAC rät, FIN auf Fahrzeug und in Zulassungsbescheinigung Teil I/II abzugleichen — [ADAC Gebrauchtwagenkauf](https://www.adac.de/rund-ums-fahrzeug/auto-kaufen-verkaufen/gebrauchtwagenkauf/gebrauchtwagen-kauf/)
- Die FIN steht in der Zulassungsbescheinigung (Teil I und Teil II) und am Fahrzeug — [pkw.de](https://www.pkw.de/magazin/fahrgestellnummer-pruefen/), [anwaltonline.com](https://www.anwaltonline.com/verkehrsrecht/tipps/1610/gebraucht-oder-neu-worauf-beim-autokauf-rechtlich-zu-achten-ist)
- Privatverkäufer können Gewährleistung vertraglich ausschließen ("gekauft wie besehen"), nicht aber bei arglistigem Verschweigen; wer regelmäßig verkauft, gilt als Unternehmer (§ 14 BGB) — [anwaltonline.com](https://www.anwaltonline.com/verkehrsrecht/tipps/1610/gebraucht-oder-neu-worauf-beim-autokauf-rechtlich-zu-achten-ist)
- Datenschutzaspekt: carVertical zeigt vollständige FIN in Berichten nur eingeschränkt — [carVertical Hilfe](https://www.carvertical.com/at/help/uber-den-service/why-cant-i-see-the-full-vin-number-in-the-report)
- Suche nach Verbraucherzentrale-/ADAC-Aussagen zu FIN-Verweigerung: keine Treffer; Verbraucherzentrale-Suche lieferte keine einschlägige Quelle.

### Inferences
- Rechtlich besteht ohne Vertragsanbahnung keine Auskunftspflicht des Verkäufers zur FIN; das Verlangen ist eine Bitte. Vorvertragliche Aufklärungspflichten (§ 311 Abs. 2, § 241 Abs. 2 BGB) betreffen wesentliche Umstände (Unfallschäden), nicht die FIN als solche. (Eigene Einordnung, ohne Beleg in den Quellen.)
- Verkäufer können legitime Gründe haben (Betrugsmaschen, z. B. FIN für gefälschte Anzeigen oder Zulassungsbetrug); carVertical-Betrugsratgeber und Finn-Blog nennen Betrugsmaschen beim Autoverkauf, daher sollte die Vorlage ein Verständnis für Verweigerung signalisieren und Alternativen (Besichtigung, FIN-Foto am Termin, Teilmaske) anbieten.
- Textvorlage: kurz, höflich, Zweck nennen (eigene Historienprüfung), ausdrücklich freiwillig, keine Drohung; Datenschutzhinweis: Verkäufer-FIN nicht an Dritte weitergeben außer an Prüfdienst. Das Produkt sollte die Anfrage nicht selbst versenden/speichern, sondern nur Text bereitstellen (Nutzer sendet über Plattform), um die eigene Verantwortlichkeit gering zu halten.
- Nachrichtenversand durch das Tool im Auftrag des Nutzers kann UWG § 7 (unzumutbare Belästigung, E-Mail-Werbung) berühren, wenn massenhaft/automatisiert; bei Einzelanfragen eines Nutzers an einen Verkäufer eher unkritisch (nicht recherchiert).

### Gaps
- Keine Quelle der Verbraucherzentrale/ADAC zur Rechtslage "FIN-Verweigerung".
- Keine Rechtsprechung zur Auskunftspflicht über FIN beim Privatkauf gefunden.
- Mobile.de/Kleinanzeigen-Regeln zur FIN-Angabe in Inseraten nicht recherchiert (mobile.de lässt FIN-Feld in Händlerinseraten — nicht belegt).

## 6. Scraping von Inseraten (mobile.de, AutoScout24, Kleinanzeigen): AGB-Verbote, Datenbankschutz

### Takeaway
Die BGH-Rechtsprechung zu Autobörsen (2011) und Screen Scraping (2014) war scraping-freundlich, der EuGH (Ryanair, 2015) erlaubt aber vertragliche Verbote bei nicht geschützten Datenbanken. Es bleibt ein Rest-Risiko aus AGB, § 87b UrhG (Wesentlichkeit/systematische Entnahme), UWG-Behinderung und DSGVO (Verkäuferdaten). Für ein Produkt mit regelmäßigem Scraping hohes Streitrisiko.

### Cited Findings
- BGH, Urteil vom 22.06.2011, I ZR 159/10 ("Automobil-Onlinebörse"): Nutzer einer Metasuchmaschine, die Autobörsen-Daten (AutoScout24-Fall; Software "Autobingooo") abfragen, verletzten § 87b Abs. 1 UrhG nicht; Vorinstanz OLG Hamburg, 18.08.2010, 5 U 62/09 hatte keine Verletzung angenommen. AGB-Verbot trug die Entscheidung nicht; technische Schutzmaßnahmen fehlten — [JurPC](https://www.jurpc.de/jurpc/show?id=20110157), [ihde.de](https://ihde.de/bundesgerichtshof-zum-screen-scraping-auslesen-von-datenbanken-durch-bots-bgh-urteil-vom-22-06-2011-az-i-zr-159-10-automobil-onlineboerse/), [OLG Hamburg](https://dejure.org/dienste/vernetzung/rechtsprechung?Gericht=OLG+Hamburg&Datum=18.08.2010&Aktenzeichen=5+U+62%2F09)
- BGH, Urteil vom 30.04.2014, I ZR 224/12 ("Flugvermittlung im Internet", Ryanair): Screen Scraping von frei zugänglichen Flugdaten ist nicht per se wettbewerbswidrige gezielte Behinderung (§ 4 Nr. 10 UWG a. F.); das bloße Anklicken von AGB, die Screen Scraping verbieten, ist keine wirksame technische Schutzmaßnahme; Missachtung der AGB allein genügt nicht für Unlauterkeit; aufgehoben und zurückverwiesen (OLG Hamburg 5 U 38/10). Nur wettbewerbsrechtliche Seite, "kein Freibrief" — [LTO](https://www.lto.de/recht/hintergruende/h/bgh-urteil-izr22412-screen-scraping-flugdaten-automatisiert-auslesen-ryanair-reiseportal), [anwalt24](https://www.anwalt24.de/urteile/bgh/2014-04-30/i-zr-224_12), [Otto Schmidt](https://www.otto-schmidt.de/news/wirtschaftsrecht/zur-frage-der-zulassigkeit-des-sogenannten-screen-scraping-2014-04-30.html)
- EuGH, 15.01.2015, C-30/14 (Ryanair/PR Aviation): Eine Datenbank, die weder urheberrechtlich noch durch das Sui-generis-Recht geschützt ist, kann vertraglich geschützt werden; Website-Betreiber können Screen Scraping durch AGB untersagen, soweit nationales Recht dies zulässt (Datum nach dem Wissen des Autors; die Treffer nennen "2015") — [Pinsent Masons/Out-Law](https://www.pinsentmasons.com/out-law/news/website-operators-can-prohibit-screen-scraping-of-unprotected-data-via-terms-and-conditions-says-eu-court-in-ryanair-case), [Kluwer Copyright Blog](https://copyrightblog.kluweriplaw.com/2015/01/26/ryanair-ltd-v-pr-aviation-bv-contracts-rights-and-users-in-a-low-cost-database-law/?output=pdf)
- Es gibt weitere Entscheidungen zur Verbotsklausel in Autobörsen-AGB (ein LG-München-I-Urteil vom 05.06.2023, 15 O 4501/22, taucht in Suchergebnissen auf; Inhalt nicht geprüft) — [gesetze-bayern.de](https://www.gesetze-bayern.de/Content/Rtf/Y-300-Z-BECKRS-B-2023-N-13806?all=False)
- AutoScout24-Händler-AGB verbieten laut Suchergebnis das automatisierte Abfragen der Datenbank per Software; mobile.de-AGB-HB (Händlerbereich) gültig ab 01.04.2026, öffentliche AGB (AGB-ÖB) nicht geprüft; Kleinanzeigen-AGB-Klausel nicht gefunden — [AutoScout24 B2B-AGB](https://www.autoscout24.de/unternehmen/haendler-agb/), [mobile.de AGB-HB](https://www.mobile.de/service/agbProfessional/)
- Kommentierung: Aus BGH Ryanair folgen keine zwingenden Schlüsse für die Verarbeitung personenbezogener Daten ohne Einwilligung — [Suchzusammenfassung Ferner Alsdorf](https://www.ferner-alsdorf.de/screen-scraping-wettbewerbsrechtlich-nicht-zwingend-ein-problem/)

### Inferences
- Die Entscheidungen von 2011/2014 liegen mehr als zehn Jahre zurück und betrafen Nutzer-getriebene bzw. einzelne Abfragen; für systematisches Massen-Crawling (periodische Vervielfältigung wesentlicher Teile, § 87b Abs. 1 S. 2 UrhG) ist das Risiko höher (eigene Einordnung).
- Inserate enthalten personenbezogene Daten von Privatverkäufern (Telefonnummern, Name, Ort); DSGVO gilt unabhängig von Datenbankrecht (Informationspflicht Art. 14, Zweckbindung, Berechtigtes Interesse nach Art. 6 Abs. 1 lit. f); deshalb nur Fahrzeugdaten übernehmen, Kontaktdaten nicht speichern.
- Sicherer Weg: Nutzer gibt Inserat-URL/Daten selbst ein (Nutzer-initiierte Einzelabfrage), offizielle Partner-/API-Zugänge, Lizenzverträge.

### Gaps
- Aktuelle (2020-2026) deutsche Rechtsprechung zu Scraping von mobile.de, AutoScout24, Kleinanzeigen nicht gefunden; Inhalt des LG München I (15 O 4501/22) unverifiziert.
- Wortlaut der aktuellen AGB-Verbote bei mobile.de (öffentlicher Bereich) und Kleinanzeigen nicht ermittelt.
- Rolle von Art. 4 DSM-RL / § 44b UrhG (Text-und-Data-Mining-Vorbehalt) und KI-Verordnung nicht recherchiert.
