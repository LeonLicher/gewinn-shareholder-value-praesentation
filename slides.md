---
theme: default
highlighter: shiki
favicon: /images/favicon.png
title: Aufsichtsratssitzung Unternehmen 1
fonts:
  sans: 'Nunito Sans'
  serif: 'Nunito Sans'
  mono: 'Fira Code'
  weights: '400, 500, 600,700'
presentationInfo:
  title: 'Aufsichtsratssitzung U1'
  subtitle: 'Ziele, Strategien und Ergebnisse bis Periode 3'
  semester: 'WiSe 2026/27 · Unternehmensführung · Unternehmen 1'
  authors:
    - name: 'Mathis Arends'
    - name: 'Leon Licher'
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
---
layout: cover

---
layout: team
title: Vorstellung
---

---
title: Agenda
subtitle: Aufsichtsratssitzung Unternehmen 1 · Stand Periode 3
---

<div class="agenda">
  <div class="agenda-row"><NumberBadge :number="1" size="sm" /><span class="agenda-title">Ziele</span><span class="agenda-detail">Was wir erreichen wollen und woran wir es messen</span></div>
  <div class="agenda-row"><NumberBadge :number="2" size="sm" /><span class="agenda-title">Strategien</span><span class="agenda-detail">Produkt, Europa, Nordamerika, Südamerika, Versorgung</span></div>
  <div class="agenda-row"><NumberBadge :number="3" size="sm" /><span class="agenda-title">Ergebnisse</span><span class="agenda-detail">Regionen und Konzern in Periode 3</span></div>
  <div class="agenda-row"><NumberBadge :number="4" size="sm" /><span class="agenda-title">Zusammenfassung</span><span class="agenda-detail">Was gut lief, wo wir nachsteuern</span></div>
  <div class="agenda-row"><NumberBadge :number="5" size="sm" /><span class="agenda-title">Ausblick</span><span class="agenda-detail">Was wir ab Periode 4 prüfen und steuern</span></div>
</div>

<!--
Kurz: Wir berichten dem Aufsichtsrat zum Stand nach Periode 3. Fünf Kapitel, wie in der Einführung vorgegeben. Die Zahlen stammen aus den TOPSIM-Sammelberichten; Details stehen im Anhang.
-->

---
title: Ziele
subtitle: Unternehmenswert steigern durch profitables, solide finanziertes Wachstum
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
Sprecher: Person 1 · ca. 2 Min.

ENTWURF – Ziele mit dem Team abgleichen (aus den Berichten sind nur die Messgrößen ableitbar, nicht unsere tatsächlich beschlossenen Ziele).

Zusammenhang: Wachstum über neue Märkte bringt Absatz, der Absatz lastet das Werk aus und senkt die Stückkosten, das steigert das Ergebnis und damit den Unternehmenswert. Finanzielle Stabilität ist die Nebenbedingung: Expansion ohne Überziehungskredit.

Messgrößen orientieren sich an den Bewertungskriterien des Planspiels: kumulierter Jahresüberschuss, Aktienkurs, Absatz/Marktanteil, Herstellkosten/Auslastung, Planungsqualität (Überziehung, Lager).

Quelle: Sammelberichte P0 und P3, TNB01.
-->

---
title: Produktentwicklung P1–P3
subtitle: FlexWash von Stufe 1/1 auf Technologie 4 und Ökologie 3
chapter: 2
---

<Columns columns="1fr 1fr" gap="2rem">
  <div class="flex flex-col gap-5">
    <BarChart
      title="Technologiestufe P3"
      :decimals="0"
      :max="6"
      label-width="8.5rem"
      :items="[
        { label: 'U1 (wir)', value: 4, highlight: true },
        { label: 'U2', value: 5 },
        { label: 'Restmarkt Europa', value: 4 },
        { label: 'Restmarkt N.-Amerika', value: 5 }
      ]"
    />
    <BarChart
      title="Ökologiestufe P3"
      :decimals="0"
      :max="6"
      label-width="8.5rem"
      :items="[
        { label: 'U1 (wir)', value: 3, highlight: true },
        { label: 'U2', value: 4 },
        { label: 'Restmarkt Europa', value: 4 },
        { label: 'Restmarkt N.-Amerika', value: 3 }
      ]"
    />
  </div>

  <BulletedList title="Strategie">
    <li>
      <b>Start bei Stufe 1/1</b><Footnote text="TOPSIM-Sammelbericht P0 und P3, Unternehmen 1, TNB10 und TNB2 (Marktforschung)." />
      <SubText>Schrittweise Upgrades in P1 und P2 auf 4/3</SubText>
    </li>
    <li>
      <b>Kundenwunsch als Kompass</b>
      <SubText>Europa: Technologie und Ökologie hoch; Nordamerika: Technologie hoch</SubText>
    </li>
    <li>
      <b>P3 bewusst ohne Upgrade</b>
      <SubText>Keine fixen Forschungskosten; nur variable Kosten von 53 €/Stück (31,29 Mio. €)</SubText>
    </li>
    <li>
      <b>Rückstand zur Spitze</b>
      <SubText>U2 liegt mit 5/4 eine Stufe vor uns</SubText>
    </li>
  </BulletedList>
</Columns>

<Todo text="Upgrade-Schritte in P1 und P2 aus den Entscheidungsprotokollen ergänzen" />

<!--
Sprecher: Person 1 · ca. 1,5 Min.

- P0: Technologie 1, Ökologie 1 (Sammelbericht P0, TNB10). P3: Technologie 4, Ökologie 3 (P3, TNB10).
- Fixe Forschungskosten fallen nur im Jahr des Upgrades an (Stufe 4 Technologie: 8,90 Mio. €; Stufe 4 Ökologie: 6,40 Mio. €, TNB20). Variable Kosten: 35 €/Stück (Technologie 4) + 18 €/Stück (Ökologie 3).
- Kundenpräferenzen: Europa (P0-Marktforschung) Technologie hoch, Ökologie hoch; Nordamerika (P3) Technologie hoch, Ökologie mittel; Südamerika Technologie mittel, Ökologie niedrig.
- Überleitung: Das Produkt ist die Basis – zuerst für den Heimatmarkt Europa.
-->

---
title: Europa als Heimatmarkt
subtitle: Stärkste Wettbewerbsposition und wichtigste Ertragsquelle
chapter: 2
---

<div class="grid grid-cols-4 gap-3">
  <KpiTile label="Absatz P3" value="391.134" unit="Stück" note="P0: 412.506 (−5,2 %)" tone="negative" />
  <KpiTile label="Marktanteil" value="16,3" unit="%" note="P0: 17,6 %" />
  <KpiTile label="Competitiveness-Index" value="96" note="U2: 32 · U4: 17 · Restmarkt Ø 90" />
  <KpiTile label="Regionsergebnis" value="+49,17" unit="Mio. €" note="67 % des Konzernumsatzes" />
</div>

<Columns columns="1.2fr 0.8fr" gap="1.75rem">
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

  <BulletedList title="Strategie">
    <li>
      <b>Premiumposition halten</b><Footnote text="TOPSIM-Sammelbericht P3, Unternehmen 1, TNB01, TNB03 und TNB2 (Marktforschung Europa); P0: TNB01." />
      <SubText>Preis über Ø, starker eigener Vertrieb</SubText>
    </li>
    <li>
      <b>Produktionsbasis für alle Märkte</b>
      <SubText>Einziges Werk steht in Deutschland</SubText>
    </li>
    <li>
      <b>Markt schrumpft leicht</b>
      <SubText>1.283 → 1.258 Mio. € (P2 → P3)</SubText>
    </li>
  </BulletedList>
</Columns>

<!--
Sprecher: Person 1 · ca. 1,5 Min.

- Europa ist unser Heimatmarkt (Heimatregion-Bonus im Image) und trägt 67 % des Umsatzes.
- Competitiveness-Index 96: Image 92, Marktwissen 100, keine Marktbarrieren.
- Wettbewerber mit eigenen Marktaktivitäten: U2 (eigener Vertrieb, technisch vorne mit 5/4) und U4 (Kooperation, Niedrigpreis 483 €).
- Achtung: Absatz liegt unter P0 (412.506) und unter Plan (405.000). Der Restmarkt hat technisch aufgeholt (Ø 4/4).
- Die echten Europa-Werte für P1 und P2 fehlen noch (nur in den Sammelberichten P1/P2 der echten Runden).
-->

---
title: Nordamerika – Markteintritt in P2
subtitle: Eigener Vertrieb in einem großen, technologieorientierten Markt
chapter: 2
---

<Columns columns="1fr 1fr" gap="2rem">
  <BulletedList title="Warum Nordamerika?">
    <li>
      <b>Großer Markt</b><Footnote text="TOPSIM-Sammelbericht P3, Unternehmen 1, TNB2 (Marktforschung Nordamerika), TNB06 und TNB09." />
      <SubText>Marktvolumen 1.165 Mio. € in P2 – nahezu so groß wie Europa</SubText>
    </li>
    <li>
      <b>Passende Kundenpräferenzen</b>
      <SubText>Technologie hoch, Preis niedrig: unsere Stärken zählen</SubText>
    </li>
    <li>
      <b>Hohes Preisniveau</b>
      <SubText>Restmarkt Ø 522 €; Belieferung aus Deutschland für 17 €/Stück</SubText>
    </li>
  </BulletedList>

  <BulletedList title="Wie sind wir eingestiegen?">
    <li>
      <b>Eigener Vertrieb statt Kooperation</b>
      <SubText>Marktwissen selbst aufbauen, keine Provision, volle Preishoheit</SubText>
    </li>
    <li>
      <b>Schlanker Start</b>
      <SubText>25 Vertriebsmitarbeitende, kein eigenes Werk</SubText>
    </li>
    <li>
      <b>Lehrgeld in P2</b>
      <SubText>47.739 Stück blieben als Lager in Nordamerika</SubText>
    </li>
  </BulletedList>
</Columns>

<Todo text="P2-Werte Nordamerika ergänzen (Preis, Absatz, Regionsergebnis P2)" />

<!--
Sprecher: Person 2 · ca. 1,5 Min.

- Marktvolumen Nordamerika P2: 1.165,17 Mio. € (P3: 1.138,23). Europa P2: 1.282,99 Mio. €.
- Kundenpräferenzen Nordamerika: Technologie hoch, Werbung hoch, Ökologie mittel, Preis niedrig, Vertrieb niedrig.
- Kosten eigener Vertrieb laut Marktforschung (Stand P3): Eröffnung 3,5 Mio. €, Geschäftsausstattung 2,5 Mio. €, Fixkosten 3,0 Mio. € und Miete 0,75 Mio. € je Periode.
- Lager: Zu Beginn von P3 lagen 47.739 Stück in Nordamerika (TNB06, Anfangsbestand) → der P2-Absatz blieb hinter der gelieferten Menge zurück.
- Vertriebspersonal Nordamerika: 25 (TNB09).
-->

---
title: Nordamerika – Anpassung in P3
subtitle: Kundenpräferenzen und Wettbewerb mit U2 bestimmen den Kurs
chapter: 2
---

<Columns columns="1.1fr 0.9fr" gap="1.75rem">
  <div class="flex flex-col gap-3">
    <Table
      :headers="['Nordamerika P3', 'U1 (wir)', 'U2 (Heimatmarkt)']"
      :rows="[
        ['Preis [€]', '<b>530</b>', '536'],
        ['Werbung [Mio. €]', '<b>5,00</b>', '11,00'],
        ['Technologie/Ökologie', '<b>4/3</b>', '5/4'],
        ['Vertriebspersonal', '<b>25</b>', '130'],
        ['Image / Marktwissen', '<b>58 / 35</b>', '95 / 100'],
        ['Competitiveness-Index', '<b>21</b>', '98'],
        ['Absatz [Stück]', '<b>94.871</b>', '445.210'],
        ['Marktanteil [%]', '<b>4,4</b>', '20,6']
      ]"
      :columnWidths="['44%', '28%', '28%']"
      accent="blue"
      size="sm"
    />
    <SubText>Kundenpräferenzen: Technologie <b>hoch</b> · Werbung <b>hoch</b> · Ökologie mittel · Preis niedrig · Vertrieb niedrig</SubText>
  </div>

  <BulletedList title="Unsere Anpassungen in P3">
    <li>
      <b>Preis knapp unter U2</b><Footnote text="TOPSIM-Sammelbericht P3, Unternehmen 1, TNB2 (Marktforschung Nordamerika), TNB11 und TNB19." />
      <SubText>530 € statt 536 € – Preis ist hier wenig entscheidend</SubText>
    </li>
    <li>
      <b>Drei Projekte für 12,5 Mio. €</b>
      <SubText>Marktstudie (Marktwissen +7), Waschmittel-Kooperation (Image +9), begleiteter Markteinstieg (Barrieren −30 → −25)</SubText>
    </li>
    <li>
      <b>Ergebnis</b>
      <SubText>Absatz 94.871 Stück statt geplanter 75.000</SubText>
    </li>
  </BulletedList>
</Columns>

<!--
Sprecher: Person 2 · ca. 1,5 Min.

- U2 hat Nordamerika als Heimatmarkt: Image 95, Marktwissen 100, keine Barrieren → Competitiveness-Index 98.
- Wir setzen dort an, wo der Kunde Gewicht legt (Technologie, Werbung) und wo unser Index am schwächsten ist (Marktwissen 35, Barrieren −25).
- Die drei Projekte (TNB11): Studie Haushaltsgroßgeräte 3,5 Mio. €, Kooperation mit Waschmittelhersteller 5 Mio. €, begleiteter Markteinstieg 4 Mio. €. Alle seit P3 aktiv.
- Kritisch: Werbung (5 vs. 11 Mio. €) und Vertriebspersonal (25 vs. 130) liegen weit unter U2 – Index 21 bleibt niedrig.
- U4 ist mit Kooperation und 490 € ebenfalls im Markt (Absatz 48.402).
-->

---
title: Südamerika – Markteintritt in P3
subtitle: Einstieg über einen Vertriebspartner
chapter: 2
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
Sprecher: Person 3 · ca. 1,5 Min.

- Kundenpräferenzen Südamerika: Vertrieb hoch, Preis mittel, Werbung mittel, Technologie mittel, Ökologie niedrig.
- Kooperation Alternative 1 (TNB19: „Kooperation 1"); Kooperationen laufen zwei Perioden. Kosten der Kooperation in P3: 5,30 Mio. € (TNB04).
- Marktforschung Bericht 3 kostet in Südamerika 5,0 Mio. € – das ist der teuerste Bericht aller Regionen.
- Wir haben technisch den Vorsprung (4/3 gegenüber 3/2 bei U3), aber Image (47) und Marktwissen (55) sind noch niedrig, die Barrieren liegen bei −25.
- Spaltenzuordnung U3/U4/U5 aus der Marktforschung am PDF gegenprüfen.
-->

---
title: Versorgung der Auslandsmärkte
subtitle: Ein Werk in Deutschland beliefert drei Märkte – Lager vollständig abgebaut
chapter: 2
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
Sprecher: Person 3 · ca. 1,5 Min.

- Kein Auslandswerk: Wir sparen Investitionen (Werk USA laut Marktforschung 98,5 Mio. €, Kanada 62,0 Mio. €) und halten das Anlagevermögen niedrig (60,2 Mio. € – niedrigster Wert der Branche).
- Transportkosten von Europa: 17 €/Stück nach Nordamerika, 21 €/Stück nach Südamerika (TNB20). Transport & Zoll gesamt: 8,50 Mio. €.
- Lagerabbau: Zu Beginn von P3 lagen 87.379 Stück (39.640 Europa, 47.739 Nordamerika). Am Ende von P3: 0 Stück in allen Regionen (TNB06).
- Planung: Die automatische Umverteilung hat zusätzlich 24.245 Stück aus Europa in die Auslandsmärkte geschoben (Priorität Europa 1, Nordamerika 2, Südamerika 3). In Südamerika fehlten trotzdem 11.174 Stück → die Nachfrage war höher als geplant.
- Fertigung: 630 Mitarbeitende; Produktivität 848 Stück je Mitarbeitenden (TNB07). Maschinenkapazität 550.000 Stück.
-->

---
title: Regionale Bilanz P3
subtitle: Europa trägt das Ergebnis – Nordamerika durch Anlaufprojekte belastet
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
      Nordamerika läge bei rund <b>+2,65 Mio. €</b>. Die Projekte sind Investitionen in Image, Marktwissen und Marktbarrieren.
    </ExampleBox>
  </div>
</Columns>

<!--
Sprecher: Person 3 · ca. 2 Min.

- Summe der Regionsergebnisse = Betriebsergebnis 39,49 Mio. € (globale Kosten wie F&E, Verwaltung und Logistik sind auf die Regionen umgelegt).
- Nordamerika im Detail (TNB04): Vertriebspersonal 1,87 + eigener Vertrieb 4,00 + Werbung 5,00 + Marktforschung 2,50 = 13,37; variable F&E 5,03 + Gemeinkosten 5,17 = 10,20.
- Südamerika: Kosten der Kooperation 5,30 Mio. €, Marktforschung 5,00 Mio. € → trotzdem knapp positiv.
- Alle drei Regionen haben den geplanten Absatz übertroffen bzw. (Europa) knapp verfehlt.
Quelle: Sammelbericht P3, TNB03, TNB04, TNB19.
-->

---
title: Konzernergebnis P3
subtitle: Überschuss über Plan, höchste Umsatzrendite der Branche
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
      ['Umsatzrendite [%]', '9,92', '4,72', '6,18', '<b>7,96</b>'],
      ['Aktienkurs [€]', '342,53', '398,95', '418,40', '<b>457,34</b>'],
      ['EK-Quote [%]', '63,57', '63,57', '65,72', '<b>69,39</b>']
    ]"
    :columnWidths="['32%', '17%', '17%', '17%', '17%']"
    accent="blue"
    size="sm"
  />
</Columns>

<!--
Sprecher: Person 4 · ca. 2 Min.

- Umsatz +37 % gegenüber P2 (223,68 → 306,25) durch die zwei Auslandsmärkte.
- Branchenvergleich P3 (TNB16): Überschuss U4 26,54 (Platz 1), U1 24,37 (Platz 2). EBIT-Marge U1 12,90 % = Platz 1. Umsatz U1 306,25 = Platz 5 → wir verdienen pro Euro Umsatz am meisten.
- Bilanz: kein Überziehungskredit, nur der langfristige Kredit (50 Mio. €), Rating von BBB auf A verbessert (Zinsen −0,25 Pp. in P4).
- Wertorientiert: EVA 15,66 Mio. € (Vorperiode 4,83), ROCE 20,47 %, WACC 7,98 % (TNB18).
- Kumulierter Jahresüberschuss P1–P3: 48,61 Mio. €.
-->

---
title: Zusammenfassung
subtitle: Was gut lief – und wo wir nachsteuern müssen
chapter: 4
---

<Columns columns="1fr 1fr" gap="2rem">
  <BulletedList title="Was gut lief">
    <li>
      <b>Expansion schafft Absatz</b>
      <SubText>+199.245 Stück aus Nord- und Südamerika; Konzernabsatz 590.379 Stück</SubText>
    </li>
    <li>
      <b>Lager abgebaut, Werk ausgelastet</b>
      <SubText>Endbestand 0, Auslastung 91 %, Herstellkosten 226,50 €/Stück</SubText>
    </li>
    <li>
      <b>Ergebnis über Plan</b>
      <SubText>24,37 statt 17,00 Mio. €; Umsatzrendite Branchen-Platz 1; Rating A</SubText>
    </li>
  </BulletedList>

  <BulletedList title="Wo wir nachsteuern">
    <li>
      <b>Nordamerika bleibt defizitär</b>
      <SubText>−9,85 Mio. €; Index 21 gegenüber 98 bei U2</SubText>
    </li>
    <li>
      <b>Europa-Absatz rückläufig</b>
      <SubText>−5,2 % gegenüber P0 in unserer wichtigsten Ertragsquelle</SubText>
    </li>
    <li>
      <b>Planung der Liefermengen</b>
      <SubText>24.245 Stück automatisch umverteilt, 11.174 Stück Fehlmenge in Südamerika</SubText>
    </li>
  </BulletedList>
</Columns>

<!--
Sprecher: Person 4 · ca. 1,5 Min.

- Nord- und Südamerika zusammen: 94.871 + 104.374 = 199.245 Stück.
- Der Lagerabbau hat das Ergebnis in P3 gestützt; dieser Effekt wiederholt sich nicht. Ab P4 muss der Auslandsabsatz vollständig aus der laufenden Produktion kommen.
- Technologisch liegen wir eine Stufe hinter U2 (5/4).
-->

---
title: Ausblick ab Periode 4
subtitle: Was wir prüfen und steuern
chapter: 5
---

<div class="grid grid-cols-3 gap-4">
  <DefinitionBox title="Europa absichern">
    <b>Absatzrückgang stoppen</b><br />
    Upgrade bei Ökologie prüfen: Kunden gewichten sie hoch, der Restmarkt liegt bei Ø 4/4.<br /><br />
    Preis und Vertrieb als Premiumanbieter halten.
  </DefinitionBox>
  <DefinitionBox title="Südamerika verstetigen">
    <b>Ergebnisbeitrag ausbauen</b><br />
    Liefermenge an die Nachfrage anpassen (P3: 11.174 Stück Fehlmenge).<br /><br />
    Vor Ablauf der Kooperation entscheiden: verlängern oder eigener Vertrieb?
  </DefinitionBox>
  <DefinitionBox title="Nordamerika: eigenes Werk?">
    <b>Kriterien festlegen</b><br />
    Nachfrage: heute rund 95.000 Stück, Werk USA ausgelegt auf 390.000.<br /><br />
    Auslastung: Werk Deutschland bei 91 %.<br /><br />
    Liquidität: Kasse 37,92 Mio. €, Werk USA rund 98,5 Mio. €.
  </DefinitionBox>
</div>

<!--
Sprecher: Person 4 · ca. 1,5 Min.

- Europa: Ökologie-Stufe 4 kostet einmalig 6,40 Mio. € fix plus 3 €/Stück mehr variabel (21 statt 18 €). Technologie 5: 10,10 Mio. € fix, 40 statt 35 €/Stück (TNB20).
- Südamerika: Kooperationen laufen laut Marktforschung zwei Perioden. Vertrieb ist dort das wichtigste Kaufkriterium → eigener Vertrieb (Eröffnung 3,0 Mio. €, Fixkosten 2,2 Mio. €) als Option.
- Nordamerika: Werk USA laut Marktforschung 8 + 64 + 26,5 = 98,5 Mio. € Investition, 13,5 Mio. € Fixkosten je Periode, Vorlaufzeit 1 Periode; Werk Kanada 62,0 Mio. €, 10,0 Mio. € Fixkosten. Ein Werk lohnt erst bei deutlich höherem Absatz – sonst Fixkostenfalle.
- Das Werk Deutschland hat eine Maschinenkapazität von 550.000 Stück. Bei weiterem Wachstum wird die Kapazität zum Engpass → dann Werksausbau oder Auslandswerk.
- Ab P4 ist zusätzlich der Markteintritt in Afrika möglich (Einführung, Folie 52).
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

<div class="text-xs text-gray-500">Umsatzrendite U2–U5 berechnet als Periodenüberschuss / Umsatz.<Footnote text="TOPSIM-Sammelbericht P3, Unternehmen 1, TNB16 (Geschäftsberichte der Branche)." /></div>

---
title: Anhang B – Wertorientierte Kennzahlen und Cashflow
subtitle: Periode 3 im Vergleich zur Vorperiode (TNB17, TNB18)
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
    { id: '2', text: 'TOPSIM GmbH (2026): Mastering Global Expansion, Sammelbericht Periode 0, Unternehmen 1, Version 8.1.' },
    { id: '3', text: 'Schreiber, Martin (2026): Planspiel TOPSIM Mastering Global Expansion – Einführung, Unternehmensführung, WiSe 2026/27, FH Münster.' }
  ]"
  idWidth="10%"
/>
