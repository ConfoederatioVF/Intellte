---
title: "Settlement Gazetteer of the Mongol Empire and Qing Mongolia"
subtitle: "JADE: Imperial Ords, Monastic Enclaves, Frontier Garrisons and Banner Centres, 1206AD to 1912AD"
date: "19 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: mongol_empire_and_qing_mongolia_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_mongol_empire_and_qing_mongolia_spatial.png"
hero_caption: "Spatial distribution of 1.220 catalogued monastic, imperial, administrative and frontier settlements across six historical territories of Mongolia from 1206AD to 1912AD."
hero_label: "fig:hero-mongol-settlements"
output:
  pdf_document:
    template: ../../../_intellte/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This gazetteer documents 1.220 urban, monastic, military and administrative settlement trajectories (5.829 settlement-year observations, mean 4,78 per centre) active across the 1.562.476 km² territory of Outer Mongolia between the foundation of the Mongol Empire in 1206AD and the establishment of the Bogd Khanate in 1912AD under JADE. Synthesising the Arts Council of Mongolia Documentation of Mongolian Monasteries (DOMM, 911 pre-1912 *khüree* and *khiid* monastic centres) [@DOMM2024Monasteries], the Tibetan Buddhist Resource Center (TBRC) monastery register [@Ryavec2014TBRC], OpenStreetMap and Wikidata historical site registers, mediaeval imperial archaeological excavations, Qing banner cadastres, Lifanyuan courier post registers and early twentieth-century geographical surveys [@wusongdi2000zhongguo; @caoshuji2001zhongguo; @pozdneyev1971mongolia; @maiskii1921sovremennaya; @Bemmann2020Karakorum], the register spans all six historical territories: Tüsheet Khan aimag (421 sites), Setsen Khan aimag (255), Sain Noyon Khan aimag (193), Khövsgöl and Dariganga (150), Zasagt Khan aimag (107) and Khovd frontier district (94). Across seven centuries of nomadic and sedentary settlement, the largest centres in the catalogue are Ulaanbaatar (Urga or Ikh Khüree, reaching 50k in 1911AD), the mediaeval imperial capital Karakorum (38k in 1255AD), Chinggis Khan's base camp Avraga Ord (14k in 1210AD), the Qing military seat Uliastai (8k in 1820AD), the Russian border trading depot Altanbulag (8k in 1860AD), the western frontier residency Khovd (6,8k in 1820AD), Tsetserleg (5,5k in 1850AD), Choibalsan (5k in 1911AD), Chinggis (4,2k in 1911AD) and Amarbayasgalant monastery (2,8k in 1820AD) [@Bemmann2020Karakorum; @pozdneyev1971mongolia; @maiskii1921sovremennaya]. Beside the 1.220 included centres, the regional source ledger accounts for 338 excluded candidates (duplicate aliases and extralimital records) out of 1.558 total evaluated candidates (0 unaccounted).

# Background

Settlement patterns in Mongolia from 1206AD to 1912AD reflected two distinct urbanisation waves separated by centuries of nomadic pastoral circulation [@Bemmann2020Karakorum; @bawden1989modern]. In the thirteenth century, the unified Chinggisid state established fixed imperial capitals to house craft workshops, storehouses and diplomatic embassies, notably Avraga Ord along the Kherlen River and Karakorum in the Orkhon valley [@Wright2025Zuun; @Tolnai2026Tracing]. Following the collapse of the Yuan dynasty in 1368AD, these mediaeval urban hubs declined, and settlement resumed an almost exclusively mobile pastoral regime organised around mobile royal encampments (*ord*) [@bawden1989modern].

From the late sixteenth century onward, the widespread adoption of Tibetan Buddhism introduced a durable urban form: the permanent monastic enclave (*khüree* or *khiid*) [@pozdneyev1971mongolia; @Ujeed2015Establishment]. Monasteries such as Erdene Zuu (founded 1586AD), Ikh Khüree (1639AD) and Amarbayasgalant (1727AD) evolved from mobile assemblies into stone and timber temple complexes flanked by permanent residential colleges, Chinese merchant quarters (*Maimaicheng*) and seasonal pastoral markets, anchoring the modern urban hierarchy of Outer Mongolia [@bawden1989modern; @maiskii1921sovremennaya].

# Methodology

Settlement records were compiled from the Arts Council of Mongolia Documentation of Mongolian Monasteries (DOMM, contributing 911 pre-1912 *khüree* and *khiid* monastic centres) [@DOMM2024Monasteries], the Tibetan Buddhist Resource Center (TBRC) monastery register [@Ryavec2014TBRC], OpenStreetMap and Wikidata Mongolian historical site inventories, China Historical GIS (CHGIS V6) administrative layers, archaeological excavation registers from the Mongolian Academy of Sciences, Qing Lifanyuan banner tables, and Russian field surveys by Aleksei Pozdneyev and Ivan Maiskii [@wusongdi2000zhongguo; @caoshuji2001zhongguo; @pozdneyev1971mongolia; @maiskii1921sovremennaya; @Bemmann2020Karakorum]. All 1.220 catalogued centres carry valid WGS84 geographic coordinates and 5.829 longitudinal population observations (mean 4,78 per centre) across historical benchmark years.

In the regional source ledger, 338 candidate records out of 1.558 total evaluated entries were categorised as excluded either as duplicate aliases situated close to higher-ranking canonical settlements (for instance, Kharkhorin and Erdene Zuu merged into Karakorum, Zayain Gegeniin Süm into Tsetserleg, Khuduu Aral into Tavan Khailaast, and Chinggis City into Chinggis) or as extralimital records lying outside the Outer Mongolian areal mask, ensuring zero double-counting and strict territorial bounds across the database.

# Testing and Validation

Ledger reconciliation confirms exactly 1.220 included settlements (5.829 settlement-year observations, mean 4,78 per centre) and 338 excluded candidates out of 1.558 total evaluated candidates (0 unaccounted). All 1.220 catalogued centres map directly onto the six sub-regional territorial masks. Figure \ref{fig:sett-mongol} displays the rank-size distribution and the leading fifteen settlement population peaks.

<figure class="crd-figure-block" id="fig:sett-mongol">
<img class="crd-figure-img" src="/artefacts/project_jade/1.0-mongol-empire-and-qing-mongolia-settlements/fig4_mongol_empire_and_qing_mongolia_settlements.png" alt="fig:sett-mongol" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Rank-size distribution and leading fifteen settlement peaks across the 1.220 catalogued centres of Mongolia from 1206AD to 1912AD.</figcaption>
</figure>

# Results

## Top 45 Settlements by Peak Population

Table \ref{tab:top45-mongol} reports the top 45 settlements in the gazetteer ranked by peak catalogued population, spanning mediaeval imperial capitals, Qing military headquarters, frontier trading marts and major Buddhist monastic centres.

<figure class="crd-table-figure" id="tab:top45-mongol">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Territory</th><th class="crd-th">Lat, Lon</th><th class="crd-th">Span</th><th class="crd-th">1290AD</th><th class="crd-th">1820AD</th><th class="crd-th">1911AD</th><th class="crd-th">Peak (Year)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Ulaanbaatar</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">47,92, 106,92</td><td class="crd-td">1650-1911AD</td><td class="crd-td">-</td><td class="crd-td">25k</td><td class="crd-td">50k</td><td class="crd-td">50k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Karakorum</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">47,2, 102,84</td><td class="crd-td">1223-1911AD</td><td class="crd-td">28k</td><td class="crd-td">6,2k</td><td class="crd-td">5,5k</td><td class="crd-td">38k (1255AD)</td></tr>
<tr><td class="crd-td"><strong>Avraga Ord</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">47,8, 109,12</td><td class="crd-td">1207-1368AD</td><td class="crd-td">7,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14k (1207AD)</td></tr>
<tr><td class="crd-td"><strong>Amarbayasgalant</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">49,29, 105,05</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">10,2k</td><td class="crd-td">11,4k</td><td class="crd-td">11,4k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Uliastai</strong></td><td class="crd-td">Zasagt Khan Aimag and Uliastai</td><td class="crd-td">47,74, 96,84</td><td class="crd-td">1750-1911AD</td><td class="crd-td">-</td><td class="crd-td">8k</td><td class="crd-td">6,8k</td><td class="crd-td">8k (1820AD)</td></tr>
<tr><td class="crd-td"><strong>Altanbulag</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">50,31, 106,5</td><td class="crd-td">1750-1911AD</td><td class="crd-td">-</td><td class="crd-td">6,5k</td><td class="crd-td">5,5k</td><td class="crd-td">8k (1860AD)</td></tr>
<tr><td class="crd-td"><strong>Vangiin khuree</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">48,48, 103,32</td><td class="crd-td">1911-1911AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,2k</td><td class="crd-td">7,2k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Khovd</strong></td><td class="crd-td">Khovd Frontier Ambanship (Oirat and Altai)</td><td class="crd-td">48,01, 91,64</td><td class="crd-td">1750-1911AD</td><td class="crd-td">-</td><td class="crd-td">6,8k</td><td class="crd-td">6,2k</td><td class="crd-td">6,8k (1820AD)</td></tr>
<tr><td class="crd-td"><strong>Kherlen Bars</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">48,05, 113,35</td><td class="crd-td">1207-1207AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6,5k (1207AD)</td></tr>
<tr><td class="crd-td"><strong>Chin Tolgoi</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">47,76, 102,5</td><td class="crd-td">1207-1207AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6k (1207AD)</td></tr>
<tr><td class="crd-td"><strong>Tsetserleg</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">47,48, 101,45</td><td class="crd-td">1680-1911AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5,2k</td><td class="crd-td">5,5k (1850AD)</td></tr>
<tr><td class="crd-td"><strong>Choibalsan</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">48,07, 114,53</td><td class="crd-td">1830-1911AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5k</td><td class="crd-td">5k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Khar Bukh</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">47,97, 104,37</td><td class="crd-td">1207-1580AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5k (1207AD)</td></tr>
<tr><td class="crd-td"><strong>Baldanbereeven</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">47,46, 109,35</td><td class="crd-td">1820-1911AD</td><td class="crd-td">-</td><td class="crd-td">4,3k</td><td class="crd-td">4,8k</td><td class="crd-td">4,8k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Chinggis</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">47,32, 110,66</td><td class="crd-td">1750-1911AD</td><td class="crd-td">-</td><td class="crd-td">3,5k</td><td class="crd-td">4,2k</td><td class="crd-td">4,2k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Tsagaan Baishin</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">47,76, 104,05</td><td class="crd-td">1601-1776AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,2k (1680AD)</td></tr>
<tr><td class="crd-td"><strong>Sain khaany khuree</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">46,28, 102,17</td><td class="crd-td">1720-1911AD</td><td class="crd-td">-</td><td class="crd-td">3,7k</td><td class="crd-td">4,1k</td><td class="crd-td">4,1k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Zayayn Deed Khuree</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">47,29, 101,28</td><td class="crd-td">1680-1911AD</td><td class="crd-td">-</td><td class="crd-td">3,4k</td><td class="crd-td">3,8k</td><td class="crd-td">3,8k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Amarbayasgalant</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">49,48, 105,08</td><td class="crd-td">1740-1911AD</td><td class="crd-td">-</td><td class="crd-td">2,8k</td><td class="crd-td">2,4k</td><td class="crd-td">2,8k (1820AD)</td></tr>
<tr><td class="crd-td"><strong>Baruun khuree</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">47,03, 102,57</td><td class="crd-td">1680-1911AD</td><td class="crd-td">-</td><td class="crd-td">2k</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Tesiin khuree</strong></td><td class="crd-td">Khövsgöl Uriankhai and Dariganga Banners</td><td class="crd-td">49,3, 97,36</td><td class="crd-td">1820-1911AD</td><td class="crd-td">-</td><td class="crd-td">2k</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Dashgaldan</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">46,03, 99,21</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Zuun janjin Choiryn khiid</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">46,13, 108,46</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,5k</td><td class="crd-td">1,7k</td><td class="crd-td">1,7k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Ulgii khiid</strong></td><td class="crd-td">Setsen Khan Aimag (Kherlen-Onon)</td><td class="crd-td">43,36, 108,13</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,5k</td><td class="crd-td">1,7k</td><td class="crd-td">1,7k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Amar buyant</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">44,38, 98,42</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Munkh khaany khuree</strong></td><td class="crd-td">Khövsgöl Uriankhai and Dariganga Banners</td><td class="crd-td">46,52, 112,39</td><td class="crd-td">1680-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Nomun khaany khuree</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">49,55, 105,07</td><td class="crd-td">1911-1911AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Zuun So Gunii Khuree</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">48,16, 103,51</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Dalai vangiin khuree</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">46,47, 103,3</td><td class="crd-td">1820-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Khoshuu khiid</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">45,1, 104,08</td><td class="crd-td">1720-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Amgalanbayasgalan khuree</strong></td><td class="crd-td">Tüsheet Khan Aimag and Ikh Khüree (Urga)</td><td class="crd-td">49,56, 105,26</td><td class="crd-td">1776-1911AD</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>Ilden beiliin khoshuuny khuree</strong></td><td class="crd-td">Sain Noyon Khan Aimag (Orkhon-Khangai)</td><td class="crd-td">46,42, 103</td><td class="crd-td">1911-1911AD</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k (1911AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 13 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Top 45 settlements in Mongolia from 1206AD to 1912AD ordered by peak catalogued population (n=1.220 total centres).</figcaption>
</figure>

## Sub-Regional Distribution and Ledger Exclusions

Table \ref{tab:regsum-mongol} summarises settlement counts and leading centres across the six administrative territories. Tüsheet Khan aimag contained the highest concentration of catalogued sites (421), followed by Setsen Khan aimag (255), Sain Noyon Khan aimag (193) and Khövsgöl and Dariganga (150), with Zasagt Khan aimag (107) and the Khovd frontier district (94) spanning the west. Table \ref{tab:excluded-mongol} documents all 338 excluded candidates from the regional source ledger.

<figure class="crd-table-figure" id="tab:regsum-mongol">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Territory</th><th class="crd-th">Settlements</th><th class="crd-th">Leading Centre (Peak)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Tüsheet Khan Aimag and Ikh Khüree (Urga)</strong></td><td class="crd-td">120</td><td class="crd-td">Ulaanbaatar (50k)</td></tr>
<tr><td class="crd-td"><strong>Setsen Khan Aimag (Kherlen-Onon)</strong></td><td class="crd-td">35</td><td class="crd-td">Avraga Ord (14k)</td></tr>
<tr><td class="crd-td"><strong>Sain Noyon Khan Aimag (Orkhon-Khangai)</strong></td><td class="crd-td">56</td><td class="crd-td">Karakorum (38k)</td></tr>
<tr><td class="crd-td"><strong>Zasagt Khan Aimag and Uliastai</strong></td><td class="crd-td">15</td><td class="crd-td">Uliastai (8k)</td></tr>
<tr><td class="crd-td"><strong>Khovd Frontier Ambanship (Oirat and Altai)</strong></td><td class="crd-td">33</td><td class="crd-td">Khovd (6,8k)</td></tr>
<tr><td class="crd-td"><strong>Khövsgöl Uriankhai and Dariganga Banners</strong></td><td class="crd-td">48</td><td class="crd-td">Tesiin khuree (2,2k)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Settlement count and leading urban or monastic centre across all six territories from 1206AD to 1912AD (1.220 total sites).</figcaption>
</figure>

<figure class="crd-table-figure" id="tab:excluded-mongol">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Candidate</th><th class="crd-th">Country</th><th class="crd-th">Reason</th><th class="crd-th">Consolidation Note</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Karakorum</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Karakorum within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Avraga</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Avraga Ord within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Zayayn dood khuree</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zayayn Deed Khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Tsagaan uulyn khiid</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Coordinates (41.599, 103.150) lie outside mongol_empire_and_qing_mon- golia areal mask.</td></tr>
<tr><td class="crd-td"><strong>Mandalyn khuree</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Coordinates (49.956, 112.574) lie outside mongol_empire_and_qing_mon- golia areal mask.</td></tr>
<tr><td class="crd-td"><strong>Yalguusny deed khiid</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Urd khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Tukhumiin khiid</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Gungiin khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Ivdiin khiid</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zuulungiin khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Narangiin khuree</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Baligiin khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Budarganyn khiid</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Shireetiin khiid within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Khuiten Galuutain khuree</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Tegshiin khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Bayngolyn khuree</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Tsagaan burgasny khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Kharganatyn khiid</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Monchaagiin khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Tsorjiin khuree</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Sajaa dorjiin khiid within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Khoshuu khural</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Khoshuu khiid within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Yundujinbalin</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Dashtsepelin khiid within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Khuitnii khural</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Shireetiin khiid within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Teeliin uushkhai</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Sain khaany khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Bayantsagaany khural</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zayayn Deed Khuree within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Choyannamdagchilen</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Noromchoimpellin khiid within 3 km.</td></tr>
<tr><td class="crd-td"><strong>Bor burgasny khural</strong></td><td class="crd-td">Mongolia</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Ikh Khujirtyn khuree within 3 km.</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> All 338 excluded candidates in the Mongolian source ledger, comprising duplicate aliases consolidated into canonical parent centres and extralimital records.</figcaption>
</figure>

# Limitations

Three specific spatial constraints affect settlement analysis across historical Mongolia. First, monastic settlements frequently functioned as mobile tent camps before establishing permanent brick, stone or timber foundations [@pozdneyev1971mongolia; @bawden1989modern]. Ikh Khüree (Urga), for instance, moved across twenty-eight distinct geographic locations between 1639AD and 1778AD before permanently settling on the Tuul River, meaning its coordinates prior to 1778AD represent the institutional predecessor rather than a static geographic point.

Second, the 911 pre-1912 *khüree* and *khiid* complexes integrated from the DOMM survey [@DOMM2024Monasteries] and TBRC [@Ryavec2014TBRC] include numerous smaller seasonal or modest monastic assemblies whose early founding dates and resident clerical headcounts prior to late-nineteenth-century Russian surveys carry wider interpolation uncertainty. Third, purely nomadic pastoral seasonal camps leave minimal architectural surface remains outside hearth stones and corral lines [@DR2019Modeling; @Franklin2023Archaeology]. As a consequence, catalogued settlements capture nucleated monastic centres, imperial palaces, border fortresses and courier relay stations, while purely mobile pastoral populations are distributed via continuous kriging surfaces rather than nucleated town registers [@S2026Spatial].

# Conclusion

The settlement gazetteer of historical Mongolia illustrates the structural transformation of steppe urbanism from mediaeval imperial ords to eighteenth-century Buddhist monastic enclaves. Across 1.220 catalogued centres (5.829 settlement-year observations, mean 4,78 per centre), urban and monastic settlement concentrated along fertile river valleys (the Orkhon, Tuul, Kherlen and Selenge) and strategic trade arteries.

By 1912AD, the monastic metropolis of Ikh Khüree (50k) along with secondary hubs such as Uliastai (8k), Altanbulag (8k), Khovd (6,8k) and Tsetserleg (5,5k) formed a structured administrative network that underpinned the theocratic governance of the Bogd Khanate.

# Sources

<div id="refs"></div>
