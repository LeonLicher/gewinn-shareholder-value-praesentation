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
subtitle: Unternehmenswert durch profitables Wachstum steigern
chapter: 1
---

<Columns columns="0.85fr 1.15fr" gap="1.75rem">
  <NumberedList title="Zielsystem" size="sm">
    <li>
      <b>Oberziel: Unternehmenswert</b>
      <SubText>Aktienkurs und kumulierten Jahresüberschuss steigern</SubText>
    </li>
    <li>
      <b>Profitables Wachstum</b>
      <SubText>Absatz in neuen Märkten aufbauen, ohne Europa zu schwächen</SubText>
    </li>
    <li>
      <b>Kosteneffizienz</b>
      <SubText>Werk Deutschland auslasten, Herstellkosten je Stück senken</SubText>
    </li>
    <li>
      <b>Finanzielle Stabilität</b>
      <SubText>Kein Überziehungskredit, kein Lagerüberhang, gutes Rating</SubText>
    </li>
  </NumberedList>

  <Table
    :headers="['Messgröße', 'P0', 'P3', 'Entwicklung']"
    :rows="[
      ['Aktienkurs [€]', '342,53', '<b>457,34</b>', '+33,5 %'],
      ['Periodenüberschuss [Mio. €]', '20,86', '<b>24,37</b>', 'kum. P1–P3: 48,61'],
      ['Absatz [Stück]', '412.506', '<b>590.379</b>', '+43,1 %'],
      ['Herstellkosten [€/Stück]', '246,75', '<b>226,50</b>', '−8,2 %'],
      ['Auslastung Werk [%]', '77,27', '<b>91,45</b>', '+14,2 Pp.'],
      ['Überziehungskredit [Mio. €]', '0,00', '<b>0,00</b>', 'Kasse 37,92'],
      ['Rating', 'BBB', '<b>A</b>', 'Zins −0,25 Pp.']
    ]"
    :columnWidths="['40%', '17%', '17%', '26%']"
    accent="blue"
    size="md"
  />
</Columns>

<!--
Sprecher: Leon Licher · ca. 2 Min.

Die Ziele wurden zu Spielbeginn nicht formal festgelegt und sind rückblickend aus unserem Handeln und den Bewertungskriterien des Planspiels abgeleitet. Falls der Aufsichtsrat fragt, offen so sagen.

Zusammenhang: Wachstum über neue Märkte bringt Absatz, der Absatz lastet das Werk aus und senkt die Stückkosten, das steigert das Ergebnis und damit den Unternehmenswert. Finanzielle Stabilität ist die Nebenbedingung: Expansion ohne Überziehungskredit.

Messgrößen orientieren sich an den Bewertungskriterien des Planspiels: kumulierter Jahresüberschuss, Aktienkurs, Absatz/Marktanteil, Herstellkosten/Auslastung, Planungsqualität (Überziehung, Lager).

Quelle: Sammelberichte P0 und P3, TNB01.
-->

---
layout: chapter-intro
title: Kapitel 2 – Strategien
chapter: 2
---

---
title: Produktentwicklung P1–P3
subtitle: Produktentwicklung P1–P3 und Investitionen in Technologie und Ökologie
chapter: 2
section: Produkt und Europa
---

<Columns columns="1.05fr 0.95fr" gap="1.75rem">
  <div class="flex flex-col gap-3">
    <Table
      :headers="['Periode', 'Technologie', 'Ökologie', 'Fixe F&amp;E-Kosten']"
      :rows="[
        ['P0 (Start)', '1', '1', '–'],
        ['P1', '<b>3</b> (+2)', '<b>3</b> (+2)', '32,80 Mio. €'],
        ['P2', '<b>4</b> (+1)', '3', '11,10 Mio. €'],
        ['P3', '4', '3', '0,00 Mio. €']
      ]"
      :columnWidths="['25%', '23%', '23%', '29%']"
      accent="blue"
      size="md"
    />
    <Table
      :headers="['Stand P3', 'U1 (wir)', 'U2', 'Restmarkt EU', 'Restmarkt NA']"
      :rows="[['Technologie/Ökologie', '<b>4/3</b>', '5/4', 'Ø 4/4', 'Ø 5/3']]"
      :columnWidths="['32%', '17%', '17%', '17%', '17%']"
      accent="gray"
      size="sm"
    />
  </div>

  <BulletedList title="Strategie">
    <li>
      <b>Großer Sprung in P1</b><Footnote text="TOPSIM-Sammelberichte P1–P3, Unternehmen 1, TNB10, TNB16, TNB19 und TNB2 (Marktforschung)." />
      <SubText>Europas Kunden gewichten Technologie und Ökologie hoch. Die Fixkosten drückten den Überschuss auf 10,42 Mio. € (Plan: 15,00).</SubText>
    </li>
    <li>
      <b>Technologie 4 für Nordamerika</b>
      <SubText>Dort zählt Technologie am meisten – Upgrade zum Markteintritt in P2</SubText>
    </li>
    <li>
      <b>Pause in P3</b>
      <SubText>Keine Fixkosten; nur variable Kosten von 53 €/Stück</SubText>
    </li>
    <li>
      <b>U2 zieht vorbei</b>
      <SubText>In P2 gleichauf (4/3), in P3 bei 5/4</SubText>
    </li>
  </BulletedList>
</Columns>

<!--
Sprecher: Leon Licher · ca. 1,5 Min.

- Upgrades laut Entscheidungsprotokollen (TNB19): P1 Technologie +2, Ökologie +2; P2 Technologie +1; P3 keine.
- Fixe Forschungskosten (TNB10): P1 19,20 (Technologie) + 13,60 (Ökologie) = 32,80 Mio. €; P2 11,10 Mio. €; P3 0.
- Variable Kosten P3: 35 €/Stück (Technologie 4) + 18 €/Stück (Ökologie 3) = 53 €/Stück, in Summe 31,29 Mio. €.
- Kundenpräferenzen: Europa Technologie hoch, Ökologie hoch; Nordamerika Technologie hoch, Ökologie mittel; Südamerika Technologie mittel, Ökologie niedrig.
- Restmarkt Europa: P0 Ø 1/2 → P3 Ø 4/4. Der Markt zieht technisch nach.
-->

---
title: Europa als Heimatmarkt
subtitle: Europa als wichtigste Ertragsquelle bei sinkendem Absatz
chapter: 2
section: Produkt und Europa
---

<div class="grid grid-cols-4 gap-3">
  <KpiTile label="Absatz P3" value="391.134" unit="Stück" note="P1: 424.593 (−7,9 %)" tone="negative" />
  <KpiTile label="Marktanteil" value="16,3" unit="%" note="P1: 17,8 %" tone="negative" />
  <KpiTile label="Competitiveness-Index" value="96" note="U2: 32 · U4: 17 · Restmarkt Ø 90" />
  <KpiTile label="Regionsergebnis" value="+49,17" unit="Mio. €" note="P2: 38,06 · P1: 18,03" />
</div>

<Columns columns="1fr 1fr" gap="1.75rem">
  <BarChart
    title="Absatz Europa [Stück] und Preis"
    :decimals="0"
    label-width="4.5rem"
    :items="[
      { label: 'P0', sub: '510 €', value: 412506 },
      { label: 'P1', sub: '520 €', value: 424593 },
      { label: 'P2', sub: '532 €', value: 400261 },
      { label: 'P3', sub: '525 €', value: 391134, highlight: true }
    ]"
  />

  <Table
    :headers="['Europa P3', 'U1 (wir)', 'U2', 'U4', 'Restmarkt Ø']"
    :rows="[
      ['Preis [€]', '<b>525</b>', '530', '483', '515'],
      ['Werbung [Mio. €]', '<b>6,70</b>', '4,00', '0,90', '6,80'],
      ['Vertriebspersonal', '<b>130</b>', '55', '0', '128'],
      ['Technologie/Ökologie', '<b>4/3</b>', '5/4', '2/2', '4/4'],
      ['Absatz [Stück]', '<b>391.134</b>', '150.662', '66.440', '–']
    ]"
    :columnWidths="['32%', '17%', '17%', '17%', '17%']"
    accent="blue"
    size="sm"
  />
</Columns>

<!--
Sprecher: Leon Licher · ca. 1,5 Min.

- Strategie: Premiumanbieter im Heimatmarkt. Preis über dem Restmarkt (P3: 525 € vs. Ø 515 €), starker eigener Vertrieb (130 Personen), Werbung auf Marktniveau. Europa ist zugleich die Produktionsbasis für alle Märkte.
- Verlauf (TNB01/TNB03 P0–P3): Absatz 412.506 → 424.593 → 400.261 → 391.134; Marktanteil 17,6 → 17,8 → 16,6 → 16,3 %.
- Gründe für den Rückgang: Preiserhöhung auf 532 € in P2 (in P3 wieder auf 525 € gesenkt). Ab P2 neue Wettbewerber: U2 und U4 sind in Europa eingestiegen (8 statt 6 aktive Unternehmen). Der Restmarkt hat technisch aufgeholt (Ø 4/4). Das Marktvolumen sinkt seit P2 (1.283 → 1.258 Mio. €).
- Gleichzeitig steigt das Regionsergebnis kräftig (18,03 → 38,06 → 49,17 Mio. €), weil die F&E-Fixkosten wegfallen und die Herstellkosten sinken.
- Competitiveness-Index 96: Image 92, Marktwissen 100, keine Marktbarrieren.
Quelle: Sammelberichte P0–P3, TNB01, TNB03, TNB2 (Marktforschung Europa).
-->

---
title: Nordamerika – Markteintritt in P2
subtitle: Nordamerika – Markteintritt mit eigenem Vertrieb in P2
chapter: 2
section: Nordamerika
---

<div class="grid grid-cols-4 gap-3">
  <KpiTile label="Geliefert" value="68.000" unit="Stück" note="Plan-Absatz: 65.000" />
  <KpiTile label="Verkauft" value="20.261" unit="Stück" note="Marktanteil 0,9 %" tone="negative" />
  <KpiTile label="Competitiveness-Index" value="3" note="U2: 96" tone="negative" />
  <KpiTile label="Regionsergebnis" value="−14,80" unit="Mio. €" note="Europa P2: +38,06" tone="negative" />
</div>

<Columns columns="1fr 1fr" gap="2rem">
  <BulletedList title="Warum Nordamerika – und wie?">
    <li>
      <b>Großer Markt, passende Kunden</b><Footnote text="TOPSIM-Sammelbericht P2, Unternehmen 1, TNB01, TNB03, TNB04, TNB06, TNB19 und TNB2 (Marktforschung Nordamerika)." />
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
    <li>
      <b>47.739 Stück blieben auf Lager</b>
    </li>
  </BulletedList>
</Columns>

<!--
Sprecher: Mathis Arends · ca. 1,5 Min.

- Kundenpräferenzen Nordamerika: Technologie hoch, Werbung hoch, Ökologie mittel, Preis niedrig, Vertrieb niedrig.
- Marktvolumen P2: 1.165,17 Mio. € (Europa P2: 1.282,99 Mio. €). Restmarkt-Preis Ø 522 €.
- Kosten P2 (TNB04): eigener Vertrieb 7,50 Mio. € (inkl. Eröffnung), Werbung 4,00, Marktforschung 2,50, Vertriebspersonal 2,10 Mio. €.
- Competitiveness-Index 3 = (Image 43 × 0,5 + Marktwissen 24 × 0,5) − 30 Barrieren. U2: Image 94, Marktwissen 97, keine Barrieren → 96.
- Lager (TNB06): 68.000 Stück geliefert, 20.261 verkauft, 47.739 Stück Endbestand in Nordamerika.
- Lehre: Der Competitiveness-Index bestimmt den Absatz. Ohne Marktwissen und mit Barrieren hilft das gute Produkt wenig.
-->

---
title: Nordamerika – Anpassung in P3
subtitle: Nordamerika – Anpassung an Kundenpräferenzen und Wettbewerb in P3
chapter: 2
section: Nordamerika
---

<Columns columns="1.15fr 0.85fr" gap="1.75rem">
  <div class="flex flex-col gap-3">
    <Table
      :headers="['Nordamerika', 'U1 P2', 'U1 P3', 'U2 P3']"
      :rows="[
        ['Preis [€]', '530', '<b>530</b>', '536'],
        ['Werbung [Mio. €]', '4,00', '<b>5,00</b>', '11,00'],
        ['Projekte [Mio. €]', '–', '<b>12,50</b>', '–'],
        ['Image / Marktwissen', '43 / 24', '<b>58 / 35</b>', '95 / 100'],
        ['Marktbarrieren', '−30', '<b>−25</b>', '0'],
        ['Competitiveness-Index', '3', '<b>21</b>', '98'],
        ['Absatz [Stück]', '20.261', '<b>94.871</b>', '445.210'],
        ['Regionsergebnis [Mio. €]', '−14,80', '<b>−9,85</b>', '–']
      ]"
      :columnWidths="['40%', '20%', '20%', '20%']"
      accent="blue"
      size="sm"
    />
    <SubText>Kundenpräferenzen: Technologie <b>hoch</b> · Werbung <b>hoch</b> · Ökologie mittel · Preis niedrig · Vertrieb niedrig</SubText>
  </div>

  <BulletedList title="Unsere Anpassungen in P3">
    <li>
      <b>Index gezielt aufbauen</b><Footnote text="TOPSIM-Sammelberichte P2 und P3, Unternehmen 1, TNB2 (Marktforschung Nordamerika), TNB03, TNB11 und TNB19." />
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

<!--
Sprecher: Mathis Arends · ca. 1,5 Min.

- Projekte (TNB11, alle seit P3 aktiv): Studie Haushaltsgroßgeräte 3,5 Mio. €, Kooperation mit Waschmittelhersteller 5 Mio. €, begleiteter Markteinstieg 4 Mio. €.
- Der Preis blieb bei 530 € knapp unter U2 (536 €), weil Preis hier wenig zählt.
- U2 hat Nordamerika als Heimatmarkt und hat in P3 auf Technologie 5 / Ökologie 4 aufgerüstet. In P2 lagen wir mit 4/3 noch gleichauf.
- Kritisch: Werbung (5 vs. 11 Mio. €) und Vertriebspersonal (25 vs. 130) liegen weit unter U2. Der Index bleibt mit 21 niedrig.
- Absatz: 94.871 / 20.261 = Faktor 4,7. Davon stammten 47.739 Stück aus dem Lager von P2.
-->

---
title: Südamerika – Markteintritt in P3
subtitle: Südamerika – Markteintritt über einen Vertriebspartner in P3
chapter: 2
section: Südamerika und Versorgung
---

<div class="grid grid-cols-4 gap-3">
  <KpiTile label="Absatz P3" value="104.374" unit="Stück" note="Plan: 80.000" />
  <KpiTile label="Potenzieller Absatz" value="115.548" unit="Stück" note="11.174 Stück nicht lieferbar" tone="negative" />
  <KpiTile label="Marktanteil" value="4,9" unit="%" note="U3: 19,2 % · U5: 8,4 %" />
  <KpiTile label="Regionsergebnis" value="+0,17" unit="Mio. €" note="bereits im Eintrittsjahr positiv" />
</div>

<Columns columns="1fr 1fr" gap="1.75rem">
  <BulletedList title="Warum ein Vertriebspartner?">
    <li>
      <b>Vertrieb ist kaufentscheidend</b><Footnote text="TOPSIM-Sammelbericht P3, Unternehmen 1, TNB01, TNB03, TNB04 und TNB2 (Marktforschung Südamerika)." />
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
      ['Vertriebsform', '<b>Kooperation</b>', 'eigener', 'eigener'],
      ['Technologie/Ökologie', '<b>4/3</b>', '3/2', '2/2'],
      ['Competitiveness-Index', '<b>26</b>', '90', '34'],
      ['Absatz [Stück]', '<b>104.374</b>', '405.416', '176.399']
    ]"
    :columnWidths="['40%', '22%', '19%', '19%']"
    accent="blue"
    size="sm"
  />
</Columns>

<!--
Sprecher: Daniel Fischer · ca. 1,5 Min.

- Kundenpräferenzen Südamerika: Vertrieb hoch, Preis mittel, Werbung mittel, Technologie mittel, Ökologie niedrig.
- Kooperation Alternative 1 (TNB19: „Kooperation 1"); Kooperationen laufen zwei Perioden. Kosten der Kooperation in P3: 5,30 Mio. € (TNB04).
- Marktforschung Bericht 3 kostet in Südamerika 5,0 Mio. € – das ist der teuerste Bericht aller Regionen.
- Wir haben technisch den Vorsprung (4/3 gegenüber 3/2 bei U3), aber Image (47) und Marktwissen (55) sind noch niedrig, die Barrieren liegen bei −25.
- Spaltenzuordnung U3/U4/U5 aus der Marktforschung am PDF gegenprüfen.
-->

---
title: Versorgung der Auslandsmärkte
subtitle: Versorgung der Auslandsmärkte aus dem Werk in Deutschland
chapter: 2
section: Südamerika und Versorgung
---

<Columns columns="1.45fr 0.55fr" gap="1.5rem">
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

  <div class="flex flex-col gap-3">
    <KpiTile label="Endbestand P3" value="0" unit="Stück" note="Lagerwert 21,07 → 0 Mio. €" />
    <KpiTile label="Herstellkosten" value="226,50" unit="€/Stück" note="Bestandswert P2: 241,12 €" />
    <KpiTile label="Auslastung Werk" value="91,5" unit="%" note="Personal: 94,2 %" />
  </div>
</Columns>

<!--
Sprecher: Daniel Fischer · ca. 1,5 Min.

- Kein Auslandswerk: Wir sparen Investitionen (Werk USA laut Marktforschung 98,5 Mio. €, Kanada 62,0 Mio. €) und halten das Anlagevermögen niedrig (60,2 Mio. € – niedrigster Wert der Branche).
- Transportkosten von Europa: 17 €/Stück nach Nordamerika, 21 €/Stück nach Südamerika (TNB20). Transport & Zoll gesamt: 8,50 Mio. €.
- Lagerhistorie (TNB06): Endbestand P0 12.494 → P1 47.901 → P2 87.379 (39.640 Europa, 47.739 Nordamerika) → P3 0. In P1/P2 wurde je 460.000 Stück produziert, aber weniger verkauft. P3 hat den Überhang vollständig abgebaut.
- Planung: Die automatische Umverteilung hat zusätzlich 24.245 Stück aus Europa in die Auslandsmärkte geschoben (Priorität Europa 1, Nordamerika 2, Südamerika 3). In Südamerika fehlten trotzdem 11.174 Stück → die Nachfrage war höher als geplant.
- Fertigung: 630 Mitarbeitende; Produktivität 848 Stück je Mitarbeitenden (TNB07). Maschinenkapazität 550.000 Stück.
-->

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

<Columns columns="1.05fr 0.95fr" gap="1.75rem">
  <div class="flex flex-col gap-4">
    <BarChart
      title="Regionsergebnis P3 [Mio. €]"
      :signed="true"
      label-width="6.5rem"
      :items="[
        { label: 'Europa', value: 49.17 },
        { label: 'Nordamerika', value: -9.85 },
        { label: 'Südamerika', value: 0.17 }
      ]"
    />
    <Table
      :headers="['P3', 'Europa', 'N.-Amerika', 'S.-Amerika']"
      :rows="[
        ['Absatz [Stück]', '391.134', '94.871', '104.374'],
        ['Plan [Stück]', '405.000', '75.000', '80.000'],
        ['Umsatz [Mio. €]', '205,35', '50,28', '50,62'],
        ['Marktanteil [%]', '16,32', '4,42', '4,93']
      ]"
      :columnWidths="['31%', '23%', '23%', '23%']"
      accent="gray"
      size="sm"
    />
  </div>

  <div class="flex flex-col gap-3">
    <Table
      :headers="['Nordamerika [Mio. €]', 'P3']"
      :rows="[
        ['Umsatz', '50,28'],
        ['− Umsatzkosten', '−22,17'],
        ['− Vertrieb, Werbung, Marktforschung', '−13,37'],
        ['− <b>Projekte</b>', '<b>−12,50</b>'],
        ['− Transport', '−1,89'],
        ['− F&amp;E und Gemeinkosten (anteilig)', '−10,20'],
        ['<b>= Regionsergebnis</b>', '<b>−9,85</b>']
      ]"
      :columnWidths="['72%', '28%']"
      accent="blue"
      size="sm"
    />
    <ExampleBox title="Ohne Projekte">
      Nordamerika läge bei rund <b>+2,65 Mio. €</b>. Gegenüber P2 (−14,80 Mio. €) ist der Verlust bereits um 4,95 Mio. € kleiner.
    </ExampleBox>
  </div>
</Columns>

<!--
Sprecher: Daniel Fischer · ca. 2 Min.

- Summe der Regionsergebnisse = Betriebsergebnis 39,49 Mio. € (globale Kosten wie F&E, Verwaltung und Logistik sind auf die Regionen umgelegt).
- Nordamerika im Detail (TNB04): Vertriebspersonal 1,87 + eigener Vertrieb 4,00 + Werbung 5,00 + Marktforschung 2,50 = 13,37; variable F&E 5,03 + Gemeinkosten 5,17 = 10,20.
- Südamerika: Kosten der Kooperation 5,30 Mio. €, Marktforschung 5,00 Mio. € → trotzdem knapp positiv.
- Alle drei Regionen haben den geplanten Absatz übertroffen bzw. (Europa) knapp verfehlt.
Quelle: Sammelbericht P3, TNB03, TNB04, TNB19.
-->

---
title: Konzernergebnis P3
subtitle: Konzernergebnis P3 – Überschuss über Plan und Aktienkurs auf Platz 2
chapter: 3
---

<div class="grid grid-cols-4 gap-3">
  <KpiTile label="Periodenüberschuss" value="24,37" unit="Mio. €" note="Plan: 17,00 Mio. € (+43 %)" />
  <KpiTile label="Umsatzrendite" value="7,96" unit="%" note="Branche: 5,9–6,5 % · Platz 1" />
  <KpiTile label="Aktienkurs" value="457,34" unit="€" note="P0: 342,53 € · Platz 2" />
  <KpiTile label="Free Cashflow" value="32,93" unit="Mio. €" note="Kasse: 37,92 Mio. €" />
</div>

<Columns columns="1fr 1fr" gap="1.75rem">
  <BarChart
    title="Aktienkurs P3 im Branchenvergleich [€]"
    label-width="3.5rem"
    :items="[
      { label: 'U1', value: 457.34, highlight: true },
      { label: 'U2', value: 472.91 },
      { label: 'U3', value: 423.39 },
      { label: 'U4', value: 452.48 },
      { label: 'U5', value: 407.93 }
    ]"
  />

  <Table
    :headers="['U1', 'P0', 'P1', 'P2', 'P3']"
    :rows="[
      ['Umsatz [Mio. €]', '210,38', '220,79', '223,68', '<b>306,25</b>'],
      ['Überschuss [Mio. €]', '20,86', '10,42', '13,82', '<b>24,37</b>'],
      ['Plan [Mio. €]', '–', '15,00', '20,00', '<b>17,00</b>'],
      ['Umsatzrendite [%]', '9,92', '4,72', '6,18', '<b>7,96</b>'],
      ['Aktienkurs [€]', '342,53', '398,95', '418,40', '<b>457,34</b>'],
      ['Rang Aktienkurs (von 5)', '–', '5', '5', '<b>2</b>']
    ]"
    :columnWidths="['32%', '17%', '17%', '17%', '17%']"
    accent="blue"
    size="sm"
  />
</Columns>

<!--
Sprecher: Matteo Krandick · ca. 2 Min.

- Umsatz +37 % gegenüber P2 (223,68 → 306,25) durch die zwei Auslandsmärkte.
- Branchenvergleich P3 (TNB16): Überschuss U4 26,54 (Platz 1), U1 24,37 (Platz 2). EBIT-Marge U1 12,90 % = Platz 1. Umsatz U1 306,25 = Platz 5 → wir verdienen pro Euro Umsatz am meisten.
- Bilanz: kein Überziehungskredit, nur der langfristige Kredit (50 Mio. €), Rating von BBB auf A verbessert (Zinsen −0,25 Pp. in P4).
- Wertorientiert: EVA 15,66 Mio. € (Vorperiode 4,83), ROCE 20,47 %, WACC 7,98 % (TNB18).
- P1 und P2: Plan verfehlt (10,42 statt 15,00 bzw. 13,82 statt 20,00 Mio. €), Aktienkurs und Überschuss jeweils auf Platz 5 der Branche (TNB16 P1/P2). Ursachen: F&E-Fixkosten in P1 (32,80 Mio. €), Anlaufverlust Nordamerika in P2 (−14,80 Mio. €).
- Kumulierter Jahresüberschuss P1–P3: 48,61 Mio. € – kumuliert immer noch Platz 5 (U5: 93,38 Mio. €). Offen ansprechen, falls gefragt.
-->

---
layout: chapter-intro
title: Kapitel 4 – Zusammenfassung
chapter: 4
---

---
title: Was hat uns die Expansion bisher gebracht?
chapter: 4
---

<Columns columns="1fr 1fr" gap="2rem">
  <div>
    <SectionTitle>Absatz in P3 [Stück]</SectionTitle>
    <BarChart
      :decimals="0"
      label-width="6.4rem"
      :items="[
        { label: 'Europa', value: 391134 },
        { label: 'Nordamerika', value: 94871 },
        { label: 'Südamerika', value: 104374 }
      ]"
    />
  </div>
  <div>
    <SectionTitle>Regionsergebnis in P3 [Mio. €]</SectionTitle>
    <BarChart
      signed
      label-width="6.4rem"
      :items="[
        { label: 'Europa', value: 49.17 },
        { label: 'Nordamerika', value: -9.85 },
        { label: 'Südamerika', value: 0.17 }
      ]"
    />
  </div>
</Columns>

<Text title="Rund ein Drittel des Absatzes kam aus den Auslandsmärkten" class="mt-3">
  Südamerika war mit dem Vertriebspartner knapp profitabel. Nordamerika blieb im Minus.
  Europa trug weiterhin den größten Teil des Ergebnisses.
</Text>

<!--
Sprechzeit: ca. 1:00 Min.

Frage des Aufsichtsrats: Haben wir unser Ziel erreicht, profitabel zu wachsen?

- Beide Auslandsmärkte tragen inzwischen zum Absatz bei. Zusammen waren es 199.245 von 590.379 Geräten in P3. Der Einstieg über einen Vertriebspartner in Südamerika war mit +0,17 Mio. € knapp profitabel. In Nordamerika stieg der Absatz auf 94.871 Geräte, das Regionsergebnis blieb mit −9,85 Mio. € im Minus. Darin sind 12,50 Mio. € Projektkosten enthalten.
- Europa war trotz rückläufigen Absatzes seit P1 mit 49,17 Mio. € weiterhin die wichtigste Ertragsquelle. Unser Zwischenfazit: Die Expansion hat neue Nachfrage erschlossen. Der Ergebnisbeitrag der beiden Auslandsmärkte war in Summe noch negativ.
- Übergang: „Was hätten wir bei den beiden Markteintritten anders planen können?“
- Quellen: Sammelbericht P3, TNB01, TNB03, TNB04 und TNB11. Der Absatzanteil ist aus den regionalen Absatzmengen berechnet.
-->

---
title: Was hätten wir anders planen müssen?
chapter: 4
---

<Columns columns="1.15fr 1fr" gap="2rem">
  <div class="flex flex-col gap-5">
    <div>
      <SectionTitle>Nordamerika beim Einstieg in P2</SectionTitle>
      <BarChart
        :max="120000"
        :decimals="0"
        unit="Stück"
        label-width="5rem"
        :items="[
          { label: 'Plan', value: 65000 },
          { label: 'Absatz', value: 20261, highlight: true }
        ]"
      />
    </div>
    <div>
      <SectionTitle>Südamerika beim Einstieg in P3</SectionTitle>
      <BarChart
        :max="120000"
        :decimals="0"
        unit="Stück"
        label-width="5rem"
        :items="[
          { label: 'Potenzial', value: 115548 },
          { label: 'Absatz', value: 104374, highlight: true }
        ]"
      />
    </div>
  </div>
  <BulletedList title="Wo die Planung danebenlag">
    <li>
      <b>Nachfrage in Nordamerika überschätzt</b>
      <SubText>Wenig Marktwissen, hohe Eintrittsbarrieren und Anlaufkosten für den eigenen Vertrieb. 47.739 Geräte blieben im Lager.</SubText>
    </li>
    <li>
      <b>Zu wenig Ware für Südamerika</b>
      <SubText>Die Vertriebskooperation erschloss den Markt. Für 11.174 weitere Geräte fehlte die Ware.</SubText>
    </li>
  </BulletedList>
</Columns>

<Text title="Lehre für P4" class="mt-3">
  Nachfrage, Liefermenge und Vertriebsaufwand je Markt gemeinsam planen.
</Text>

<!--
Sprechzeit: ca. 1:10 Min.

Frage des Aufsichtsrats: Wo lag unser Fehler?

- Nordamerika P2: 65.000 Geräte geplant, 68.000 geliefert, 20.261 verkauft. Bei wenig Marktwissen und Marktbarrieren von −30 hätten wir den erreichbaren Absatz vorsichtiger einschätzen und Liefermenge und Vertriebsaufwand daran ausrichten müssen. Der eigene Vertrieb, Werbung und Marktforschung kosteten bereits Geld. Der Regionalverlust von 14,80 Mio. € entspricht rund 730 € je verkauftem Gerät, einschließlich Anlaufkosten und umgelegter Gemeinkosten.
- Südamerika P3: Mit dem Vertriebspartner erreichten wir 104.374 Verkäufe. Das Potenzial laut Marktforschung lag bei 115.548 Geräten. Die Differenz von 11.174 zeigt, dass wir bei der Lieferplanung auch einen stärkeren Nachfragefall brauchen.
- Übergang: „In Nordamerika hatten wir beim Einstieg zu viel Ware, in Südamerika in P3 zu wenig. Deshalb leiten wir die Liefermengen künftig vom erwarteten Absatz ab.“
- Quellen: Sammelbericht P2, TNB03, TNB04, TNB06 und TNB19. Sammelbericht P3, TNB02, TNB03 und TNB06.
-->

---
layout: chapter-intro
title: Kapitel 5 – Ausblick
chapter: 5
---

---
title: Wie planen wir P4?
chapter: 5
---

<Columns columns="1.1fr 1fr" gap="2rem">
  <NumberedList title="Von der Nachfrage zur Liefermenge">
    <li>
      <b>Absatz je Region in Szenarien schätzen</b>
      <SubText>Aus vorsichtiger, mittlerer und hoher Nachfrage die Liefermengen ableiten.</SubText>
    </li>
    <li>
      <b>Europas Versorgung sichern</b>
      <SubText>Liefermenge für unseren wichtigsten Ertragsmarkt zuerst einplanen.</SubText>
    </li>
    <li>
      <b>Zusätzliche Geräte nach Deckungsbeitrag verteilen</b>
      <SubText>Je Stück Erlös abzüglich variabler Kosten, Fracht und gegebenenfalls Provision vergleichen.</SubText>
    </li>
  </NumberedList>
  <div>
    <SectionTitle>Warum die Lieferplanung in P4 enger wird</SectionTitle>
    <Table
      class="supply-balance"
      :headers="['Versorgung in P3', 'Geräte']"
      :columnWidths="['73%', '27%']"
      :rows="[
        ['Laufende Fertigung', '503.000'],
        ['Aus dem Anfangslager verkauft', '+87.379'],
        ['Absatz insgesamt', '590.379']
      ]"
    />
    <div class="mt-4 grid grid-cols-2 gap-3">
      <KpiTile label="Lager am Ende von P3" value="0" unit="Geräte" />
      <KpiTile label="Werkskapazität" value="550.000" unit="Stück" note="je Periode in Deutschland" />
    </div>
  </div>
</Columns>

<style scoped>
.supply-balance :deep(tr) {
  background: transparent;
  border-bottom: 1px solid #d8e2eb;
}
.supply-balance :deep(th),
.supply-balance :deep(td) {
  border-inline: 0;
  padding: 0.4rem 0.6rem;
}
.supply-balance :deep(:is(th, td):last-child) {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
.supply-balance :deep(tbody tr:last-child) {
  background: #edf4fa;
  color: #003978;
  font-weight: 700;
  border-bottom: 0;
}
</style>

<!--
Sprechzeit: ca. 1:05 Min.

Frage des Aufsichtsrats: Was ändern wir konkret?

- Den Ausgangspunkt bildet der erwartete Absatz. Je Region prüfen wir Kundenpräferenzen, Konkurrenz und unseren Marketing-Mix und rechnen einen vorsichtigen, mittleren und hohen Fall. Daraus leiten wir ab, welche Menge wir wo bereitstellen müssen. Europas Liefermengen planen wir zuerst ein. Für zusätzliche Geräte vergleichen wir den Deckungsbeitrag je Stück nach variablen Kosten, Fracht und gegebenenfalls Provision. In Südamerika bleibt der bestehende Vertriebspartner unser Absatzkanal.
- In P3 haben uns 87.379 Geräte aus dem Anfangslager geholfen. Der Bestand ist aufgebraucht. Wenn wir den P3-Absatz halten oder steigern wollen, brauchen wir daher mehr laufende Fertigung oder Zukauf.
- Quellen: Sammelbericht P3, TNB02, TNB04, TNB06 und TNB07. Deckungsbeitrag und Szenarien sind die vorgeschlagene Planungsmethode für P4.
-->

---
title: Wie bauen wir Nordamerika weiter aus?
chapter: 5
---

<Table
  :headers="['Option', 'Vorteil', 'Worauf es ankommt']"
  :columnWidths="['26%', '32%', '42%']"
  :rows="[
    ['<b>Aus Deutschland liefern</b>', 'Vorhandenes Werk nutzen', 'Belegt Kapazität in Deutschland. In P3 kostete die Fracht 17 € je Gerät.'],
    ['<b>Vor Ort fertigen lassen</b>', 'Zusätzliche Geräte für eine Periode zukaufen', 'Einkaufspreis und Mindestabnahme müssen zur erwarteten Nachfrage passen.'],
    ['<b>Eigenes Werk bauen</b>', 'Marktbarrieren senken und Kapazität aufbauen', 'Investition, Anlauf und laufende Fixkosten müssen sich tragen.']
  ]"
/>

<Text title="Empfehlung für P4" class="mt-3">
  Lokale Fertigung gegen die Weiterbelieferung aus Deutschland rechnen und den eigenen Vertrieb beibehalten.
  Ein eigenes Werk kommt bei belastbarer Nachfrage, ausreichender Auslastung und gesicherter Finanzierung in die engere Wahl.
</Text>

<!--
Sprechzeit: ca. 1:15 Min.

Frage des Aufsichtsrats: Welche Option empfehlen wir?

- Deutschland weiter nutzen oder vor Ort fertigen lassen: Für P4 vergleichen wir bei gleichen Absatzszenarien die Kosten, die Auswirkungen auf die deutsche Kapazität und das Risiko unverkaufter Ware. Eine lokale Fertigungskooperation kann eine Periode lang zusätzliche Geräte bereitstellen. Einkaufspreis und Mindestabnahme entscheiden, ob sie sich lohnt. Der eigene Vertrieb bleibt bei beiden Optionen bestehen.
- Eigenes Werk: Lokale Produktion kann die Marktbarrieren senken, die in P3 bei −25 lagen, und unser deutsches Werk entlasten. Der Bau kommt in die engere Wahl, wenn die erwartete Nachfrage die Anlauf- und Fixkosten trägt und die Finanzierung auch im schwächeren Szenario reicht. Bei Rückfragen: Kanada kostet laut Marktforschung 62,0 Mio. € bei 300.000 Geräten Maschinenkapazität, USA 98,5 Mio. € bei 390.000. Beide Optionen haben eine Periode Vorlauf.
- Quellen: Sammelbericht P3, TNB02, TNB03, TNB04, TNB07, TNB12 und TOPSIM-Teilnehmerhandbuch. Die Optionen für P4 sind Empfehlungen auf Basis des Stands P3.
-->

---
layout: closing
---

---
title: Anhang A – Branchenvergleich P3
subtitle: Geschäftsberichte der Branche (TNB16)
chapter: 6
---

<Table
  :headers="['P3', 'U1', 'U2', 'U3', 'U4', 'U5']"
  :rows="[
    ['Umsatz [Mio. €]', '<b>306,25</b>', '371,23', '358,60', '405,72', '361,34'],
    ['Betriebsergebnis [Mio. €]', '<b>39,49</b>', '37,48', '36,44', '44,25', '37,68'],
    ['EBIT-Marge [%]', '<b>12,90</b>', '10,10', '10,16', '10,91', '10,43'],
    ['Periodenüberschuss [Mio. €]', '<b>24,37</b>', '22,32', '21,30', '26,54', '21,62'],
    ['Überschuss kumuliert P1–P3 [Mio. €]', '<b>48,61</b>', '68,10', '82,04', '86,57', '93,38'],
    ['Umsatzrendite [%]', '<b>7,96</b>', '6,01', '5,94', '6,54', '5,98'],
    ['Aktienkurs [€]', '<b>457,34</b>', '472,91', '423,39', '452,48', '407,93'],
    ['F&amp;E-Aufwand [% vom Umsatz]', '<b>10,22</b>', '16,24', '8,89', '10,98', '8,43'],
    ['Anlagevermögen [Mio. €]', '<b>60,20</b>', '114,20', '110,80', '66,70', '132,10'],
    ['Fertige Erzeugnisse [Mio. €]', '<b>0,00</b>', '13,36', '23,29', '57,95', '33,77'],
    ['Kassenbestand [Mio. €]', '<b>37,92</b>', '8,82', '12,02', '1,00', '2,64'],
    ['Verbindlichkeiten [Mio. €]', '<b>50,00</b>', '85,00', '85,00', '68,27', '105,00']
  ]"
  :columnWidths="['35%', '13%', '13%', '13%', '13%', '13%']"
  accent="blue"
  size="sm"
/>

<div class="text-xs text-gray-500">Umsatzrendite U2–U5 und kumulierte Überschüsse selbst berechnet.<Footnote text="TOPSIM-Sammelberichte P1–P3, Unternehmen 1, TNB16 (Geschäftsberichte der Branche)." /></div>

---
title: Anhang B – Kennzahlen und Cashflow
subtitle: Wertorientierte Kennzahlen im Vergleich P2–P3 (TNB17, TNB18)
chapter: 6
---

<Columns columns="1fr 1fr" gap="1.75rem">
  <Table
    :headers="['Kennzahl', 'P2', 'P3']"
    :rows="[
      ['Eigenkapitalrendite [%]', '16,85', '<b>27,40</b>'],
      ['NOPAT [Mio. €]', '15,12', '<b>25,67</b>'],
      ['WACC [%]', '7,68', '<b>7,98</b>'],
      ['Net Capital Employed [Mio. €]', '133,95', '<b>125,40</b>'],
      ['ROCE [%]', '11,29', '<b>20,47</b>'],
      ['EVA [Mio. €]', '4,83', '<b>15,66</b>'],
      ['CFROI [%]', '16,25', '<b>25,77</b>'],
      ['Market Value Added [Mio. €]', '207,48', '<b>218,25</b>']
    ]"
    :columnWidths="['56%', '22%', '22%']"
    accent="blue"
    size="sm"
  />

  <Table
    :headers="['Cashflow P3 [Mio. €]', '']"
    :rows="[
      ['Periodenüberschuss', '24,37'],
      ['+ Abschreibungen', '7,95'],
      ['− Aufbau Materialvorräte', '−3,95'],
      ['+ Abbau fertige Erzeugnisse', '21,07'],
      ['− Aufbau Forderungen', '−16,51'],
      ['<b>= Operativer Cashflow</b>', '<b>32,93</b>'],
      ['− Dividende (aus P2)', '−6,91'],
      ['<b>= Veränderung Kasse</b>', '<b>26,02</b>']
    ]"
    :columnWidths="['72%', '28%']"
    accent="gray"
    size="sm"
  />
</Columns>

<div class="text-xs text-gray-500">Keine Investitionen in P3: Free Cashflow = operativer Cashflow.<Footnote text="TOPSIM-Sammelbericht P3, Unternehmen 1, TNB17 und TNB18." /></div>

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
