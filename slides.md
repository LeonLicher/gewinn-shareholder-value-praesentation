---
theme: default
highlighter: shiki
favicon: /images/favicon.png
title: Aufsichtsratssitzung
lang: de
defaults:
  useChapterHeading: true
  outlineSize: md
  outlineTitle: Aufsichtsratssitzung
fonts:
  sans: 'Nunito Sans'
  serif: 'Nunito Sans'
  mono: 'Fira Code'
  weights: '400,600,700'
presentationInfo:
  title: 'Aufsichtsratssitzung'
  subtitle: 'Ziele, Strategien und Ergebnisse bis Periode 3'
  semester: 'WiSe 2026/27 · Unternehmensführung · Unternehmen 1'
  authors:
    - name: 'Leon Licher'
    - name: 'Mathis Arends'
    - name: 'Daniel Fischer'
    - name: 'Matteo Krandick'
  chapters:
    - number: 1
      title: 'Ziele'
    - number: 2
      title: 'Strategien'
    - number: 3
      title: 'Ergebnisse'
    - number: 4
      title: 'Zusammenfassung'
    - number: 5
      title: 'Ausblick'
    - number: 6
      title: 'Anhang'
      showInOutline: false
---

layout: cover

<!--
WashTech AG
-->

---
layout: team
title: Vorstellung
---

---
layout: chapter-intro
title: Inhaltsverzeichnis
chapter: 1
---

<!--
Kurz: Wir berichten dem Aufsichtsrat zum Stand nach Periode 3. Fünf Kapitel, wie in der Einführung vorgegeben. Die Zahlen stammen aus den TOPSIM-Sammelberichten; Details stehen im Anhang.
-->

---
title: Ziele
subtitle: 'Zielhierarchie: Unternehmenswert durch profitables Wachstum steigern'
chapter: 1
source: 'Schreiber (2026), Einführung, Folie 21 (Bewertungskriterien)'
---

<GoalTree
  :root="{
    kicker: 'Oberziel',
    title: 'Unternehmenswert steigern',
    text: 'Aktienkurs und kumulierten Jahresüberschuss erhöhen'
  }"
  :root-metrics="[
    { label: 'Aktienkurs' },
    { label: 'Jahresüberschuss kumuliert' }
  ]"
  :goals="[
    {
      kicker: 'Unterziel 1',
      title: 'Profitables Wachstum',
      text: 'Neue Märkte erschließen, ohne Europa zu schwächen',
      metrics: [
        { label: 'Absatz gesamt' },
        { label: 'Absatz Ausland' },
        { label: 'Marktanteil Europa' }
      ]
    },
    {
      kicker: 'Unterziel 2',
      title: 'Kosteneffizienz',
      text: 'Werk Deutschland auslasten und Stückkosten senken',
      metrics: [
        { label: 'Herstellkosten je Gerät' },
        { label: 'Auslastung Werk' }
      ]
    },
    {
      kicker: 'Nebenbedingung',
      title: 'Finanzielle Stabilität',
      text: 'Wachsen ohne Überziehungskredit und Fehlmengen',
      metrics: [
        { label: 'Überziehungskredit' },
        { label: 'Fehlmengen' },
        { label: 'Rating' }
      ]
    }
  ]"
/>

<p class="chart-note mt-auto">Die Messgrößen folgen den Bewertungskriterien des Planspiels: finanzieller Erfolg, Markterfolg, Kosten und Planungsqualität. Ob wir die Ziele erreicht haben, bewerten wir in der Zusammenfassung.</p>

<!--
Sprecher: Leon Licher, ca. 40 Sek.
Fremdkapitalquote Umsatz Ökologielevel Periodenüberschuss/-fehlbetrag Planungsqualität Technologielevel Umsatzrendite Eigenkapital

Logik der Hierarchie (Mittel-Zweck-Beziehung): Mehr Absatz in neuen Märkten lastet das Werk aus, das senkt die Stückkosten, das hebt das Ergebnis und damit den Aktienkurs. Die finanzielle Stabilität ist die Nebenbedingung: Wir wollten wachsen, ohne in den Überziehungskredit (10 % Zins) zu laufen.

Die Folie zeigt bewusst nur die Messgrößen, keine Zahlen. Falls nach dem Ausgangspunkt gefragt wird (P0): Aktienkurs 342,53 €, Überschuss 20,86 Mio. €, Absatz 412.506 Geräte nur in Europa, Marktanteil 17,61 %, Herstellkosten 246,75 €/Gerät, Auslastung 77,27 %, kein Überziehungskredit, keine Fehlmengen, Rating BBB.

Bewusst ohne Ist P3: Ob wir die Ziele erreicht haben, zeigen die Ergebnisse (Kapitel 3) und die Bewertung in der Zusammenfassung (Kapitel 4). Hier nur kurz ankündigen.

Ehrlich, falls gefragt: Formale Planwerte gab es nur für den Überschuss und den Absatz je Region (TNB19). Sie stehen auf den Folien Konzernergebnis, Regionale Bilanz und Europa.

Quelle: Einführung Folie 21 (Bewertungskriterien). Ausgangswerte: Sammelbericht P0, TNB01 (Aktienkurs, Überschuss, Rating, Überziehungskredit), TNB06/07 (Fehlmenge, Auslastung, Herstellkosten).
-->

---
layout: chapter-intro
title: Kapitel 2 – Strategien
chapter: 2
---

---
title: Ausgangslage im Heimatmarkt
subtitle: 'Ausgangslage P0: Kundenpräferenzen in Europa und unsere Position'
chapter: 2
section: Strategische Analyse
source: 'TOPSIM-Sammelbericht P0, Unternehmen 1, TNB01, TNB03, TNB07 und TNB2 (Marktforschung Europa, Bericht 3)'
hide: true
---

<Columns columns="1.3fr 0.7fr" gap="2.5rem">
  <Table
    :headers="['Kaufkriterium Europa', 'Bedeutung', 'U1 (wir)', 'Restmarkt Ø', 'Einordnung']"
    :rows="[
      ['Technologie', { dots: 3, of: 3, text: 'hoch' }, 'Stufe 1', 'Stufe 1', 'gleichauf'],
      ['Ökologie', { dots: 3, of: 3, text: 'hoch' }, 'Stufe 1', 'Stufe 2', '<b>Rückstand</b>'],
      ['Vertrieb', { dots: 2, of: 3, text: 'mittel' }, '130 MA', '128 MA', 'gleichauf'],
      ['Preis', { dots: 1, of: 3, text: 'niedrig' }, '510 €', '510 €', 'gleichauf'],
      ['Werbung', { dots: 1, of: 3, text: 'niedrig' }, '6,70 Mio. €', '6,80 Mio. €', 'gleichauf']
    ]"
    :columnWidths="['26%', '20%', '17%', '17%', '20%']"
    :align="['left', 'left', 'center', 'center', 'left']"
    :highlight-col="2"
    size="md"
    row-padding="0.7rem"
  />

  <div class="grid grid-cols-2 gap-x-6 gap-y-7 content-start">
    <KpiTile label="Marktanteil" value="17,61" unit="%" note="Restmarkt: 5 Anbieter mit zusammen 82,39 %" />
    <KpiTile label="Competitiveness-Index" value="92" note="Restmarkt Ø 90<br>Image 92 und Marktwissen 93" />
    <KpiTile label="Umsatzrendite" value="9,92" unit="%" note="Überschuss 20,86 Mio. €" />
    <KpiTile label="Auslastung Werk" value="77,27" unit="%" note="rund 125.000 Geräte Kapazität frei" />
  </div>
</Columns>

<Callout title="Unser Vorsprung lag im Vertrieb, nicht im Produkt" class="mt-auto">
  Den Index von 92 tragen Image und Marktwissen. Bei den zwei Kriterien, die Europas Kunden am höchsten gewichten, waren wir nur Durchschnitt (Technologie) oder lagen hinten (Ökologie).
</Callout>

<!--
Sprecher: Leon Licher, ca. 30 Sek.

Kernsatz: Bevor wir Strategien festlegen, schauen wir, was unsere Kunden wollen und wo wir stehen.

- Kundenpräferenzen Europa (Marktforschungsbericht 3, P0): Technologie und Ökologie hoch, Vertrieb mittel, Preis und Werbung niedrig. Europas Kunden kaufen also über das Produkt, nicht über den Preis.
- Unsere Position in P0 gegenüber dem Restmarkt (5 Anbieter): Bei Preis, Werbung und Vertrieb lagen wir praktisch gleichauf, technisch bei Stufe 1 wie der Restmarkt und bei Ökologie sogar eine Stufe dahinter (1 gegen Ø 2).
- Competitiveness-Index = (Image × 0,5 + Marktwissen × 0,5) + Marktbarrieren = (92 × 0,5 + 93 × 0,5) + 0 ≈ 92. Der Vorsprung kommt also aus Bekanntheit, CSR und eigenem Vertrieb.
- Kapazität: Werk 550.000 Geräte, gefertigt 425.000 → rund 125.000 Geräte frei.

Überleitung: Daraus leiten wir in der SWOT die Stoßrichtung ab.

Quelle: Sammelbericht P0, TNB2 (Marktforschung Europa), TNB03 (Index-Aufbau), TNB07 (Werk).
-->

---
title: SWOT-Analyse
subtitle: 'SWOT-Analyse der Ausgangslage in Europa und im Weltmarkt'
chapter: 2
section: Strategische Analyse
source: 'TOPSIM-Sammelberichte P0–P2, Unternehmen 1, TNB01, TNB07 und TNB2 (Marktforschung) sowie Schreiber (2026), Einführung, Folie „Ausgangssituation“'
---

<SwotMatrix
  internal-label="intern (U1)"
  external-label="extern (Märkte)"
  :strengths="[
    { label: 'Starke Stellung im Heimatmarkt', text: 'Marktanteil 17,61 %, Index 92 (Restmarkt Ø 90)' },
    { label: 'Eingespielter eigener Vertrieb', text: '130 Vertriebsmitarbeitende, Bekanntheit 90, Marktwissen 93' },
    { label: 'Solide Finanzen', text: 'EK-Quote 63,57 %, Umsatzrendite 9,92 %, kein Überziehungskredit' }
  ]"
  :weaknesses="[
    { label: 'Produkt nur Durchschnitt', text: 'Technologie/Ökologie 1/1, Restmarkt Europa Ø 1/2' },
    { label: 'Ein Markt, ein Werk', text: '100 % des Umsatzes in Europa, einziges Werk in Deutschland' },
    { label: 'Werk nicht ausgelastet', text: 'Auslastung 77,27 %, Herstellkosten 246,75 €/Gerät' }
  ]"
  :opportunities="[
    { label: 'Vier Auslandsmärkte, zusammen fast viermal Europa', text: 'Volumen 4.594 Mio. € (Europa: 1.195)' },
    { label: 'Freie Kapazität für den Export', text: 'Rund 125.000 Geräte ohne neue Investition lieferbar' },
    { label: 'Nordamerika gewichtet Technologie hoch', text: 'Wie in Europa, dazu lag der Restmarkt dort in P1 nur bei Ø 3/2' }
  ]"
  :threats="[
    { label: 'Der Restmarkt rüstet auf', text: 'Europa: Ø Technologie/Ökologie von 1/2 (P0) auf 2/3 (P1)' },
    { label: 'Mitspieler drängen in unseren Heimatmarkt', text: 'U2–U5 haben dieselben Optionen. Ab P2 sind U2 und U4 in Europa aktiv' },
    { label: 'Fremde Heimatmärkte sind gut verteidigt', text: 'U2 in Nordamerika: Index 96. Neue starten mit Marktbarrieren bis −30' }
  ]"
/>

<Callout title="Abgeleitete Stoßrichtung" class="mt-auto">
  <div class="flex gap-12">
    <span><b>①</b> Produkt aufrüsten (P1)</span>
    <span><b>②</b> Europa verteidigen</span>
    <span><b>③</b> Freie Kapazität exportieren (P2/P3)</span>
  </div>
</Callout>

<!--
Sprecher: Leon Licher, ca. 40 Sek.

Kernsatz: Die SWOT verbindet unsere Ausgangslage in Europa mit dem Weltmarkt. Aus ihr folgen die drei Strategien, die wir gleich zeigen.

Stärken und Schwächen (intern, im Vergleich zum Restmarkt Europa):
- Stark: Marktanteil 17,61 % (Ø je Restmarkt-Anbieter rund 16,5 %), Index 92, eigener Vertrieb mit 130 Personen, EK-Quote 63,57 %.
- Schwach: Produkt 1/1 bei Restmarkt Ø 1/2. Komplett abhängig von Europa und einem Werk. Werk nur zu 77 % ausgelastet → hohe Stückkosten.

Chancen und Risiken (extern, Weltmarkt laut Einführung):
- Grundmarktvolumen P0: Nordamerika 1.082, Südamerika 998, Zentralasien 1.343, Asien-Pazifik 1.171 Mio. € = 4.594 Mio. €. Restmarkt: 4 / 4 / 3 / 3 Anbieter.
- Nordamerika: Präferenzen Technologie hoch, Werbung hoch (Marktforschung ab P2). Restmarkt in P1 Ø Technologie 3, Ökologie 2.
- Risiken: Restmarkt Europa rüstet schon in P1 auf Ø 2/3. Die anderen Teams können ebenfalls nach Europa kommen (ab P2: U2, U4). In fremden Heimatmärkten ist der Platzhirsch stark (U2 in Nordamerika: Index 96 in P2), wir starteten dort mit Marktbarrieren −30.

Hinweis: Für die Auslandsmärkte nutzen wir jeweils den frühesten verfügbaren Bericht (P1/P2), weil wir in P0 nur die Marktforschung Europa gekauft hatten.

Überleitung: ① Produkt, ② Europa, ③ Expansion – genau in dieser Reihenfolge gehen wir die Strategien durch.
-->

---
title: Expansionsstrategie
subtitle: 'Expansionsstrategie: wann wir wohin und wie eingestiegen sind'
chapter: 2
section: Strategische Analyse
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB2 (Marktforschung
  Europa, Nordamerika und Südamerika) und TNB19'
---

<Columns columns="0.92fr 1.08fr" gap="2.25rem">
  <Table
    :headers="['Kaufkriterium', 'Europa', 'Nordamerika', 'Südamerika']"
    :rows="[
      ['Technologie', { dots: 3, of: 3, text: 'hoch' }, { dots: 3, of: 3, text: 'hoch' }, { dots: 2, of: 3, text: 'mittel' }],
      ['Ökologie', { dots: 3, of: 3, text: 'hoch' }, { dots: 2, of: 3, text: 'mittel' }, { dots: 1, of: 3, text: 'niedrig' }],
      ['Vertrieb', { dots: 2, of: 3, text: 'mittel' }, { dots: 1, of: 3, text: 'niedrig' }, { dots: 3, of: 3, text: 'hoch' }],
      ['Werbung', { dots: 1, of: 3, text: 'niedrig' }, { dots: 3, of: 3, text: 'hoch' }, { dots: 2, of: 3, text: 'mittel' }],
      ['Preis', { dots: 1, of: 3, text: 'niedrig' }, { dots: 1, of: 3, text: 'niedrig' }, { dots: 2, of: 3, text: 'mittel' }],
      ['Restmarkt Ø Tech./Ökol.', '1/2 <small>(P0)</small>', '3/2 <small>(P1)</small>', '2/2 <small>(P2)</small>'],
      ['Volumen [Mio. €]', '1.194,50 <small>(P0)</small>', '1.116,19 <small>(P1)</small>', '1.057,12 <small>(P2)</small>']
    ]"
    :columnWidths="['31%', '23%', '23%', '23%']"
    :align="['left', 'left', 'left', 'left']"
    size="sm"
  />

  <div class="flex flex-col gap-4">
    <Roadmap
      title="Expansionspfad P0–P3"
      label-width="6.6rem"
      :periods="['P0', 'P1', 'P2', 'P3']"
      :rows="[
        { label: 'Produkt', items: [
          { from: 0, text: 'Stufe 1/1', tone: 'neutral' },
          { from: 1, text: 'Stufe 3/3', sub: 'Tech. +2, Ökol. +2' },
          { from: 2, text: 'Stufe 4/3', sub: 'Tech. +1' },
          { from: 3, text: 'Pause', sub: 'keine Upgrades', tone: 'neutral' }
        ] },
        { label: 'Europa', sub: 'Heimatmarkt', items: [
          { from: 0, to: 3, text: 'Eigener Vertrieb und Werk Deutschland', sub: 'Premiumpreis 510–532 €', tone: 'soft' }
        ] },
        { label: 'Nordamerika', sub: 'ab P2', items: [
          { from: 2, to: 3, text: 'Eigener Vertrieb', sub: 'Lieferung aus Deutschland' }
        ] },
        { label: 'Südamerika', sub: 'ab P3', items: [
          { from: 3, text: 'Vertriebspartner', sub: 'Lieferung aus DE' }
        ] }
      ]"
    />
    <BulletedList>
      <li>
        <b>Nordamerika zuerst: Die Kunden wollen Technik wie in Europa</b>
        <SubText>Technologie 4 ab P2 trifft die Präferenz. Werbung zählt dort aber hoch.</SubText>
      </li>
      <li>
        <b>Südamerika danach über einen Partner: Dort entscheidet der Vertrieb</b>
        <SubText>Der Partner bringt sein Netz mit, Technologie zählt nur mittel</SubText>
      </li>
    </BulletedList>
  </div>
</Columns>

<!--
Kernsatz: Reihenfolge und Eintrittsform nach  Kundenpräferenzen ausgerichtet. Erst das Produkt, dann die Märkte, deren Kunden unser Produkt honorieren 

- P1: Produkt auf 3/3 – Voraussetzung für alles Weitere (Europa: Technologie und Ökologie hoch).
- P2: Nordamerika mit eigenem Vertrieb (25 Personen, Preis 530 €). Präferenzen ähnlich wie Europa: Technologie hoch, Preis niedrig. Deshalb Technologie 4 genau zum Eintritt. Restmarkt dort in P1 nur Ø 3/2.
- P3: Südamerika Vertriebskooperation (Alternative 1).
- Alle Auslandsmärkte werden aus dem Werk Deutschland beliefert (freie Kapazität rund 125.000 Geräte, Lagerbestand).

Konditionen der Eintrittsformen (Marktforschung Bericht 3: Nordamerika aus Sammelbericht P2, Südamerika aus Sammelbericht P3, jeweils TNB2):

Eigener Vertrieb (gewählt für Nordamerika)
- Nordamerika: Eröffnung 3,50 Mio. € einmalig, Geschäftsausstattung 2,50 Mio. € (Abschreibung über 10 Perioden), Miete 0,75 Mio. € und Fixkosten 3,00 Mio. € je Periode. Dazu eigenes Vertriebspersonal (Gehalt 59,8 TEUR je Person in P2).
- Südamerika zum Vergleich: Eröffnung 3,00, Ausstattung 2,00, Miete 0,30, Fixkosten 2,20 Mio. €.
- Ist P3 Nordamerika (TNB04): eigener Vertrieb 4,00 Mio. € (= Miete 0,75 + Fixkosten 3,00 + Abschreibung 0,25) plus Vertriebspersonal 1,87 Mio. €.
- Eigenschaft: fixe Kosten unabhängig vom Absatz, kein Umsatzanteil an Dritte, Marktwissen wächst über eigenes Personal, aber langsam.

Vertriebskooperation (gewählt für Südamerika, Alternative 1)
- Eröffnung 3,00 Mio. € (Nordamerika 3,50) einmalig, Laufzeit 2 Perioden, kein eigenes Vertriebspersonal.
- Provision vom Umsatz: Südamerika 8,5 / 9,5 / 11,0 %, Nordamerika 7,5 / 8,5 / 9,5 % (Alternative 1 / 2 / 3).
- Der Partner bringt sofort Marktwissen mit: Südamerika 30 / 35 / 40, Nordamerika 35 / 40 / 45.
- Wir haben Alternative 1 gewählt: niedrigste Provision (8,5 %), dafür das geringste Marktwissen (30).
- Ist P3 Südamerika (TNB04): Vertriebskooperation 5,30 Mio. € (50,81 € je Gerät).
- Eigenschaft: Kosten steigen mit dem Umsatz, schneller Start ohne Fixkosten für Personal, aber auf 2 Perioden gebunden.

Eigenes Werk (nicht gewählt)
- Vorlaufzeit 1 Periode: Ein Werk liefert erst in der Periode nach der Entscheidung.
- Nordamerika: USA 390.000 Geräte, Investition 98,50 Mio. € (Grundstück 8,00, Gebäude 64,00, Maschinen 26,50), Fixkosten 13,50 Mio. € je Periode. Kanada 300.000 Geräte, Investition 62,00 Mio. € (7,00 + 35,00 + 20,00), Fixkosten 10,00 Mio. €.
- Südamerika: Brasilien 320.000 Geräte, Investition 74,50 Mio. € (5,00 + 45,00 + 24,50), Fixkosten 10,50 Mio. €. Chile 400.000 Geräte, Investition 65,00 Mio. € (4,00 + 32,00 + 29,00), Fixkosten 12,50 Mio. €.
- Vorteil laut Einführung: Lokale Produktion baut Marktbarrieren ab und spart Transport und Zoll (P3: Nordamerika 19,91 €, Südamerika 29,66 € je Gerät).
- Zum Vergleich Fertigungskooperation (sofort verfügbar, 1 Periode, Mindestabnahme): Einkaufspreis Nordamerika 243 bis 253 €, Südamerika 224 bis 231 € je Gerät. Unsere Herstellkosten in Deutschland P3: 226,50 € plus Transport.

Warum so entschieden: Werk Deutschland hatte rund 125.000 Geräte frei, ein Auslandswerk hätte 62 bis 98,50 Mio. € gebunden und erst eine Periode später geliefert. In Südamerika zählt der Vertrieb hoch, deshalb ein Partner mit sofortigem Marktwissen statt eigenem Aufbau. In Nordamerika wollten wir den Markt dauerhaft selbst bearbeiten, ohne Umsatzanteil an einen Partner.
-->

---
title: Produktentwicklung P1–P3
subtitle: 'Produktentwicklung: Entscheidungen und Kosten P1–P3'
chapter: 2
section: Produkt und Europa
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB01, TNB04, TNB10, TNB19 und TNB2 (Marktforschung Europa)'
---

<Columns columns="1.12fr 0.88fr" gap="2.25rem">
  <div class="flex flex-col gap-7">
    <Table
      :headers="['Periode', 'Technologie', 'Ökologie', 'Fixe F&amp;E-Kosten', 'Variabel [€/Gerät]']"
      :rows="[
        ['P0', { dots: 1, text: '1' }, { dots: 1, text: '1' }, { bar: 0.436, text: '14,30 Mio. €' }, '32'],
        ['P1', { dots: 3, text: '3 <small>(+2)</small>' }, { dots: 3, text: '3 <small>(+2)</small>' }, { bar: 1, text: '32,80 Mio. €' }, '48'],
        ['P2', { dots: 4, text: '4 <small>(+1)</small>' }, { dots: 3, text: '3' }, { bar: 0.338, text: '11,10 Mio. €' }, '53'],
        ['P3', { dots: 4, text: '4' }, { dots: 3, text: '3' }, { bar: 0, text: '0,00 Mio. €' }, '53']
      ]"
      :columnWidths="['15%', '20%', '18%', '29%', '18%']"
      :align="['left', 'left', 'left', 'left', 'center']"
      size="md"
    />
    <div class="grid grid-cols-3 gap-6">
      <KpiTile label="Fixe F&amp;E-Kosten P1–P3" value="43,90" unit="Mio. €" note="P1 32,80 und P2 11,10" />
      <KpiTile label="Variable F&amp;E-Kosten" value="+21" unit="€/Gerät" note="32 € (P0) → 53 € (P3)" tone="negative" />
      <KpiTile label="Preis Europa" value="+15" unit="€" note="510 € (P0) → 525 € (P3)" />
    </div>
  </div>

  <BulletedList title="Strategie und Wirkung">
    <li>
      <b>P1: großer Sprung auf 3/3</b>
      <SubText>Europas Kunden gewichten beides hoch. Marktanteil trotz Preis +10 € gehalten (17,61 → 17,60 %), Absatz +12.087</SubText>
    </li>
    <li>
      <b>Der Preis dafür: Überschuss unter Plan</b>
      <SubText>In P1 nur 10,42 statt 15,00 Mio. € Überschuss und Platz 5</SubText>
    </li>
    <li>
      <b>P2: Technologie 4 für Nordamerika</b>
      <SubText>Dort zählt Technologie hoch, deshalb das Upgrade zum Eintritt</SubText>
    </li>
    <li>
      <b>P3: Pause ohne Fixkosten</b>
      <SubText>Variable Kosten bleiben: 53 €/Gerät, 31,29 Mio. €</SubText>
    </li>
  </BulletedList>
</Columns>

<Callout title="Jede Stufe verteuert dauerhaft jedes verkaufte Gerät" class="mt-auto">
  Die variablen F&amp;E-Kosten stiegen um 21 € je Gerät, den Preis in Europa haben wir nur um 15 € erhöht. Aufgefangen haben das die sinkenden Herstellkosten (−20,25 € je Gerät).
</Callout>

<!--
Sprecher: Leon Licher, ca. 35 Sek.

Kernsatz: Strategie ① – das Produkt nach den Präferenzen aufrüsten. Wir haben früh und kräftig investiert und dann pausiert.

- Upgrades (TNB19): P1 Technologie +2 und Ökologie +2, P2 Technologie +1, P3 keine.
- Fixe Forschungskosten (TNB10): P0 8,30 + 6,00 = 14,30; P1 19,20 + 13,60 = 32,80; P2 11,10; P3 0 Mio. €. Summe P1–P3: 43,90 Mio. €.
- Variable Kosten je Gerät (TNB04/TNB10): P0 20 + 12 = 32 €; P1 30 + 18 = 48 €; ab P2 35 + 18 = 53 €. Sie fallen auf jedes verkaufte Gerät an – auch in Nord- und Südamerika.
- Wirkung P1: Marktanteil laut Marktforschung 17,61 % → 17,60 % trotz Preis 510 → 520 €; Absatz 412.506 → 424.593. Der Markt wuchs (1.194,50 → 1.238,56 Mio. €), und der Restmarkt rüstete parallel auf Ø 2/3 auf – ohne unser Upgrade hätten wir Anteile verloren.
- Kosten: Überschuss P1 10,42 statt 15,00 Mio. € Plan, Platz 5 bei Überschuss und Aktienkurs.

Kritisch: Preis +15 € gegenüber +21 € variable F&E-Kosten. Den Rest hat das Werk über niedrigere Herstellkosten getragen (246,75 → 226,50 €).
-->

---
title: Produktentwicklung im Wettbewerb
subtitle: 'Produktentwicklung im Wettbewerb: Der Restmarkt holt auf'
chapter: 2
section: Produkt und Europa
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB2 (Marktforschung Europa und Nordamerika) und TNB20 (Kosten der F&E-Stufen)'
hide: true
---

<Columns columns="1.1fr 0.9fr" gap="2.5rem">
  <div class="flex flex-col gap-6">
    <Table
      :headers="['Europa', 'Technologie U1', 'Rest Ø', 'Ökologie U1', 'Rest Ø']"
      :rows="[
        ['P0', { dots: 1, text: '1 <small>(±0)</small>' }, { dots: 1, text: '1' }, { dots: 1, text: '1 <small>(−1)</small>' }, { dots: 2, text: '2' }],
        ['P1', { dots: 3, text: '3 <small>(+1)</small>' }, { dots: 2, text: '2' }, { dots: 3, text: '3 <small>(±0)</small>' }, { dots: 3, text: '3' }],
        ['P2', { dots: 4, text: '4 <small>(+1)</small>' }, { dots: 3, text: '3' }, { dots: 3, text: '3 <small>(±0)</small>' }, { dots: 3, text: '3' }],
        ['P3', { dots: 4, text: '4 <small>(±0)</small>' }, { dots: 4, text: '4' }, { dots: 3, text: '<b>3 (−1)</b>' }, { dots: 4, text: '4' }]
      ]"
      :columnWidths="['12%', '24%', '20%', '24%', '20%']"
      :align="['left', 'left', 'left', 'left', 'left']"
      :highlight-col="3"
      size="md"
    />
    <Table
      :headers="['Tech./Ökol. P3', 'U1 (wir)', 'U2', 'U4', 'Rest EU', 'Rest NA']"
      :rows="[['Stufe', '4/3', '5/4', '2/2', 'Ø 4/4', 'Ø 5/3']]"
      :columnWidths="['30%', '15%', '12%', '12%', '15%', '16%']"
      :highlight-col="1"
      size="md"
    />
  </div>

  <div class="flex flex-col gap-5">
    <TrendChart
      title="Fixkosten der nächsten Stufe [Mio. €]"
      height="6.5rem"
      :points="[
        { label: 'P1', value: 23.4 },
        { label: 'P2', value: 20.7 },
        { label: 'P3', value: 18.4 },
        { label: 'P4', value: 16.5 }
      ]"
      note="Technologie 5 und Ökologie 4 zusammen, dazu 8 €/Gerät variabel"
    />
    <BulletedList>
      <li>
        <b>Ökologie: wieder hinter dem Restmarkt</b>
        <SubText>Ø 4 gegen unsere 3 bei hoher Gewichtung. Ökologie 4 kostet in P4 6,40 Mio. € fix</SubText>
      </li>
      <li>
        <b>U2 zieht vorbei</b>
        <SubText>In P2 gleichauf (4/3), in P3 bei 5/4</SubText>
      </li>
    </BulletedList>
  </div>
</Columns>

<Callout title="Die Pause in P3 hat Ergebnis gebracht, aber den Vorsprung gekostet" class="mt-auto">
  Wir haben die fixen F&amp;E-Kosten gespart (P2: 11,10 Mio. €), doch der Restmarkt hat gleichgezogen.
</Callout>

<!--
Sprecher: Leon Licher, ca. 35 Sek.

Kernsatz: Unser Technikvorsprung war nur eine Momentaufnahme. Der Restmarkt Europa ist von Ø 1/2 (P0) auf Ø 4/4 (P3) gestiegen.

- Abstand Technologie: P0 ±0, P1 +1, P2 +1, P3 ±0.
- Abstand Ökologie: P0 −1, P1 ±0, P2 ±0, P3 wieder −1. Ökologie ist in Europa hoch gewichtet.
- Restmarkt Europa laut Marktforschung: P0 1/2, P1 2/3, P2 3/3, P3 4/4. Nordamerika Restmarkt P3 Ø 5/3. U2 5/4, U4 2/2.
- F&E-Kosten sinken über die Zeit (TNB20 – die Tabelle im Bericht einer Periode gilt für die Entscheidung der nächsten Periode): Technologie 5 + Ökologie 4 bei Upgrade in P1: 14,70 + 8,70 = 23,40; P2: 12,90 + 7,80 = 20,70; P3: 11,40 + 7,00 = 18,40; P4: 10,10 + 6,40 = 16,50 Mio. €. Variabel: Technologie 5 = 40 € (+5), Ökologie 4 = 21 € (+3) je Gerät.
- Abwägung: Warten spart Geld, kostet aber Wettbewerbsposition. In P3 haben wir uns für das Ergebnis entschieden.

Überleitung: Wie hat sich das in Europa ausgewirkt?
-->

---
title: Europa als Heimatmarkt
subtitle: 'Europa: Premiumposition gehalten, Absatz jede Periode unter Plan'
chapter: 2
section: Produkt und Europa
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB01, TNB03, TNB19 (Planwerte) und TNB2 (Marktforschung Europa)'
---

<Columns columns="0.95fr 1.05fr" gap="2.5rem">
  <TrendChart
    type="line"
    title="Absatz Europa [Geräte] mit Plan und Preis je Periode"
    target-label="Plan"
    :decimals="0"
    height="11rem"
    :points="[
      { label: 'P0', sub: '510 €', value: 412506 },
      { label: 'P1', sub: '520 €', value: 424593, target: 444000 },
      { label: 'P2', sub: '532 €', value: 400261, target: 430000 },
      { label: 'P3', sub: '525 €', value: 391134, target: 405000 }
    ]"
  />

  <Table
    :headers="['Europa P3', 'U1 (wir)', 'U2', 'U4', 'Restmarkt Ø']"
    :rows="[
      ['Preis [€]', '525', '530', '483', '515'],
      ['Werbung [Mio. €]', '6,70', '4,00', '0,90', '6,80'],
      ['Vertriebspersonal', '130', '55', '0', '128'],
      ['Tech./Ökologie', '4/3', '5/4', '2/2', '4/4'],
      ['Image / Marktwissen', '92 / 100', '51 / 33', '27 / 52', '–'],
      ['Index', '96', '32', '17', '90'],
      ['Absatz [Geräte]', '391.134', '150.662', '66.440', '–']
    ]"
    :columnWidths="['34%', '17%', '15%', '14%', '20%']"
    :highlight-col="1"
    size="md"
    row-padding="0.3rem"
  />
</Columns>

<Callout title="Wir haben den Europa-Absatz in jeder Periode zu hoch geplant" class="mt-auto">
  Abweichung P1 −19.407, P2 −29.739, P3 −13.866 Geräte. Ursachen: Preiserhöhung auf 532 € in P2, Markteintritt von U2 und U4, und ein Restmarkt, der technisch gleichgezogen hat.
</Callout>

<!--
Sprecher: Leon Licher, ca. 35 Sek.

Kernsatz: Strategie ② – Europa als Premiumanbieter verteidigen. Das ist gelungen: höchster Index im Markt (96) bei einem Preis über dem Restmarkt. Aber der Absatz sinkt, und wir haben das jede Periode unterschätzt.

- Positionierung P3: Preis 525 € (Restmarkt Ø 515 €, U4 483 €), Werbung auf Marktniveau, 130 Vertriebsmitarbeitende. Image 92 und Marktwissen 100 → Index 96.
- Absatz: 412.506 → 424.593 → 400.261 → 391.134 (−7,9 % seit P1).
- Plan (TNB19): P1 444.000, P2 430.000, P3 405.000. Ist jeweils darunter.
- Gründe: P2 Preis 532 € (größter Einbruch: −24.332 Geräte). Ab P2 acht statt sechs Anbieter. Marktvolumen sinkt seit P2 (1.282,99 → 1.258,10 Mio. €). Der Restmarkt hat auf Ø 4/4 aufgeholt.
- Lehre für die Planung: Absatzplan künftig aus Marktvolumen × erwartetem Marktanteil ableiten, nicht aus der Vorperiode fortschreiben.

Quelle: TNB01/TNB03 (Absatz, Preis), TNB19 (Plan), TNB2 Marktforschung Europa P3 (Wettbewerb).
-->

---
title: Europa im Wettbewerb
subtitle: 'Europa: Die Neueinsteiger nehmen vor allem dem Restmarkt Anteile ab'
chapter: 2
section: Produkt und Europa
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB01 und TNB2 (Marktforschung Europa)'
---

<Columns columns="1.15fr 0.85fr" gap="2.75rem">
  <div class="flex flex-col gap-4">
    <SplitBar
      title="P1 vor dem Eintritt von U2 und U4"
      total="1.238,56 Mio. € bei 6 Anbietern"
      unit="%"
      :decimals="2"
      :segments="[
        { label: 'U1 (wir)', value: 17.6 },
        { label: 'Restmarkt', value: 82.4, tone: 'neutral' }
      ]"
    />
    <SplitBar
      title="P2"
      total="1.282,99 Mio. € bei 8 Anbietern"
      unit="%"
      :decimals="2"
      :segments="[
        { label: 'U1 (wir)', value: 16.6 },
        { label: 'U2 + U4', value: 6.18, tone: 'accent' },
        { label: 'Restmarkt', value: 77.22, tone: 'neutral' }
      ]"
    />
    <SplitBar
      title="P3"
      total="1.258,10 Mio. € bei 8 Anbietern"
      unit="%"
      :decimals="2"
      :segments="[
        { label: 'U1 (wir)', value: 16.06 },
        { label: 'U2 + U4', value: 8.92, tone: 'accent' },
        { label: 'Restmarkt', value: 75.02, tone: 'neutral' }
      ]"
    />
  </div>

  <div class="flex flex-col gap-6">
    <BarChart
      title="Veränderung Marktanteil P1 → P3 [Pp.]"
      :signed="true"
      label-width="6.4rem"
      :items="[
        { label: 'U1 (wir)', value: -1.54, highlight: true },
        { label: 'U2 + U4', value: 8.92 },
        { label: 'Restmarkt', value: -7.38 }
      ]"
    />
    <BulletedList>
      <li>
        <b>U2: Technikführer ohne Marktzugang</b>
        <SubText>Stufe 5/4 zu 530 €, aber nur Index 32 und 150.662 Geräte</SubText>
      </li>
      <li>
        <b>U4: Preiskampf</b>
        <SubText>Preis 483 €, Werbung 0,90 Mio. €, Index 17 und 66.440 Geräte</SubText>
      </li>
    </BulletedList>
  </div>
</Columns>

<p class="chart-note mt-2">Marktanteile [%]. P0: U1 17,61 %. P2: nur Bericht 1 gekauft, daher Anteil U1 aus TNB01 und U2 + U4 als Differenz zu 100 %.</p>

<!--
Sprecher: Leon Licher, ca. 30 Sek.

Kernsatz: Seit P2 sind U2 und U4 in unserem Heimatmarkt. Sie haben zusammen 8,92 % Marktanteil gewonnen – aber fast alles vom Restmarkt.

- Restmarkt: 82,40 % (P1) → 75,02 % (P3) = −7,38 Pp.
- U1: 17,60 % → 16,06 % = −1,54 Pp.
- U2 (P3): Preis 530 €, Werbung 4,00 Mio. €, 55 Vertriebsmitarbeitende, 5/4, Image 51, Marktwissen 33, Marktbarrieren −10 → Index 32, Absatz 150.662.
- U4 (P3): Preis 483 €, Werbung 0,90 Mio. €, Vertriebskooperation, 2/2, Index 17, Absatz 66.440.
- Interpretation: Unser Vertrieb und unser Image wirken als Eintrittsbarriere. Für Neue liegt der Index weit unter unserem (96).

Hinweis zu den Zahlen: Marktanteile aus der Marktforschung (TNB2). In P2 hatten wir nur Bericht 1 ohne Wettbewerberdaten, deshalb dort der Anteil aus TNB01.
-->

---
title: Europa als Ertragsquelle
subtitle: 'Europa: die Ertragsquelle, die unsere Expansion finanziert'
chapter: 2
section: Produkt und Europa
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB01 und TNB04 (Regionsergebnis)'
---

<Columns columns="0.88fr 1.12fr" gap="2.75rem">
  <div class="flex flex-col gap-6">
    <TrendChart
      title="Regionsergebnis Europa je Gerät [€]"
      height="7.5rem"
      :points="[
        { label: 'P0', value: 82.66 },
        { label: 'P1', sub: 'F&amp;E-Sprung', value: 42.47 },
        { label: 'P2', value: 95.1 },
        { label: 'P3', value: 125.71 }
      ]"
    />
    <div class="grid grid-cols-2 gap-6">
      <KpiTile label="Regionsergebnis Europa P3" value="49,17" unit="Mio. €" note="125 % des Betriebsergebnisses (39,49)" />
      <KpiTile label="Auslandsmärkte P3" value="−9,68" unit="Mio. €" note="Nordamerika −9,85 und Südamerika +0,17" tone="negative" />
    </div>
  </div>

  <Waterfall
    title="Europa P3: vom Umsatz zum Regionsergebnis [Mio. €]"
    label-width="13.2rem"
    :items="[
      { label: 'Umsatz', value: 205.35 },
      { label: 'Umsatzkosten', value: -89.01 },
      { label: 'Vertrieb, Werbung, Marktforschung', value: -21.53 },
      { label: 'Transport, Zoll und Lager', value: -3.8 },
      { label: 'Variable F&amp;E (53 €/Gerät)', value: -20.73 },
      { label: 'Gemeinkosten (anteilig)', value: -21.1 },
      { label: 'Regionsergebnis', value: 49.17, total: true }
    ]"
  />
</Columns>

<Callout title="Europa verdient je Gerät 52 % mehr als in P0" class="mt-auto">
  Mit Preis +15 €, Herstellkosten −20,25 € und ohne fixe F&amp;E-Kosten deckt Europa die Anlaufverluste in Nordamerika.
</Callout>

<!--
Sprecher: Leon Licher, ca. 35 Sek., danach Übergabe an Matteo (Nordamerika)

Kernsatz: Europa ist unsere Cash-Cow. Das Regionsergebnis ist größer als das gesamte Betriebsergebnis – die Auslandsmärkte zehren noch davon.

- Regionsergebnis je Gerät (TNB04): P0 82,66 €, P1 42,47 € (F&E-Fixkosten 32,80 Mio. €), P2 95,10 €, P3 125,71 € → +52 % gegenüber P0.
- In Mio. €: 34,10 → 18,03 → 38,06 → 49,17.
- Überleitung P3 (TNB04): Umsatz 205,35; Umsatzkosten 89,01; Vertriebspersonal 9,63 + eigener Vertrieb 3,30 + Werbung 6,70 + Marktforschung 1,90 = 21,53; Transport & Zoll 3,52 + Lager 0,28 = 3,80; variable Technologie 13,69 + Ökologie 7,04 = 20,73; Corporate Identity, Verwaltung und Logistik anteilig 21,10 → 49,17 Mio. €.
- Ausland P3: Nordamerika −9,85 (davon 12,50 Projekte), Südamerika +0,17 → −9,68 Mio. €. Betriebsergebnis 39,49 Mio. €.

Übergabe: „Wie wir Nordamerika aufgebaut haben und warum es noch Geld kostet, zeigt Matteo.“
-->

---
title: Nordamerika – Markteintritt in P2
subtitle: Nordamerika – Markteintritt mit eigenem Vertrieb in P2
chapter: 2
section: Nordamerika
source: 'TOPSIM-Sammelbericht P2, Unternehmen 1, TNB01, TNB03, TNB04, TNB06, TNB19 und TNB2 (Marktforschung Nordamerika)'
---

<Columns columns="1fr 1fr" gap="2.5rem">
  <div class="flex flex-col gap-9">
    <BulletedList title="Warum Nordamerika – und wie?">
      <li>
        <b>Großer Markt, passende Kunden</b>
        <SubText>1.165 Mio. € Marktvolumen; Technologie hoch, Preis niedrig gewichtet</SubText>
      </li>
      <li>
        <b>Eigener Vertrieb, kein Werk</b>
        <SubText>25 Vertriebsmitarbeitende, Preis 530 €, Ware aus Deutschland</SubText>
      </li>
    </BulletedList>
    <BulletedList title="Warum der Start misslang">
      <li>
        <b>Kaum Marktwissen, hohe Barrieren</b>
        <SubText>Marktwissen 24, Marktbarrieren −30 – U2 ist hier zu Hause</SubText>
      </li>
      <li>
        <b>Zu wenig Werbung</b>
        <SubText>4 Mio. € gegenüber 11 Mio. € bei U2 – Werbung zählt hier viel</SubText>
      </li>
    </BulletedList>
  </div>

  <div class="flex flex-col gap-12">
    <SplitBar
      title="Lieferung in P2"
      total="68.000 Stück geliefert"
      unit="Stück"
      :segments="[
        { label: 'Verkauft', value: 20261 },
        { label: 'Auf Lager geblieben', value: 47739, tone: 'accent' }
      ]"
    />
    <div class="grid grid-cols-2 gap-6">
      <KpiTile label="Competitiveness-Index" value="3" note="U2: 96" tone="negative" />
      <KpiTile label="Regionsergebnis" value="−14,80" unit="Mio. €" note="Europa P2: +38,06" tone="negative" />
    </div>
  </div>
</Columns>


---
title: Nordamerika – Anpassung in P3
subtitle: Nordamerika – Anpassung an Kundenpräferenzen und Wettbewerb in P3
chapter: 2
section: Nordamerika
source: 'TOPSIM-Sammelberichte P2 und P3, Unternehmen 1, TNB2 (Marktforschung Nordamerika), TNB03, TNB11 und TNB19'
---

<Columns columns="1.15fr 0.85fr" gap="1.75rem">
  <div class="flex flex-col gap-3">
    <Table
      :headers="['Nordamerika', 'U1 P2', 'U1 P3', 'U2 P3']"
      :rows="[
        ['Werbung [Mio. €]', '4,00', '5,00', '11,00'],
        ['Image / Marktwissen', '43 / 24', '58 / 35', '95 / 100'],
        ['Marktbarrieren', '−30', '−25', '0'],
        ['Competitiveness-Index', '3', '21', '98'],
        ['Absatz [Stück]', '20.261', '94.871', '445.210'],
        ['Regionsergebnis [Mio. €]', '−14,80', '−9,85', '–']
      ]"
      :columnWidths="['40%', '20%', '20%', '20%']"
      :highlight-col="2"
      size="md"
      row-padding="0.55rem"
    />
    <p class="chart-note">Kundenpräferenzen: Technologie <b>hoch</b> · Werbung <b>hoch</b> · Ökologie mittel · Preis niedrig · Vertrieb niedrig</p>
  </div>

  <BulletedList title="Unsere Anpassungen in P3">
    <li>
      <b>Index gezielt aufbauen</b>
      <SubText>Drei Projekte: Marktstudie (+7 Marktwissen), Waschmittel-Kooperation (+9 Image), begleiteter Markteinstieg (+5 Barrierenabbau)</SubText>
    </li>
    <li>
      <b>Mehr Werbung</b>
      <SubText>4 → 5 Mio. € – Werbung ist hier kaufentscheidend</SubText>
    </li>
    <li>
      <b>Ergebnis</b>
      <SubText>Absatz fast verfünffacht (Plan: 75.000), Verlust um 4,95 Mio. € kleiner</SubText>
    </li>
  </BulletedList>
</Columns>


---
title: Südamerika – Markteintritt in P3
subtitle: Südamerika – Markteintritt über einen Vertriebspartner in P3
chapter: 2
section: Südamerika und Versorgung
source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB01, TNB03, TNB04 und TNB2 (Marktforschung Südamerika)'
---

<div class="grid grid-cols-4 gap-6">
  <KpiTile label="Absatz P3" value="104.374" unit="Stück" note="Plan: 80.000" />
  <KpiTile label="Potenzieller Absatz" value="115.548" unit="Stück" note="11.174 Stück nicht lieferbar" tone="negative" />
  <KpiTile label="Marktanteil" value="4,9" unit="%" note="U3: 19,2 % · U5: 8,4 %" />
  <KpiTile label="Regionsergebnis" value="+0,17" unit="Mio. €" note="bereits im Eintrittsjahr positiv" />
</div>

<Columns columns="1fr 1fr" gap="2.5rem" class="mt-3">
  <BulletedList title="Warum ein Vertriebspartner?">
    <li>
      <b>Vertrieb ist kaufentscheidend</b>
      <SubText>Partner bringt Netz und Marktwissen (+30) mit</SubText>
    </li>
    <li>
      <b>Geringes Risiko</b>
      <SubText>Kein Personalaufbau, Laufzeit nur zwei Perioden</SubText>
    </li>
    <li>
      <b>Preis am Marktniveau</b>
      <SubText>485 € bei Restmarkt Ø 490 € und U3 490 €</SubText>
    </li>
  </BulletedList>

  <Table
    :headers="['Südamerika P3', 'U1 (wir)', 'U3', 'U5']"
    :rows="[
      ['Vertriebsform', 'Kooperation', 'eigener', 'eigener'],
      ['Technologie/Ökologie', '4/3', '3/2', '2/2'],
      ['Competitiveness-Index', '26', '90', '34'],
      ['Absatz [Stück]', '104.374', '405.416', '176.399']
    ]"
    :columnWidths="['40%', '22%', '19%', '19%']"
    :highlight-col="1"
    size="md"
    row-padding="0.55rem"
  />
</Columns>


---
title: Versorgung der Auslandsmärkte
subtitle: Versorgung der Auslandsmärkte aus dem Werk in Deutschland
chapter: 2
section: Südamerika und Versorgung
---

<Columns columns="1.5fr 0.5fr" gap="2.5rem">
  <SupplyFlow
    :source="{
      title: 'Werk Deutschland 1',
      lines: ['503.000 Stück Fertigung', '+ 87.379 Stück Lager P2', '= 590.379 Stück']
    }"
    :targets="[
      { title: 'Europa', value: '391.134 Stück', note: 'inkl. 39.640 Stück Lager', link: 'verbleibt in Europa', volume: 391134 },
      { title: 'Nordamerika', value: '94.871 Stück', note: 'inkl. 47.739 Stück Lager', link: '42.261 + 9.871', linkSub: 'geplant + automatisch', volume: 52132 },
      { title: 'Südamerika', value: '104.374 Stück', note: 'Fehlmenge 11.174 Stück', link: '85.000 + 14.374', linkSub: 'geplant + automatisch', volume: 99374 }
    ]"
    :cross-links="[{ from: 1, to: 2, label: '5.000' }]"
  />

  <div class="flex flex-col justify-between">
    <KpiTile label="Endbestand P3" value="0" unit="Stück" note="Lagerwert 21,07 → 0 Mio. €" />
    <KpiTile label="Herstellkosten" value="226,50" unit="€/Stück" note="Bestandswert P2: 241,12 €" />
    <KpiTile label="Auslastung Werk" value="91,5" unit="%" note="Personal: 94,2 %" />
  </div>
</Columns>


---
title: Werk Deutschland – Kosten und Auslastung
subtitle: 'Werk Deutschland: Mehr Auslastung senkt die Herstellkosten'
chapter: 2
section: Südamerika und Versorgung
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB01, TNB07 (Werke) und TNB08 (Produktionskosten)'
---

<Columns columns="1.25fr 0.75fr" gap="2.75rem">
  <ScatterPath
    title="Herstellkosten je Gerät und Auslastung des Werks, P0–P3"
    x-title="Auslastung Werk [%]"
    y-title="Herstellkosten [€/Gerät]"
    :x-domain="[75, 95]"
    :y-domain="[220, 250]"
    :x-ticks="[75, 80, 85, 90, 95]"
    :y-ticks="[220, 230, 240, 250]"
    x-unit="%"
    y-unit="€"
    height="12.5rem"
    :points="[
      { label: 'P0', x: 77.27, y: 246.75, sub: '425.000 Geräte' },
      { label: 'P1', x: 83.64, y: 238.77, sub: '460.000 Geräte', pos: 'left' },
      { label: 'P2', x: 83.64, y: 241.35, sub: '460.000 Geräte' },
      { label: 'P3', x: 91.45, y: 226.5, sub: '503.000 Geräte', pos: 'left' }
    ]"
  />

  <div class="flex flex-col justify-between">
    <KpiTile label="Werksfixkosten je Gerät" value="35,79" unit="€" note="P0: 42,35 € · 18 Mio. € je Periode" />
    <KpiTile label="Produktivität" value="847,76" unit="Geräte/MA" note="P0: 706,31 · Training und Prozessoptimierung" />
    <KpiTile label="Material je Gerät" value="84,00" unit="€" note="P0: 88,00 € · Mengenstaffel Lieferant Europa" />
  </div>
</Columns>

<Callout title="Die Kostensenkung stößt an die Kapazitätsgrenze" class="mt-auto">
  Von P0 bis P3 sanken die Herstellkosten um 20,25 € je Gerät, vor allem weil sich die Fixkosten auf mehr Geräte verteilen. Bei 91,45 % Auslastung ist dieser Hebel fast ausgeschöpft.
</Callout>

---
layout: chapter-intro
title: Kapitel 3 – Ergebnisse
chapter: 3
---

---
title: Regionale Bilanz P3
subtitle: Regionale Bilanz P3 – Europa trägt das Ergebnis
chapter: 3
---

<Columns columns="0.94fr 1.06fr" gap="2.5rem">
  <div class="flex flex-col gap-6">
    <BarChart
      title="Regionsergebnis P3 [Mio. €]"
      :signed="true"
      size="lg"
      label-width="6.2rem"
      :items="[
        { label: 'Europa', value: 49.17 },
        { label: 'Nordamerika', value: -9.85 },
        { label: 'Südamerika', value: 0.17 }
      ]"
    />
    <Table
      :headers="['P3', 'Europa', 'Nordamerika', 'Südamerika']"
      :rows="[
        ['Absatz [Stück]', '391.134', '94.871', '104.374'],
        ['Plan [Stück]', '405.000', '75.000', '80.000'],
        ['Umsatz [Mio. €]', '205,35', '50,28', '50,62']
      ]"
      :columnWidths="['31%', '21%', '25%', '23%']"
      size="md"
      row-padding="0.55rem"
    />
  </div>

  <div class="flex flex-col gap-5">
    <Waterfall
      title="Nordamerika P3: vom Umsatz zum Regionsergebnis [Mio. €]"
      label-width="14.4rem"
      :items="[
        { label: 'Umsatz', value: 50.28 },
        { label: 'Umsatzkosten', value: -22.17 },
        { label: 'Vertrieb, Werbung, Marktforschung', value: -13.37 },
        { label: 'Projekte', value: -12.5, highlight: true },
        { label: 'Transport', value: -1.89 },
        { label: 'F&amp;E und Gemeinkosten (anteilig)', value: -10.2 },
        { label: 'Regionsergebnis', value: -9.85, total: true }
      ]"
    />
    <Callout title="Ohne Projekte">
      Nordamerika läge bei rund <b>+2,65 Mio. €</b>. Gegenüber P2 (−14,80 Mio. €) ist der Verlust bereits um 4,95 Mio. € kleiner.
    </Callout>
  </div>
</Columns>


---
title: Konzernergebnis P3
subtitle: Konzernergebnis P3 – Überschuss über Plan und Aktienkurs auf Platz 2
chapter: 3
---

<div class="grid grid-cols-4 gap-6">
  <KpiTile label="Periodenüberschuss" value="24,37" unit="Mio. €" note="Plan: 17,00 Mio. € (+43 %)" />
  <KpiTile label="Umsatzrendite" value="7,96" unit="%" note="Branche: 5,9–6,5 % · Platz 1" />
  <KpiTile label="Aktienkurs" value="457,34" unit="€" note="P0: 342,53 € · Platz 2" />
  <KpiTile label="Free Cashflow" value="32,93" unit="Mio. €" note="Kasse: 37,92 Mio. €" />
</div>

<Columns columns="1fr 1fr" gap="3.5rem" class="mt-4">
  <TrendChart
    title="Periodenüberschuss und Plan [Mio. €]"
    target-label="Plan"
    height="10.5rem"
    :points="[
      { label: 'P0', value: 20.86 },
      { label: 'P1', sub: 'Plan 15,00', value: 10.42, target: 15 },
      { label: 'P2', sub: 'Plan 20,00', value: 13.82, target: 20 },
      { label: 'P3', sub: 'Plan 17,00', value: 24.37, target: 17 }
    ]"
  />

  <TrendChart
    title="Aktienkurs [€] und Rang in der Branche"
    height="10.5rem"
    :points="[
      { label: 'P0', value: 342.53 },
      { label: 'P1', sub: 'Rang 5 von 5', value: 398.95 },
      { label: 'P2', sub: 'Rang 5 von 5', value: 418.4 },
      { label: 'P3', sub: 'Rang 2 von 5', value: 457.34 }
    ]"
  />
</Columns>


---
layout: chapter-intro
title: Kapitel 4 – Zusammenfassung
chapter: 4
---

---
title: Haben wir unsere Ziele erreicht?
chapter: 4
source: 'TOPSIM-Sammelberichte P0–P3, Unternehmen 1, TNB01, TNB03, TNB04, TNB06 und TNB16'
---

<Table
  :headers="['Ziel', 'Was gut lief', 'Was nicht gut lief', 'Urteil']"
  :rows="[
    ['<b>Unternehmenswert</b>', 'Aktienkurs +33,5&nbsp;% auf 457,34&nbsp;€, Platz&nbsp;2', 'Kumulierter Überschuss 48,61&nbsp;Mio.&nbsp;€, Platz&nbsp;5', 'teilweise'],
    ['<b>Profitables Wachstum</b>', 'Absatz +43,1&nbsp;%, ein Drittel im Ausland', 'Ausland −9,68&nbsp;Mio.&nbsp;€, Absatz Europa −7,9&nbsp;%', 'teilweise'],
    ['<b>Kosteneffizienz</b>', 'Herstellkosten −8,2&nbsp;%, Auslastung 91,5&nbsp;%', 'Werk fast voll, Fehlmenge Südamerika', 'erreicht'],
    ['<b>Finanzielle Stabilität</b>', 'Kein Überziehungskredit, Rating A', 'Kapital kaum eingesetzt, EK-Quote 69,4&nbsp;%', 'teilweise']
  ]"
  :columnWidths="['20%', '35%', '35%', '10%']"
  :align="['left', 'left', 'left', 'left']"
  :highlight-col="3"
  size="md"
  row-padding="0.9rem"
/>

<Callout title="Effizient und solide, aber zu langsam gewachsen" class="mt-auto">
  Das Ergebnis von P3 tragen Europa und der einmalige Lagerabbau. Die Auslandsmärkte verdienen noch kein Geld.
</Callout>


---
title: Wo liegen unsere Probleme?
chapter: 4
source: 'TOPSIM-Sammelberichte P2 und P3, Unternehmen 1, TNB01, TNB03, TNB06, TNB16 und TNB2 (Marktforschung)'
---

<Columns columns="1fr 1fr" gap="3rem">
  <NumberedList title="Drei Probleme">
    <li>
      <b>Zu wenig Absatz</b>
      <SubText>Umsatz auf Platz 5. In Nordamerika liegt unser Index bei 21, bei U2 bei 98. In P2 verkauften wir dort 20.261 statt 65.000 Geräte.</SubText>
    </li>
    <li>
      <b>Kapazität am Limit</b>
      <SubText>Werk zu 91,5&nbsp;% ausgelastet, Lager leer. In Südamerika fehlten 11.174 Geräte.</SubText>
    </li>
    <li>
      <b>Kapital nicht eingesetzt</b>
      <SubText>Höchste Kasse, niedrigste Schulden und kleinstes Anlagevermögen der Branche.</SubText>
    </li>
  </NumberedList>

  <Table
    :headers="['P3', 'U1', 'U2–U5']"
    :rows="[
      ['Umsatz [Mio. €]', '306,25', '358,60–405,72'],
      ['Anlagevermögen [Mio. €]', '60,20', '66,70–132,10'],
      ['Kassenbestand [Mio. €]', '37,92', '1,00–12,02'],
      ['Verbindlichkeiten [Mio. €]', '50,00', '68,27–105,00'],
      ['Index Nordamerika', '21', 'U2: 98']
    ]"
    :columnWidths="['46%', '20%', '34%']"
    :highlight-col="1"
    size="md"
    row-padding="0.7rem"
  />
</Columns>

<Callout title="Gemeinsame Ursache: Wir sind zu vorsichtig expandiert" class="mt-auto">
  Wir haben zu wenig in Marktaufbau und Kapazität investiert. Das brachte kurzfristig Marge und Cashflow, aber zu wenig Wachstum.
</Callout>


---
layout: chapter-intro
title: Kapitel 5 – Ausblick
chapter: 5
---

---
title: Wie steigern wir den Absatz?
chapter: 5
source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB03, TNB11 und TNB2 (Marktforschung) · Projektangebote P4 · Testrunde P2 (Werkauftrag) · Ziel: eigene Planung'
---

<Columns columns="0.9fr 1.1fr" gap="3rem">
  <TrendChart
    title="Competitiveness-Index Nordamerika"
    :decimals="0"
    height="11rem"
    target-label="Kanada ausgelastet"
    :max="100"
    :points="[
      { label: 'P2', value: 3 },
      { label: 'P3', value: 21 },
      { label: 'Ziel', sub: 'so schnell wie möglich', value: 100, target: 70 }
    ]"
    note="Grenzwert 100 · zum Vergleich U2 in P3: 98"
  />

  <BulletedList title="Hebel in Nordamerika ab P4">
    <li>
      <b>Wie in P3 alle drei Projekte</b>
      <SubText>Universität, PR und Top-Arbeitgeber für 8,0&nbsp;Mio.&nbsp;€ in P4. Die Projekte aus P3 brachten +13 Indexpunkte.</SubText>
    </li>
    <li>
      <b>Marktbarrieren abbauen</b>
      <SubText>Der Werkauftrag senkte sie in der Testrunde um 10 Punkte. Mit Top&#8209;Arbeitgeber (bis zu 10) sinken sie von −25 auf bis zu −5.</SubText>
    </li>
    <li>
      <b>Werbung und Vertrieb ausbauen</b>
      <SubText>In P3 lagen wir weit hinter U2: Werbung 5 statt 11&nbsp;Mio.&nbsp;€, 25 statt 130 Vertriebsmitarbeitende.</SubText>
    </li>
  </BulletedList>
</Columns>

<Callout title="Ziel: den Index so schnell wie möglich Richtung 100 bringen" class="mt-auto">
  Ein Indexpunkt brachte in P3 rund 4.400 Geräte: Ab 70 ist Kanada ausgelastet, 100 entspräche rund 444.000.
</Callout>


---
title: Woher kommen die Geräte?
chapter: 5
source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB02, TNB06, TNB07 und TNB20 · Mengen P4 und Stückkosten: eigene Planung'
---

<Columns columns="1.1fr 0.9fr" gap="3rem">
  <div class="flex flex-col gap-8">
    <SplitBar
      title="P3 (Ist)"
      total="590.379 Geräte verkauft"
      :max="770000"
      :marker="{ value: 550000, label: 'Kapazität Werk Deutschland' }"
      :segments="[
        { label: 'Fertigung Deutschland', value: 503000 },
        { label: 'Aus dem Lager', value: 87379, tone: 'neutral' }
      ]"
    />
    <SplitBar
      title="P4 (eigene Planung)"
      total="770.000 Geräte verfügbar"
      :max="770000"
      :marker="{ value: 550000, label: 'Kapazität Werk Deutschland' }"
      :segments="[
        { label: 'Werk Deutschland', value: 550000 },
        { label: 'Fertigungskooperation 2 Südamerika', value: 220000 }
      ]"
    />
  </div>

  <div class="flex flex-col gap-4">
    <SectionTitle>Ab P5: eigenes Werk in Kanada</SectionTitle>
    <SubText>62&nbsp;Mio.&nbsp;€ Investition, 300.000 Geräte Kapazität, 10&nbsp;Mio.&nbsp;€ Fixkosten je Periode. Beauftragt in P4.</SubText>
    <BarChart
      title="Fixkosten und Abschreibung je Gerät [€]"
      label-width="8.4rem"
      :items="[
        { label: '170.000 Geräte', value: 80.88 },
        { label: '250.000 Geräte', value: 55.0 },
        { label: '300.000 Geräte', value: 45.83, highlight: true }
      ]"
    />
  </div>
</Columns>

<Callout title="P4 mit der Kooperation überbrücken, ab P5 das eigene Werk schnell auslasten" class="mt-auto">
  Ohne Zukauf hätten wir in P4 weniger Geräte als in P3 verkauft. Kanada lohnt sich erst nahe der Vollauslastung.
</Callout>


---
title: Wie finanzieren wir das Wachstum?
chapter: 5
source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB01, TNB02, TNB04, TNB16 und TNB18 · Kreditrahmen und Anlaufkosten: eigene Planung'
---

<Columns columns="0.95fr 1.05fr" gap="3rem">
  <BarChart
    title="Konzern P3: Rendite und Kapitalkosten [%]"
    size="lg"
    unit="%"
    label-width="9rem"
    :items="[
      { label: 'Rendite (ROCE)', value: 20.47, highlight: true },
      { label: 'Hürde: WACC', value: 7.98 },
      { label: 'Kreditzins P4', value: 3.25 }
    ]"
  />

  <NumberedList title="Warum wir Fremdkapital aufnehmen">
    <li>
      <b>Das Geschäft verdient mehr, als das Kapital kostet</b>
      <SubText>20,47&nbsp;% Rendite gegen 7,98&nbsp;% Kapitalkosten und 3,25&nbsp;% Kreditzins. Das hebt die Eigenkapitalrendite (Leverage-Effekt).</SubText>
    </li>
    <li>
      <b>Die Kasse reicht nicht für das Werk</b>
      <SubText>62&nbsp;Mio.&nbsp;€ werden bei Eröffnung in P5 fällig, Kasse Ende P3: 37,92&nbsp;Mio.&nbsp;€. Geplant sind rund 25–30&nbsp;Mio.&nbsp;€ Kredit.</SubText>
    </li>
    <li>
      <b>Wir haben Spielraum</b>
      <SubText>EK-Quote 69,4&nbsp;%, Rating A, die niedrigsten Schulden der Branche.</SubText>
    </li>
  </NumberedList>
</Columns>

<Callout title="Risiko: Die 20,47 % verdient Europa, nicht Nordamerika" class="mt-auto">
  Nordamerika liegt bei −9,85&nbsp;Mio.&nbsp;€, Kanada ist im Anlauf teurer als ein Partner. Ab P5 fallen rund 14,7&nbsp;Mio.&nbsp;€ Werkfixkosten und Zinsen je Periode an, auch wenn der Absatz ausbleibt.
</Callout>


---
layout: closing
---

---
title: Anhang A1 – Ergebnis im Branchenvergleich P3
subtitle: Geschäftsberichte der Branche (TNB16)
chapter: 6
source: 'TOPSIM-Sammelberichte P1–P3, Unternehmen 1, TNB16 (Geschäftsberichte der Branche)'
---

<Table
  :headers="['Ergebnis [Mio. €]', 'U1', 'U2', 'U3', 'U4', 'U5']"
  :rows="[
      ['Umsatz', '306,25', '371,23', '358,60', '405,72', '361,34'],
      ['Betriebsergebnis', '39,49', '37,48', '36,44', '44,25', '37,68'],
      ['EBIT-Marge [%]', '12,90', '10,10', '10,16', '10,91', '10,43'],
      ['Periodenüberschuss', '24,37', '22,32', '21,30', '26,54', '21,62'],
      ['Überschuss P1–P3', '48,61', '68,10', '82,04', '86,57', '93,38'],
      ['Umsatzrendite [%]', '7,96', '6,01', '5,94', '6,54', '5,98']
    ]"
  :columnWidths="['30%', '14%', '14%', '14%', '14%', '14%']"
  :highlight-col="1"
  size="md"
  row-padding="0.6rem"
/>

<p class="chart-note">Überschuss P1–P3 kumuliert und Umsatzrendite U2–U5 selbst berechnet.</p>

---
title: Anhang A2 – Bilanz im Branchenvergleich P3
subtitle: Geschäftsberichte der Branche (TNB16)
chapter: 6
source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB16 (Geschäftsberichte der Branche)'
---

<Table
  :headers="['Bilanz [Mio. €]', 'U1', 'U2', 'U3', 'U4', 'U5']"
  :rows="[
      ['Anlagevermögen', '60,20', '114,20', '110,80', '66,70', '132,10'],
      ['Fertige Erzeugnisse', '0,00', '13,36', '23,29', '57,95', '33,77'],
      ['Kassenbestand', '37,92', '8,82', '12,02', '1,00', '2,64'],
      ['Verbindlichkeiten', '50,00', '85,00', '85,00', '68,27', '105,00'],
      ['Aktienkurs [€]', '457,34', '472,91', '423,39', '452,48', '407,93'],
      ['F&amp;E-Quote [%]', '10,22', '16,24', '8,89', '10,98', '8,43']
    ]"
  :columnWidths="['30%', '14%', '14%', '14%', '14%', '14%']"
  :highlight-col="1"
  size="md"
  row-padding="0.6rem"
/>

<p class="chart-note">F&amp;E-Quote = F&amp;E-Aufwand in % vom Umsatz.</p>

---
title: Anhang B – Kennzahlen und Cashflow
subtitle: Wertorientierte Kennzahlen im Vergleich P2–P3 (TNB17, TNB18)
chapter: 6
source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB17 und TNB18'
---

<Columns columns="1fr 1fr" gap="3rem">
  <Table
    :headers="['Kennzahl', 'P2', 'P3']"
    :rows="[
      ['Eigenkapitalrendite [%]', '16,85', '27,40'],
      ['NOPAT [Mio. €]', '15,12', '25,67'],
      ['WACC [%]', '7,68', '7,98'],
      ['Net Capital Employed [Mio. €]', '133,95', '125,40'],
      ['ROCE [%]', '11,29', '20,47'],
      ['EVA [Mio. €]', '4,83', '15,66'],
      ['CFROI [%]', '16,25', '25,77'],
      ['Market Value Added [Mio. €]', '207,48', '218,25']
    ]"
    :columnWidths="['56%', '22%', '22%']"
    :highlight-col="2"
    size="md"
  />

  <Table
    :headers="['Cashflow P3 [Mio. €]', '']"
    :rows="[
      ['Periodenüberschuss', '24,37'],
      ['+ Abschreibungen', '7,95'],
      ['− Aufbau Materialvorräte', '−3,95'],
      ['+ Abbau fertige Erzeugnisse', '21,07'],
      ['− Aufbau Forderungen', '−16,51'],
      ['= Operativer Cashflow', '32,93'],
      ['− Dividende (aus P2)', '−6,91'],
      ['= Veränderung Kasse', '26,02']
    ]"
    :columnWidths="['72%', '28%']"
    :emphasis="[5, 7]"
    size="md"
  />
</Columns>

<p class="chart-note">Keine Investitionen in P3: Free Cashflow = operativer Cashflow.</p>

---
title: Anhang C – Quellen
subtitle: Quellenverzeichnis
chapter: 6
---

<CitationTable
  :citations="[
    { id: '1', text: 'TOPSIM GmbH (2026): Mastering Global Expansion, Sammelbericht Periode 3, Unternehmen 1, Version 8.1.' },
    { id: '2', text: 'TOPSIM GmbH (2026): Mastering Global Expansion, Sammelberichte Periode 0, 1 und 2, Unternehmen 1, Version 8.1.' },
    { id: '3', text: 'Schreiber, Martin (2026): Planspiel TOPSIM Mastering Global Expansion – Einführung, Unternehmensführung, WiSe 2026/27, FH Münster.' }
  ]"
  idWidth="10%"
/>
