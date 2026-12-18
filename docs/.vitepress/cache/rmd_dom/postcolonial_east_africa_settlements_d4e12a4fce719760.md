---
title: "Post-Colonial East Africa (1961-Present)"
subtitle: "Settlement Gazetteer Across Twelve East African Countries (1961-2025)"
date: "23 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org

bibliography: postcolonial_east_africa_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true

hero_figure: "figures/fig_01_map.png"
hero_caption: "Spatial distribution of 1.880 assessed towns and agglomerations across Uganda, Kenya, Tanzania, Rwanda, Burundi and border zones from 1961AD to 2025AD."
hero_label: "fig:hero-settlements-east-africa"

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
    template: ../../../_intellte/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This gazetteer compiles coordinates, spatial scope classifications and multi-decade population series for 1.880 assessed towns and metropolitan agglomerations across twelve East and Central African countries between 1961AD and 2025AD. Screened from 2.826 candidate municipal and urban entries (946 duplicate aliases excluded), the retained ledger spans 7.163 dated observations across 1.838 city-proper units and 42 metropolitan agglomerations. Active interpolated entries rise from 1.187 towns in 1961AD to 1.199 in 1991AD, 1.223 in 2000AD, 1.276 in 2015AD and 1.240 in 2025AD, documenting urban hierarchies from primate national capitals such as Nairobi, Dar es Salaam, Kampala, Kigali and Bujumbura down to rural market towns across Uganda, Kenya, Tanzania, Rwanda, Burundi and adjacent border corridors.



# Background

Reconstructing urban settlement hierarchies in post-colonial East Africa requires harmonising statutory municipal census divisions with satellite-detected built-up footprints [@KNBS2019KenyaCensus; @NBSTanzania2022Census; @UBOS2024UgandaCensus; @OECD2024Africapolis]. Whereas administrative city limits in Nairobi, Dar es Salaam, Kampala, Kigali and Bujumbura capture core municipal districts, rapid peri-urban expansion after 1990AD pushed urban populations far beyond colonial town boundaries into surrounding counties and highland corridors [@Bank2012EastAfrican; @Bank2017RwandaEconomic; @Hayashi2007LongTerm]. Compiling both city-proper census series and metropolitan agglomerations within a single ledger preserves comparability across all twelve jurisdictions inside the East African study rectangle [@Tatem2007HighResolution; @Runfola2020GeoBoundaries].

# Methodology

## Candidate Screening and Territorial Scope

Candidate urban records were screened from KNBS, NBS/OCGS, UBOS, NISR and ISTEEBU census volumes, UNSD Demographic Yearbook tables and Africapolis [@KNBS2019KenyaCensus; @NBSTanzania2022Census; @UBOS2024UgandaCensus; @OECD2024Africapolis]. Of 2.826 candidates within the 1.743.957 km² study frame, 946 overlapping synonym records were merged or excluded, retaining 1.880 assessed settlements across 7.163 observations. Five core republics account for 1.735 entries - Tanzania (522), Uganda (519), Kenya (418), Burundi (198) and Rwanda (78) - alongside 145 adjacent border-zone towns in eastern Democratic Republic of the Congo (112), Malawi (10), Zambia (6), South Sudan (6), Somalia (4), Ethiopia (4) and Mozambique (3).

## Interpolation and Scope Conventions

Each entry reports either municipal city-proper populations (*City*) or continuous morphological agglomerations (*Metro*). Regional tables present linearly interpolated populations at four benchmark dates (1961AD, 1981AD, 2000AD and 2025AD) alongside each entry's peak population and peak year; benchmarks outside a town's observed span are marked with a hyphen (-). Notice that in densely farmed Lake Victoria, Mount Kenya, Mount Elgon and northern Burundi corridors, Africapolis morphological clusters merge extensive rural-urban settlements into multi-million conurbations (such as Kisumu, Embu, Mbale and Kayanza) that far exceed statutory town boundaries [@OECD2024Africapolis].

# Testing and Validation

Rank-size regression across the upper 180 urban peaks yields $q = 1,06$ ($R^2 = 0,99$), while full-sample regression across all 1.880 entries yields $q = 1,14$ ($R^2 = 0,95$), aligning closely with the 1.764 spatially deduplicated centres plotted in Figure \ref{fig:settlements-rank} [@Hayashi2007LongTerm; @OECD2024Africapolis]. Cross-checking city-proper and metropolitan entries confirms zero duplicate alias keys and clear separation between municipal and agglomeration series [@KNBS2019KenyaCensus; @UBOS2024UgandaCensus].

<figure class="crd-figure-block" id="fig:settlements-rank">
<img class="crd-figure-img" src="/artefacts/project_nicethi/1.0-postcolonial-east-africa-settlements/fig_03_rank_size.png" alt="fig:settlements-rank" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Zipf rank-size curve across 1.764 deduplicated urban settlements (upper-tier q = 1,06, R² = 0,99) and top ten sub-regional densities in 2025AD.</figcaption>
</figure>

# Results

## Country-Level Urban Ledger Summary

Table \ref{tab:country-summary-gazetteer} summarises settlement counts, city-proper versus metropolitan splits, observation totals and active interpolated counts at four benchmarks across all twelve countries in the gazetteer.

<figure class="crd-table-figure" id="tab:country-summary-gazetteer">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Polity</th><th class="crd-th">Sites</th><th class="crd-th">City</th><th class="crd-th">Metro</th><th class="crd-th">Obs</th><th class="crd-th">1961AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Leading Entry</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kenya</strong></td><td class="crd-td">418</td><td class="crd-td">389</td><td class="crd-td">29</td><td class="crd-td">1.540</td><td class="crd-td">296</td><td class="crd-td">309</td><td class="crd-td">138</td><td class="crd-td">Kisumu (17,56M)</td></tr>
<tr><td class="crd-td"><strong>Tanzania</strong></td><td class="crd-td">522</td><td class="crd-td">521</td><td class="crd-td">1</td><td class="crd-td">2.371</td><td class="crd-td">318</td><td class="crd-td">325</td><td class="crd-td">487</td><td class="crd-td">Dar es Salaam (Agglomeration) (6,89M)</td></tr>
<tr><td class="crd-td"><strong>Uganda</strong></td><td class="crd-td">519</td><td class="crd-td">511</td><td class="crd-td">8</td><td class="crd-td">1.751</td><td class="crd-td">297</td><td class="crd-td">303</td><td class="crd-td">316</td><td class="crd-td">Kampala (Agglomeration) (6,11M)</td></tr>
<tr><td class="crd-td"><strong>Rwanda</strong></td><td class="crd-td">78</td><td class="crd-td">77</td><td class="crd-td">1</td><td class="crd-td">363</td><td class="crd-td">65</td><td class="crd-td">68</td><td class="crd-td">45</td><td class="crd-td">Kigali (Agglomeration) (3,62M)</td></tr>
<tr><td class="crd-td"><strong>Burundi</strong></td><td class="crd-td">198</td><td class="crd-td">195</td><td class="crd-td">3</td><td class="crd-td">503</td><td class="crd-td">118</td><td class="crd-td">120</td><td class="crd-td">117</td><td class="crd-td">Kayanza (Agglomeration) (3,86M)</td></tr>
<tr><td class="crd-td"><strong>DR Congo</strong></td><td class="crd-td">112</td><td class="crd-td">112</td><td class="crd-td">0</td><td class="crd-td">483</td><td class="crd-td">69</td><td class="crd-td">71</td><td class="crd-td">107</td><td class="crd-td">Goma (1,77M)</td></tr>
<tr><td class="crd-td"><strong>Malawi</strong></td><td class="crd-td">10</td><td class="crd-td">10</td><td class="crd-td">0</td><td class="crd-td">42</td><td class="crd-td">6</td><td class="crd-td">8</td><td class="crd-td">9</td><td class="crd-td">Kilupula TA west (124,1k)</td></tr>
<tr><td class="crd-td"><strong>Zambia</strong></td><td class="crd-td">6</td><td class="crd-td">6</td><td class="crd-td">0</td><td class="crd-td">32</td><td class="crd-td">5</td><td class="crd-td">6</td><td class="crd-td">4</td><td class="crd-td">Nakonde/Tunduma [ZMB] (105,9k)</td></tr>
<tr><td class="crd-td"><strong>South Sudan</strong></td><td class="crd-td">6</td><td class="crd-td">6</td><td class="crd-td">0</td><td class="crd-td">35</td><td class="crd-td">5</td><td class="crd-td">5</td><td class="crd-td">6</td><td class="crd-td">Yei (93,7k)</td></tr>
<tr><td class="crd-td"><strong>Somalia</strong></td><td class="crd-td">4</td><td class="crd-td">4</td><td class="crd-td">0</td><td class="crd-td">16</td><td class="crd-td">4</td><td class="crd-td">4</td><td class="crd-td">4</td><td class="crd-td">Dhoobaale (93,5k)</td></tr>
<tr><td class="crd-td"><strong>Ethiopia</strong></td><td class="crd-td">4</td><td class="crd-td">4</td><td class="crd-td">0</td><td class="crd-td">16</td><td class="crd-td">2</td><td class="crd-td">2</td><td class="crd-td">4</td><td class="crd-td">Hilaweyn Refugee Camp (46k)</td></tr>
<tr><td class="crd-td"><strong>Mozambique</strong></td><td class="crd-td">3</td><td class="crd-td">3</td><td class="crd-td">0</td><td class="crd-td">11</td><td class="crd-td">2</td><td class="crd-td">2</td><td class="crd-td">3</td><td class="crd-td">Palma sede (40k)</td></tr>
<tr><td class="crd-td"><strong>All Countries</strong></td><td class="crd-td">1.880</td><td class="crd-td">1.838</td><td class="crd-td">42</td><td class="crd-td">7.163</td><td class="crd-td">1.187</td><td class="crd-td">1.223</td><td class="crd-td">1.240</td><td class="crd-td">Kisumu / Nairobi (17,56M / 15,95M)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Country-level summary of assessed settlements, spatial scopes, dated observations and active counts at 1961AD, 2000AD and 2025AD.</figcaption>
</figure>

## Kenya Urban Hierarchy

Table \ref{tab:gaz-kenya} records all 418 assessed towns and agglomerations in Kenya (389 city-proper and 29 metropolitan entries), led by Nairobi (4,4M city-proper in 2019; 15,95M agglomeration in 2025AD), Mombasa (2,13M agglomeration), Nakuru (2,31M), Kisumu and Eldoret [@KNBS2019KenyaCensus; @Clark2013TransitionsAdulthood].

<figure class="crd-table-figure" id="tab:gaz-kenya">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kisumu</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,04, 34,71</td><td class="crd-td">22,3k</td><td class="crd-td">160k</td><td class="crd-td">332,4k</td><td class="crd-td">17,56M</td><td class="crd-td">17,56M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nairobi (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,2, 36,79</td><td class="crd-td">318,9k</td><td class="crd-td">915,5k</td><td class="crd-td">3,02M</td><td class="crd-td">15,95M</td><td class="crd-td">15,95M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Embu</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,29, 37,66</td><td class="crd-td">3,8k</td><td class="crd-td">17,8k</td><td class="crd-td">109,7k</td><td class="crd-td">-</td><td class="crd-td">4,46M (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Nairobi</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,2, 36,79</td><td class="crd-td">336,6k</td><td class="crd-td">883,2k</td><td class="crd-td">1,81M</td><td class="crd-td">-</td><td class="crd-td">4,4M (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Nakuru</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,33, 36,04</td><td class="crd-td">35,6k</td><td class="crd-td">105,1k</td><td class="crd-td">427,7k</td><td class="crd-td">2,31M</td><td class="crd-td">2,31M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mombasa (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -3,99, 39,71</td><td class="crd-td">170,6k</td><td class="crd-td">363,2k</td><td class="crd-td">711k</td><td class="crd-td">2,13M</td><td class="crd-td">2,13M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kikima</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,57, 37,47</td><td class="crd-td">664</td><td class="crd-td">1,3k</td><td class="crd-td">17,2k</td><td class="crd-td">-</td><td class="crd-td">1,23M (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Mombasa</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -3,99, 39,71</td><td class="crd-td">185,2k</td><td class="crd-td">365,3k</td><td class="crd-td">689,1k</td><td class="crd-td">-</td><td class="crd-td">1,21M (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Nakuru (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -0,33, 36,04</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">570,6k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Naivasha</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,68, 36,43</td><td class="crd-td">5,4k</td><td class="crd-td">15,4k</td><td class="crd-td">38,4k</td><td class="crd-td">-</td><td class="crd-td">493,3k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Ruiru</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,15, 36,96</td><td class="crd-td">1,7k</td><td class="crd-td">6k</td><td class="crd-td">95,6k</td><td class="crd-td">-</td><td class="crd-td">490,1k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Ruiru (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,15, 36,96</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">490k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Eldoret</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: 0,52, 35,27</td><td class="crd-td">14,4k</td><td class="crd-td">62,8k</td><td class="crd-td">175,1k</td><td class="crd-td">-</td><td class="crd-td">475,7k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Eldoret (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: 0,52, 35,27</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">475,7k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Molo</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,45, 35,52</td><td class="crd-td">4,3k</td><td class="crd-td">8,4k</td><td class="crd-td">47,6k</td><td class="crd-td">417,2k</td><td class="crd-td">417,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Malindi</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -3,2, 40,1</td><td class="crd-td">7,9k</td><td class="crd-td">25,2k</td><td class="crd-td">83,1k</td><td class="crd-td">399,7k</td><td class="crd-td">399,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kisumu (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -0,04, 34,71</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">397,9k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Thika</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,06, 37,1</td><td class="crd-td">12,6k</td><td class="crd-td">44,2k</td><td class="crd-td">91,9k</td><td class="crd-td">-</td><td class="crd-td">358,2k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Kitui</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,29, 38,03</td><td class="crd-td">2,6k</td><td class="crd-td">6,8k</td><td class="crd-td">49,5k</td><td class="crd-td">357,4k</td><td class="crd-td">357,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kikuyu</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,25, 36,66</td><td class="crd-td">41k</td><td class="crd-td">101,6k</td><td class="crd-td">160,5k</td><td class="crd-td">-</td><td class="crd-td">323,9k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Kikuyu (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,25, 36,66</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">323,8k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Nanyuky</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,1, 37,03</td><td class="crd-td">8,8k</td><td class="crd-td">19,9k</td><td class="crd-td">62,6k</td><td class="crd-td">321,7k</td><td class="crd-td">321,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nyahururu</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,21, 36,39</td><td class="crd-td">6k</td><td class="crd-td">11,9k</td><td class="crd-td">68,7k</td><td class="crd-td">-</td><td class="crd-td">317,5k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Kakuma</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: 3,73, 34,81</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">69,2k</td><td class="crd-td">284,5k</td><td class="crd-td">284,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Thika (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,06, 37,1</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">248,9k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Kilifi</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -3,63, 39,85</td><td class="crd-td">2,4k</td><td class="crd-td">9,6k</td><td class="crd-td">31,7k</td><td class="crd-td">232,6k</td><td class="crd-td">232,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kangundo (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,3, 37,35</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">218,6k (2009AD)</td></tr>
<tr><td class="crd-td"><strong>Naivasha (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -0,68, 36,43</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">198,4k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Karuri</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,18, 36,76</td><td class="crd-td">5,3k</td><td class="crd-td">12,2k</td><td class="crd-td">28,5k</td><td class="crd-td">-</td><td class="crd-td">194,3k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Karuri (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,18, 36,76</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">194,3k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Matuu</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,07, 37,33</td><td class="crd-td">2k</td><td class="crd-td">3,8k</td><td class="crd-td">5,8k</td><td class="crd-td">-</td><td class="crd-td">183,3k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Garissa</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -0,45, 39,66</td><td class="crd-td">7,1k</td><td class="crd-td">16,9k</td><td class="crd-td">57,7k</td><td class="crd-td">181,8k</td><td class="crd-td">181,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ongata Rongai</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,4, 36,76</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">36,3k</td><td class="crd-td">-</td><td class="crd-td">172,6k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Ongata Rongai (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,4, 36,76</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">172,5k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Mariakani</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -3,9, 39,51</td><td class="crd-td">3,6k</td><td class="crd-td">7k</td><td class="crd-td">29,7k</td><td class="crd-td">-</td><td class="crd-td">166k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Kitale</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: 1,02, 35,01</td><td class="crd-td">9,6k</td><td class="crd-td">33,9k</td><td class="crd-td">66,7k</td><td class="crd-td">-</td><td class="crd-td">162,2k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Kitale (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: 1,02, 35,01</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">162,2k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Juja</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -1,1, 37,01</td><td class="crd-td">2,5k</td><td class="crd-td">4,3k</td><td class="crd-td">9,4k</td><td class="crd-td">-</td><td class="crd-td">156k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Juja (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">KEN: -1,1, 37,01</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">156k (2019AD)</td></tr>
<tr><td class="crd-td"><strong>Kaloleni</strong></td><td class="crd-td">City</td><td class="crd-td">KEN: -3,82, 39,63</td><td class="crd-td">2,1k</td><td class="crd-td">3,3k</td><td class="crd-td">4,5k</td><td class="crd-td">155,7k</td><td class="crd-td">155,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 378 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Assessed settlements and metropolitan agglomerations in Kenya (1961AD to 2025AD) (top 40 of 418 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Tanzania and Zanzibar Urban Hierarchy

Table \ref{tab:gaz-tanzania} documents all 522 settlements across mainland Tanzania and Zanzibar (521 city-proper and one metropolitan entry), headed by Dar es Salaam (5,38M municipal in 2022; 6,89M agglomeration in 2025AD), Mwanza (1,25M), Arusha (1,16M), Zanzibar (840,1k) and Dodoma (765,2k) [@NBSTanzania2022Census; @Masanja2014RuralUrban].

<figure class="crd-table-figure" id="tab:gaz-tanzania">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Dar es Salaam (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">TZA: -6,81, 39,18</td><td class="crd-td">178,8k</td><td class="crd-td">833,9k</td><td class="crd-td">2,21M</td><td class="crd-td">6,89M</td><td class="crd-td">6,89M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Dar es Salaam</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -6,81, 39,18</td><td class="crd-td">143,4k</td><td class="crd-td">813,1k</td><td class="crd-td">1,75M</td><td class="crd-td">-</td><td class="crd-td">5,38M (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Mwanza</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -2,55, 32,95</td><td class="crd-td">25,6k</td><td class="crd-td">117,3k</td><td class="crd-td">377,6k</td><td class="crd-td">1,25M</td><td class="crd-td">1,25M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Arusha</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,38, 36,71</td><td class="crd-td">16,3k</td><td class="crd-td">64,2k</td><td class="crd-td">430,5k</td><td class="crd-td">1,16M</td><td class="crd-td">1,16M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Zanzibar</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -6,11, 39,22</td><td class="crd-td">62,4k</td><td class="crd-td">123,1k</td><td class="crd-td">346,1k</td><td class="crd-td">840,1k</td><td class="crd-td">840,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Dodoma</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -6,13, 35,73</td><td class="crd-td">17k</td><td class="crd-td">53,6k</td><td class="crd-td">150,8k</td><td class="crd-td">464,3k</td><td class="crd-td">765,2k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Moshi</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,32, 37,37</td><td class="crd-td">18,1k</td><td class="crd-td">58,5k</td><td class="crd-td">255,2k</td><td class="crd-td">678,7k</td><td class="crd-td">678,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mbeya</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -8,96, 33,35</td><td class="crd-td">12,7k</td><td class="crd-td">86,3k</td><td class="crd-td">253,1k</td><td class="crd-td">485,1k</td><td class="crd-td">541,6k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Morogoro</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -6,78, 37,66</td><td class="crd-td">18,6k</td><td class="crd-td">82,7k</td><td class="crd-td">219,5k</td><td class="crd-td">456,6k</td><td class="crd-td">471,4k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Mbomai</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,21, 37,62</td><td class="crd-td">114,9k</td><td class="crd-td">239,3k</td><td class="crd-td">357,6k</td><td class="crd-td">448,5k</td><td class="crd-td">454,2k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Kahama</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,83, 32,6</td><td class="crd-td">4,5k</td><td class="crd-td">9,6k</td><td class="crd-td">56,7k</td><td class="crd-td">159,5k</td><td class="crd-td">453,7k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Tanga</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -5,07, 39,1</td><td class="crd-td">56,5k</td><td class="crd-td">113,6k</td><td class="crd-td">167,5k</td><td class="crd-td">-</td><td class="crd-td">393,4k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Geita</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -2,9, 32,23</td><td class="crd-td">5,6k</td><td class="crd-td">22,9k</td><td class="crd-td">45,6k</td><td class="crd-td">184k</td><td class="crd-td">318k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Tanga 1</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -5,1, 39,1</td><td class="crd-td">45,4k</td><td class="crd-td">78,4k</td><td class="crd-td">194,4k</td><td class="crd-td">299,7k</td><td class="crd-td">299,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kigoma</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -4,86, 29,64</td><td class="crd-td">18,2k</td><td class="crd-td">43k</td><td class="crd-td">132,6k</td><td class="crd-td">288,9k</td><td class="crd-td">288,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Songea</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -10,67, 35,64</td><td class="crd-td">9,9k</td><td class="crd-td">31,4k</td><td class="crd-td">92,9k</td><td class="crd-td">267k</td><td class="crd-td">286,3k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Kibaha</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -6,77, 38,92</td><td class="crd-td">10,7k</td><td class="crd-td">26,2k</td><td class="crd-td">41k</td><td class="crd-td">-</td><td class="crd-td">265,4k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Bariadi</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -2,82, 33,99</td><td class="crd-td">2,4k</td><td class="crd-td">8,3k</td><td class="crd-td">30,3k</td><td class="crd-td">76,4k</td><td class="crd-td">260,9k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Mpanda</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -6,35, 31,07</td><td class="crd-td">7,3k</td><td class="crd-td">16,4k</td><td class="crd-td">42,6k</td><td class="crd-td">242,3k</td><td class="crd-td">242,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Tabora</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -5,03, 32,81</td><td class="crd-td">18,1k</td><td class="crd-td">84,3k</td><td class="crd-td">124,2k</td><td class="crd-td">240,3k</td><td class="crd-td">240,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kasulu</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -4,58, 30,1</td><td class="crd-td">6k</td><td class="crd-td">13k</td><td class="crd-td">41,1k</td><td class="crd-td">79,6k</td><td class="crd-td">238,3k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Kisumu/Mbale/Busia/Sirari [TZA]</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -1,27, 34,48</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">40k</td><td class="crd-td">234,5k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Tarime</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -1,36, 34,38</td><td class="crd-td">5,4k</td><td class="crd-td">11,3k</td><td class="crd-td">60,5k</td><td class="crd-td">231,9k</td><td class="crd-td">231,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Tunduma</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -9,3, 32,77</td><td class="crd-td">7,5k</td><td class="crd-td">17,6k</td><td class="crd-td">27,2k</td><td class="crd-td">174,3k</td><td class="crd-td">219,3k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Iringa</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -7,77, 35,68</td><td class="crd-td">13,2k</td><td class="crd-td">36,6k</td><td class="crd-td">90,7k</td><td class="crd-td">215,5k</td><td class="crd-td">215,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ifakara</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -8,11, 36,69</td><td class="crd-td">8,3k</td><td class="crd-td">18,7k</td><td class="crd-td">63,1k</td><td class="crd-td">109,2k</td><td class="crd-td">205,8k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Bukoba</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -1,32, 31,81</td><td class="crd-td">7,8k</td><td class="crd-td">26,9k</td><td class="crd-td">61k</td><td class="crd-td">185,3k</td><td class="crd-td">185,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bunda</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -2,02, 33,87</td><td class="crd-td">4,5k</td><td class="crd-td">13,3k</td><td class="crd-td">51,1k</td><td class="crd-td">100,1k</td><td class="crd-td">183k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Sumbawanga</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -7,97, 31,63</td><td class="crd-td">22,9k</td><td class="crd-td">47,3k</td><td class="crd-td">82k</td><td class="crd-td">127,6k</td><td class="crd-td">183k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Singida</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -4,81, 34,76</td><td class="crd-td">8,4k</td><td class="crd-td">32,1k</td><td class="crd-td">71,9k</td><td class="crd-td">137,8k</td><td class="crd-td">165,5k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Musoma</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -1,52, 33,8</td><td class="crd-td">13,2k</td><td class="crd-td">49,2k</td><td class="crd-td">110,2k</td><td class="crd-td">149,3k</td><td class="crd-td">164,2k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Shinyanga</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,67, 33,42</td><td class="crd-td">9,1k</td><td class="crd-td">23,3k</td><td class="crd-td">87,6k</td><td class="crd-td">151,9k</td><td class="crd-td">151,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mtwara</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -10,3, 40,17</td><td class="crd-td">17,1k</td><td class="crd-td">31,5k</td><td class="crd-td">74,4k</td><td class="crd-td">134,4k</td><td class="crd-td">140,8k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Nzega</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -4,21, 33,18</td><td class="crd-td">5,3k</td><td class="crd-td">11k</td><td class="crd-td">39,7k</td><td class="crd-td">60,5k</td><td class="crd-td">125,2k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Kyela</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -9,64, 33,89</td><td class="crd-td">3,2k</td><td class="crd-td">7,7k</td><td class="crd-td">25,9k</td><td class="crd-td">98,1k</td><td class="crd-td">117k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Masama</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,22, 37,17</td><td class="crd-td">9,1k</td><td class="crd-td">17,4k</td><td class="crd-td">25,2k</td><td class="crd-td">-</td><td class="crd-td">116,3k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Makambako</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -8,87, 34,82</td><td class="crd-td">4,4k</td><td class="crd-td">12,8k</td><td class="crd-td">43,7k</td><td class="crd-td">109,2k</td><td class="crd-td">116,2k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Sengerema</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -2,65, 32,64</td><td class="crd-td">8,5k</td><td class="crd-td">16,4k</td><td class="crd-td">45k</td><td class="crd-td">109k</td><td class="crd-td">110k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Handeni</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -5,42, 38,03</td><td class="crd-td">5,5k</td><td class="crd-td">10,4k</td><td class="crd-td">27,6k</td><td class="crd-td">38,3k</td><td class="crd-td">109k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Katoro</strong></td><td class="crd-td">City</td><td class="crd-td">TZA: -3,01, 31,93</td><td class="crd-td">18k</td><td class="crd-td">29,5k</td><td class="crd-td">50,4k</td><td class="crd-td">63,4k</td><td class="crd-td">107,5k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 482 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Assessed settlements and metropolitan agglomerations in Tanzania and Zanzibar (1961AD to 2025AD) (top 40 of 522 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Uganda Urban Hierarchy

Table \ref{tab:gaz-uganda} catalogues all 519 assessed towns and agglomerations in Uganda (511 city-proper and eight metropolitan entries), anchored by Kampala (1,8M city-proper in 2024; 6,11M agglomeration in 2025AD), Mbale, Fort Portal (1,01M), Jinja (755,5k) and Bunagana (1,49M) [@UBOS2024UgandaCensus; @Nzabona2018CorrelatesYouth].

<figure class="crd-table-figure" id="tab:gaz-uganda">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kampala (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">UGA: 0,33, 32,57</td><td class="crd-td">155,4k</td><td class="crd-td">499,7k</td><td class="crd-td">1,47M</td><td class="crd-td">6,11M</td><td class="crd-td">6,11M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mbale</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 1,01, 34,31</td><td class="crd-td">15,3k</td><td class="crd-td">30,5k</td><td class="crd-td">66,9k</td><td class="crd-td">4,15M</td><td class="crd-td">4,15M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kampala</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,33, 32,57</td><td class="crd-td">175,3k</td><td class="crd-td">376,1k</td><td class="crd-td">891k</td><td class="crd-td">-</td><td class="crd-td">1,8M (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Bunagana</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: -1,26, 29,63</td><td class="crd-td">4,9k</td><td class="crd-td">8,4k</td><td class="crd-td">11,7k</td><td class="crd-td">1,49M</td><td class="crd-td">1,49M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Fort Portal</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,49, 30,14</td><td class="crd-td">13,5k</td><td class="crd-td">27,4k</td><td class="crd-td">39k</td><td class="crd-td">1,01M</td><td class="crd-td">1,01M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Jinja</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,55, 33,16</td><td class="crd-td">35k</td><td class="crd-td">46,6k</td><td class="crd-td">81k</td><td class="crd-td">755,5k</td><td class="crd-td">755,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Arua</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 3,06, 30,87</td><td class="crd-td">7,8k</td><td class="crd-td">16,5k</td><td class="crd-td">39,9k</td><td class="crd-td">710,7k</td><td class="crd-td">710,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nansana</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,36, 32,53</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">692,5k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Mpondwe/Lhubiriha [UGA]</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,07, 29,76</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">530,6k</td><td class="crd-td">530,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kisumu/Mbale/Busia/Sirari [UGA] 2</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,4, 34,01</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">35,8k</td><td class="crd-td">463k</td><td class="crd-td">463k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kira</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,4, 32,63</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">459,8k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Makindye-Ssabagabo</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,24, 32,56</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">439,6k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Nansana (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">UGA: 0,36, 32,53</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">365,9k (2014AD)</td></tr>
<tr><td class="crd-td"><strong>Lira</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 2,22, 32,9</td><td class="crd-td">9,8k</td><td class="crd-td">20,9k</td><td class="crd-td">71,7k</td><td class="crd-td">359,9k</td><td class="crd-td">359,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Iganga</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,54, 33,5</td><td class="crd-td">7,9k</td><td class="crd-td">15,8k</td><td class="crd-td">33,7k</td><td class="crd-td">357,7k</td><td class="crd-td">357,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Yumbe</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 3,46, 31,24</td><td class="crd-td">4,2k</td><td class="crd-td">9,2k</td><td class="crd-td">14k</td><td class="crd-td">333,3k</td><td class="crd-td">333,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kira (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">UGA: 0,4, 32,63</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">317,4k (2014AD)</td></tr>
<tr><td class="crd-td"><strong>Kyengera</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,3, 32,5</td><td class="crd-td">46,9k</td><td class="crd-td">103k</td><td class="crd-td">156,3k</td><td class="crd-td">-</td><td class="crd-td">311,1k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Mukono</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,35, 32,76</td><td class="crd-td">24,7k</td><td class="crd-td">57,3k</td><td class="crd-td">88,3k</td><td class="crd-td">-</td><td class="crd-td">305,9k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Masaka</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: -0,35, 31,74</td><td class="crd-td">9,6k</td><td class="crd-td">31,1k</td><td class="crd-td">58,8k</td><td class="crd-td">243,8k</td><td class="crd-td">294,2k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Gulu</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 2,77, 32,29</td><td class="crd-td">11,9k</td><td class="crd-td">17,6k</td><td class="crd-td">94,3k</td><td class="crd-td">291,3k</td><td class="crd-td">291,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kasangati</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,44, 32,6</td><td class="crd-td">28,7k</td><td class="crd-td">71,6k</td><td class="crd-td">112,3k</td><td class="crd-td">-</td><td class="crd-td">277,7k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Mbarara</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: -0,58, 30,68</td><td class="crd-td">11,4k</td><td class="crd-td">24,9k</td><td class="crd-td">62,5k</td><td class="crd-td">201,1k</td><td class="crd-td">264,4k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Kabale</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: -1,26, 29,99</td><td class="crd-td">11,3k</td><td class="crd-td">22,1k</td><td class="crd-td">41,7k</td><td class="crd-td">-</td><td class="crd-td">251,4k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Njeru</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,43, 33,15</td><td class="crd-td">14,1k</td><td class="crd-td">27,7k</td><td class="crd-td">49,3k</td><td class="crd-td">-</td><td class="crd-td">201,5k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Bundibugyo</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,71, 30,06</td><td class="crd-td">4k</td><td class="crd-td">8,2k</td><td class="crd-td">12,3k</td><td class="crd-td">184,2k</td><td class="crd-td">184,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Soroti</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 1,66, 33,72</td><td class="crd-td">9,1k</td><td class="crd-td">17,5k</td><td class="crd-td">41,3k</td><td class="crd-td">182,1k</td><td class="crd-td">182,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Rukungiri</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: -0,77, 29,96</td><td class="crd-td">4,6k</td><td class="crd-td">9,8k</td><td class="crd-td">14,8k</td><td class="crd-td">-</td><td class="crd-td">178,4k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Katabi</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,08, 32,47</td><td class="crd-td">42,4k</td><td class="crd-td">66,3k</td><td class="crd-td">89k</td><td class="crd-td">-</td><td class="crd-td">169,6k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Mukono (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">UGA: 0,35, 32,76</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">162,7k (2014AD)</td></tr>
<tr><td class="crd-td"><strong>Bugiri</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,54, 33,78</td><td class="crd-td">3,7k</td><td class="crd-td">7,8k</td><td class="crd-td">11,8k</td><td class="crd-td">161,5k</td><td class="crd-td">161,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Lugazi</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,32, 33,03</td><td class="crd-td">5,6k</td><td class="crd-td">10,7k</td><td class="crd-td">26,6k</td><td class="crd-td">160,6k</td><td class="crd-td">160,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kajjansi</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,22, 32,55</td><td class="crd-td">21,9k</td><td class="crd-td">48,7k</td><td class="crd-td">74,2k</td><td class="crd-td">-</td><td class="crd-td">155,1k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Hoima</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 1,48, 31,34</td><td class="crd-td">7,8k</td><td class="crd-td">15,1k</td><td class="crd-td">22k</td><td class="crd-td">139,8k</td><td class="crd-td">143,3k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>Kasese</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,21, 30,02</td><td class="crd-td">8,1k</td><td class="crd-td">15k</td><td class="crd-td">43,8k</td><td class="crd-td">-</td><td class="crd-td">142k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Mubende</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,55, 31,42</td><td class="crd-td">5,2k</td><td class="crd-td">9,9k</td><td class="crd-td">14,4k</td><td class="crd-td">140,3k</td><td class="crd-td">140,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bweyale</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 1,98, 32,17</td><td class="crd-td">5,6k</td><td class="crd-td">9,8k</td><td class="crd-td">13,8k</td><td class="crd-td">138,8k</td><td class="crd-td">138,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Buyanga</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,63, 33,57</td><td class="crd-td">8,5k</td><td class="crd-td">18,2k</td><td class="crd-td">31,8k</td><td class="crd-td">138,3k</td><td class="crd-td">138,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kabonera</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: -0,42, 31,61</td><td class="crd-td">10k</td><td class="crd-td">18,6k</td><td class="crd-td">26,8k</td><td class="crd-td">130,8k</td><td class="crd-td">130,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mityana</strong></td><td class="crd-td">City</td><td class="crd-td">UGA: 0,38, 32,02</td><td class="crd-td">8,7k</td><td class="crd-td">17,1k</td><td class="crd-td">32,1k</td><td class="crd-td">93,5k</td><td class="crd-td">126,1k (2024AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 479 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Assessed settlements and metropolitan agglomerations in Uganda (1961AD to 2025AD) (top 40 of 519 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Rwanda Urban Hierarchy

Table \ref{tab:gaz-rwanda} presents all 78 assessed settlements in Rwanda (77 city-proper and one metropolitan entry), led by Kigali (1,52M city-proper in 2022; 3,62M agglomeration in 2025AD), Gisenyi (1,47M), Ruhango (944,2k), Umutara (653,9k) and Rubavu (546,7k) [@Shipsey2022MakingThe; @Bank2017RwandaEconomic].

<figure class="crd-table-figure" id="tab:gaz-rwanda">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kigali (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">RWA: -1,79, 30,04</td><td class="crd-td">36,9k</td><td class="crd-td">138,7k</td><td class="crd-td">790,7k</td><td class="crd-td">3,62M</td><td class="crd-td">3,62M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kigali</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,79, 30,04</td><td class="crd-td">53,6k</td><td class="crd-td">143,6k</td><td class="crd-td">536,3k</td><td class="crd-td">-</td><td class="crd-td">1,52M (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Gisenyi</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,58, 29,49</td><td class="crd-td">8,8k</td><td class="crd-td">14,5k</td><td class="crd-td">20,8k</td><td class="crd-td">1,47M</td><td class="crd-td">1,47M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ruhango</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,1, 29,73</td><td class="crd-td">14,4k</td><td class="crd-td">34k</td><td class="crd-td">52,7k</td><td class="crd-td">944,2k</td><td class="crd-td">944,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Umutara</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,3, 30,32</td><td class="crd-td">3,8k</td><td class="crd-td">7,9k</td><td class="crd-td">11,8k</td><td class="crd-td">35,5k</td><td class="crd-td">653,9k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Rubavu</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,69, 29,3</td><td class="crd-td">74,7k</td><td class="crd-td">229,5k</td><td class="crd-td">376,5k</td><td class="crd-td">-</td><td class="crd-td">546,7k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Rusizi</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,48, 28,91</td><td class="crd-td">52,3k</td><td class="crd-td">194,4k</td><td class="crd-td">329,3k</td><td class="crd-td">-</td><td class="crd-td">485,5k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Huye</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,25, 29,8</td><td class="crd-td">92,1k</td><td class="crd-td">187,1k</td><td class="crd-td">277,4k</td><td class="crd-td">-</td><td class="crd-td">381,9k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Gatsibo</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,61, 30,43</td><td class="crd-td">4,9k</td><td class="crd-td">11,3k</td><td class="crd-td">17,3k</td><td class="crd-td">350,5k</td><td class="crd-td">350,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Cyangugu</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,46, 28,91</td><td class="crd-td">-</td><td class="crd-td">7,8k</td><td class="crd-td">21,7k</td><td class="crd-td">324,9k</td><td class="crd-td">324,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nyamata</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,16, 30,1</td><td class="crd-td">5,6k</td><td class="crd-td">12,8k</td><td class="crd-td">19,6k</td><td class="crd-td">252,1k</td><td class="crd-td">252,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Butare</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,58, 29,73</td><td class="crd-td">11,7k</td><td class="crd-td">23,4k</td><td class="crd-td">117,7k</td><td class="crd-td">241,3k</td><td class="crd-td">241,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bugaragara</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,19, 30,41</td><td class="crd-td">5,5k</td><td class="crd-td">11,6k</td><td class="crd-td">17,4k</td><td class="crd-td">178,7k</td><td class="crd-td">178,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ruhengeri</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,5, 29,63</td><td class="crd-td">9,6k</td><td class="crd-td">21,3k</td><td class="crd-td">46,3k</td><td class="crd-td">-</td><td class="crd-td">153,4k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Kinazi</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,2, 29,91</td><td class="crd-td">8,7k</td><td class="crd-td">17,5k</td><td class="crd-td">25,8k</td><td class="crd-td">147,1k</td><td class="crd-td">147,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ngeruka</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,31, 30,05</td><td class="crd-td">8,7k</td><td class="crd-td">18k</td><td class="crd-td">26,8k</td><td class="crd-td">146,3k</td><td class="crd-td">146,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Busasama</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,35, 29,76</td><td class="crd-td">9,5k</td><td class="crd-td">12,1k</td><td class="crd-td">34,9k</td><td class="crd-td">-</td><td class="crd-td">141,2k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Gitarama</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,07, 29,76</td><td class="crd-td">5,4k</td><td class="crd-td">10,6k</td><td class="crd-td">116,1k</td><td class="crd-td">-</td><td class="crd-td">138k (2002AD)</td></tr>
<tr><td class="crd-td"><strong>Katabagemu</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,46, 30,24</td><td class="crd-td">8,9k</td><td class="crd-td">16k</td><td class="crd-td">22,8k</td><td class="crd-td">127,2k</td><td class="crd-td">127,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mabanza</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,08, 29,35</td><td class="crd-td">6,8k</td><td class="crd-td">14,8k</td><td class="crd-td">22,3k</td><td class="crd-td">119,2k</td><td class="crd-td">119,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nzahaha</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,59, 28,94</td><td class="crd-td">8k</td><td class="crd-td">16,3k</td><td class="crd-td">24,1k</td><td class="crd-td">-</td><td class="crd-td">117,4k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Gahini</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,81, 30,48</td><td class="crd-td">6,8k</td><td class="crd-td">14,8k</td><td class="crd-td">22,4k</td><td class="crd-td">92,2k</td><td class="crd-td">92,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kiramuruzi</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,78, 30,39</td><td class="crd-td">6,3k</td><td class="crd-td">14,6k</td><td class="crd-td">22,4k</td><td class="crd-td">87,7k</td><td class="crd-td">87,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ndora</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,61, 29,81</td><td class="crd-td">4,3k</td><td class="crd-td">12k</td><td class="crd-td">19,2k</td><td class="crd-td">82,4k</td><td class="crd-td">82,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kagano</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,35, 29,09</td><td class="crd-td">7,5k</td><td class="crd-td">17,6k</td><td class="crd-td">27,2k</td><td class="crd-td">74,2k</td><td class="crd-td">74,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mugesera</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,13, 30,42</td><td class="crd-td">6,4k</td><td class="crd-td">13,3k</td><td class="crd-td">19,8k</td><td class="crd-td">-</td><td class="crd-td">72,1k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Juru</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,11, 30,19</td><td class="crd-td">6,2k</td><td class="crd-td">13,2k</td><td class="crd-td">19,8k</td><td class="crd-td">68,5k</td><td class="crd-td">68,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kamuhanda / Ruyenzi</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,97, 29,98</td><td class="crd-td">3,7k</td><td class="crd-td">7,3k</td><td class="crd-td">10,8k</td><td class="crd-td">-</td><td class="crd-td">66,2k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Ngororero</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,85, 29,63</td><td class="crd-td">7,4k</td><td class="crd-td">17k</td><td class="crd-td">26k</td><td class="crd-td">64,9k</td><td class="crd-td">64,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mugunga</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,69, 29,6</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">17,6k</td><td class="crd-td">64,4k</td><td class="crd-td">64,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nyakabuye</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,56, 29,03</td><td class="crd-td">9,1k</td><td class="crd-td">17,3k</td><td class="crd-td">25,1k</td><td class="crd-td">61,2k</td><td class="crd-td">61,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Rukoma</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,92, 29,92</td><td class="crd-td">12,1k</td><td class="crd-td">22,4k</td><td class="crd-td">32,1k</td><td class="crd-td">57,2k</td><td class="crd-td">57,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Niamiyaga</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,14, 29,95</td><td class="crd-td">8,3k</td><td class="crd-td">17,5k</td><td class="crd-td">26,3k</td><td class="crd-td">50,6k</td><td class="crd-td">50,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mamba</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,47, 29,92</td><td class="crd-td">13k</td><td class="crd-td">23,2k</td><td class="crd-td">32,8k</td><td class="crd-td">49,6k</td><td class="crd-td">49,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Gikongoro</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,46, 29,57</td><td class="crd-td">3,4k</td><td class="crd-td">6,3k</td><td class="crd-td">26k</td><td class="crd-td">47,3k</td><td class="crd-td">47,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bugarama/Kamanyola [RWA]</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,7, 29,03</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">20,9k</td><td class="crd-td">47,3k</td><td class="crd-td">47,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Rukumberi</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,17, 30,29</td><td class="crd-td">9,3k</td><td class="crd-td">13,5k</td><td class="crd-td">17,5k</td><td class="crd-td">44,6k</td><td class="crd-td">44,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mwiri</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -1,89, 30,61</td><td class="crd-td">6k</td><td class="crd-td">15,6k</td><td class="crd-td">24,7k</td><td class="crd-td">43,7k</td><td class="crd-td">43,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kanjongo</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,33, 29,14</td><td class="crd-td">16,7k</td><td class="crd-td">21,3k</td><td class="crd-td">25,7k</td><td class="crd-td">43,4k</td><td class="crd-td">43,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Busoro</strong></td><td class="crd-td">City</td><td class="crd-td">RWA: -2,31, 29,93</td><td class="crd-td">8,1k</td><td class="crd-td">16,7k</td><td class="crd-td">25k</td><td class="crd-td">43,3k</td><td class="crd-td">43,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 38 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Assessed settlements and metropolitan agglomerations in Rwanda (1961AD to 2025AD) (top 40 of 78 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Burundi Urban Hierarchy

Table \ref{tab:gaz-burundi} records all 198 assessed settlements in Burundi (195 city-proper and three metropolitan entries), led by Bujumbura (497,2k city-proper in 2008; 2,25M agglomeration in 2025AD), Kayanza (3,86M northern highland agglomeration), Muyinga (620,2k) and Kirundo (492,1k) [@Verwimp2020ForcedDisplacement; @OECD2024Africapolis].

<figure class="crd-table-figure" id="tab:gaz-burundi">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kayanza (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">BDI: -2,92, 29,63</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">25,4k</td><td class="crd-td">3,86M</td><td class="crd-td">3,86M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bujumbura (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">BDI: -3,53, 29,35</td><td class="crd-td">53,9k</td><td class="crd-td">174,7k</td><td class="crd-td">356,6k</td><td class="crd-td">2,25M</td><td class="crd-td">2,25M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Muyinga</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,9, 30,26</td><td class="crd-td">3,9k</td><td class="crd-td">5k</td><td class="crd-td">7,8k</td><td class="crd-td">-</td><td class="crd-td">620,2k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Bujumbura</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,53, 29,35</td><td class="crd-td">84,5k</td><td class="crd-td">188,6k</td><td class="crd-td">380,8k</td><td class="crd-td">-</td><td class="crd-td">497,2k (2008AD)</td></tr>
<tr><td class="crd-td"><strong>Kirundo</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,63, 30,11</td><td class="crd-td">4k</td><td class="crd-td">4,8k</td><td class="crd-td">7,9k</td><td class="crd-td">-</td><td class="crd-td">492,1k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Ngomo</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,42, 30,44</td><td class="crd-td">48,5k</td><td class="crd-td">104,7k</td><td class="crd-td">158,2k</td><td class="crd-td">441,4k</td><td class="crd-td">441,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Makamba</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -4,16, 29,76</td><td class="crd-td">3,1k</td><td class="crd-td">4,6k</td><td class="crd-td">7,5k</td><td class="crd-td">438,8k</td><td class="crd-td">438,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mugina</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,73, 29,12</td><td class="crd-td">4,7k</td><td class="crd-td">8,3k</td><td class="crd-td">11,7k</td><td class="crd-td">362,1k</td><td class="crd-td">362,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Gitega</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,4, 29,97</td><td class="crd-td">8,7k</td><td class="crd-td">11,7k</td><td class="crd-td">30,6k</td><td class="crd-td">-</td><td class="crd-td">242,5k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Buyenero</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,84, 29,51</td><td class="crd-td">31,2k</td><td class="crd-td">76,5k</td><td class="crd-td">119,5k</td><td class="crd-td">214,8k</td><td class="crd-td">214,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Muramwiya</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,28, 29,68</td><td class="crd-td">18,2k</td><td class="crd-td">44,5k</td><td class="crd-td">69,4k</td><td class="crd-td">-</td><td class="crd-td">194,2k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Muyange</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -4,3, 29,7</td><td class="crd-td">9,1k</td><td class="crd-td">21,3k</td><td class="crd-td">32,9k</td><td class="crd-td">162,3k</td><td class="crd-td">162,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Camazi</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,19, 30,79</td><td class="crd-td">4,5k</td><td class="crd-td">10,5k</td><td class="crd-td">16,1k</td><td class="crd-td">153,1k</td><td class="crd-td">153,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Giteryani</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,47, 30,47</td><td class="crd-td">28,5k</td><td class="crd-td">65,6k</td><td class="crd-td">100,9k</td><td class="crd-td">-</td><td class="crd-td">138k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Bwome/Nyarumuri</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,66, 30,21</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">133,3k</td><td class="crd-td">133,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>JendaNdava/Muhaganya/Kibima</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,35, 29,82</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">126,2k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Shombo</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,31, 30,02</td><td class="crd-td">6,6k</td><td class="crd-td">15,4k</td><td class="crd-td">23,8k</td><td class="crd-td">118,5k</td><td class="crd-td">118,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Gishubi</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,65, 29,91</td><td class="crd-td">14,2k</td><td class="crd-td">32,8k</td><td class="crd-td">50,5k</td><td class="crd-td">117,3k</td><td class="crd-td">117,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mugano</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,61, 30,41</td><td class="crd-td">22,7k</td><td class="crd-td">49k</td><td class="crd-td">74k</td><td class="crd-td">115k</td><td class="crd-td">115k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kiri</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,42, 30,02</td><td class="crd-td">32k</td><td class="crd-td">60k</td><td class="crd-td">86,6k</td><td class="crd-td">-</td><td class="crd-td">114,6k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Gitaramuka</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,03, 30,12</td><td class="crd-td">21,2k</td><td class="crd-td">50,5k</td><td class="crd-td">78,3k</td><td class="crd-td">-</td><td class="crd-td">107,6k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Ntega</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,57, 29,98</td><td class="crd-td">17,3k</td><td class="crd-td">42,7k</td><td class="crd-td">66,8k</td><td class="crd-td">105,7k</td><td class="crd-td">105,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Sampeke</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -4,24, 30</td><td class="crd-td">3,5k</td><td class="crd-td">9,6k</td><td class="crd-td">15,4k</td><td class="crd-td">-</td><td class="crd-td">93,3k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Rubanga</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,08, 29,78</td><td class="crd-td">9,3k</td><td class="crd-td">19k</td><td class="crd-td">28,2k</td><td class="crd-td">86,3k</td><td class="crd-td">86,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Gisuru</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,46, 30,51</td><td class="crd-td">13,3k</td><td class="crd-td">32,4k</td><td class="crd-td">50,5k</td><td class="crd-td">86,2k</td><td class="crd-td">86,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nyakeru</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,14, 30</td><td class="crd-td">16,5k</td><td class="crd-td">39,6k</td><td class="crd-td">61,5k</td><td class="crd-td">-</td><td class="crd-td">84,6k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Rumonge (Agglomeration)</strong></td><td class="crd-td">Metro</td><td class="crd-td">BDI: -3,97, 29,45</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">21,2k</td><td class="crd-td">83,4k</td><td class="crd-td">83,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mukenke/Kimeza</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,65, 30,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">78,9k</td><td class="crd-td">78,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kinyami</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,02, 29,79</td><td class="crd-td">8,6k</td><td class="crd-td">13,5k</td><td class="crd-td">18,1k</td><td class="crd-td">77,5k</td><td class="crd-td">77,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Gasenyi</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,94, 29,21</td><td class="crd-td">4,7k</td><td class="crd-td">9,8k</td><td class="crd-td">14,6k</td><td class="crd-td">76,7k</td><td class="crd-td">76,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kanka 2</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,6, 29,73</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">74,9k</td><td class="crd-td">74,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Rutorero</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,73, 29,25</td><td class="crd-td">16,4k</td><td class="crd-td">34,9k</td><td class="crd-td">52,4k</td><td class="crd-td">-</td><td class="crd-td">70,9k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Nyabututsi</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,51, 29,9</td><td class="crd-td">11,8k</td><td class="crd-td">28,2k</td><td class="crd-td">43,7k</td><td class="crd-td">68,9k</td><td class="crd-td">68,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Makebuko</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,55, 30,03</td><td class="crd-td">9,5k</td><td class="crd-td">22,1k</td><td class="crd-td">34k</td><td class="crd-td">68,1k</td><td class="crd-td">68,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Musema/Shinya</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,05, 29,67</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">67k</td><td class="crd-td">67k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Cendajuru Centre</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,28, 30,6</td><td class="crd-td">3,2k</td><td class="crd-td">8,3k</td><td class="crd-td">13,1k</td><td class="crd-td">59,5k</td><td class="crd-td">59,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Butezi</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,85, 30,23</td><td class="crd-td">12,2k</td><td class="crd-td">24,4k</td><td class="crd-td">36k</td><td class="crd-td">55,3k</td><td class="crd-td">55,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nyabitsinda</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,55, 30,27</td><td class="crd-td">8,9k</td><td class="crd-td">22,1k</td><td class="crd-td">34,7k</td><td class="crd-td">54,9k</td><td class="crd-td">54,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mutoyi</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -3,25, 29,99</td><td class="crd-td">11,1k</td><td class="crd-td">25,8k</td><td class="crd-td">39,8k</td><td class="crd-td">-</td><td class="crd-td">54,5k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Cibitoke</strong></td><td class="crd-td">City</td><td class="crd-td">BDI: -2,89, 29,12</td><td class="crd-td">3,7k</td><td class="crd-td">6,9k</td><td class="crd-td">14,9k</td><td class="crd-td">-</td><td class="crd-td">51,3k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 158 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 6.</span> Assessed settlements and metropolitan agglomerations in Burundi (1961AD to 2025AD) (top 40 of 198 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Eastern Democratic Republic of the Congo Border Corridor

Table \ref{tab:gaz-drc} lists 112 eastern Congolese towns falling inside the chapter bounding rectangle along Lakes Kivu, Edward and Tanganyika, led by Goma (1,77M), Bukavu (1,48M), Beni (481,6k) and Uvira (351,6k) [@OECD2024Africapolis].

<figure class="crd-table-figure" id="tab:gaz-drc">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Goma</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -1,65, 29,21</td><td class="crd-td">15,7k</td><td class="crd-td">72k</td><td class="crd-td">195k</td><td class="crd-td">1,77M</td><td class="crd-td">1,77M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bukavu</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,56, 28,87</td><td class="crd-td">65,1k</td><td class="crd-td">160,3k</td><td class="crd-td">404,7k</td><td class="crd-td">1,48M</td><td class="crd-td">1,48M (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Beni</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,5, 29,46</td><td class="crd-td">13,6k</td><td class="crd-td">37,4k</td><td class="crd-td">182,6k</td><td class="crd-td">481,6k</td><td class="crd-td">481,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Uvira</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -3,38, 29,14</td><td class="crd-td">11,8k</td><td class="crd-td">53,9k</td><td class="crd-td">115k</td><td class="crd-td">351,6k</td><td class="crd-td">351,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Rutshuru/Kiwanja</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -1,17, 29,44</td><td class="crd-td">-</td><td class="crd-td">24,2k</td><td class="crd-td">42,3k</td><td class="crd-td">223,2k</td><td class="crd-td">223,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kirumba</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -0,56, 29,19</td><td class="crd-td">7,7k</td><td class="crd-td">14,9k</td><td class="crd-td">26,7k</td><td class="crd-td">131,9k</td><td class="crd-td">131,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Oicha</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,7, 29,52</td><td class="crd-td">10k</td><td class="crd-td">20,8k</td><td class="crd-td">38,1k</td><td class="crd-td">118,7k</td><td class="crd-td">118,7k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Baraka</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -4,09, 29,09</td><td class="crd-td">20,2k</td><td class="crd-td">39,9k</td><td class="crd-td">58,6k</td><td class="crd-td">110,7k</td><td class="crd-td">110,7k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Walungu</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,7, 28,66</td><td class="crd-td">6,5k</td><td class="crd-td">13,3k</td><td class="crd-td">19,9k</td><td class="crd-td">107,6k</td><td class="crd-td">107,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Sange</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -3,07, 29,12</td><td class="crd-td">4,5k</td><td class="crd-td">9,6k</td><td class="crd-td">14,5k</td><td class="crd-td">106,8k</td><td class="crd-td">106,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Aru</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 2,85, 30,83</td><td class="crd-td">7,5k</td><td class="crd-td">12,6k</td><td class="crd-td">23,4k</td><td class="crd-td">40,2k</td><td class="crd-td">105k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Ariwara</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 3,12, 30,7</td><td class="crd-td">4,6k</td><td class="crd-td">8,8k</td><td class="crd-td">12,7k</td><td class="crd-td">104,6k</td><td class="crd-td">104,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kiliba</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -3,24, 29,16</td><td class="crd-td">11,5k</td><td class="crd-td">30,6k</td><td class="crd-td">48,8k</td><td class="crd-td">102,9k</td><td class="crd-td">102,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bashu</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,18, 29,45</td><td class="crd-td">11,2k</td><td class="crd-td">18,4k</td><td class="crd-td">32,2k</td><td class="crd-td">-</td><td class="crd-td">101k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Luvungi</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,86, 29,03</td><td class="crd-td">3,3k</td><td class="crd-td">7k</td><td class="crd-td">10,5k</td><td class="crd-td">86,1k</td><td class="crd-td">86,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bugarama/Kamanyola [ZAR]</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,73, 29</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">80,9k</td><td class="crd-td">80,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bulongo 1</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,33, 29,68</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">73k</td><td class="crd-td">73k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mahagi</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 2,31, 30,99</td><td class="crd-td">8,6k</td><td class="crd-td">10,2k</td><td class="crd-td">14,7k</td><td class="crd-td">36,3k</td><td class="crd-td">71k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Gisenyi/Goma/Kisoro/Bunagana [ZAR] 2</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -1,28, 29,54</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">65,4k</td><td class="crd-td">70k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Mutwanga</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,33, 29,73</td><td class="crd-td">5,3k</td><td class="crd-td">10,2k</td><td class="crd-td">14,9k</td><td class="crd-td">69,9k</td><td class="crd-td">69,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kanyabayonga</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -0,68, 29,18</td><td class="crd-td">7,8k</td><td class="crd-td">15,4k</td><td class="crd-td">23,6k</td><td class="crd-td">65,1k</td><td class="crd-td">65,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kavumu</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,29, 28,79</td><td class="crd-td">5,2k</td><td class="crd-td">9,3k</td><td class="crd-td">13,2k</td><td class="crd-td">64,9k</td><td class="crd-td">64,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Idohu/Milindi/Ofai/Ngeleza</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 1,15, 29,66</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">58,9k</td><td class="crd-td">58,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nzi//Lopa</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 1,73, 30,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">58,8k</td><td class="crd-td">58,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kyondo</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,01, 29,41</td><td class="crd-td">3,7k</td><td class="crd-td">7,3k</td><td class="crd-td">10,7k</td><td class="crd-td">53,6k</td><td class="crd-td">53,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Gabwe/Katungula/Lulindja</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -3,92, 29,1</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">51,6k</td><td class="crd-td">51,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Apala/Rubanga</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 2,01, 31,05</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">15,8k</td><td class="crd-td">50,7k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Katana</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,23, 28,83</td><td class="crd-td">4,1k</td><td class="crd-td">7,7k</td><td class="crd-td">11,2k</td><td class="crd-td">49,8k</td><td class="crd-td">49,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bunyakiri</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,09, 28,59</td><td class="crd-td">3,5k</td><td class="crd-td">6,5k</td><td class="crd-td">9,3k</td><td class="crd-td">49,5k</td><td class="crd-td">49,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kahe</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -1,25, 29,06</td><td class="crd-td">3,7k</td><td class="crd-td">7,8k</td><td class="crd-td">11,7k</td><td class="crd-td">48,5k</td><td class="crd-td">48,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Tchomia</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 1,44, 30,48</td><td class="crd-td">4,1k</td><td class="crd-td">7,5k</td><td class="crd-td">10,7k</td><td class="crd-td">47,9k</td><td class="crd-td">47,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Rutshuru</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -1,19, 29,45</td><td class="crd-td">14,4k</td><td class="crd-td">24,4k</td><td class="crd-td">43,4k</td><td class="crd-td">-</td><td class="crd-td">47,8k (2004AD)</td></tr>
<tr><td class="crd-td"><strong>Blukwa/Drodo/Djauda</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 1,79, 30,56</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">47,1k</td><td class="crd-td">47,1k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Kasandi</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,07, 29,7</td><td class="crd-td">7,5k</td><td class="crd-td">15,8k</td><td class="crd-td">23,7k</td><td class="crd-td">42,4k</td><td class="crd-td">42,4k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Ingbokolo/Bukalwa/Adi</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 3,39, 30,77</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">41,6k</td><td class="crd-td">41,6k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Rubaya</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -1,55, 28,87</td><td class="crd-td">1,6k</td><td class="crd-td">5k</td><td class="crd-td">8,3k</td><td class="crd-td">41,4k</td><td class="crd-td">41,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Masereke</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -0,11, 29,36</td><td class="crd-td">12,3k</td><td class="crd-td">17,7k</td><td class="crd-td">22,9k</td><td class="crd-td">41,3k</td><td class="crd-td">41,3k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Nobili/Bujerere [ZAR]</strong></td><td class="crd-td">City</td><td class="crd-td">COD: 0,64, 29,95</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">41,2k</td><td class="crd-td">41,2k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kayna</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -0,6, 29,17</td><td class="crd-td">8,7k</td><td class="crd-td">14,6k</td><td class="crd-td">23k</td><td class="crd-td">40,7k</td><td class="crd-td">40,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kidumbi</strong></td><td class="crd-td">City</td><td class="crd-td">COD: -2,4, 28,79</td><td class="crd-td">6,5k</td><td class="crd-td">14,4k</td><td class="crd-td">21,9k</td><td class="crd-td">-</td><td class="crd-td">39,5k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>... plus 72 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 7.</span> Border-corridor settlements in eastern Democratic Republic of the Congo within the East African geographic frame (1961AD to 2025AD) (top 40 of 112 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Adjacent Border Towns (Malawi, Zambia, South Sudan, Somalia, Ethiopia and Mozambique)

Table \ref{tab:gaz-border} compiles the remaining 33 peripheral border-zone towns across Malawi, Zambia, South Sudan, Somalia, Ethiopia and Mozambique included within the chapter bounding rectangle [@Runfola2020GeoBoundaries; @OECD2024Africapolis].

<figure class="crd-table-figure" id="tab:gaz-border">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Scope</th><th class="crd-th">Location</th><th class="crd-th">1961AD</th><th class="crd-th">1981AD</th><th class="crd-th">2000AD</th><th class="crd-th">2025AD</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kilupula TA west</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -9,74, 33,87</td><td class="crd-td">13k</td><td class="crd-td">27,7k</td><td class="crd-td">41,7k</td><td class="crd-td">124,1k</td><td class="crd-td">124,1k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nakonde/Tunduma [ZMB]</strong></td><td class="crd-td">City</td><td class="crd-td">ZMB: -9,32, 32,78</td><td class="crd-td">-</td><td class="crd-td">12,4k</td><td class="crd-td">27,6k</td><td class="crd-td">83,9k</td><td class="crd-td">105,9k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Yei</strong></td><td class="crd-td">City</td><td class="crd-td">SSD: 4,09, 30,68</td><td class="crd-td">5,1k</td><td class="crd-td">20,6k</td><td class="crd-td">49,2k</td><td class="crd-td">72,9k</td><td class="crd-td">93,7k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Dhoobaale</strong></td><td class="crd-td">City</td><td class="crd-td">SOM: 0,41, 41,01</td><td class="crd-td">16,5k</td><td class="crd-td">30,3k</td><td class="crd-td">43,5k</td><td class="crd-td">93,5k</td><td class="crd-td">93,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Karonga</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -9,98, 33,92</td><td class="crd-td">-</td><td class="crd-td">14,8k</td><td class="crd-td">29,8k</td><td class="crd-td">91,5k</td><td class="crd-td">91,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nakonde</strong></td><td class="crd-td">City</td><td class="crd-td">ZMB: -9,34, 32,74</td><td class="crd-td">3,9k</td><td class="crd-td">6,7k</td><td class="crd-td">9,3k</td><td class="crd-td">-</td><td class="crd-td">91,1k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Dolow (north)</strong></td><td class="crd-td">City</td><td class="crd-td">SOM: 4,16, 42,09</td><td class="crd-td">3,6k</td><td class="crd-td">7k</td><td class="crd-td">10,2k</td><td class="crd-td">88,9k</td><td class="crd-td">88,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Jalimo</strong></td><td class="crd-td">City</td><td class="crd-td">SSD: 3,83, 31,66</td><td class="crd-td">16,1k</td><td class="crd-td">36,1k</td><td class="crd-td">55,1k</td><td class="crd-td">52,9k</td><td class="crd-td">85,9k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Mpulungu</strong></td><td class="crd-td">City</td><td class="crd-td">ZMB: -8,79, 31,12</td><td class="crd-td">3,6k</td><td class="crd-td">5,6k</td><td class="crd-td">7,5k</td><td class="crd-td">80,8k</td><td class="crd-td">80,8k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nimule</strong></td><td class="crd-td">City</td><td class="crd-td">SSD: 3,59, 32,07</td><td class="crd-td">6,3k</td><td class="crd-td">13,4k</td><td class="crd-td">20,1k</td><td class="crd-td">76,5k</td><td class="crd-td">76,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Belet Xawo/Mandera [SOM]</strong></td><td class="crd-td">City</td><td class="crd-td">SOM: 3,93, 41,88</td><td class="crd-td">5,7k</td><td class="crd-td">10,6k</td><td class="crd-td">15,3k</td><td class="crd-td">72,5k</td><td class="crd-td">72,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kyungu TA west</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -9,88, 33,86</td><td class="crd-td">21,9k</td><td class="crd-td">33,3k</td><td class="crd-td">44,1k</td><td class="crd-td">-</td><td class="crd-td">55,5k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Chilanga</strong></td><td class="crd-td">City</td><td class="crd-td">ZMB: -9,38, 32,55</td><td class="crd-td">6,3k</td><td class="crd-td">11,3k</td><td class="crd-td">16,1k</td><td class="crd-td">-</td><td class="crd-td">54k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Hilaweyn Refugee Camp</strong></td><td class="crd-td">City</td><td class="crd-td">ETH: 4,37, 41,86</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">46k</td><td class="crd-td">46k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Buramino Refugee Camp</strong></td><td class="crd-td">City</td><td class="crd-td">ETH: 4,3, 41,91</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">44k</td><td class="crd-td">44k (2020AD)</td></tr>
<tr><td class="crd-td"><strong>Mbala</strong></td><td class="crd-td">City</td><td class="crd-td">ZMB: -8,86, 31,35</td><td class="crd-td">5,6k</td><td class="crd-td">11,2k</td><td class="crd-td">16,9k</td><td class="crd-td">39,9k</td><td class="crd-td">42,4k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Dolo</strong></td><td class="crd-td">City</td><td class="crd-td">ETH: 4,18, 42,06</td><td class="crd-td">6k</td><td class="crd-td">15k</td><td class="crd-td">23,1k</td><td class="crd-td">33k</td><td class="crd-td">41,4k (2022AD)</td></tr>
<tr><td class="crd-td"><strong>Palma sede</strong></td><td class="crd-td">City</td><td class="crd-td">MOZ: -10,78, 40,46</td><td class="crd-td">5,5k</td><td class="crd-td">10,2k</td><td class="crd-td">14,6k</td><td class="crd-td">40k</td><td class="crd-td">40k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Omeyo</strong></td><td class="crd-td">City</td><td class="crd-td">SSD: 4,13, 32,3</td><td class="crd-td">3,7k</td><td class="crd-td">7,1k</td><td class="crd-td">10,3k</td><td class="crd-td">37,4k</td><td class="crd-td">37,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Chitipa</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -9,7, 33,26</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,1k</td><td class="crd-td">37,3k</td><td class="crd-td">37,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Melka Softu</strong></td><td class="crd-td">City</td><td class="crd-td">ETH: 3,97, 41,85</td><td class="crd-td">9,4k</td><td class="crd-td">16,6k</td><td class="crd-td">23,3k</td><td class="crd-td">32,6k</td><td class="crd-td">32,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Kindi</strong></td><td class="crd-td">City</td><td class="crd-td">SSD: 3,69, 30,77</td><td class="crd-td">9,5k</td><td class="crd-td">13,9k</td><td class="crd-td">18k</td><td class="crd-td">28,6k</td><td class="crd-td">28,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Uliwa</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -10,44, 34,25</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">27,7k</td><td class="crd-td">27,7k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Ndenganamane</strong></td><td class="crd-td">City</td><td class="crd-td">MOZ: -11,07, 39,68</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">18,9k</td><td class="crd-td">18,9k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mlowe/Chiweta</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -10,74, 34,2</td><td class="crd-td">4,1k</td><td class="crd-td">8,1k</td><td class="crd-td">11,9k</td><td class="crd-td">18,3k</td><td class="crd-td">18,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Eel Waq</strong></td><td class="crd-td">City</td><td class="crd-td">SOM: 2,79, 41,02</td><td class="crd-td">3,2k</td><td class="crd-td">6,2k</td><td class="crd-td">9k</td><td class="crd-td">17,4k</td><td class="crd-td">17,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Bweteka</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -11,25, 34,22</td><td class="crd-td">2,6k</td><td class="crd-td">5,1k</td><td class="crd-td">7,6k</td><td class="crd-td">15,4k</td><td class="crd-td">15,4k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Owiny-Kibul</strong></td><td class="crd-td">City</td><td class="crd-td">SSD: 3,85, 32,27</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">12,9k</td><td class="crd-td">14,3k (2015AD)</td></tr>
<tr><td class="crd-td"><strong>Kliwawa</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -10,6, 34,17</td><td class="crd-td">3k</td><td class="crd-td">5,7k</td><td class="crd-td">8,3k</td><td class="crd-td">12,6k</td><td class="crd-td">12,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Nyungwe</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -10,27, 34,11</td><td class="crd-td">2,8k</td><td class="crd-td">5,6k</td><td class="crd-td">8,2k</td><td class="crd-td">12,3k</td><td class="crd-td">12,3k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Namatil</strong></td><td class="crd-td">City</td><td class="crd-td">MOZ: -11,11, 39,48</td><td class="crd-td">3,1k</td><td class="crd-td">5,5k</td><td class="crd-td">7,8k</td><td class="crd-td">11,6k</td><td class="crd-td">11,6k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Lponga</strong></td><td class="crd-td">City</td><td class="crd-td">MWI: -9,65, 33,81</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,5k</td><td class="crd-td">10,5k (2025AD)</td></tr>
<tr><td class="crd-td"><strong>Mwamba</strong></td><td class="crd-td">City</td><td class="crd-td">ZMB: -8,88, 31,6</td><td class="crd-td">2,7k</td><td class="crd-td">5k</td><td class="crd-td">7,2k</td><td class="crd-td">10,1k</td><td class="crd-td">10,1k (2025AD)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 8.</span> Peripheral border-zone settlements across Malawi, Zambia, South Sudan, Somalia, Ethiopia and Mozambique (1961AD to 2025AD).</figcaption>
</figure>

# Limitations

Three caveats govern this gazetteer. First, combining city-proper census series with Africapolis morphological agglomerations means summed column totals across Tables \ref{tab:gaz-kenya} to \ref{tab:gaz-border} overlap where metropolitan entries encompass nested constituent towns. Second, linear interpolation leaves hyphens (-) outside each settlement's earliest and latest observed dates, so 1961AD counts (157 entries) understate smaller district towns first enumerated after 1990AD. Third, 145 cross-border towns lie outside the five East African republics and are omitted from national admin-1 area totals in the companion review.

# Conclusion

Together, the 1.880 entries in this gazetteer trace the post-colonial transformation of East Africa's urban network from 157 recorded towns in 1961AD to 1.240 active centres in 2025AD, documenting both statutory municipal growth and cross-border conurbation expansion across all twelve countries.

# Appendix

## Interpolated Urban Ledger Totals by Country

Table \ref{tab:appendix-gaz-totals} reports combined interpolated populations across each country's city-proper subset at six post-colonial benchmarks, avoiding double counting from metropolitan entries.

<figure class="crd-table-figure" id="tab:appendix-gaz-totals">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Polity (City-Proper)</th><th class="crd-th">1961AD</th><th class="crd-th">1976AD</th><th class="crd-th">1991AD</th><th class="crd-th">2000AD</th><th class="crd-th">2015AD</th><th class="crd-th">2025AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kenya (389)</strong></td><td class="crd-td">1,65M</td><td class="crd-td">3,19M</td><td class="crd-td">5,52M</td><td class="crd-td">7,92M</td><td class="crd-td">21,16M</td><td class="crd-td">26,83M</td></tr>
<tr><td class="crd-td"><strong>Tanzania (521)</strong></td><td class="crd-td">2,24M</td><td class="crd-td">4,43M</td><td class="crd-td">7,61M</td><td class="crd-td">10,64M</td><td class="crd-td">19,92M</td><td class="crd-td">19,21M</td></tr>
<tr><td class="crd-td"><strong>Uganda (511)</strong></td><td class="crd-td">2,13M</td><td class="crd-td">3,71M</td><td class="crd-td">5,73M</td><td class="crd-td">7,03M</td><td class="crd-td">17,59M</td><td class="crd-td">20,34M</td></tr>
<tr><td class="crd-td"><strong>Rwanda (77)</strong></td><td class="crd-td">660,6k</td><td class="crd-td">1,29M</td><td class="crd-td">2,02M</td><td class="crd-td">2,96M</td><td class="crd-td">6,75M</td><td class="crd-td">5,84M</td></tr>
<tr><td class="crd-td"><strong>Burundi (195)</strong></td><td class="crd-td">911,4k</td><td class="crd-td">1,64M</td><td class="crd-td">2,39M</td><td class="crd-td">2,97M</td><td class="crd-td">3,44M</td><td class="crd-td">5,13M</td></tr>
<tr><td class="crd-td"><strong>DR Congo (112)</strong></td><td class="crd-td">446,4k</td><td class="crd-td">881,5k</td><td class="crd-td">1,43M</td><td class="crd-td">2M</td><td class="crd-td">3,86M</td><td class="crd-td">7,71M</td></tr>
<tr><td class="crd-td"><strong>Malawi (10)</strong></td><td class="crd-td">47,3k</td><td class="crd-td">76k</td><td class="crd-td">132,9k</td><td class="crd-td">160,7k</td><td class="crd-td">269,1k</td><td class="crd-td">349,6k</td></tr>
<tr><td class="crd-td"><strong>Zambia (6)</strong></td><td class="crd-td">22k</td><td class="crd-td">35,5k</td><td class="crd-td">62,4k</td><td class="crd-td">84,6k</td><td class="crd-td">281,7k</td><td class="crd-td">214,7k</td></tr>
<tr><td class="crd-td"><strong>South Sudan (6)</strong></td><td class="crd-td">40,7k</td><td class="crd-td">76,8k</td><td class="crd-td">121,5k</td><td class="crd-td">152,8k</td><td class="crd-td">267,7k</td><td class="crd-td">281,3k</td></tr>
<tr><td class="crd-td"><strong>Somalia (4)</strong></td><td class="crd-td">29k</td><td class="crd-td">47,8k</td><td class="crd-td">66,7k</td><td class="crd-td">78k</td><td class="crd-td">99,7k</td><td class="crd-td">272,3k</td></tr>
<tr><td class="crd-td"><strong>Ethiopia (4)</strong></td><td class="crd-td">15,4k</td><td class="crd-td">27,5k</td><td class="crd-td">39,6k</td><td class="crd-td">46,5k</td><td class="crd-td">57,6k</td><td class="crd-td">155,5k</td></tr>
<tr><td class="crd-td"><strong>Mozambique (3)</strong></td><td class="crd-td">8,6k</td><td class="crd-td">13,9k</td><td class="crd-td">19,2k</td><td class="crd-td">22,4k</td><td class="crd-td">39,1k</td><td class="crd-td">70,5k</td></tr>
<tr><td class="crd-td"><strong>All City-Proper (1.838)</strong></td><td class="crd-td">8,2M</td><td class="crd-td">15,42M</td><td class="crd-td">25,15M</td><td class="crd-td">34,08M</td><td class="crd-td">73,74M</td><td class="crd-td">86,4M</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 9.</span> Combined interpolated populations across all 1.838 city-proper settlement entries by country from 1961AD to 2025AD.</figcaption>
</figure>

# Sources

::: {#refs}
:::

# Footnotes

Linear interpolation is bounded strictly between each settlement's earliest and latest dated observation; periods outside an entry's observed span are marked with a hyphen (-). City-proper and metropolitan scopes are explicitly separated in Table \ref{tab:country-summary-gazetteer} and Table \ref{tab:appendix-gaz-totals} to prevent double counting of peri-urban suburbs.
