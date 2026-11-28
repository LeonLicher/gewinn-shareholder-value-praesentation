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

<Columns columns="0.85fr 1.15fr" gap="2.5rem">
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
      ['Aktienkurs [€]', '342,53', '457,34', '+33,5 %'],
      ['Periodenüberschuss [Mio. €]', '20,86', '24,37', 'kum. P1–P3: 48,61'],
      ['Absatz [Stück]', '412.506', '590.379', '+43,1 %'],
      ['Herstellkosten [€/Stück]', '246,75', '226,50', '−8,2 %'],
      ['Auslastung Werk [%]', '77,27', '91,45', '+14,2 Pp.'],
      ['Überziehungskredit [Mio. €]', '0,00', '0,00', 'Kasse 37,92'],
      ['Rating', 'BBB', 'A', 'Zins −0,25 Pp.']
    ]"
    :columnWidths="['38%', '14%', '15%', '33%']"
    :align="['left', 'right', 'right', 'left']"
    :highlight-col="2"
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
source: 'TOPSIM-Sammelberichte P1–P3, Unternehmen 1, TNB10, TNB16, TNB19 und TNB2 (Marktforschung)'
---

<Columns columns="1.12fr 0.88fr" gap="2.25rem">
  <div class="flex flex-col gap-7">
    <Table
      :headers="['Periode', 'Technologie', 'Ökologie', 'Fixe F&amp;E-Kosten']"
      :rows="[
        ['P0 (Start)', { dots: 1, text: '1' }, { dots: 1, text: '1' }, '–'],
        ['P1', { dots: 3, text: '3 <small>(+2)</small>' }, { dots: 3, text: '3 <small>(+2)</small>' }, { bar: 1, text: '32,80 Mio. €' }],
        ['P2', { dots: 4, text: '4 <small>(+1)</small>' }, { dots: 3, text: '3' }, { bar: 0.338, text: '11,10 Mio. €' }],
        ['P3', { dots: 4, text: '4' }, { dots: 3, text: '3' }, { bar: 0, text: '0,00 Mio. €' }]
      ]"
      :columnWidths="['19%', '24%', '24%', '33%']"
      align="left"
      size="md"
    />
    <Table
      :headers="['Stand P3', 'U1 (wir)', 'U2', 'Restmarkt EU', 'Restmarkt NA']"
      :rows="[['Technologie/Ökologie', '4/3', '5/4', 'Ø 4/4', 'Ø 5/3']]"
      :columnWidths="['32%', '17%', '13%', '19%', '19%']"
      :highlight-col="1"
      size="md"
    />
  </div>

  <BulletedList title="Strategie">
    <li>
      <b>Großer Sprung in P1</b>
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

<Columns columns="1.15fr 1fr" gap="3rem">
  <Columns columns="1fr 1fr" gap="1.5rem">
    <TrendChart
      type="line"
      title="Absatz [Stück] und Preis"
      :decimals="0"
      height="15rem"
      :points="[
        { label: 'P0', sub: '510 €', value: 412506 },
        { label: 'P1', sub: '520 €', value: 424593 },
        { label: 'P2', sub: '532 €', value: 400261 },
        { label: 'P3', sub: '525 €', value: 391134 }
      ]"
    />
    <TrendChart
      title="Regionsergebnis [Mio. €]"
      height="15rem"
      :points="[
        { label: 'P0', value: 34.1 },
        { label: 'P1', value: 18.03 },
        { label: 'P2', value: 38.06 },
        { label: 'P3', value: 49.17 }
      ]"
    />
  </Columns>

  <Table
    :headers="['Europa P3', 'U1 (wir)', 'U2', 'Restmarkt Ø']"
    :rows="[
      ['Preis [€]', '525', '530', '515'],
      ['Werbung [Mio. €]', '6,70', '4,00', '6,80'],
      ['Vertriebspersonal', '130', '55', '128'],
      ['Competitiveness-Index', '96', '32', '90']
    ]"
    :columnWidths="['43%', '20%', '15%', '22%']"
    :highlight-col="1"
    size="md"
    row-padding="0.9rem"
  />
</Columns>

<!--
Sprecher: Leon Licher · ca. 1,5 Min.

- Strategie: Premiumanbieter im Heimatmarkt. Preis über dem Restmarkt (P3: 525 € vs. Ø 515 €), starker eigener Vertrieb (130 Personen), Werbung auf Marktniveau. Europa ist zugleich die Produktionsbasis für alle Märkte.
- Verlauf (TNB01/TNB03 P0–P3): Absatz 412.506 → 424.593 → 400.261 → 391.134; Marktanteil 17,6 → 17,8 → 16,6 → 16,3 %.
- Gründe für den Rückgang: Preiserhöhung auf 532 € in P2 (in P3 wieder auf 525 € gesenkt). Ab P2 neue Wettbewerber: U2 und U4 sind in Europa eingestiegen (8 statt 6 aktive Unternehmen). Der Restmarkt hat technisch aufgeholt (Ø 4/4). Das Marktvolumen sinkt seit P2 (1.283 → 1.258 Mio. €).
- Gleichzeitig steigt das Regionsergebnis kräftig (18,03 → 38,06 → 49,17 Mio. €), weil die F&E-Fixkosten wegfallen und die Herstellkosten sinken.
- Competitiveness-Index 96: Image 92, Marktwissen 100, keine Marktbarrieren.
- Nicht auf der Folie: Technologie/Ökologie U1 4/3, U2 5/4, Restmarkt Ø 4/4. Absatz U2 150.662 Stück. U4 in Europa: Preis 483 €, Werbung 0,90 Mio. €, kein Vertriebspersonal, Technologie/Ökologie 2/2, Index 17, Absatz 66.440 Stück.
Quelle: Sammelberichte P0–P3, TNB01, TNB03, TNB2 (Marktforschung Europa).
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
