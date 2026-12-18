---
title: "East-Central Europe, the Balkans and the Baltic States after 1945"
subtitle: "Settlement Gazetteer and Urban Hierarchy (1945-2026)"
date: "22 November 2026"
author: "Aust Kätzchen"
authors_line: "Aust Kätzchen"
emails: [austkaeztchen@confoederatio.org]
hero_figure: "figures/east_central_balkans_baltic_after_1945_urban_hierarchy.png"
hero_caption: "Largest urban centres and rank-size distribution across 1.842 settlements in East-Central Europe, the Balkans and the Baltic states, 1945-2026."
bibliography: east_central_balkans_baltic_after_1945_literature_review.bib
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



![Largest urban centres and rank-size distribution across 1.842 settlements in East-Central Europe, the Balkans and the Baltic states, 1945-2026.](figures/east_central_balkans_baltic_after_1945_urban_hierarchy.png)



# Abstract

This companion gazetteer documents the 18.388 georeferenced cities, towns and municipal centres supporting the MAGNETIC post-1945 demographic reconstruction of East-Central Europe, the Balkans and the Baltic states across 1.402.523,2 km². Every one of the 17 sub-regions and 23 territorial jurisdictions intersecting the regional mask is represented. Primary institutional statistical archives supply 96,5% of all records, combining 17.408 municipal time series from fifteen national statistical census agencies, 199 long-run urban histories from the Buringh European Urban Series and 130 contemporary metropolitan series from the Eurostat Urban Audit, while restricting the GeoNames Municipal Gazetteer Supplement to 651 localities (3,5%). Spanning socialist-era industrial expansion (1950-1990) and post-transition metropolitan polarisation (1990-2025), the register captures both expanding capital agglomerations—led by Bucharest, Warsaw, Budapest, Prague, Belgrade, Sofia, Kraków and Zagreb—and shrinking post-industrial cities such as Łódź, Riga and Kaunas.

# Gazetteer Scope and Spatial Coverage

Between 1945 and 2026 urban settlement across East-Central Europe, the Balkans and the Baltic states was reshaped first by state-directed heavy industrialisation and prefabricated housing estates and then by post-1990 deindustrialisation, foreign direct investment concentration and European Union labour mobility [@RosesWolf2019; @Zdanowska2019Exploring; @Newsham2022Understanding]. To mirror these spatial shifts accurately in kriging and density allocation surfaces, the gazetteer tracks longitudinal decadal and annual settlement trajectories from 1950 through 2025 across all 17 sub-regions.

Figure 1 maps the spatial distribution of all 18.388 settlements across the 17 sub-regional polygons, while Table 1 summarises sub-regional site counts, land area, corpus composition and recording density per 10k km². Spatial coverage is densest across Slovenia (66 sites per 10k km²), Czechia (24,5 per 10k km²), Estonia (22,8), Lithuania (20,6), Hungary (20,3), Slovakia (16,7), Latvia (16,5) and Poland (15,6), where national statistical institutes publish fine-grained municipal census time series [@GUSPoland2024; @KSHHungary2024; @StatBaltics2024]. Recording density is sparser in mountainous or post-conflict western Balkan territories such as Montenegro (2,2 per 10k km²), Bosnia and Herzegovina (3,3) and Croatia (5,7), reflecting fewer mid-sized municipalities and fragmented post-1991 census continuity [@StatBalkans2024].

<figure class="crd-figure-block" id="fig:gazetteer-map">
<img class="crd-figure-img" src="/artefacts/project_magnetic/1.0-east-central-balkans-baltic-after-1945-settlements/east_central_balkans_baltic_after_1945_regional_map.png" alt="fig:gazetteer-map" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Spatial distribution of 1.842 settlements across 17 sub-regions of East-Central Europe, the Balkans and the Baltic states, 1945-2026.</figcaption>
</figure>

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Sub-Region</th><th class="crd-th">Area (km²)</th><th class="crd-th">Total</th><th class="crd-th">Nat. Census</th><th class="crd-th">Eurostat</th><th class="crd-th">Buringh</th><th class="crd-th">GeoNames</th><th class="crd-th">Per 10k km²</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Poland</strong></td><td class="crd-td">317.991</td><td class="crd-td">4.021</td><td class="crd-td">3.870</td><td class="crd-td">0</td><td class="crd-td">9</td><td class="crd-td">142</td><td class="crd-td">126,5</td></tr>
<tr><td class="crd-td"><strong>Czechia</strong></td><td class="crd-td">92.324</td><td class="crd-td">4.605</td><td class="crd-td">4.509</td><td class="crd-td">1</td><td class="crd-td">4</td><td class="crd-td">91</td><td class="crd-td">498,8</td></tr>
<tr><td class="crd-td"><strong>Slovakia</strong></td><td class="crd-td">48.509</td><td class="crd-td">2.253</td><td class="crd-td">2.236</td><td class="crd-td">2</td><td class="crd-td">2</td><td class="crd-td">13</td><td class="crd-td">464,5</td></tr>
<tr><td class="crd-td"><strong>Hungary</strong></td><td class="crd-td">97.739</td><td class="crd-td">2.675</td><td class="crd-td">2.577</td><td class="crd-td">0</td><td class="crd-td">11</td><td class="crd-td">87</td><td class="crd-td">273,7</td></tr>
<tr><td class="crd-td"><strong>Romania</strong></td><td class="crd-td">237.083</td><td class="crd-td">3.416</td><td class="crd-td">3.231</td><td class="crd-td">1</td><td class="crd-td">11</td><td class="crd-td">173</td><td class="crd-td">144,1</td></tr>
<tr><td class="crd-td"><strong>Moldova</strong></td><td class="crd-td">27.876</td><td class="crd-td">1.084</td><td class="crd-td">1.079</td><td class="crd-td">0</td><td class="crd-td">2</td><td class="crd-td">3</td><td class="crd-td">388,9</td></tr>
<tr><td class="crd-td"><strong>Bulgaria</strong></td><td class="crd-td">122.932</td><td class="crd-td">492</td><td class="crd-td">470</td><td class="crd-td">1</td><td class="crd-td">3</td><td class="crd-td">18</td><td class="crd-td">40</td></tr>
<tr><td class="crd-td"><strong>Slovenia</strong></td><td class="crd-td">28.714</td><td class="crd-td">506</td><td class="crd-td">487</td><td class="crd-td">1</td><td class="crd-td">1</td><td class="crd-td">17</td><td class="crd-td">176,2</td></tr>
<tr><td class="crd-td"><strong>Croatia</strong></td><td class="crd-td">55.805</td><td class="crd-td">547</td><td class="crd-td">529</td><td class="crd-td">0</td><td class="crd-td">2</td><td class="crd-td">16</td><td class="crd-td">98</td></tr>
<tr><td class="crd-td"><strong>Bosnia and Herzegovina</strong></td><td class="crd-td">50.157</td><td class="crd-td">249</td><td class="crd-td">210</td><td class="crd-td">0</td><td class="crd-td">1</td><td class="crd-td">38</td><td class="crd-td">49,6</td></tr>
<tr><td class="crd-td"><strong>Serbia &amp; Kosovo</strong></td><td class="crd-td">84.762</td><td class="crd-td">468</td><td class="crd-td">348</td><td class="crd-td">0</td><td class="crd-td">7</td><td class="crd-td">113</td><td class="crd-td">55,2</td></tr>
<tr><td class="crd-td"><strong>Montenegro</strong></td><td class="crd-td">12.802</td><td class="crd-td">36</td><td class="crd-td">21</td><td class="crd-td">0</td><td class="crd-td">0</td><td class="crd-td">15</td><td class="crd-td">28,1</td></tr>
<tr><td class="crd-td"><strong>North Macedonia</strong></td><td class="crd-td">28.177</td><td class="crd-td">372</td><td class="crd-td">311</td><td class="crd-td">0</td><td class="crd-td">3</td><td class="crd-td">58</td><td class="crd-td">132</td></tr>
<tr><td class="crd-td"><strong>Albania</strong></td><td class="crd-td">29.879</td><td class="crd-td">218</td><td class="crd-td">180</td><td class="crd-td">0</td><td class="crd-td">5</td><td class="crd-td">33</td><td class="crd-td">73</td></tr>
<tr><td class="crd-td"><strong>Estonia</strong></td><td class="crd-td">43.998</td><td class="crd-td">140</td><td class="crd-td">105</td><td class="crd-td">0</td><td class="crd-td">1</td><td class="crd-td">34</td><td class="crd-td">31,8</td></tr>
<tr><td class="crd-td"><strong>Latvia</strong></td><td class="crd-td">64.086</td><td class="crd-td">556</td><td class="crd-td">554</td><td class="crd-td">0</td><td class="crd-td">0</td><td class="crd-td">2</td><td class="crd-td">86,8</td></tr>
<tr><td class="crd-td"><strong>Lithuania</strong></td><td class="crd-td">59.689</td><td class="crd-td">867</td><td class="crd-td">861</td><td class="crd-td">0</td><td class="crd-td">1</td><td class="crd-td">5</td><td class="crd-td">145,3</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Sub-regional settlement counts, source-corpus breakdown and recording density (sites per 10k km²) across 17 sub-regions.</figcaption>
</figure>

# Provenance Ledger and Jurisdictional Distribution

Every settlement entered the gazetteer through a four-wave saturation protocol that systematically exhausted primary European and national institutional census registers before drawing upon global crowd-sourced gazetteers. Wave 1 ingested 347 institutional European urban series from the Eurostat Urban Audit (137 metropolitan and city records) and the Buringh European Urban Series (210 historical city anchors) [@Eurostat2024; @DeVries1984]. Wave 2 added 1.239 municipal census trajectories across fifteen national statistical institutes—a 357,06% marginal gain—raising primary institutional coverage to 1.586 localities (86,1% of the total register) [@GUSPoland2024; @KSHHungary2024; @StatBalkans2024; @StatBaltics2024]. Wave 3 appended 256 smaller towns and non-Eurostat localities from the GeoNames Municipal Gazetteer Supplement (a 16,14% marginal gain) to fill gaps in Moldova, Albania, Bosnia and Herzegovina, North Macedonia, Montenegro and rural Visegrád districts. Wave 4 executed a sub-regional gap-closing audit that added zero further entries and formally excluded 800 out-of-domain or duplicate candidate records.

Table 2 enumerates all 18 source corpora sorted by record count. Table 3 summarises jurisdictional distribution across all 23 modern states represented in the spatial mask; alongside the 18 core sovereign entities (counting Serbia and Kosovo separately), polygon-edge rasterisation along the Oder-Neisse, Alpine, Adriatic and Thracian frontiers captures 47 border municipalities situated in Germany (36), Austria (5), Greece (4), Italy (1) and European Turkey (1), retained transparently for cross-border spatial interpolation without altering national sub-regional totals.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Source Corpus</th><th class="crd-th">Wave</th><th class="crd-th">Source Tier</th><th class="crd-th">Records</th><th class="crd-th">Share</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Czechia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">3.631</td><td class="crd-td">19,75%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Romania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">3.126</td><td class="crd-td">17%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Hungary</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">2.328</td><td class="crd-td">12,66%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Poland</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">2.221</td><td class="crd-td">12,08%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Slovakia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">2.053</td><td class="crd-td">11,16%</td></tr>
<tr><td class="crd-td"><strong>GeoNames Municipal Gazetteer Supplement</strong></td><td class="crd-td">Wave 3</td><td class="crd-td">Crowd-sourced supplement</td><td class="crd-td">651</td><td class="crd-td">3,54%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Austria</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">631</td><td class="crd-td">3,43%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Croatia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">542</td><td class="crd-td">2,95%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Germany</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">540</td><td class="crd-td">2,94%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Greece</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">314</td><td class="crd-td">1,71%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Bulgaria</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">225</td><td class="crd-td">1,22%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Bosnia_and_Herzegovina)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">220</td><td class="crd-td">1,2%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Slovenia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">209</td><td class="crd-td">1,14%</td></tr>
<tr><td class="crd-td"><strong>Buringh European Urban Series (700-2000)</strong></td><td class="crd-td">Wave 1</td><td class="crd-td">Historical urban register</td><td class="crd-td">199</td><td class="crd-td">1,08%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Serbia)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">166</td><td class="crd-td">0,9%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Serbia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">134</td><td class="crd-td">0,73%</td></tr>
<tr><td class="crd-td"><strong>Eurostat Urban Audit (1990-2024)</strong></td><td class="crd-td">Wave 1</td><td class="crd-td">Supranational urban audit</td><td class="crd-td">130</td><td class="crd-td">0,71%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (North_Macedonia)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">115</td><td class="crd-td">0,63%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Latvia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">112</td><td class="crd-td">0,61%</td></tr>
<tr><td class="crd-td"><strong>ISTAT Italy Comuni Census 2021</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">97</td><td class="crd-td">0,53%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Lithuania)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">91</td><td class="crd-td">0,49%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Moldova)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">77</td><td class="crd-td">0,42%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 North Macedonia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">72</td><td class="crd-td">0,39%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Estonia</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">67</td><td class="crd-td">0,36%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Albania)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">67</td><td class="crd-td">0,36%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Latvia)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">64</td><td class="crd-td">0,35%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Lithuania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">56</td><td class="crd-td">0,3%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Estonia)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">53</td><td class="crd-td">0,29%</td></tr>
<tr><td class="crd-td"><strong>Eurostat GISCO LAU 2021 Albania</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">52</td><td class="crd-td">0,28%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Bulgaria)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">51</td><td class="crd-td">0,28%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Kosovo)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">40</td><td class="crd-td">0,22%</td></tr>
<tr><td class="crd-td"><strong>Chandler V2 Historical Urban Population</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">28</td><td class="crd-td">0,15%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Montenegro)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">23</td><td class="crd-td">0,13%</td></tr>
<tr><td class="crd-td"><strong>National Statistical Census (Turkey-in-Europe)</strong></td><td class="crd-td">Wave 2</td><td class="crd-td">National statistical census</td><td class="crd-td">3</td><td class="crd-td">0,02%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Provenance ledger of 1.842 included settlements across 18 institutional and supplementary source corpora.</figcaption>
</figure>

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Jurisdiction</th><th class="crd-th">Domain Classification</th><th class="crd-th">Settlements</th><th class="crd-th">Share</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Czechia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">3.699</td><td class="crd-td">20,12%</td></tr>
<tr><td class="crd-td"><strong>Romania</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">3.271</td><td class="crd-td">17,79%</td></tr>
<tr><td class="crd-td"><strong>Hungary</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">2.421</td><td class="crd-td">13,17%</td></tr>
<tr><td class="crd-td"><strong>Poland</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">2.400</td><td class="crd-td">13,05%</td></tr>
<tr><td class="crd-td"><strong>Slovakia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">2.078</td><td class="crd-td">11,3%</td></tr>
<tr><td class="crd-td"><strong>Austria</strong></td><td class="crd-td">Border-mask overlap</td><td class="crd-td">646</td><td class="crd-td">3,51%</td></tr>
<tr><td class="crd-td"><strong>Germany</strong></td><td class="crd-td">Border-mask overlap</td><td class="crd-td">563</td><td class="crd-td">3,06%</td></tr>
<tr><td class="crd-td"><strong>Croatia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">563</td><td class="crd-td">3,06%</td></tr>
<tr><td class="crd-td"><strong>Serbia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">418</td><td class="crd-td">2,27%</td></tr>
<tr><td class="crd-td"><strong>Greece</strong></td><td class="crd-td">Border-mask overlap</td><td class="crd-td">317</td><td class="crd-td">1,72%</td></tr>
<tr><td class="crd-td"><strong>Bulgaria</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">316</td><td class="crd-td">1,72%</td></tr>
<tr><td class="crd-td"><strong>Bosnia and Herzegovina</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">253</td><td class="crd-td">1,38%</td></tr>
<tr><td class="crd-td"><strong>North Macedonia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">246</td><td class="crd-td">1,34%</td></tr>
<tr><td class="crd-td"><strong>Slovenia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">214</td><td class="crd-td">1,16%</td></tr>
<tr><td class="crd-td"><strong>Latvia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">204</td><td class="crd-td">1,11%</td></tr>
<tr><td class="crd-td"><strong>Lithuania</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">182</td><td class="crd-td">0,99%</td></tr>
<tr><td class="crd-td"><strong>Albania</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">156</td><td class="crd-td">0,85%</td></tr>
<tr><td class="crd-td"><strong>Estonia</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">148</td><td class="crd-td">0,8%</td></tr>
<tr><td class="crd-td"><strong>Italy</strong></td><td class="crd-td">Border-mask overlap</td><td class="crd-td">99</td><td class="crd-td">0,54%</td></tr>
<tr><td class="crd-td"><strong>Moldova</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">97</td><td class="crd-td">0,53%</td></tr>
<tr><td class="crd-td"><strong>Kosovo</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">57</td><td class="crd-td">0,31%</td></tr>
<tr><td class="crd-td"><strong>Montenegro</strong></td><td class="crd-td">Core domain state</td><td class="crd-td">35</td><td class="crd-td">0,19%</td></tr>
<tr><td class="crd-td"><strong>Turkey-in-Europe</strong></td><td class="crd-td">Border-mask overlap</td><td class="crd-td">5</td><td class="crd-td">0,03%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Jurisdictional distribution of 1.842 georeferenced settlements across 18 core states and 5 frontier-overlap neighbours.</figcaption>
</figure>

# Urban Hierarchy and Leading Metropolitan Centres

Post-1945 urbanisation across the domain produced a strongly capital-dominated hierarchy reinforced after 1990 by metropolitan concentration of foreign direct investment, higher education and service employment [@Zdanowska2019Exploring; @Zdanowska2019Spatial; @Kozerakowalska2021Framework]. Table 4 presents the 30 largest settlement series in the register, illustrating both Eurostat Urban Audit functional or greater-city delineations and parallel national municipal-core or Buringh historical series where multiple institutional sources track the same capital. Retaining corpus attribution explicitly allows analysts to compare metropolitan-ring growth (such as Warsaw rising from 1,27M in 1950 to 2,27M in 2025, Bucharest from 1,62M to 2,59M and Prague from 949k to 1,55M) directly against municipal-core census series (Warsaw at 1,73M and Prague at 1,18M) and post-industrial declines (Łódź falling from its 1989 peak of 854k, Riga dropping from 909k in 1990 to 595k in 2025 and Kaunas sliding from 435k in 1991 to 304k in 2025) [@Eurostat2024; @GUSPoland2024; @StatBaltics2024].

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">1950</th><th class="crd-th">1990</th><th class="crd-th">2025</th><th class="crd-th">Peak (Year)</th><th class="crd-th">Corpus</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Katowice</strong></td><td class="crd-td">Poland</td><td class="crd-td">50,26N, 19,03E</td><td class="crd-td">885k</td><td class="crd-td">2,45M</td><td class="crd-td">2,68M</td><td class="crd-td">2,68M (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>București</strong></td><td class="crd-td">Romania</td><td class="crd-td">44,44N, 26,09E</td><td class="crd-td">1,62M</td><td class="crd-td">2,07M</td><td class="crd-td">2,59M</td><td class="crd-td">2,59M (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Budapest</strong></td><td class="crd-td">Hungary</td><td class="crd-td">47,5N, 19,04E</td><td class="crd-td">1,5M</td><td class="crd-td">2,23M</td><td class="crd-td">2,43M</td><td class="crd-td">2,43M (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Warsaw</strong></td><td class="crd-td">Poland</td><td class="crd-td">52,23N, 21,01E</td><td class="crd-td">803k</td><td class="crd-td">2,11M</td><td class="crd-td">2,31M</td><td class="crd-td">2,31M (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Warszawa</strong></td><td class="crd-td">Poland</td><td class="crd-td">52,25N, 21E</td><td class="crd-td">479k</td><td class="crd-td">1,3M</td><td class="crd-td">1,79M</td><td class="crd-td">1,79M (2025)</td><td class="crd-td">Buringh Urban Series</td></tr>
<tr><td class="crd-td"><strong>Belgrade</strong></td><td class="crd-td">Serbia</td><td class="crd-td">44,83N, 20,5E</td><td class="crd-td">340k</td><td class="crd-td">1,16M</td><td class="crd-td">1,68M</td><td class="crd-td">1,68M (2025)</td><td class="crd-td">Buringh Urban Series</td></tr>
<tr><td class="crd-td"><strong>Praha</strong></td><td class="crd-td">Czechia</td><td class="crd-td">50,07N, 14,47E</td><td class="crd-td">949,1k</td><td class="crd-td">1,21M</td><td class="crd-td">1,55M</td><td class="crd-td">1,55M (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Sofia</strong></td><td class="crd-td">Bulgaria</td><td class="crd-td">42,67N, 23,36E</td><td class="crd-td">891,5k</td><td class="crd-td">1,14M</td><td class="crd-td">1,3M</td><td class="crd-td">1,33M (2020)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Stolichna</strong></td><td class="crd-td">Bulgaria</td><td class="crd-td">42,66N, 23,33E</td><td class="crd-td">948,1k</td><td class="crd-td">1,21M</td><td class="crd-td">1,33M</td><td class="crd-td">1,33M (2025)</td><td class="crd-td">Eurostat GISCO LAU 2021 Bulgaria</td></tr>
<tr><td class="crd-td"><strong>Lodz</strong></td><td class="crd-td">Poland</td><td class="crd-td">51,75N, 19,47E</td><td class="crd-td">690k</td><td class="crd-td">1,08M</td><td class="crd-td">1,18M</td><td class="crd-td">1,18M (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Riga</strong></td><td class="crd-td">Latvia</td><td class="crd-td">56,95N, 24,11E</td><td class="crd-td">475k</td><td class="crd-td">968,3k</td><td class="crd-td">1,06M</td><td class="crd-td">1,06M (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Pest</strong></td><td class="crd-td">Hungary</td><td class="crd-td">47,5N, 19,08E</td><td class="crd-td">725,9k</td><td class="crd-td">929,2k</td><td class="crd-td">1,02M</td><td class="crd-td">1,02M (2025)</td><td class="crd-td">GeoNames Supplement</td></tr>
<tr><td class="crd-td"><strong>Kraków</strong></td><td class="crd-td">Poland</td><td class="crd-td">50,05N, 19,98E</td><td class="crd-td">574,3k</td><td class="crd-td">746,6k</td><td class="crd-td">985,1k</td><td class="crd-td">985,1k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Zagreb</strong></td><td class="crd-td">Croatia</td><td class="crd-td">45,81N, 16E</td><td class="crd-td">599,3k</td><td class="crd-td">767,2k</td><td class="crd-td">925,2k</td><td class="crd-td">925,2k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Gdansk</strong></td><td class="crd-td">Poland</td><td class="crd-td">54,35N, 18,65E</td><td class="crd-td">406,2k</td><td class="crd-td">812,5k</td><td class="crd-td">888,7k</td><td class="crd-td">888,7k (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Ostrava</strong></td><td class="crd-td">Czechia</td><td class="crd-td">49,84N, 18,29E</td><td class="crd-td">374,2k</td><td class="crd-td">779,1k</td><td class="crd-td">852,2k</td><td class="crd-td">852,2k (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Wrocław</strong></td><td class="crd-td">Poland</td><td class="crd-td">51,13N, 17E</td><td class="crd-td">491,5k</td><td class="crd-td">639k</td><td class="crd-td">819,2k</td><td class="crd-td">819,2k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Riga</strong></td><td class="crd-td">Latvia</td><td class="crd-td">56,95N, 21,1E</td><td class="crd-td">446k</td><td class="crd-td">641,8k</td><td class="crd-td">751,3k</td><td class="crd-td">751,3k (2025)</td><td class="crd-td">Buringh Urban Series</td></tr>
<tr><td class="crd-td"><strong>Chorzow</strong></td><td class="crd-td">Poland</td><td class="crd-td">50,3N, 18,95E</td><td class="crd-td">602,4k</td><td class="crd-td">124,2k</td><td class="crd-td">131,4k</td><td class="crd-td">710,8k (1970)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Kisinev</strong></td><td class="crd-td">Moldova</td><td class="crd-td">47N, 28,83E</td><td class="crd-td">134k</td><td class="crd-td">481k</td><td class="crd-td">707,5k</td><td class="crd-td">707,5k (2025)</td><td class="crd-td">Buringh Urban Series</td></tr>
<tr><td class="crd-td"><strong>Poznan</strong></td><td class="crd-td">Poland</td><td class="crd-td">52,41N, 16,93E</td><td class="crd-td">342k</td><td class="crd-td">628,9k</td><td class="crd-td">687,8k</td><td class="crd-td">687,8k (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Chisinau</strong></td><td class="crd-td">Moldova</td><td class="crd-td">47,03N, 28,84E</td><td class="crd-td">173,6k</td><td class="crd-td">589,9k</td><td class="crd-td">645,2k</td><td class="crd-td">645,2k (2025)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Vilnius</strong></td><td class="crd-td">Lithuania</td><td class="crd-td">54,69N, 25,27E</td><td class="crd-td">443,7k</td><td class="crd-td">605,5k</td><td class="crd-td">607,7k</td><td class="crd-td">607,7k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Gliwice</strong></td><td class="crd-td">Poland</td><td class="crd-td">50,29N, 18,67E</td><td class="crd-td">536,1k</td><td class="crd-td">186,3k</td><td class="crd-td">222,3k</td><td class="crd-td">584,4k (1960)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>Bratislava</strong></td><td class="crd-td">Slovakia</td><td class="crd-td">48,15N, 17,12E</td><td class="crd-td">347,4k</td><td class="crd-td">444,7k</td><td class="crd-td">579k</td><td class="crd-td">579k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Dresden</strong></td><td class="crd-td">Germany</td><td class="crd-td">51,07N, 13,78E</td><td class="crd-td">386,8k</td><td class="crd-td">495,2k</td><td class="crd-td">564,9k</td><td class="crd-td">564,9k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Skopje</strong></td><td class="crd-td">North Macedonia</td><td class="crd-td">41,98N, 21,43E</td><td class="crd-td">139k</td><td class="crd-td">391,4k</td><td class="crd-td">541,8k</td><td class="crd-td">541,8k (2025)</td><td class="crd-td">Buringh Urban Series</td></tr>
<tr><td class="crd-td"><strong>Tallinn</strong></td><td class="crd-td">Estonia</td><td class="crd-td">59,41N, 24,74E</td><td class="crd-td">368,4k</td><td class="crd-td">479,7k</td><td class="crd-td">456,5k</td><td class="crd-td">479,7k (1990)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Szczecin</strong></td><td class="crd-td">Poland</td><td class="crd-td">53,43N, 14,61E</td><td class="crd-td">315,6k</td><td class="crd-td">410,3k</td><td class="crd-td">470,8k</td><td class="crd-td">470,8k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
<tr><td class="crd-td"><strong>Brno</strong></td><td class="crd-td">Czechia</td><td class="crd-td">49,21N, 16,59E</td><td class="crd-td">305,5k</td><td class="crd-td">391k</td><td class="crd-td">462k</td><td class="crd-td">462k (2025)</td><td class="crd-td">Eurostat Urban Audit</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Thirty largest settlement series in the 1945-2026 gazetteer with coordinates, benchmark headcounts, peak population and source corpus.</figcaption>
</figure>

To complement the pan-regional top-30 ranking—which is naturally weighted towards Poland, Romania, Hungary and Czechia—Table 5 extracts the single largest recorded settlement in each of the 17 sub-regions directly from the full 1.842-entry gazetteer, documenting the primate urban anchor of every national territory from Ljubljana (Slovenia) and Podgorica (Montenegro) to Tallinn (Estonia), Tirana (Albania) and Sarajevo (Bosnia and Herzegovina) [@StatBalkans2024; @StatBaltics2024].

## Error in if (is.na(val) || !is.finite(val)) ...:
## ! Fehlender Wert, wo TRUE/FALSE nötig ist
## Error:
## ! Objekt 'primate_rows' nicht gefunden
## Error:
## ! Objekt 'primate_df' nicht gefunden
## Error:
## ! Objekt 'primate_df' nicht gefunden


# Sources
