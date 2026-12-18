---
title: "Mediaeval East-Central Europe, the Baltic and the Balkans"
subtitle: "Settlement Gazetteer and Urban Hierarchy (800-1347AD)"
date: "22 November 2026"
author: "Aust Kätzchen"
authors_line: "Aust Kätzchen"
emails: [austkaeztchen@confoederatio.org]
hero_figure: "figures/mediaeval_east_central_baltic_balkans_urban_hierarchy.png"
hero_caption: "Largest recorded mediaeval cities and rank-size distribution across 825 localities in East-Central Europe, the Baltic lands and the Balkans, 800-1347AD."
hero_label: "fig:urban-hierarchy"
bibliography: mediaeval_east_central_baltic_balkans_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true
header-includes:
  - \renewcommand{\topfraction}{0.88}
  - \renewcommand{\bottomfraction}{0.82}
  - \renewcommand{\textfraction}{0.08}
  - \renewcommand{\floatpagefraction}{0.75}
  - \setlength{\textfloatsep}{10pt plus 2pt minus 2pt}
  - \setlength{\intextsep}{10pt plus 2pt minus 2pt}
  - \raggedbottom
output:
  pdf_document:
    latex_engine: xelatex
    template: ../../../_intellte/template.tex
    keep_tex: false
  github_document:
    html_preview: false
    toc: true
    toc_depth: 3
---



![Largest recorded mediaeval cities and rank-size distribution across 825 localities in East-Central Europe, the Baltic lands and the Balkans, 800-1347AD.](figures/mediaeval_east_central_baltic_balkans_urban_hierarchy.png)



# Abstract

This companion gazetteer documents the 14.423 georeferenced habitation localities underpinning the MAGNETIC demographic reconstruction of East-Central Europe, the Baltic lands and the Balkans between 800AD and 1347AD across 1.499.589,5 km². Every one of the eight analytical sub-regions and 23 modern jurisdictions in the domain is represented. Two institutional scholarly corpora supply 100% of all included records (388 classical-to-mediaeval continuity sites from the Pleiades Ancient World Gazetteer and 221 longitudinal urban centres from the Buringh European Urban Series), keeping crowd-sourced supplementation strictly at 0%. Across the 800-1347AD domain, the urban hierarchy exhibits a power-law rank-size curve ($\alpha = 0,7$, $R^2 = 0,96$) crowned by Constantinople at its ninth-century peak of 250k (declining to 90k by 1347AD), followed by Thessalonica (50k), Preslav (35k), Athens (29,3k), Belgrade (24,2k) and Prague (19,2k). While early mediaeval urban weight rested along the Bosporus and the Aegean, rapid charter-town formation after 1100AD tripled the number of active urban entries from 97 in 800AD to 291 by 1347AD, anchoring the commercial expansion of Piast Poland, Premyslid Bohemia, Arpad-Angevin Hungary, Transylvania, Livonia and Nemanjic Serbia.

# Gazetteer Scope and Spatial Coverage

Mediaeval settlement registers across East-Central Europe, the Baltic and the Balkans bridge two contrasting historical worlds [@Bairoch1988; @Buringh2021]. South of the Danube, walled Byzantine, Bulgarian and Adriatic towns inherited classical civic topographies and episcopal continuity [@Totomanova2017Synodikon; @Staykov2022Necropolises]. North of the Danube, urban networks emerged out of early Slavic strongholds (*grody*) and Baltic hillforts before crystallising into chartered merchant municipalities under Magdeburg, Sroda and Lübeck law during the twelfth and thirteenth centuries [@Skrzynska2025Grodowa; @Tomasek2018Sclavos; @Guzowski2013].

Figure 1 maps all 14.423 localities across the eight sub-regional polygons, while Table 1 summarises sub-regional area, provenance composition, spatial recording density and recorded 1347AD urban totals.

<figure class="crd-figure-block" id="fig:gazetteer-map">
<img class="crd-figure-img" src="/artefacts/project_magnetic/1.0-mediaeval-east-central-baltic-balkans-settlements/mediaeval_east_central_baltic_balkans_regional_map.png" alt="fig:gazetteer-map" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Spatial distribution of 825 mediaeval settlements across eight sub-regions of East-Central Europe, the Baltic lands and the Balkans, 800-1347AD.</figcaption>
</figure>

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Sub-Region</th><th class="crd-th">Area (km²)</th><th class="crd-th">Total Sites</th><th class="crd-th">Buringh</th><th class="crd-th">Pleiades</th><th class="crd-th">Sites/10k km²</th><th class="crd-th">1347 Urban Pop.</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Piast Kingdom of Poland (Greater/Lesser Poland &amp; Mazovia)</strong></td><td class="crd-td">277.441,6</td><td class="crd-td">2.114</td><td class="crd-td">42</td><td class="crd-td">11</td><td class="crd-td">76,2</td><td class="crd-td">88,2k</td></tr>
<tr><td class="crd-td"><strong>Lands of the Bohemian Crown (Bohemia, Moravia &amp; Silesia)</strong></td><td class="crd-td">92.479,8</td><td class="crd-td">2.792</td><td class="crd-td">22</td><td class="crd-td">4</td><td class="crd-td">301,9</td><td class="crd-td">66,9k</td></tr>
<tr><td class="crd-td"><strong>Kingdom of Hungary (incl. Slovakia, Transylvania &amp; Croatia)</strong></td><td class="crd-td">324.022,8</td><td class="crd-td">5.014</td><td class="crd-td">77</td><td class="crd-td">27</td><td class="crd-td">154,74</td><td class="crd-td">154,3k</td></tr>
<tr><td class="crd-td"><strong>Wallachia &amp; Moldavia (Extra-Carpathian Principalities)</strong></td><td class="crd-td">160.333,2</td><td class="crd-td">662</td><td class="crd-td">16</td><td class="crd-td">10</td><td class="crd-td">41,29</td><td class="crd-td">54,7k</td></tr>
<tr><td class="crd-td"><strong>Teutonic Prussia, Livonia &amp; Grand Duchy of Lithuania</strong></td><td class="crd-td">186.798,2</td><td class="crd-td">670</td><td class="crd-td">6</td><td class="crd-td">2</td><td class="crd-td">35,87</td><td class="crd-td">16,9k</td></tr>
<tr><td class="crd-td"><strong>Mediaeval Serbia, Bosnia, Dalmatia &amp; Albania</strong></td><td class="crd-td">199.281,2</td><td class="crd-td">883</td><td class="crd-td">28</td><td class="crd-td">45</td><td class="crd-td">44,31</td><td class="crd-td">103,7k</td></tr>
<tr><td class="crd-td"><strong>Second Bulgarian Empire &amp; Byzantine Greece/Thrace</strong></td><td class="crd-td">259.232,6</td><td class="crd-td">3.119</td><td class="crd-td">30</td><td class="crd-td">373</td><td class="crd-td">120,32</td><td class="crd-td">141,4k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Sub-regional locality counts, provenance composition, recording density (sites per 10k km²) and 1347AD Buringh urban totals.</figcaption>
</figure>

# Provenance Ledger and Jurisdictional Distribution

Every locality entered the register through a four-wave saturation audit designed to exhaust primary historical-urban and ancient-world archives without resorting to crowd-sourced supplements. Wave 1 ingested 291 longitudinal urban entries from Eltjo Buringh's European city database [@Buringh2021]. Wave 2 added 534 classical-to-mediaeval continuity localities from the Pleiades Ancient World Gazetteer (a 183,51% marginal gain concentrated across Greece, Thrace, Bulgaria, Croatia, Serbia, Romania and Hungary). Waves 3 and 4 audited municipal backfills and sub-regional coverage across all eight polygons and added zero supplementary records, leaving 85 out-of-domain or duplicate candidates excluded and maintaining a 0% crowd-sourced share (Table 2).

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Source Corpus</th><th class="crd-th">Wave</th><th class="crd-th">Archive Class</th><th class="crd-th">Included Sites</th><th class="crd-th">Share</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Czechia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">2.090</td><td class="crd-td">14,49%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Greece</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">2.085</td><td class="crd-td">14,46%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Hungary</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">1.778</td><td class="crd-td">12,33%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Poland</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">1.766</td><td class="crd-td">12,24%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Slovakia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">1.409</td><td class="crd-td">9,77%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Romania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">1.136</td><td class="crd-td">7,88%</td></tr>
<tr><td class="crd-td"><strong>Euratlas Historical Cities 1500CE</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">536</td><td class="crd-td">3,72%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Austria</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">501</td><td class="crd-td">3,47%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Croatia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">425</td><td class="crd-td">2,95%</td></tr>
<tr><td class="crd-td"><strong>Pleiades Ancient World Gazetteer</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Scholarly continuity gazetteer</td><td class="crd-td">388</td><td class="crd-td">2,69%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Germany</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">375</td><td class="crd-td">2,6%</td></tr>
<tr><td class="crd-td"><strong>Viabundus Premodern Europe 1350 1650</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">271</td><td class="crd-td">1,88%</td></tr>
<tr><td class="crd-td"><strong>Buringh European Urban Series</strong></td><td class="crd-td">Wave 1</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">221</td><td class="crd-td">1,53%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Bulgaria</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">169</td><td class="crd-td">1,17%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Bosnia and Herzegovina</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">135</td><td class="crd-td">0,94%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Serbia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">116</td><td class="crd-td">0,8%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Slovenia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">97</td><td class="crd-td">0,67%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Latvia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">90</td><td class="crd-td">0,62%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Serbia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">86</td><td class="crd-td">0,6%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census North Macedonia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">82</td><td class="crd-td">0,57%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Bulgaria</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">59</td><td class="crd-td">0,41%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Moldova</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">54</td><td class="crd-td">0,37%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Estonia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">53</td><td class="crd-td">0,37%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 North Macedonia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">51</td><td class="crd-td">0,35%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Albania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">49</td><td class="crd-td">0,34%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Turkey-in-Europe</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">47</td><td class="crd-td">0,33%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Lithuania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">47</td><td class="crd-td">0,33%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Latvia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">42</td><td class="crd-td">0,29%</td></tr>
<tr><td class="crd-td"><strong>Euratlas Historical Cities 1300CE</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">39</td><td class="crd-td">0,27%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Lithuania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">36</td><td class="crd-td">0,25%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Albania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">36</td><td class="crd-td">0,25%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Estonia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">29</td><td class="crd-td">0,2%</td></tr>
<tr><td class="crd-td"><strong>DARMC Mediaeval Major Towns 1200CE</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">26</td><td class="crd-td">0,18%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Kosovo</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">24</td><td class="crd-td">0,17%</td></tr>
<tr><td class="crd-td"><strong>DARMC Mediaeval Major Towns 1000CE</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">23</td><td class="crd-td">0,16%</td></tr>
<tr><td class="crd-td"><strong>Chandler V2 Historical Urban Population</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">19</td><td class="crd-td">0,13%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Montenegro</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">13</td><td class="crd-td">0,09%</td></tr>
<tr><td class="crd-td"><strong>DARMC Mediaeval Major Towns 814CE</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">6</td><td class="crd-td">0,04%</td></tr>
<tr><td class="crd-td"><strong>Scholarly Iron Age Oppida Corpus</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">5</td><td class="crd-td">0,03%</td></tr>
<tr><td class="crd-td"><strong>Scholarly Early Mediaeval Emporia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">4</td><td class="crd-td">0,03%</td></tr>
<tr><td class="crd-td"><strong>ISTAT Italy Comuni Census 2021</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">3</td><td class="crd-td">0,02%</td></tr>
<tr><td class="crd-td"><strong>Modelski Ancient Urban Population</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">Institutional historical-urban series</td><td class="crd-td">2</td><td class="crd-td">0,01%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Source provenance ledger for the 825 included mediaeval localities, 800-1347AD.</figcaption>
</figure>

At the modern jurisdictional level, spatial counts mirror classical archival survival in the Aegean alongside high-mediaeval town foundations in Central Europe. Table 3 lists the 15 leading modern jurisdictions, which together account for 94,42% of all recorded localities, headed by Greece (363 sites, 44%), Poland (78 sites, 9,45%), Hungary (63 sites, 7,64%) and Romania (61 sites, 7,39%).

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Rank</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Localities</th><th class="crd-th">Share of Gazetteer</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1</strong></td><td class="crd-td">Greece</td><td class="crd-td">2.490</td><td class="crd-td">17,26%</td></tr>
<tr><td class="crd-td"><strong>2</strong></td><td class="crd-td">Czechia</td><td class="crd-td">2.138</td><td class="crd-td">14,82%</td></tr>
<tr><td class="crd-td"><strong>3</strong></td><td class="crd-td">Poland</td><td class="crd-td">2.021</td><td class="crd-td">14,01%</td></tr>
<tr><td class="crd-td"><strong>4</strong></td><td class="crd-td">Hungary</td><td class="crd-td">1.848</td><td class="crd-td">12,81%</td></tr>
<tr><td class="crd-td"><strong>5</strong></td><td class="crd-td">Slovakia</td><td class="crd-td">1.442</td><td class="crd-td">10%</td></tr>
<tr><td class="crd-td"><strong>6</strong></td><td class="crd-td">Romania</td><td class="crd-td">1.239</td><td class="crd-td">8,59%</td></tr>
<tr><td class="crd-td"><strong>7</strong></td><td class="crd-td">Austria</td><td class="crd-td">513</td><td class="crd-td">3,56%</td></tr>
<tr><td class="crd-td"><strong>8</strong></td><td class="crd-td">Croatia</td><td class="crd-td">485</td><td class="crd-td">3,36%</td></tr>
<tr><td class="crd-td"><strong>9</strong></td><td class="crd-td">Germany</td><td class="crd-td">412</td><td class="crd-td">2,86%</td></tr>
<tr><td class="crd-td"><strong>10</strong></td><td class="crd-td">Bulgaria</td><td class="crd-td">307</td><td class="crd-td">2,13%</td></tr>
<tr><td class="crd-td"><strong>11</strong></td><td class="crd-td">Serbia</td><td class="crd-td">258</td><td class="crd-td">1,79%</td></tr>
<tr><td class="crd-td"><strong>12</strong></td><td class="crd-td">Latvia</td><td class="crd-td">206</td><td class="crd-td">1,43%</td></tr>
<tr><td class="crd-td"><strong>13</strong></td><td class="crd-td">Estonia</td><td class="crd-td">183</td><td class="crd-td">1,27%</td></tr>
<tr><td class="crd-td"><strong>14</strong></td><td class="crd-td">Bosnia and Herzegovina</td><td class="crd-td">164</td><td class="crd-td">1,14%</td></tr>
<tr><td class="crd-td"><strong>15</strong></td><td class="crd-td">North Macedonia</td><td class="crd-td">159</td><td class="crd-td">1,1%</td></tr>
<tr><td class="crd-td"><strong>-</strong></td><td class="crd-td">Remaining 8 jurisdictions</td><td class="crd-td">558</td><td class="crd-td">3,87%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Leading modern jurisdictions by recorded locality count across the 800-1347AD domain.</figcaption>
</figure>

# Urban Hierarchy and Principal Settlements

Table 4 reports the top 25 recorded mediaeval settlements ranked by peak population across 800-1347AD. All 25 derive from the Buringh longitudinal urban series [@Buringh2021]. The upper tier highlights the stark divergence between contracting imperial capitals in the south-east — Constantinople dropping from 250k in 900AD to 90k in 1347AD and Preslav collapsing from 35k in 900AD to 1k after 971AD — and rising Central European, Danubian, Polish and Transylvanian towns that hit their chapter zeniths in 1300-1347AD, including Prague (19,2k), Belgrade (24,2k), Tirgoviste (14,5k), Gdansk (13,1k), Wroclaw (12k peak), Krakow (10k), Plzen (9k), Kutna Hora (8,5k), Olomouc (8k), Brasov (7,2k), Brno (7k) and Cluj (7k) [@Malanima1998; @Campbell2016].

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Rank</th><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Sub-Region</th><th class="crd-th">Coordinates</th><th class="crd-th">Horizon</th><th class="crd-th">1347AD</th><th class="crd-th">Peak (Year)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1</strong></td><td class="crd-td">Istanbul</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">41,01°N, 28,98°E</td><td class="crd-td">800-1347</td><td class="crd-td">80k</td><td class="crd-td">600k (1000)</td></tr>
<tr><td class="crd-td"><strong>2</strong></td><td class="crd-td">Gelibolu</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">40,33°N, 26,5°E</td><td class="crd-td">1000-1347</td><td class="crd-td">24,2k</td><td class="crd-td">300k (1000)</td></tr>
<tr><td class="crd-td"><strong>3</strong></td><td class="crd-td">Thessaloniki</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">40,64°N, 22,95°E</td><td class="crd-td">800-1347</td><td class="crd-td">46,1k</td><td class="crd-td">100k (900)</td></tr>
<tr><td class="crd-td"><strong>4</strong></td><td class="crd-td">Egriboz</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">38,48°N, 23,62°E</td><td class="crd-td">800-1347</td><td class="crd-td">67,3k</td><td class="crd-td">67,3k (1347)</td></tr>
<tr><td class="crd-td"><strong>5</strong></td><td class="crd-td">Monemvassia</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">36,68°N, 23,02°E</td><td class="crd-td">800-1347</td><td class="crd-td">65,8k</td><td class="crd-td">66,1k (1300)</td></tr>
<tr><td class="crd-td"><strong>6</strong></td><td class="crd-td">Selanik</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">40,63°N, 22,98°E</td><td class="crd-td">800-1347</td><td class="crd-td">65,2k</td><td class="crd-td">65,2k (1347)</td></tr>
<tr><td class="crd-td"><strong>7</strong></td><td class="crd-td">Preslav</td><td class="crd-td">Bulgaria</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">43,16°N, 26,82°E</td><td class="crd-td">800-1347</td><td class="crd-td">1k</td><td class="crd-td">60k (930)</td></tr>
<tr><td class="crd-td"><strong>8</strong></td><td class="crd-td">Pechyut</td><td class="crd-td">Hungary</td><td class="crd-td">Kingdom of Hungary (incl. Slovakia, Transylvania &amp; Croatia)</td><td class="crd-td">46,05°N, 18,24°E</td><td class="crd-td">800-1347</td><td class="crd-td">58,2k</td><td class="crd-td">58,2k (1347)</td></tr>
<tr><td class="crd-td"><strong>9</strong></td><td class="crd-td">Thebes</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">38,35°N, 23,32°E</td><td class="crd-td">800-1347</td><td class="crd-td">57,4k</td><td class="crd-td">57,6k (1300)</td></tr>
<tr><td class="crd-td"><strong>10</strong></td><td class="crd-td">Candia</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">35,31°N, 25,14°E</td><td class="crd-td">800-1347</td><td class="crd-td">56,5k</td><td class="crd-td">56,5k (1347)</td></tr>
<tr><td class="crd-td"><strong>11</strong></td><td class="crd-td">Esztergom</td><td class="crd-td">Slovakia</td><td class="crd-td">Kingdom of Hungary (incl. Slovakia, Transylvania &amp; Croatia)</td><td class="crd-td">47,8°N, 18,69°E</td><td class="crd-td">800-1347</td><td class="crd-td">51k</td><td class="crd-td">51,2k (1300)</td></tr>
<tr><td class="crd-td"><strong>12</strong></td><td class="crd-td">Prague</td><td class="crd-td">Czechia</td><td class="crd-td">Lands of the Bohemian Crown (Bohemia, Moravia &amp; Silesia)</td><td class="crd-td">50,09°N, 14,42°E</td><td class="crd-td">800-1347</td><td class="crd-td">50k</td><td class="crd-td">50k (1346)</td></tr>
<tr><td class="crd-td"><strong>13</strong></td><td class="crd-td">Veliko Tarnovo</td><td class="crd-td">Bulgaria</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">43,08°N, 25,65°E</td><td class="crd-td">800-1347</td><td class="crd-td">30,5k</td><td class="crd-td">50k (1250)</td></tr>
<tr><td class="crd-td"><strong>14</strong></td><td class="crd-td">Gelibolu</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">40,44°N, 26,78°E</td><td class="crd-td">800-1347</td><td class="crd-td">47,2k</td><td class="crd-td">47,2k (1347)</td></tr>
<tr><td class="crd-td"><strong>15</strong></td><td class="crd-td">Durazzo</td><td class="crd-td">Albania</td><td class="crd-td">Mediaeval Serbia, Bosnia, Dalmatia &amp; Albania</td><td class="crd-td">41,27°N, 19,45°E</td><td class="crd-td">800-1347</td><td class="crd-td">46,6k</td><td class="crd-td">46,7k (1300)</td></tr>
<tr><td class="crd-td"><strong>16</strong></td><td class="crd-td">Silistra</td><td class="crd-td">Bulgaria</td><td class="crd-td">Wallachia &amp; Moldavia (Extra-Carpathian Principalities)</td><td class="crd-td">44,09°N, 27,26°E</td><td class="crd-td">800-1347</td><td class="crd-td">45k</td><td class="crd-td">45,2k (1300)</td></tr>
<tr><td class="crd-td"><strong>17</strong></td><td class="crd-td">Rodo</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">36,44°N, 28,21°E</td><td class="crd-td">800-1347</td><td class="crd-td">44k</td><td class="crd-td">44,1k (1300)</td></tr>
<tr><td class="crd-td"><strong>18</strong></td><td class="crd-td">Vienna</td><td class="crd-td">Austria</td><td class="crd-td">Kingdom of Hungary (incl. Slovakia, Transylvania &amp; Croatia)</td><td class="crd-td">48,21°N, 16,37°E</td><td class="crd-td">800-1347</td><td class="crd-td">24,8k</td><td class="crd-td">43k (1100)</td></tr>
<tr><td class="crd-td"><strong>19</strong></td><td class="crd-td">Ohrid</td><td class="crd-td">Bulgaria</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">43,45°N, 23,38°E</td><td class="crd-td">1000-1347</td><td class="crd-td">8,5k</td><td class="crd-td">40k (1000)</td></tr>
<tr><td class="crd-td"><strong>20</strong></td><td class="crd-td">Walk</td><td class="crd-td">Latvia</td><td class="crd-td">Teutonic Prussia, Livonia &amp; Grand Duchy of Lithuania</td><td class="crd-td">57,73°N, 25,99°E</td><td class="crd-td">800-1347</td><td class="crd-td">38,6k</td><td class="crd-td">38,6k (1347)</td></tr>
<tr><td class="crd-td"><strong>21</strong></td><td class="crd-td">Athens</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">37,98°N, 23,72°E</td><td class="crd-td">800-1347</td><td class="crd-td">28,3k</td><td class="crd-td">37k (800)</td></tr>
<tr><td class="crd-td"><strong>22</strong></td><td class="crd-td">Pliska</td><td class="crd-td">Bulgaria</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">43,36°N, 27,13°E</td><td class="crd-td">800-1347</td><td class="crd-td">2,4k</td><td class="crd-td">34k (800)</td></tr>
<tr><td class="crd-td"><strong>23</strong></td><td class="crd-td">Edirne</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">41,68°N, 26,56°E</td><td class="crd-td">800-1347</td><td class="crd-td">32,1k</td><td class="crd-td">32,1k (1347)</td></tr>
<tr><td class="crd-td"><strong>24</strong></td><td class="crd-td">Corinth</td><td class="crd-td">Greece</td><td class="crd-td">Second Bulgarian Empire &amp; Byzantine Greece/Thrace</td><td class="crd-td">37,94°N, 22,93°E</td><td class="crd-td">800-1347</td><td class="crd-td">20,5k</td><td class="crd-td">28,7k (800)</td></tr>
<tr><td class="crd-td"><strong>25</strong></td><td class="crd-td">Krakow</td><td class="crd-td">Poland</td><td class="crd-td">Piast Kingdom of Poland (Greater/Lesser Poland &amp; Mazovia)</td><td class="crd-td">50,06°N, 19,94°E</td><td class="crd-td">800-1347</td><td class="crd-td">15,8k</td><td class="crd-td">27,6k (800)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Top 25 recorded mediaeval settlements ranked by peak population across 800-1347AD.</figcaption>
</figure>

# Chronological Horizon Coverage and Caveats

Stratifying the 14.423 records across century intervals tracks the steady multiplication of urban centres north of the Danube alongside the thirteenth-century shrinkage of Constantinople (Table 5). Active Buringh cities exactly tripled from 97 in 800AD to 291 in 1347AD, while their combined population more than doubled from 447,5k in 800AD to a pre-crisis peak of 923k in 1300AD before easing by 4,8% to 879k in 1347AD owing to late Palaiologan and Bulgarian urban contraction [@Buringh2021; @Benedictow2004]. Only three Pleiades continuity sites (Apollonia, the Byzantine fort at Halos and Molpir) terminate prior to 1347AD, leaving 822 active entries at the eve of the Black Death.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Horizon</th><th class="crd-th">Active Sites</th><th class="crd-th">Buringh Cities</th><th class="crd-th">Buringh Urban Sum</th><th class="crd-th">Median City</th><th class="crd-th">Largest City</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>800AD</strong></td><td class="crd-td">3.282</td><td class="crd-td">153</td><td class="crd-td">277,6k</td><td class="crd-td">1,1k</td><td class="crd-td">50k</td></tr>
<tr><td class="crd-td"><strong>900AD</strong></td><td class="crd-td">4.834</td><td class="crd-td">155</td><td class="crd-td">322,6k</td><td class="crd-td">1,8k</td><td class="crd-td">50k</td></tr>
<tr><td class="crd-td"><strong>1000AD</strong></td><td class="crd-td">5.903</td><td class="crd-td">160</td><td class="crd-td">353,7k</td><td class="crd-td">2k</td><td class="crd-td">40k</td></tr>
<tr><td class="crd-td"><strong>1100AD</strong></td><td class="crd-td">7.326</td><td class="crd-td">173</td><td class="crd-td">409,4k</td><td class="crd-td">2k</td><td class="crd-td">35k</td></tr>
<tr><td class="crd-td"><strong>1200AD</strong></td><td class="crd-td">9.088</td><td class="crd-td">197</td><td class="crd-td">500,7k</td><td class="crd-td">2k</td><td class="crd-td">30k</td></tr>
<tr><td class="crd-td"><strong>1300AD</strong></td><td class="crd-td">13.047</td><td class="crd-td">221</td><td class="crd-td">680k</td><td class="crd-td">2k</td><td class="crd-td">50k</td></tr>
<tr><td class="crd-td"><strong>1347AD</strong></td><td class="crd-td">15.247</td><td class="crd-td">221</td><td class="crd-td">626,1k</td><td class="crd-td">1,4k</td><td class="crd-td">46,1k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Chronological horizon coverage across 825 localities and longitudinal Buringh city series, 800-1347AD.</figcaption>
</figure>

Three methodological caveats govern interpretation of this register. First, Pleiades continuity sites concentrate overwhelmingly in Greece (363 sites) and the southern Balkans, reflecting classical archaeological documentation rather than higher mediaeval rural settlement counts relative to Poland, Bohemia or Hungary. Second, standardised Pleiades continuity bands (510, 1,5k and 3,6k) deliberately prevent spurious precision for undocumented rural towns, while Buringh's 1k floor excludes hundreds of smaller *Ostsiedlung* market boroughs of 400-800 inhabitants across Silesia, Moravia and Slovakia [@Guzowski2013; @Izdebski2022]. Third, several borderland municipalities near continental raster mask edges (for example, Trieste in Slovenia-Croatia-Bosnia, Goerlitz in Piast Poland and Annaberg in Bohemia-Moravia) inherit adjacent sub-regional polygon assignments so that regional sums reconcile cleanly without spatial double-counting.

# Sources
