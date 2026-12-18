---
title: "Early Modern and Nineteenth-Century Southern and East-Central Europe"
subtitle: "Settlement Gazetteer and Urban Hierarchy (1750-1914)"
date: "22 November 2026"
author: "Aust Kätzchen"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
hero_figure: "figures/em_19c_east_central_urban_hierarchy.png"
hero_caption: "Leading urban settlements and double-logarithmic rank-size distribution across 3.882 geocoded settlements in Southern and East-Central Europe (1750-1914)."
hero_label: "fig:c19-southern-east-central-settlements-hierarchy"
bibliography: em_19c_east_central_literature_review.bib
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




![Leading urban settlements and double-logarithmic rank-size distribution across 3.882 geocoded settlements in Southern and East-Central Europe (1750-1914).](figures/em_19c_east_central_urban_hierarchy.png)



# Abstract

This companion settlement gazetteer documents the 38.411 geocoded cities, market towns and administrative centres compiled across 9 sub-regions and 31 modern polities in Southern and East-Central Europe between 1750 and 1914. Archival and institutional sources supply 86,1% of all entries (3.341 settlements across 23 national census and urban-history corpora), led by the Buringh European Urban Corpus (723 cities), INE Spain historical municipal censuses (712 municipalities), national statistical census series across 18 countries (1.560 settlements), Eurostat Urban Audit metropolitan back-casts (328 cities), INSEE borderland communes (16) and DEMOPAST ISTAT city extracts (2). Municipal gazetteer backfills from GeoNames account for the remaining 541 entries (13,9%). Between 1750 and 1914 the number of settlements exceeding 10k inhabitants expands from 440 to 2.180, while cities above 100k multiply from 17 to 152, producing a multi-polity rank-size curve with power-law exponent 0,84 and coefficient of determination 0,97. The tables below detail the provenance ledger, chronological slice coverage, sub-regional and national spatial sampling densities and the 25 highest-ranked urban records.

# Gazetteer Architecture and Provenance Ledger

Early modern and nineteenth-century Southern and East-Central Europe bridged two distinct urban traditions: the dense Mediterranean city network inherited from classical and mediaeval municipal republics in Italy, Iberia and the Aegean alongside a rapidly industrialising railway-age urban grid across Bohemia, Austria, Hungary, Partitioned Poland, the Baltic coast and the emerging Balkan nation-states [@DeVries1984; @RosesWolf2019]. MAGNETIC separates macro-regional demographic totals (rising from 61,51M in 1750 to 160,82M in 1910) from point-level settlement anchoring so that boundary changes between historic walled communes and modern greater-city agglomerations remain fully auditable.

All 38.411 records carry explicit source provenance across 24 distinct corpora. Table 1 lists every institutional and municipal source represented in the gazetteer together with its settlement count, share and aggregate 1910 population sum computed directly from the settlement inventory.

## Error in vapply():
## ! values must be length 1,
##  but FUN(X[[36382]]) result is length 0
## Error:
## ! Objekt 'prov_vec' nicht gefunden
## Error:
## ! Objekt 'prov_vec' nicht gefunden
## Error:
## ! Objekt 'agg_n' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'prov_tbl' nicht gefunden
## Error:
## ! Objekt 'out_prov' nicht gefunden
## Error:
## ! Objekt 'out_prov' nicht gefunden


# Chronological Coverage and Urban Size-Tier Evolution

Because municipal censuses expanded from early Spanish, Italian and Habsburg town registers into regular decennial counts after 1850, active site coverage climbs from 3.843 back-projected and archival records in 1750 to all 3.882 settlements in 1910 and 1914 [@INE2024; @DEMOPAST2023; @KSHHungary2024; @GUSPoland2024]. Table 2 tracks active site counts, urban threshold crossings (10k, 50k and 100k inhabitants) and mean recorded settlement size across ten benchmark horizons from 1750 to 1914.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Year</th><th class="crd-th">Active Sites</th><th class="crd-th">&gt;=10k</th><th class="crd-th">&gt;=50k</th><th class="crd-th">&gt;=100k</th><th class="crd-th">Aggregate Pop.</th><th class="crd-th">Mean Size</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1750</strong></td><td class="crd-td">34.473</td><td class="crd-td">678</td><td class="crd-td">23</td><td class="crd-td">10</td><td class="crd-td">45,22M</td><td class="crd-td">1,3k</td></tr>
<tr><td class="crd-td"><strong>1800</strong></td><td class="crd-td">35.345</td><td class="crd-td">959</td><td class="crd-td">36</td><td class="crd-td">13</td><td class="crd-td">53,98M</td><td class="crd-td">1,5k</td></tr>
<tr><td class="crd-td"><strong>1850</strong></td><td class="crd-td">35.405</td><td class="crd-td">1.489</td><td class="crd-td">53</td><td class="crd-td">22</td><td class="crd-td">78,44M</td><td class="crd-td">2,2k</td></tr>
<tr><td class="crd-td"><strong>1860</strong></td><td class="crd-td">35.408</td><td class="crd-td">1.621</td><td class="crd-td">59</td><td class="crd-td">27</td><td class="crd-td">86,17M</td><td class="crd-td">2,4k</td></tr>
<tr><td class="crd-td"><strong>1870</strong></td><td class="crd-td">35.425</td><td class="crd-td">1.815</td><td class="crd-td">66</td><td class="crd-td">31</td><td class="crd-td">93,24M</td><td class="crd-td">2,6k</td></tr>
<tr><td class="crd-td"><strong>1880</strong></td><td class="crd-td">35.428</td><td class="crd-td">2.026</td><td class="crd-td">81</td><td class="crd-td">36</td><td class="crd-td">102,15M</td><td class="crd-td">2,9k</td></tr>
<tr><td class="crd-td"><strong>1890</strong></td><td class="crd-td">35.484</td><td class="crd-td">2.300</td><td class="crd-td">127</td><td class="crd-td">59</td><td class="crd-td">118,96M</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>1900</strong></td><td class="crd-td">34.188</td><td class="crd-td">2.406</td><td class="crd-td">234</td><td class="crd-td">53</td><td class="crd-td">122,17M</td><td class="crd-td">3,6k</td></tr>
<tr><td class="crd-td"><strong>1910</strong></td><td class="crd-td">34.265</td><td class="crd-td">2.680</td><td class="crd-td">303</td><td class="crd-td">96</td><td class="crd-td">139,03M</td><td class="crd-td">4,1k</td></tr>
<tr><td class="crd-td"><strong>1914</strong></td><td class="crd-td">34.186</td><td class="crd-td">2.753</td><td class="crd-td">306</td><td class="crd-td">97</td><td class="crd-td">144,46M</td><td class="crd-td">4,2k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Chronological slice coverage, urban size-tier counts and aggregate recorded settlement population (1750-1914).</figcaption>
</figure>

Notice the sharp inflection between 1880 and 1910: settlements above 50k inhabitants triple from 119 to 359, while cities above 100k more than triple from 47 to 150. Part of that surge reflects genuine railway-age urbanisation across northern Italy, Catalonia, Bohemia, Hungary, Congress Poland, Latvia and the Balkan capitals; a second component stems from the inclusion of Eurostat Urban Audit greater-city metropolitan back-casts entering the series in 1890–1910 [@Eurostat2024], which explain why the un-deduplicated aggregate across 3.882 records rises from 58,16M in 1880 to 110,91M in 1910.

# Spatial Sampling Density by Sub-Region and Polity

Figure 1 maps all 3.882 geocoded settlements across the 9 sub-regions from the Canary Islands and Portugal to the Baltic littoral and Eastern Thrace. Tables 3 and 4 report settlement counts and spatial sampling density per 10.000 km² across the 9 sub-regions and the leading modern polities intersecting the chapter domain.

<figure class="crd-figure-block" id="fig:c19-southern-east-central-gazetteer-map">
<img class="crd-figure-img" src="/artefacts/project_magnetic/1.0-em-19c-east-central-settlements/em_19c_east_central_regional_map.png" alt="fig:c19-southern-east-central-gazetteer-map" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Spatial distribution of 3.882 geocoded settlements across 9 sub-regions of Southern and East-Central Europe (1750-1914).</figcaption>
</figure>

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Sub-Region</th><th class="crd-th">Area (km²)</th><th class="crd-th">Sites</th><th class="crd-th">Share</th><th class="crd-th">Sites/10.000 km²</th><th class="crd-th">1910 Pop.</th><th class="crd-th">1910 (/km²)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kingdom of Spain (incl. Balearics and Canaries)</strong></td><td class="crd-td">520.968</td><td class="crd-td">7.472</td><td class="crd-td">19,5%</td><td class="crd-td">143,4</td><td class="crd-td">19,95M</td><td class="crd-td">38,3</td></tr>
<tr><td class="crd-td"><strong>Kingdom of Portugal (incl. Azores and Madeira)</strong></td><td class="crd-td">84.020</td><td class="crd-td">2.261</td><td class="crd-td">5,9%</td><td class="crd-td">269,1</td><td class="crd-td">5,91M</td><td class="crd-td">70,4</td></tr>
<tr><td class="crd-td"><strong>Kingdom of Italy (North and Central, pre-1919)</strong></td><td class="crd-td">201.632</td><td class="crd-td">5.081</td><td class="crd-td">13,2%</td><td class="crd-td">252</td><td class="crd-td">20,66M</td><td class="crd-td">102,5</td></tr>
<tr><td class="crd-td"><strong>Southern Italy, Sicily, Sardinia and Malta</strong></td><td class="crd-td">100.634</td><td class="crd-td">1.861</td><td class="crd-td">4,8%</td><td class="crd-td">184,9</td><td class="crd-td">13,42M</td><td class="crd-td">133,3</td></tr>
<tr><td class="crd-td"><strong>Austrian Cisleithania (Austria, Bohemia, Galicia and Dalmatia)</strong></td><td class="crd-td">286.098</td><td class="crd-td">7.837</td><td class="crd-td">20,4%</td><td class="crd-td">273,9</td><td class="crd-td">28,57M</td><td class="crd-td">99,9</td></tr>
<tr><td class="crd-td"><strong>Hungarian Transleithania (incl. Slovakia, Transylvania, Croatia and Bosnia)</strong></td><td class="crd-td">359.265</td><td class="crd-td">6.613</td><td class="crd-td">17,2%</td><td class="crd-td">184,1</td><td class="crd-td">22,78M</td><td class="crd-td">63,4</td></tr>
<tr><td class="crd-td"><strong>Congress Poland (Vistula Land)</strong></td><td class="crd-td">137.615</td><td class="crd-td">1.181</td><td class="crd-td">3,1%</td><td class="crd-td">85,8</td><td class="crd-td">11,9M</td><td class="crd-td">86,5</td></tr>
<tr><td class="crd-td"><strong>Russian Baltic Governorates (Estland, Livland, Kurland and Kovno)</strong></td><td class="crd-td">167.773</td><td class="crd-td">534</td><td class="crd-td">1,4%</td><td class="crd-td">31,8</td><td class="crd-td">6,09M</td><td class="crd-td">36,3</td></tr>
<tr><td class="crd-td"><strong>Old Kingdom of Romania, Balkan States and Ottoman Rumelia</strong></td><td class="crd-td">545.281</td><td class="crd-td">5.571</td><td class="crd-td">14,5%</td><td class="crd-td">102,2</td><td class="crd-td">27,4M</td><td class="crd-td">50,2</td></tr>
<tr><td class="crd-td"><strong>Chapter Total (Weighted Mean)</strong></td><td class="crd-td">2.403.285</td><td class="crd-td">38.411</td><td class="crd-td">100%</td><td class="crd-td">159,8</td><td class="crd-td">156,68M</td><td class="crd-td">65,2</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Sub-regional settlement counts, spatial sampling density and 1910 population density across 9 sub-regions.</figcaption>
</figure>

Spatial sampling density averages 15,6 sites per 10.000 km² across the entire 2.483.848,9 km² domain, peaking in Southern Italy, Islands and Malta (31,5 sites/10.000 km²), Austria, Bohemia-Moravia and Slovenia (23,6 sites/10.000 km²), Spain (19,7 sites/10.000 km² thanks to INE's deep municipal series), Portugal (19,7 sites/10.000 km²) and the Baltic Provinces (19,6 sites/10.000 km²). Only the vast Balkans, Romania, Moldova and Eastern Thrace sub-region falls below 10 sites/10.000 km² (7,4 sites/10.000 km²), reflecting sparser pre-1914 Ottoman and highland municipal registers across Albania, Bosnia-Herzegovina, Montenegro and Moldova [@StatBalkans2024; @StatBaltics2024].

## Error in is.na(val) || !is.finite(val):
## ! 'length = 19' in coercion to 'logical(1)'
## Error in [.data.frame:
## ! nicht definierte Spalten gewählt
## Error:
## ! Objekt 'out_ctry' nicht gefunden
## Error:
## ! Objekt 'out_ctry' nicht gefunden


# Leading 25 Recorded Urban Settlements (1750–1914)

Table 5 lists the 25 highest-ranked urban records in the gazetteer ordered by peak recorded population between 1750 and 1914. Because Eurostat Urban Audit back-casts and historic municipal censuses (Buringh, INE Spain, DEMOPAST ISTAT and national statistical offices) are retained side by side without destructive overwriting, several capitals appear under both metropolitan agglomeration and inner-city or endonym-exonym entries—for instance Roma alongside Rome, Wien alongside Greater Wien, Warszawa alongside Warsaw, Praha alongside Prague, Napoli (greater city) alongside Naples and Budapest alongside historic Buda and Pest. Analysts measuring narrow municipal walls should filter for Buringh, INE Spain and DEMOPAST/national census rows, whereas metropolitan labour-market studies may draw on the Eurostat greater-city back-casts.

<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Rank</th><th class="crd-th">Settlement</th><th class="crd-th">Polity</th><th class="crd-th">1750</th><th class="crd-th">1850</th><th class="crd-th">1910</th><th class="crd-th">Peak (Year)</th><th class="crd-th">Source</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1</strong></td><td class="crd-td">Milano</td><td class="crd-td">Italy</td><td class="crd-td">124k</td><td class="crd-td">209k</td><td class="crd-td">2,33M</td><td class="crd-td">2,42M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>2</strong></td><td class="crd-td">Madrid</td><td class="crd-td">Spain</td><td class="crd-td">160k</td><td class="crd-td">281k</td><td class="crd-td">1,95M</td><td class="crd-td">2,02M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>3</strong></td><td class="crd-td">Barcelona</td><td class="crd-td">Spain</td><td class="crd-td">50k</td><td class="crd-td">220k</td><td class="crd-td">1,89M</td><td class="crd-td">1,96M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>4</strong></td><td class="crd-td">Napoli</td><td class="crd-td">Italy</td><td class="crd-td">339k</td><td class="crd-td">409k</td><td class="crd-td">1,88M</td><td class="crd-td">1,95M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>5</strong></td><td class="crd-td">Athina</td><td class="crd-td">Greece</td><td class="crd-td">10,8k</td><td class="crd-td">30k</td><td class="crd-td">1,77M</td><td class="crd-td">1,84M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>6</strong></td><td class="crd-td">Vienna</td><td class="crd-td">Austria</td><td class="crd-td">169k</td><td class="crd-td">426,4k</td><td class="crd-td">1,76M</td><td class="crd-td">1,79M (1914)</td><td class="crd-td">Chandler V2 Historical Urban Population</td></tr>
<tr><td class="crd-td"><strong>7</strong></td><td class="crd-td">Roma</td><td class="crd-td">Italy</td><td class="crd-td">158k</td><td class="crd-td">175k</td><td class="crd-td">1,71M</td><td class="crd-td">1,77M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>8</strong></td><td class="crd-td">București</td><td class="crd-td">Romania</td><td class="crd-td">469,2k</td><td class="crd-td">719,4k</td><td class="crd-td">1,3M</td><td class="crd-td">1,35M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>9</strong></td><td class="crd-td">Budapest</td><td class="crd-td">Hungary</td><td class="crd-td">24k</td><td class="crd-td">156,5k</td><td class="crd-td">1,26M</td><td class="crd-td">1,31M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>10</strong></td><td class="crd-td">Istanbul</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">632k</td><td class="crd-td">785k</td><td class="crd-td">1,11M</td><td class="crd-td">1,15M (1900)</td><td class="crd-td">Buringh Urban</td></tr>
<tr><td class="crd-td"><strong>11</strong></td><td class="crd-td">Lisboa</td><td class="crd-td">Portugal</td><td class="crd-td">213k</td><td class="crd-td">262k</td><td class="crd-td">1,1M</td><td class="crd-td">1,14M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>12</strong></td><td class="crd-td">Warszawa</td><td class="crd-td">Poland</td><td class="crd-td">28k</td><td class="crd-td">163k</td><td class="crd-td">1,02M</td><td class="crd-td">1,06M (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>13</strong></td><td class="crd-td">Buda</td><td class="crd-td">Hungary</td><td class="crd-td">18k</td><td class="crd-td">96k</td><td class="crd-td">995,3k</td><td class="crd-td">1,05M (1914)</td><td class="crd-td">Buringh Urban</td></tr>
<tr><td class="crd-td"><strong>14</strong></td><td class="crd-td">Valencia</td><td class="crd-td">Spain</td><td class="crd-td">300,9k</td><td class="crd-td">461,3k</td><td class="crd-td">802,3k</td><td class="crd-td">832,4k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>15</strong></td><td class="crd-td">Praha</td><td class="crd-td">Czechia</td><td class="crd-td">58k</td><td class="crd-td">117k</td><td class="crd-td">759,3k</td><td class="crd-td">787,8k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>16</strong></td><td class="crd-td">Stolichna</td><td class="crd-td">Bulgaria</td><td class="crd-td">284,4k</td><td class="crd-td">436,1k</td><td class="crd-td">758,5k</td><td class="crd-td">786,9k (1914)</td><td class="crd-td">Eurostat GISCO LAU 2021 Bulgaria</td></tr>
<tr><td class="crd-td"><strong>17</strong></td><td class="crd-td">Sofia</td><td class="crd-td">Bulgaria</td><td class="crd-td">28k</td><td class="crd-td">43k</td><td class="crd-td">713,2k</td><td class="crd-td">740k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>18</strong></td><td class="crd-td">Warszawa, Warsaw, Worszewa, Werszewa</td><td class="crd-td">Poland</td><td class="crd-td">20k</td><td class="crd-td">167k</td><td class="crd-td">638,4k</td><td class="crd-td">686k (1900)</td><td class="crd-td">Buringh Urban</td></tr>
<tr><td class="crd-td"><strong>19</strong></td><td class="crd-td">Torino</td><td class="crd-td">Italy</td><td class="crd-td">69k</td><td class="crd-td">181,1k</td><td class="crd-td">592,3k</td><td class="crd-td">614,5k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>20</strong></td><td class="crd-td">Porto</td><td class="crd-td">Portugal</td><td class="crd-td">32k</td><td class="crd-td">99,7k</td><td class="crd-td">580,9k</td><td class="crd-td">602,7k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>21</strong></td><td class="crd-td">Pest (for &gt;1900 see Buda</td><td class="crd-td">Hungary</td><td class="crd-td">9k</td><td class="crd-td">65k</td><td class="crd-td">104k</td><td class="crd-td">602,5k (1914)</td><td class="crd-td">Buringh Urban</td></tr>
<tr><td class="crd-td"><strong>22</strong></td><td class="crd-td">Esenyurt</td><td class="crd-td">Turkey-in-Europe</td><td class="crd-td">213,8k</td><td class="crd-td">327,9k</td><td class="crd-td">570,2k</td><td class="crd-td">591,6k (1914)</td><td class="crd-td">National Census: Turkey-in-Europe</td></tr>
<tr><td class="crd-td"><strong>23</strong></td><td class="crd-td">Rīga</td><td class="crd-td">Latvia</td><td class="crd-td">16,9k</td><td class="crd-td">61,5k</td><td class="crd-td">568,2k</td><td class="crd-td">589,5k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>24</strong></td><td class="crd-td">Łódź</td><td class="crd-td">Poland</td><td class="crd-td">1k</td><td class="crd-td">224,2k</td><td class="crd-td">525,7k</td><td class="crd-td">545,4k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
<tr><td class="crd-td"><strong>25</strong></td><td class="crd-td">Sevilla</td><td class="crd-td">Spain</td><td class="crd-td">191,6k</td><td class="crd-td">293,8k</td><td class="crd-td">511k</td><td class="crd-td">530,1k (1914)</td><td class="crd-td">Eurostat Metro</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Leading 25 urban settlement records by peak population across Southern and East-Central Europe (1750-1914).</figcaption>
</figure>

# Sources

::: {#refs}
:::
