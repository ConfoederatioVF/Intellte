---
title: "The Black Death and the Late Mediaeval Crisis across Europe"
subtitle: "Settlement Gazetteer and Urban Hierarchy (1347-1500)"
date: "22 November 2026"
author: "Aust Kätzchen"
authors_line: "Aust Kätzchen"
emails: [austkaeztchen@confoederatio.org]
hero_figure: "figures/black_death_and_late_mediaeval_crisis_urban_hierarchy.png"
hero_caption: "Leading European cities and urban rank-size distribution across 1.943 recorded settlements, 1347-1500."
bibliography: black_death_and_late_mediaeval_crisis_literature_review.bib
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



![Leading European cities and urban rank-size distribution across 1.943 recorded settlements, 1347-1500.](figures/black_death_and_late_mediaeval_crisis_urban_hierarchy.png)



# Abstract

This companion gazetteer documents the 82.551 georeferenced European and North Atlantic settlements underpinning the MAGNETIC demographic reconstruction of the Black Death and Late Mediaeval Crisis between 1347AD and 1500AD across 7.148.884,3 km². All 11 sub-regions and 47 modern jurisdictions in the study domain are represented. Primary institutional and scholarly archives account for 99,69% of all included records (1.654 urban centres from Buringh's European Urban corpus, 2 Faroese municipal anchors from the National Statistical Census of the Faroe Islands and 2 Icelandic radiocarbon localities from the European Radiocarbon Settlement Corpus), limiting global crowd-sourced supplementation to 0% (6 small Faroese coastal communities). Total recorded urban population contracted from 6,89M in 1347 across 1.802 active settlements to 6,27M in 1400 across 1.854 settlements before expanding ahead of rural recovery to 7,35M in 1450 and 9,3M in 1500 across 1.941 active settlements, headed by Ottoman Istanbul (200k), Edirne (127k) and Aragonese Napoli (125k).

# Gazetteer Scope and Spatial Coverage

Late mediaeval European urbanisation underwent a striking spatial realignment between 1347 and 1500. Although repeated waves of *Yersinia pestis*, prolonged warfare and agrarian desertion held rural densities below their high mediaeval peaks across Western, Northern and Mediterranean Europe [@Broadberry2015; @Campbell2016; @Malanima1998], regional market towns, maritime ports and princely capitals drew surviving rural migrants into urban workshops [@Galanaud2020Mortality; @Buringh2021; @Bairoch1988]. Consequently, cities of 10k inhabitants or more expanded from 109 in 1347 and 1400 to 195 in 1500, while metropolises of 50k or more increased from 10 to 15 over the same span.

Figure 1 maps all 82.551 recorded settlements across the 11 sub-regional polygons, and Table 1 summarises sub-regional site counts, archive composition, spatial recording density and aggregate 1500 urban totals.

<figure class="crd-figure-block" id="fig:gazetteer-map">
<img class="crd-figure-img" src="/artefacts/project_magnetic/1.0-black-death-and-late-mediaeval-crisis-settlements/black_death_and_late_mediaeval_crisis_regional_map.png" alt="fig:gazetteer-map" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Spatial distribution of 1.943 recorded European and North Atlantic settlements across 11 sub-regions, 1347-1500.</figcaption>
</figure>

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Sub-Region</th><th class="crd-th">Area (km²)</th><th class="crd-th">Total Sites</th><th class="crd-th">Buringh Urban</th><th class="crd-th">North Atlantic Anchors</th><th class="crd-th">Sites per 10k km²</th><th class="crd-th">1500 Urban Pop.</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>British Isles (England, Scotland &amp; Ireland)</strong></td><td class="crd-td">311.814</td><td class="crd-td">15.098</td><td class="crd-td">155</td><td class="crd-td">14.943</td><td class="crd-td">484,2</td><td class="crd-td">5,85M</td></tr>
<tr><td class="crd-td"><strong>Kingdom of France (c. 1400 Frontiers)</strong></td><td class="crd-td">416.083</td><td class="crd-td">17.560</td><td class="crd-td">196</td><td class="crd-td">17.364</td><td class="crd-td">422,03</td><td class="crd-td">8,6M</td></tr>
<tr><td class="crd-td"><strong>Holy Roman Empire (incl. Low Countries, Switzerland, Bohemia &amp; Austria)</strong></td><td class="crd-td">919.626</td><td class="crd-td">31.122</td><td class="crd-td">487</td><td class="crd-td">30.635</td><td class="crd-td">338,42</td><td class="crd-td">24,16M</td></tr>
<tr><td class="crd-td"><strong>Italian Peninsula, Sicily, Sardinia &amp; Malta</strong></td><td class="crd-td">225.819</td><td class="crd-td">4.819</td><td class="crd-td">300</td><td class="crd-td">4.519</td><td class="crd-td">213,4</td><td class="crd-td">6,29M</td></tr>
<tr><td class="crd-td"><strong>Iberian Kingdoms &amp; Atlantic Islands</strong></td><td class="crd-td">599.441</td><td class="crd-td">8.933</td><td class="crd-td">289</td><td class="crd-td">8.644</td><td class="crd-td">149,02</td><td class="crd-td">6,51M</td></tr>
<tr><td class="crd-td"><strong>Kalmar Union (Denmark, Norway, Sweden &amp; Finland)</strong></td><td class="crd-td">1.164.945</td><td class="crd-td">2.664</td><td class="crd-td">23</td><td class="crd-td">2.641</td><td class="crd-td">22,87</td><td class="crd-td">3,1M</td></tr>
<tr><td class="crd-td"><strong>Iceland, Faroe Islands &amp; Greenland</strong></td><td class="crd-td">2.178.793</td><td class="crd-td">16</td><td class="crd-td">1</td><td class="crd-td">15</td><td class="crd-td">0,07</td><td class="crd-td">6,5k</td></tr>
<tr><td class="crd-td"><strong>Poland-Lithuania &amp; Teutonic Order</strong></td><td class="crd-td">404.229</td><td class="crd-td">2.778</td><td class="crd-td">31</td><td class="crd-td">2.747</td><td class="crd-td">68,72</td><td class="crd-td">4,18M</td></tr>
<tr><td class="crd-td"><strong>Kingdom of Hungary (incl. Slovakia, Transylvania &amp; Croatia)</strong></td><td class="crd-td">311.699</td><td class="crd-td">6.014</td><td class="crd-td">93</td><td class="crd-td">5.921</td><td class="crd-td">192,94</td><td class="crd-td">3,69M</td></tr>
<tr><td class="crd-td"><strong>Wallachia &amp; Moldavia</strong></td><td class="crd-td">160.333</td><td class="crd-td">1.242</td><td class="crd-td">24</td><td class="crd-td">1.218</td><td class="crd-td">77,46</td><td class="crd-td">1,47M</td></tr>
<tr><td class="crd-td"><strong>Balkans &amp; Ottoman Rumelia</strong></td><td class="crd-td">456.103</td><td class="crd-td">3.947</td><td class="crd-td">63</td><td class="crd-td">3.884</td><td class="crd-td">86,54</td><td class="crd-td">6,52M</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Sub-regional settlement counts, archive split, recording density (sites per 10k km²) and 1500 urban population across 11 sub-regions.</figcaption>
</figure>

Recording density mirrors late mediaeval commercial urbanisation directly. Italy and Malta reach 12,88 recorded urban settlements per 10k km² (387 cities across 300.408 km²), followed by France and the Low Countries at 7,12 per 10k km² (438 cities), the German Empire, Austria and Switzerland at 5,76 (277 cities), the British Isles at 5,74 (179 cities) and Iberia at 5,15 (306 cities). Further north and east, where settlement remained overwhelmingly rural, densities taper to 3,71 per 10k km² in Bohemia-Hungary (81 towns), 1,78 in Poland and the Baltic Lands (85 towns), 1,73 in the Balkans and Ottoman Rumelia (95 towns), 1,68 in Wallachia, Moldavia and Transylvania (44 towns), 0,34 in Scandinavia and Finland (40 towns) and 0,05 in Iceland, the Faroe Islands and Greenland (11 localities).

# Provenance Ledger and Jurisdictional Distribution

Every settlement entered the gazetteer through a four-wave saturation protocol prioritising primary institutional and scholarly archives ahead of any global crowd-sourced supplement. Wave 1 ingested 1.933 urban trajectories directly from Eltjo Buringh's European Urban corpus [@Buringh2021]. Wave 2 audited regional secondary gazetteers and added zero non-overlapping records. Wave 3 backfilled two Icelandic archaeological localities (Rangárbotnar and Svinavath) from the European Radiocarbon Settlement Corpus (a 0,1% marginal gain). Wave 4 closed the Faroese spatial gap inside the North Atlantic sub-region with two institutional municipal anchors (Tórshavn and Klaksvík) from the National Statistical Census of the Faroe Islands and six small coastal settlements (Leirvík, Miðvágur, Sørvágur, Vestmanna, Við Sjógv and Vágur) from the GeoNames Municipal Gazetteer Supplement (a 0,41% marginal gain), while 10 out-of-domain or duplicate candidate records were excluded.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Source Corpus</th><th class="crd-th">Wave</th><th class="crd-th">Archive Class</th><th class="crd-th">Included Sites</th><th class="crd-th">Share</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>INSEE Recensement 1876 2023</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">21.582</td><td class="crd-td">26,14%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Germany</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">6.770</td><td class="crd-td">8,2%</td></tr>
<tr><td class="crd-td"><strong>Open Domesday Book 1086 England</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">6.184</td><td class="crd-td">7,49%</td></tr>
<tr><td class="crd-td"><strong>ISTAT Italy Comuni Census 2021</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">6.052</td><td class="crd-td">7,33%</td></tr>
<tr><td class="crd-td"><strong>INE Spain Censos Historicos 1857 2021</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">5.978</td><td class="crd-td">7,24%</td></tr>
<tr><td class="crd-td"><strong>Viabundus Premodern Europe 1350 1650</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">5.032</td><td class="crd-td">6,1%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Czechia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">3.337</td><td class="crd-td">4,04%</td></tr>
<tr><td class="crd-td"><strong>ONS UK Built Up Areas Census 2021 2022</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">3.226</td><td class="crd-td">3,91%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Greece</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">2.305</td><td class="crd-td">2,79%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Hungary</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">2.123</td><td class="crd-td">2,57%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Portugal</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">2.089</td><td class="crd-td">2,53%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Poland</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">2.024</td><td class="crd-td">2,45%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Romania</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">2.004</td><td class="crd-td">2,43%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Slovakia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">1.900</td><td class="crd-td">2,3%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Austria</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">1.871</td><td class="crd-td">2,27%</td></tr>
<tr><td class="crd-td"><strong>Buringh European Urban (700-2000)</strong></td><td class="crd-td">Wave 1</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">1.654</td><td class="crd-td">2%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Switzerland</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">1.486</td><td class="crd-td">1,8%</td></tr>
<tr><td class="crd-td"><strong>Euratlas Historical Cities 1700CE</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">1.088</td><td class="crd-td">1,32%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Croatia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">493</td><td class="crd-td">0,6%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Belgium</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">442</td><td class="crd-td">0,54%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Belgium</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">412</td><td class="crd-td">0,5%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Netherlands</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">349</td><td class="crd-td">0,42%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Norway</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">298</td><td class="crd-td">0,36%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Sweden</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">257</td><td class="crd-td">0,31%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Sweden</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">243</td><td class="crd-td">0,29%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Finland</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">221</td><td class="crd-td">0,27%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Slovenia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">206</td><td class="crd-td">0,25%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Bulgaria</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">194</td><td class="crd-td">0,24%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Finland</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">194</td><td class="crd-td">0,24%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Ireland</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">172</td><td class="crd-td">0,21%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Bosnia and Herzegovina</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">168</td><td class="crd-td">0,2%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Denmark</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">161</td><td class="crd-td">0,2%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Norway</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">149</td><td class="crd-td">0,18%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census Serbia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">138</td><td class="crd-td">0,17%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Netherlands</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">132</td><td class="crd-td">0,16%</td></tr>
<tr><td class="crd-td"><strong>Chandler V2 Historical Urban Population</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">119</td><td class="crd-td">0,14%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Serbia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">115</td><td class="crd-td">0,14%</td></tr>
<tr><td class="crd-td"><strong>Euratlas Historical Cities 1300CE</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">99</td><td class="crd-td">0,12%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Luxembourg</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">98</td><td class="crd-td">0,12%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Latvia</strong></td><td class="crd-td">Wave 4</td><td class="crd-td">Primary urban historical archive</td><td class="crd-td">97</td><td class="crd-td">0,12%</td></tr>
<tr><td class="crd-td"><strong>... plus 34 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Source provenance ledger for the 1.943 included European and North Atlantic settlements, 1347-1500 (top 40 of 74 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

At the modern jurisdictional level, five countries — Italy (385 settlements, 19,81%), France (316, 16,26%), Spain (258, 13,28%), Germany (236, 12,15%) and the United Kingdom (163, 8,39%) — together account for 69,89% of the entire gazetteer (Table 3). Poland (71), Belgium (66), the Netherlands (58), Hungary (48) and Portugal (46) make up the second tier of densely documented late mediaeval town networks.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Rank</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Settlements</th><th class="crd-th">Share of Gazetteer</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1</strong></td><td class="crd-td">France</td><td class="crd-td">21.992</td><td class="crd-td">26,64%</td></tr>
<tr><td class="crd-td"><strong>2</strong></td><td class="crd-td">Germany</td><td class="crd-td">10.287</td><td class="crd-td">12,46%</td></tr>
<tr><td class="crd-td"><strong>3</strong></td><td class="crd-td">United Kingdom</td><td class="crd-td">9.633</td><td class="crd-td">11,67%</td></tr>
<tr><td class="crd-td"><strong>4</strong></td><td class="crd-td">Italy</td><td class="crd-td">6.539</td><td class="crd-td">7,92%</td></tr>
<tr><td class="crd-td"><strong>5</strong></td><td class="crd-td">Spain</td><td class="crd-td">6.321</td><td class="crd-td">7,66%</td></tr>
<tr><td class="crd-td"><strong>6</strong></td><td class="crd-td">Czechia</td><td class="crd-td">3.383</td><td class="crd-td">4,1%</td></tr>
<tr><td class="crd-td"><strong>7</strong></td><td class="crd-td">Greece</td><td class="crd-td">2.430</td><td class="crd-td">2,94%</td></tr>
<tr><td class="crd-td"><strong>8</strong></td><td class="crd-td">Poland</td><td class="crd-td">2.352</td><td class="crd-td">2,85%</td></tr>
<tr><td class="crd-td"><strong>9</strong></td><td class="crd-td">Hungary</td><td class="crd-td">2.203</td><td class="crd-td">2,67%</td></tr>
<tr><td class="crd-td"><strong>10</strong></td><td class="crd-td">Portugal</td><td class="crd-td">2.143</td><td class="crd-td">2,6%</td></tr>
<tr><td class="crd-td"><strong>11</strong></td><td class="crd-td">Romania</td><td class="crd-td">2.125</td><td class="crd-td">2,57%</td></tr>
<tr><td class="crd-td"><strong>12</strong></td><td class="crd-td">Slovakia</td><td class="crd-td">1.936</td><td class="crd-td">2,35%</td></tr>
<tr><td class="crd-td"><strong>13</strong></td><td class="crd-td">Austria</td><td class="crd-td">1.911</td><td class="crd-td">2,31%</td></tr>
<tr><td class="crd-td"><strong>14</strong></td><td class="crd-td">Switzerland</td><td class="crd-td">1.535</td><td class="crd-td">1,86%</td></tr>
<tr><td class="crd-td"><strong>15</strong></td><td class="crd-td">Netherlands</td><td class="crd-td">1.191</td><td class="crd-td">1,44%</td></tr>
<tr><td class="crd-td"><strong>-</strong></td><td class="crd-td">Remaining 32 jurisdictions</td><td class="crd-td">6.570</td><td class="crd-td">7,96%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Leading modern jurisdictions by recorded settlement count across the 1347-1500 study domain.</figcaption>
</figure>

# Urban Hierarchy and Largest Cities

Table 4 lists the 25 largest European cities ranked by peak population between 1347 and 1500. Two structural patterns stand out immediately. First, Ottoman imperial consolidation transformed the urban apex of Europe: Istanbul more than doubled from 90k in 1347 (80k in 1400) to 200k in 1500, while Edirne expanded twentyfold from 6,4k in 1347 to 127k in 1500. Second, Italy remained Europe's most balanced polycentric urban heartland, placing 10 cities inside the continental top 25 (Napoli, Milano, Venezia, Genova, Firenze, Palermo, Roma, Bologna, Brescia and Cremona) [@Malanima1998]. Conversely, 10 major fourteenth-century commercial centres in the top 25 — Sevilla, Genova, Gent, Firenze, London, Cordoba, Saloniki, Toledo, Barcelona and Granada — reached their chapter peaks in 1347 or 1400 and stood lower in 1500.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Rank</th><th class="crd-th">City</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coordinates</th><th class="crd-th">1347</th><th class="crd-th">1400</th><th class="crd-th">1500</th><th class="crd-th">Peak (Year)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1</strong></td><td class="crd-td">Paris</td><td class="crd-td">France</td><td class="crd-td">48,86°N, 2,35°E</td><td class="crd-td">222,2k</td><td class="crd-td">280k</td><td class="crd-td">185k</td><td class="crd-td">300k (1382)</td></tr>
<tr><td class="crd-td"><strong>2</strong></td><td class="crd-td">Granada</td><td class="crd-td">Spain</td><td class="crd-td">37,18°N, 3,6°W</td><td class="crd-td">61,5k</td><td class="crd-td">90k</td><td class="crd-td">70k</td><td class="crd-td">200k (1476)</td></tr>
<tr><td class="crd-td"><strong>3</strong></td><td class="crd-td">Istanbul</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">41,02°N, 28,95°E</td><td class="crd-td">90k</td><td class="crd-td">80k</td><td class="crd-td">200k</td><td class="crd-td">200k (1500)</td></tr>
<tr><td class="crd-td"><strong>4</strong></td><td class="crd-td">Napoli</td><td class="crd-td">Italy</td><td class="crd-td">40,83°N, 14,25°E</td><td class="crd-td">52,4k</td><td class="crd-td">45k</td><td class="crd-td">150k</td><td class="crd-td">150k (1500)</td></tr>
<tr><td class="crd-td"><strong>5</strong></td><td class="crd-td">Edirne</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">41,67°N, 26,57°E</td><td class="crd-td">6,4k</td><td class="crd-td">15k</td><td class="crd-td">127k</td><td class="crd-td">127k (1500)</td></tr>
<tr><td class="crd-td"><strong>6</strong></td><td class="crd-td">Venice</td><td class="crd-td">Italy</td><td class="crd-td">45,44°N, 12,32°E</td><td class="crd-td">110k</td><td class="crd-td">110k</td><td class="crd-td">115k</td><td class="crd-td">115k (1500)</td></tr>
<tr><td class="crd-td"><strong>7</strong></td><td class="crd-td">Milano</td><td class="crd-td">Italy</td><td class="crd-td">45,47°N, 9,18°E</td><td class="crd-td">95,2k</td><td class="crd-td">90k</td><td class="crd-td">100k</td><td class="crd-td">100k (1500)</td></tr>
<tr><td class="crd-td"><strong>8</strong></td><td class="crd-td">Venezia</td><td class="crd-td">Italy</td><td class="crd-td">45,45°N, 12,35°E</td><td class="crd-td">71,4k</td><td class="crd-td">55k</td><td class="crd-td">100k</td><td class="crd-td">100k (1500)</td></tr>
<tr><td class="crd-td"><strong>9</strong></td><td class="crd-td">Prague</td><td class="crd-td">Czechia</td><td class="crd-td">50,09°N, 14,42°E</td><td class="crd-td">50k</td><td class="crd-td">95k</td><td class="crd-td">70k</td><td class="crd-td">95k (1378)</td></tr>
<tr><td class="crd-td"><strong>10</strong></td><td class="crd-td">Patrasso</td><td class="crd-td">Greece</td><td class="crd-td">38,22°N, 21,82°E</td><td class="crd-td">69,8k</td><td class="crd-td">73,9k</td><td class="crd-td">80,2k</td><td class="crd-td">80,2k (1500)</td></tr>
<tr><td class="crd-td"><strong>11</strong></td><td class="crd-td">Brugge</td><td class="crd-td">Belgium</td><td class="crd-td">51,21°N, 3,23°E</td><td class="crd-td">37,3k</td><td class="crd-td">60k</td><td class="crd-td">60k</td><td class="crd-td">80k (1437)</td></tr>
<tr><td class="crd-td"><strong>12</strong></td><td class="crd-td">Gent</td><td class="crd-td">Belgium</td><td class="crd-td">51,05°N, 3,73°E</td><td class="crd-td">55,7k</td><td class="crd-td">70k</td><td class="crd-td">80k</td><td class="crd-td">80k (1450)</td></tr>
<tr><td class="crd-td"><strong>13</strong></td><td class="crd-td">Rouen</td><td class="crd-td">France</td><td class="crd-td">49,44°N, 1,1°E</td><td class="crd-td">40,5k</td><td class="crd-td">80k</td><td class="crd-td">50k</td><td class="crd-td">80k (1400)</td></tr>
<tr><td class="crd-td"><strong>14</strong></td><td class="crd-td">Sevilla</td><td class="crd-td">Spain</td><td class="crd-td">37,38°N, 5,98°W</td><td class="crd-td">80k</td><td class="crd-td">70k</td><td class="crd-td">45k</td><td class="crd-td">80k (1347)</td></tr>
<tr><td class="crd-td"><strong>15</strong></td><td class="crd-td">Genova</td><td class="crd-td">Italy</td><td class="crd-td">44,41°N, 8,95°E</td><td class="crd-td">70,8k</td><td class="crd-td">66k</td><td class="crd-td">62k</td><td class="crd-td">78k (1460)</td></tr>
<tr><td class="crd-td"><strong>16</strong></td><td class="crd-td">Lissabon</td><td class="crd-td">Portugal</td><td class="crd-td">38,68°N, 9,23°W</td><td class="crd-td">67,8k</td><td class="crd-td">71,8k</td><td class="crd-td">78k</td><td class="crd-td">78k (1500)</td></tr>
<tr><td class="crd-td"><strong>17</strong></td><td class="crd-td">Valencia</td><td class="crd-td">Spain</td><td class="crd-td">39,47°N, 0,37°W</td><td class="crd-td">32,5k</td><td class="crd-td">40k</td><td class="crd-td">75k</td><td class="crd-td">75k (1500)</td></tr>
<tr><td class="crd-td"><strong>18</strong></td><td class="crd-td">Selanik</td><td class="crd-td">Greece</td><td class="crd-td">40,63°N, 22,98°E</td><td class="crd-td">65,1k</td><td class="crd-td">68,9k</td><td class="crd-td">74,9k</td><td class="crd-td">74,9k (1500)</td></tr>
<tr><td class="crd-td"><strong>19</strong></td><td class="crd-td">Frankfurt</td><td class="crd-td">Germany</td><td class="crd-td">50,08°N, 8,66°E</td><td class="crd-td">61,9k</td><td class="crd-td">65,5k</td><td class="crd-td">71,2k</td><td class="crd-td">71,2k (1500)</td></tr>
<tr><td class="crd-td"><strong>20</strong></td><td class="crd-td">Egriboz</td><td class="crd-td">Greece</td><td class="crd-td">38,48°N, 23,62°E</td><td class="crd-td">67,3k</td><td class="crd-td">68,9k</td><td class="crd-td">70k</td><td class="crd-td">70k (1500)</td></tr>
<tr><td class="crd-td"><strong>21</strong></td><td class="crd-td">Florence</td><td class="crd-td">Italy</td><td class="crd-td">43,77°N, 11,25°E</td><td class="crd-td">55k</td><td class="crd-td">61k</td><td class="crd-td">70k</td><td class="crd-td">70k (1500)</td></tr>
<tr><td class="crd-td"><strong>22</strong></td><td class="crd-td">Granata</td><td class="crd-td">Spain</td><td class="crd-td">37,16°N, 3,58°W</td><td class="crd-td">68,1k</td><td class="crd-td">67,2k</td><td class="crd-td">63,9k</td><td class="crd-td">68,1k (1347)</td></tr>
<tr><td class="crd-td"><strong>23</strong></td><td class="crd-td">Monemvassia</td><td class="crd-td">Greece</td><td class="crd-td">36,68°N, 23,02°E</td><td class="crd-td">65,8k</td><td class="crd-td">65k</td><td class="crd-td">61,9k</td><td class="crd-td">65,8k (1347)</td></tr>
<tr><td class="crd-td"><strong>24</strong></td><td class="crd-td">Lisboa</td><td class="crd-td">Portugal</td><td class="crd-td">38,72°N, 9,13°W</td><td class="crd-td">43,3k</td><td class="crd-td">55k</td><td class="crd-td">65k</td><td class="crd-td">65k (1500)</td></tr>
<tr><td class="crd-td"><strong>25</strong></td><td class="crd-td">London</td><td class="crd-td">United Kingdom</td><td class="crd-td">51,51°N, 0,12°W</td><td class="crd-td">64,5k</td><td class="crd-td">50k</td><td class="crd-td">50k</td><td class="crd-td">65k (1348)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Top 25 European cities ranked by peak population between 1347AD and 1500AD.</figcaption>
</figure>

# Temporal Horizon Coverage and Limitations

Tracking all 82.551 settlements across the five recorded chronological horizons (1347, 1400, 1450, 1492 and 1500) documents how Europe's urban network contracted during the late fourteenth century before surging past its pre-plague ceiling during the second half of the fifteenth century (Table 5). Median settlement size slipped from 2,4k in 1347 to 2k in 1400 and 1450 before climbing to 2,7k in 1492 and 3k in 1500, while total urban population rose by 34,87% over the 153-year window.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Horizon</th><th class="crd-th">Active Cities</th><th class="crd-th">Urban Total</th><th class="crd-th">Median Size</th><th class="crd-th">Largest City</th><th class="crd-th">10k+ Cities</th><th class="crd-th">50k+ Cities</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1347AD</strong></td><td class="crd-td">83.549</td><td class="crd-td">66,27M</td><td class="crd-td">346</td><td class="crd-td">222,2k</td><td class="crd-td">246</td><td class="crd-td">30</td></tr>
<tr><td class="crd-td"><strong>1400AD</strong></td><td class="crd-td">86.821</td><td class="crd-td">54,29M</td><td class="crd-td">238</td><td class="crd-td">280k</td><td class="crd-td">258</td><td class="crd-td">32</td></tr>
<tr><td class="crd-td"><strong>1450AD</strong></td><td class="crd-td">89.228</td><td class="crd-td">60,94M</td><td class="crd-td">270</td><td class="crd-td">165k</td><td class="crd-td">260</td><td class="crd-td">35</td></tr>
<tr><td class="crd-td"><strong>1492AD</strong></td><td class="crd-td">91.474</td><td class="crd-td">69,72M</td><td class="crd-td">316</td><td class="crd-td">185,9k</td><td class="crd-td">301</td><td class="crd-td">37</td></tr>
<tr><td class="crd-td"><strong>1500AD</strong></td><td class="crd-td">91.907</td><td class="crd-td">70,38M</td><td class="crd-td">316</td><td class="crd-td">200k</td><td class="crd-td">338</td><td class="crd-td">40</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Chronological horizon coverage, urban aggregates and city-size thresholds across 1.943 settlements, 1347-1500.</figcaption>
</figure>

Four caveats govern use of this settlement register. First, because 99,49% of entries derive from Buringh's urban historical series [@Buringh2021], the gazetteer captures towns and market boroughs rather than the rural villages and deserted *Wüstungen* where the majority of late mediaeval Europeans lived; sub-regional rural totals in the paired literature review therefore rely on fiscal registers, hearth counts and palaeoecological proxies [@Broadberry2015; @Izdebski2022]. Second, two Icelandic radiocarbon anchors (Rangárbotnar and Svinavath) carry entries only through 1450, which accounts for the slight drop from 1.854 active settlements in 1450 to 1.852 in 1492 before newly emerging towns raise the 1500 total to 1.941. Third, Greenland contains zero urban localities inside the gazetteer because its dispersed Norse farmsteads lay below urban recording thresholds and were abandoned during the fourteenth and fifteenth centuries [@Dugmore2012]. Fourth, interpolated 1347 and 1492 city figures between century benchmarks smooth acute epidemic drops such as the 1348-1350 shock in Florence, London and Siena or the rapid post-1453 repopulation of Ottoman Istanbul.

# Sources
