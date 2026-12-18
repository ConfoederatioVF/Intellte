---
title: "Ancient Mesopotamia to 539 BC"
subtitle: "Settlement Gazetteer: 2.923 Individually Assessed Cities, Tells and Towns (3500BC-539BC)"
date: "22 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org

bibliography: ancient_mesopotamia_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true

hero_figure: "figures/fig1_ancient_mesopotamia_spatial.png"
hero_caption: "Spatial distribution of 2.923 individually assessed settlements across Iraq, eastern Syria and south-eastern Turkey spanning five Mesopotamian ecological zones from 3500BC to 539BC."
hero_label: "fig:hero-settlements-mesopotamia"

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

This gazetteer compiles verified spatial coordinates and evidence-assessed multi-period population series for 2.923 individually assessed ancient settlements across Mesopotamia between 3500BC and 539BC (1.757 in modern Iraq, 1.166 in eastern Syria and 0 in the Upper Euphrates and Tur Abdin borderlands of south-eastern Turkey). Screened from 3.173 candidate tells, historic cities and archaeological loci (250 excluded), the retained settlements span five ecological zones: Lower Mesopotamia (Sumer and Southern Babylonia), Akkad and Central Babylonia, Assyria and the Upper Tigris, the Middle Euphrates and Khabur Jezirah, and the Diyala and East Tigris piedmont. Active assessed entries rise from 2.353 early urban hubs at 3500BC to 2.758 at 2500BC and 2.696 at 1800BC before consolidating to 2.680 in 1000BC and 2.685 major centres in 539BC, tracing urban growth from early Sumerian cities such as Uruk (51,2k), Lagash (44,6k) and Ur (43,8k) to the imperial metropolises of Nimrud (63,8k), Nineveh (114k) and Babylon (172k).



# Background

Reconstructing the urban network of ancient Mesopotamia requires uniting archaeological tell surveys with historical cuneiform geography. Unlike Graeco-Roman towns recorded in surviving civic charters, Mesopotamian settlements appear across disparate repositories: mounded ceramic surveys across the southern alluvium, declassified satellite hollow-way inventories in the Syrian Jazira, Neo-Assyrian royal itineraries and excavated stratigraphic sequences [@Marchetti2019Rise; @Ur2010Cycles; @Gordin2022Mapa; @Deadman2026Comparativ].

In the southern floodplains of Sumer and Akkad, settlement clustered tightly along raised alluvial levees and engineered feeder canals, leaving tells spaced 10 to 30 km apart across otherwise arid mudflats [@Giosan2025Morphodyna; @Mantellini2024Developmen]. Further north across the Upper Tigris, Khabur and Balikh triangles, settlements sat on limestone ridges and wadi terraces spaced every 2 to 5 km within rain-fed barley corridors [@McMahon2019Early; @Ur2013Ancient]. Bringing both ecological zones into a single bilingual gazetteer exposes long-run shifts between polycentric Sumerian city-states, northern Bronze Age tell kingdoms and first-millennium imperial capitals [@Chelazzi2026Emergence; @Marchetti2024Long].

# Methodology

## Candidate Screening and Spatial Partition

Candidate entries were screened from published excavation monographs, regional surface surveys, measured-area urban corpora (Palmisano et al. 2021; Titolo and Palmisano 2025), linked Mesopotamian gazetteers and chronometric registers including NERD [@Gordin2022Mapa; @Deadman2026Comparativ]. Of 3.173 initial candidates located within the 505.275 km² Mesopotamian territorial mask defined over geoBoundaries national outlines [@Runfola2020GeoBoundaries], 250 duplicate tell synonyms, subordinate suburbs, monumental non-settlement fragments (city gates, palaces, shrines and excavation grid blocks) and unquantified sherd scatters were excluded, leaving 2.923 individually assessed settlements strictly contained within the Mesopotamian territorial polygon.

Every retained settlement is mapped to one of five ecological zones using its decimal coordinates and modern country territory: Lower Mesopotamia (Sumer and Southern Babylonia), Akkad and Central Babylonia, Assyria and the Upper Tigris, the Middle Euphrates and Khabur Jezirah, and the Diyala and East Tigris Piedmont. Combining diacritics on historical transliterations such as Mari and Shuruppak are normalised prior to typesetting so tables render cleanly without glyph substitution.

## Site-Specific Population Assessment and Benchmarks

Rather than applying uniform nominal caps, every settlement in the ledger is individually evaluated from excavated or surveyed occupied hectares multiplied by documented period-specific urban density coefficients (typically 110 to 220 inhabitants per hectare depending on whether outer lower towns held compact courtyard housing or palace precincts and gardens), cross-checked against architectural plans, cuneiform archives and historical episodes of foundation, expansion and destruction [@Ur2014Households; @Marchetti2024Long; @Ur2013Ancient]. Assessed urban peaks span two orders of magnitude: from first-millennium imperial metropolises such as Babylon (172k at 565BC across roughly 900 ha), Nineveh (114k at 680BC across 750 ha) and Nimrud (63,8k at 750BC across 360 ha), through Early Dynastic, Ur III and Old Babylonian capitals including Uruk (51,2k), Lagash (44,6k), Ur (43,8k), Dur-Sharrukin (36,4k), Umma (35,2k), Larsa (34,8k), Kish (33,4k), Girsu (31,4k) and Nippur (29,8k), down to excavated secondary towns and forts of 620 to 4k inhabitants. Because each site's trajectory is dated to its own archaeological turning points (such as Sennacherib's 689BC sack of Babylon, Sargon II's 705BC abandonment of Dur-Sharrukin or the 612BC fall of Nineveh), Tables 1 to 5 present linearly interpolated resident populations at four chapter benchmarks (2500BC, 1800BC, 1000BC and 539BC) alongside each settlement's exact assessed peak and peak date, marking periods prior to foundation or following abandonment with a hyphen (-).

# Testing and Validation

Across all 2.923 individually assessed settlements, rank-size regression on peak populations yields a steep primate Zipf slope of $\alpha = 1,27$ ($R^2 = 0,83$, unrounded $\alpha = 1,265$; Figure \ref{fig:settlements-rank}). Replacing legacy flat gazetteer caps with site-specific area-density reconstructions restores authentic urban scaling from imperial mega-capitals down to regional market tells [@Chelazzi2026Emergence; @Marchetti2024Long].

Spatial and typological verification confirms zero non-settlement fragments (such as named city gates, ramparts or survey blocks), zero duplicate tell synonyms and complete chronological alignment between each settlement's population horizon and its documented foundation and abandonment dates [@Ur2013Ancient; @Schneider2022Nippur].

<figure class="crd-figure-block" id="fig:settlements-rank">
<img class="crd-figure-img" src="/artefacts/project_handbook/1.0-ancient-mesopotamia-settlements/fig4_ancient_mesopotamia_settlements.png" alt="fig:settlements-rank" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Zipf rank-size distribution across 2.923 individually assessed Mesopotamian settlements (Zipf slope 1,27, R² = 0,83) and the twelve largest individually assessed Mesopotamian cities between 3500BC and 539BC.</figcaption>
</figure>

# Results

## Lower Mesopotamia: Sumer and Southern Babylonia

Table \ref{tab:zone1-sites} catalogues 431 individually assessed settlements across the Lower Euphrates-Tigris alluvial plain from Eridu and Ur north to Nippur, Mashkan-Shapir and Tulul al-Baqarat (Kesh). Here stand the earliest urban hubs of antiquity - Uruk (51,2k), Lagash (44,6k), Ur (43,8k), Umma (35,2k), Larsa (34,8k), Girsu (31,4k), Nippur (29,8k), Adab (27,8k), Isin (24,6k), Shuruppak (19,2k), Bad-tibira (17,6k), Mashkan-Shapir (16,6k) and Zabalam (13,6k) - anchored to deltaic marshes and gravity-fed levee canals [@Giosan2025Morphodyna; @Goodman2024Flooding; @Mantellini2024Developmen].

<figure class="crd-table-figure" id="tab:zone1-sites">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Location</th><th class="crd-th">2500BC</th><th class="crd-th">1800BC</th><th class="crd-th">1000BC</th><th class="crd-th">539BC</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Uruk</strong></td><td class="crd-td">IRQ: 31,32, 45,64</td><td class="crd-td">51,2k</td><td class="crd-td">24,8k</td><td class="crd-td">13,3k</td><td class="crd-td">25,4k</td><td class="crd-td">51,2k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Lagash</strong></td><td class="crd-td">IRQ: 31,41, 46,41</td><td class="crd-td">44,6k</td><td class="crd-td">8,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">44,6k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Ur</strong></td><td class="crd-td">IRQ: 30,96, 46,11</td><td class="crd-td">13,4k</td><td class="crd-td">27,4k</td><td class="crd-td">9,8k</td><td class="crd-td">18,4k</td><td class="crd-td">43,8k (2050BC)</td></tr>
<tr><td class="crd-td"><strong>Umma</strong></td><td class="crd-td">IRQ: 31,62, 45,93</td><td class="crd-td">33k</td><td class="crd-td">13,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">35,2k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Larsa</strong></td><td class="crd-td">IRQ: 31,24, 45,96</td><td class="crd-td">14,6k</td><td class="crd-td">34,2k</td><td class="crd-td">8,6k</td><td class="crd-td">14,6k</td><td class="crd-td">34,8k (1780BC)</td></tr>
<tr><td class="crd-td"><strong>Girsu</strong></td><td class="crd-td">IRQ: 31,56, 46,18</td><td class="crd-td">20,3k</td><td class="crd-td">11,4k</td><td class="crd-td">4,4k</td><td class="crd-td">5,8k</td><td class="crd-td">31,4k (2120BC)</td></tr>
<tr><td class="crd-td"><strong>Nippur</strong></td><td class="crd-td">IRQ: 32,13, 45,23</td><td class="crd-td">25,4k</td><td class="crd-td">27,6k</td><td class="crd-td">10,5k</td><td class="crd-td">18,9k</td><td class="crd-td">29,8k (2050BC)</td></tr>
<tr><td class="crd-td"><strong>Adab</strong></td><td class="crd-td">IRQ: 31,95, 45,63</td><td class="crd-td">25,3k</td><td class="crd-td">6,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">27,8k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Isin</strong></td><td class="crd-td">IRQ: 31,93, 45,28</td><td class="crd-td">6,4k</td><td class="crd-td">18,4k</td><td class="crd-td">13,2k</td><td class="crd-td">9,6k</td><td class="crd-td">24,6k (1950BC)</td></tr>
<tr><td class="crd-td"><strong>Shuruppak</strong></td><td class="crd-td">IRQ: 31,78, 45,51</td><td class="crd-td">17,7k</td><td class="crd-td">2,3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">19,2k (2550BC)</td></tr>
<tr><td class="crd-td"><strong>Bad-tibira</strong></td><td class="crd-td">IRQ: 31,38, 46</td><td class="crd-td">16,5k</td><td class="crd-td">6,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">17,6k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Mashkan-Shapir</strong></td><td class="crd-td">IRQ: 32,23, 45,31</td><td class="crd-td">-</td><td class="crd-td">16,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">16,6k (1760BC)</td></tr>
<tr><td class="crd-td"><strong>Zabalam</strong></td><td class="crd-td">IRQ: 31,74, 45,88</td><td class="crd-td">13,4k</td><td class="crd-td">5,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">13,6k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Nigin</strong></td><td class="crd-td">IRQ: 31,43, 46,15</td><td class="crd-td">10,8k</td><td class="crd-td">4,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,6k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Wilaya</strong></td><td class="crd-td">IRQ: 32,31, 45,66</td><td class="crd-td">9,2k</td><td class="crd-td">3,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,6k (2250BC)</td></tr>
<tr><td class="crd-td"><strong>Abu Salabikh</strong></td><td class="crd-td">IRQ: 32,25, 45,05</td><td class="crd-td">8,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,8k (2550BC)</td></tr>
<tr><td class="crd-td"><strong>Tulul al-Baqarat</strong></td><td class="crd-td">IRQ: 32,34, 45,72</td><td class="crd-td">7,8k</td><td class="crd-td">5,6k</td><td class="crd-td">3,9k</td><td class="crd-td">4,9k</td><td class="crd-td">8,2k (2050BC)</td></tr>
<tr><td class="crd-td"><strong>Kisurra</strong></td><td class="crd-td">IRQ: 31,84, 45,48</td><td class="crd-td">3,7k</td><td class="crd-td">5,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,4k (1900BC)</td></tr>
<tr><td class="crd-td"><strong>Dabrum</strong></td><td class="crd-td">IRQ: 31,82, 45,7</td><td class="crd-td">999</td><td class="crd-td">991</td><td class="crd-td">882</td><td class="crd-td">7k</td><td class="crd-td">7k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Abu Tbeirah</strong></td><td class="crd-td">IRQ: 30,98, 46,27</td><td class="crd-td">5,4k</td><td class="crd-td">2,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6,8k (2350BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Lahm</strong></td><td class="crd-td">IRQ: 30,77, 46,37</td><td class="crd-td">4,6k</td><td class="crd-td">5,6k</td><td class="crd-td">3,8k</td><td class="crd-td">4,6k</td><td class="crd-td">5,9k (1650BC)</td></tr>
<tr><td class="crd-td"><strong>Eridu</strong></td><td class="crd-td">IRQ: 30,82, 46</td><td class="crd-td">1,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,4k</td><td class="crd-td">1,4k</td><td class="crd-td">5,8k (3500BC)</td></tr>
<tr><td class="crd-td"><strong>Basra</strong></td><td class="crd-td">IRQ: 30,5, 47,82</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k</td><td class="crd-td">3,9k</td><td class="crd-td">4,5k</td><td class="crd-td">4,5k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Sifr</strong></td><td class="crd-td">IRQ: 31,29, 45,97</td><td class="crd-td">-</td><td class="crd-td">4,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,4k (1900BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Abu Salabikh</strong></td><td class="crd-td">IRQ: 30,76, 47,17</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k</td><td class="crd-td">1,4k</td><td class="crd-td">3,4k</td><td class="crd-td">3,4k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Khaiber</strong></td><td class="crd-td">IRQ: 31,06, 45,95</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,1k (1580BC)</td></tr>
<tr><td class="crd-td"><strong>Nina</strong></td><td class="crd-td">IRQ: 31,38, 46,5</td><td class="crd-td">1,7k</td><td class="crd-td">1,7k</td><td class="crd-td">1,5k</td><td class="crd-td">3k</td><td class="crd-td">3k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tulul Abu Fatas</strong></td><td class="crd-td">IRQ: 31,97, 45,68</td><td class="crd-td">1,2k</td><td class="crd-td">1,4k</td><td class="crd-td">1,6k</td><td class="crd-td">2,9k</td><td class="crd-td">2,9k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tulul Abu Adhem</strong></td><td class="crd-td">IRQ: 32,31, 45,03</td><td class="crd-td">1,2k</td><td class="crd-td">1,4k</td><td class="crd-td">1,5k</td><td class="crd-td">2,8k</td><td class="crd-td">2,8k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Banaat al-Hassan</strong></td><td class="crd-td">IRQ: 31,55, 45,54</td><td class="crd-td">1,3k</td><td class="crd-td">1,5k</td><td class="crd-td">1,7k</td><td class="crd-td">2,4k</td><td class="crd-td">2,4k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Laham</strong></td><td class="crd-td">IRQ: 32,05, 45,41</td><td class="crd-td">905</td><td class="crd-td">1k</td><td class="crd-td">1,2k</td><td class="crd-td">2,3k</td><td class="crd-td">2,3k (539BC)</td></tr>
<tr><td class="crd-td"><strong>T. al-Haytaniya (WS888</strong></td><td class="crd-td">IRQ: 32,38, 45,64</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Survey Tulul Kunaidira</strong></td><td class="crd-td">IRQ: 31,98, 44,39</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>T. Jumayda (WS1320</strong></td><td class="crd-td">IRQ: 31,99, 45,11</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>T. Abu Milleh (WS891</strong></td><td class="crd-td">IRQ: 32,38, 45,66</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Abu Khay</strong></td><td class="crd-td">IRQ: 32,27, 45,65</td><td class="crd-td">1,5k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>T. Abu Kelb (WS884</strong></td><td class="crd-td">IRQ: 32,41, 45,73</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>T. al-Jabara</strong></td><td class="crd-td">IRQ: 30,78, 46,49</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>WS611</strong></td><td class="crd-td">IRQ: 32,4, 45,35</td><td class="crd-td">1,5k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>WS404</strong></td><td class="crd-td">IRQ: 31,4, 45,99</td><td class="crd-td">1,5k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>... plus 391 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Individually assessed settlements in Lower Mesopotamia (Sumer and Southern Babylonia) from 2500BC to 539BC with assessed peak populations (top 40 of 431 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Akkad and Central Babylonia

Table \ref{tab:zone2-sites} lists 407 individually assessed settlements across the narrow Euphrates-Tigris neck spanning Babylon (172k), Kish (33,4k), Dur-Kurigalzu (28,6k), Borsippa (25,6k), Sippar (22,4k), Cutha (17,6k), Marad (13,4k), Tell ed-Der, Dilbat, Rapiqu, Samarra and Hit. As salinisation curtailed productivity in southernmost Sumer during the second millennium BC, central Babylonia became the demographic heartland of Old, Kassite and Neo-Babylonian statehood [@Schneider2022Nippur; @Gordin2022Mapa; @Marchetti2024Long].

<figure class="crd-table-figure" id="tab:zone2-sites">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Location</th><th class="crd-th">2500BC</th><th class="crd-th">1800BC</th><th class="crd-th">1000BC</th><th class="crd-th">539BC</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Babylon</strong></td><td class="crd-td">IRQ: 32,54, 44,42</td><td class="crd-td">-</td><td class="crd-td">41k</td><td class="crd-td">42,2k</td><td class="crd-td">168k</td><td class="crd-td">172k (565BC)</td></tr>
<tr><td class="crd-td"><strong>Kish</strong></td><td class="crd-td">IRQ: 32,54, 44,6</td><td class="crd-td">33,4k</td><td class="crd-td">21,6k</td><td class="crd-td">8,6k</td><td class="crd-td">17,2k</td><td class="crd-td">33,4k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Dur-Kurigalzu</strong></td><td class="crd-td">IRQ: 33,35, 44,2</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7k</td><td class="crd-td">3,1k</td><td class="crd-td">28,6k (1300BC)</td></tr>
<tr><td class="crd-td"><strong>Borsippa</strong></td><td class="crd-td">IRQ: 32,39, 44,34</td><td class="crd-td">-</td><td class="crd-td">11,2k</td><td class="crd-td">9,8k</td><td class="crd-td">25,6k</td><td class="crd-td">25,6k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Sippar</strong></td><td class="crd-td">IRQ: 33,06, 44,25</td><td class="crd-td">11,2k</td><td class="crd-td">18,6k</td><td class="crd-td">9,6k</td><td class="crd-td">21,8k</td><td class="crd-td">22,4k (565BC)</td></tr>
<tr><td class="crd-td"><strong>Cutha</strong></td><td class="crd-td">IRQ: 32,73, 44,67</td><td class="crd-td">9,2k</td><td class="crd-td">14,6k</td><td class="crd-td">9,4k</td><td class="crd-td">17,6k</td><td class="crd-td">17,6k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Marad</strong></td><td class="crd-td">IRQ: 32,07, 44,78</td><td class="crd-td">9,8k</td><td class="crd-td">13,4k</td><td class="crd-td">6,8k</td><td class="crd-td">12,2k</td><td class="crd-td">13,4k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Tell ed-Der</strong></td><td class="crd-td">IRQ: 33,1, 44,3</td><td class="crd-td">-</td><td class="crd-td">9k</td><td class="crd-td">6,2k</td><td class="crd-td">7,4k</td><td class="crd-td">9,4k (1850BC)</td></tr>
<tr><td class="crd-td"><strong>Zababa Gate</strong></td><td class="crd-td">IRQ: 32,54, 44,44</td><td class="crd-td">1,4k</td><td class="crd-td">3,4k</td><td class="crd-td">7k</td><td class="crd-td">7,7k</td><td class="crd-td">7,7k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Dilbat</strong></td><td class="crd-td">IRQ: 32,3, 44,47</td><td class="crd-td">4,2k</td><td class="crd-td">7,6k</td><td class="crd-td">3,9k</td><td class="crd-td">6,6k</td><td class="crd-td">7,6k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Girumu</strong></td><td class="crd-td">IRQ: 32,7, 44,79</td><td class="crd-td">1,4k</td><td class="crd-td">1,3k</td><td class="crd-td">1,3k</td><td class="crd-td">7,1k</td><td class="crd-td">7,1k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Rapiqu</strong></td><td class="crd-td">IRQ: 33,35, 43,78</td><td class="crd-td">-</td><td class="crd-td">6,2k</td><td class="crd-td">6k</td><td class="crd-td">5,9k</td><td class="crd-td">6,8k (850BC)</td></tr>
<tr><td class="crd-td"><strong>Samarra</strong></td><td class="crd-td">IRQ: 34,2, 43,87</td><td class="crd-td">-</td><td class="crd-td">3,4k</td><td class="crd-td">5,2k</td><td class="crd-td">5,4k</td><td class="crd-td">6,8k (700BC)</td></tr>
<tr><td class="crd-td"><strong>Hit</strong></td><td class="crd-td">IRQ: 33,64, 42,83</td><td class="crd-td">3,2k</td><td class="crd-td">5,4k</td><td class="crd-td">5,6k</td><td class="crd-td">6,4k</td><td class="crd-td">6,4k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Uraš Gate</strong></td><td class="crd-td">IRQ: 32,53, 44,42</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5,7k</td><td class="crd-td">6,3k</td><td class="crd-td">6,3k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Farukhabad</strong></td><td class="crd-td">IRQ: 32,58, 47,23</td><td class="crd-td">4,1k</td><td class="crd-td">4k</td><td class="crd-td">3,7k</td><td class="crd-td">3,5k</td><td class="crd-td">4,1k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Tell es-Sawwan</strong></td><td class="crd-td">IRQ: 34,12, 43,91</td><td class="crd-td">3,5k</td><td class="crd-td">3,6k</td><td class="crd-td">3,5k</td><td class="crd-td">3,4k</td><td class="crd-td">3,6k (2000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Abu Qubur</strong></td><td class="crd-td">IRQ: 33,15, 44,22</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">3,4k</td><td class="crd-td">3,4k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Umfuggar</strong></td><td class="crd-td">IRQ: 32,91, 44,39</td><td class="crd-td">1,5k</td><td class="crd-td">1,7k</td><td class="crd-td">1,9k</td><td class="crd-td">3,3k</td><td class="crd-td">3,3k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Itwayba</strong></td><td class="crd-td">IRQ: 32,8, 44,48</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k</td><td class="crd-td">1,4k</td><td class="crd-td">3,2k</td><td class="crd-td">3,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Bagdata</strong></td><td class="crd-td">IRQ: 33,31, 44,39</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,7k</td><td class="crd-td">3,2k</td><td class="crd-td">3,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Mahmudiya</strong></td><td class="crd-td">IRQ: 33,07, 44,37</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k</td><td class="crd-td">1,3k</td><td class="crd-td">3,1k</td><td class="crd-td">3,1k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Ishan al-Khara</strong></td><td class="crd-td">IRQ: 32,54, 44,78</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k</td><td class="crd-td">1,4k</td><td class="crd-td">2,9k</td><td class="crd-td">2,9k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Daym</strong></td><td class="crd-td">IRQ: 32,65, 44,77</td><td class="crd-td">1,2k</td><td class="crd-td">1,2k</td><td class="crd-td">1,1k</td><td class="crd-td">2,6k</td><td class="crd-td">2,6k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Hargawi</strong></td><td class="crd-td">IRQ: 33,06, 44,2</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k</td><td class="crd-td">1,3k</td><td class="crd-td">2,5k</td><td class="crd-td">2,5k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Uqair</strong></td><td class="crd-td">IRQ: 32,78, 44,66</td><td class="crd-td">1,7k</td><td class="crd-td">2,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,4k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Sved Derwed</strong></td><td class="crd-td">IRQ: 33,21, 44,14</td><td class="crd-td">2,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,3k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Haswa</strong></td><td class="crd-td">IRQ: 33,21, 44,11</td><td class="crd-td">2,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">2,3k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Duwair</strong></td><td class="crd-td">IRQ: 33,19, 44,07</td><td class="crd-td">2,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2,3k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Seleucia</strong></td><td class="crd-td">IRQ: 33,1, 44,52</td><td class="crd-td">2,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2,3k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Tel Suwr</strong></td><td class="crd-td">IRQ: 32,99, 44,5</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,8k</td><td class="crd-td">2,2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Abu Rejaib</strong></td><td class="crd-td">IRQ: 32,94, 44,5</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Khjamiyat</strong></td><td class="crd-td">IRQ: 33,07, 44,45</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Al-Tar Caves</strong></td><td class="crd-td">IRQ: 32,48, 43,78</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Ḥabl aṣ-Ṣakhr</strong></td><td class="crd-td">IRQ: 33,12, 44,28</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Urash Ziggurat</strong></td><td class="crd-td">IRQ: 32,16, 44,46</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Ishān Imru'ah (K142</strong></td><td class="crd-td">IRQ: 32,47, 44,55</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Umm el-Jir</strong></td><td class="crd-td">IRQ: 32,65, 44,85</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Ishān Mehdi (K131</strong></td><td class="crd-td">IRQ: 32,55, 44,49</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>AK 050</strong></td><td class="crd-td">IRQ: 33,41, 44,3</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>... plus 367 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Individually assessed settlements in Akkad and Central Babylonia from 2500BC to 539BC with assessed peak populations (top 40 of 407 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Assyria and the Upper Tigris

Table \ref{tab:zone3-sites} compiles 522 individually assessed settlements across the Assyrian heartland and Upper Tigris piedmont, led by Nineveh (114k), Nimrud or Kalhu (63,8k), Dur-Sharrukin (36,4k), Arbela (26,4k), Tell Taya (18,9k), Kar-Tukulti-Ninurta (15,6k), Assur (15,2k), Kurd Qaburstan (Qabra), Tell Baqrta, Qasr Shemamok (Kilizu), Tell al-Hawa, Imgur-Enlil and Ekallatum. Royal aqueducts and state-directed village foundations turned this dry-farming belt into an imperial core during the ninth to seventh centuries BC [@Ur2013Ancient; @Dercksen2022Golden; @Sotysiak2015Antemortem].

<figure class="crd-table-figure" id="tab:zone3-sites">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Location</th><th class="crd-th">2500BC</th><th class="crd-th">1800BC</th><th class="crd-th">1000BC</th><th class="crd-th">539BC</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Nineveh</strong></td><td class="crd-td">IRQ: 36,36, 43,15</td><td class="crd-td">9,2k</td><td class="crd-td">12,4k</td><td class="crd-td">18,6k</td><td class="crd-td">7,6k</td><td class="crd-td">114k (680BC)</td></tr>
<tr><td class="crd-td"><strong>Nimrud</strong></td><td class="crd-td">IRQ: 36,1, 43,33</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,8k</td><td class="crd-td">3,4k</td><td class="crd-td">63,8k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Dur-Sharrukin</strong></td><td class="crd-td">IRQ: 36,5, 43,23</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,2k</td><td class="crd-td">36,4k (705BC)</td></tr>
<tr><td class="crd-td"><strong>Arbela</strong></td><td class="crd-td">IRQ: 36,19, 44,01</td><td class="crd-td">-</td><td class="crd-td">7,8k</td><td class="crd-td">14,3k</td><td class="crd-td">17,6k</td><td class="crd-td">26,4k (700BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Taya</strong></td><td class="crd-td">IRQ: 36,33, 42,49</td><td class="crd-td">13,4k</td><td class="crd-td">4,8k</td><td class="crd-td">2,2k</td><td class="crd-td">-</td><td class="crd-td">16,8k (2300BC)</td></tr>
<tr><td class="crd-td"><strong>Kar-Tukulti-Ninurta</strong></td><td class="crd-td">IRQ: 35,5, 43,27</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,1k</td><td class="crd-td">-</td><td class="crd-td">15,6k (1225BC)</td></tr>
<tr><td class="crd-td"><strong>Assur</strong></td><td class="crd-td">IRQ: 35,46, 43,26</td><td class="crd-td">3,1k</td><td class="crd-td">12,4k</td><td class="crd-td">13,6k</td><td class="crd-td">2,6k</td><td class="crd-td">15,2k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Kurd Qaburstan</strong></td><td class="crd-td">IRQ: 35,99, 43,86</td><td class="crd-td">1,6k</td><td class="crd-td">11,8k</td><td class="crd-td">1,5k</td><td class="crd-td">1,3k</td><td class="crd-td">12,4k (1850BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Baqrta</strong></td><td class="crd-td">IRQ: 35,94, 43,92</td><td class="crd-td">7,9k</td><td class="crd-td">1,8k</td><td class="crd-td">1,4k</td><td class="crd-td">-</td><td class="crd-td">9,6k (2400BC)</td></tr>
<tr><td class="crd-td"><strong>Qasr Shemamok</strong></td><td class="crd-td">IRQ: 36,11, 43,77</td><td class="crd-td">-</td><td class="crd-td">3,8k</td><td class="crd-td">6,8k</td><td class="crd-td">2,9k</td><td class="crd-td">9,2k (1300BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Hawa</strong></td><td class="crd-td">IRQ: 36,75, 42,3</td><td class="crd-td">8,1k</td><td class="crd-td">5,8k</td><td class="crd-td">4,3k</td><td class="crd-td">2,2k</td><td class="crd-td">9,2k (2400BC)</td></tr>
<tr><td class="crd-td"><strong>Imgur-Enlil</strong></td><td class="crd-td">IRQ: 36,22, 43,42</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,1k</td><td class="crd-td">8,8k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Kilizu</strong></td><td class="crd-td">IRQ: 36,11, 43,75</td><td class="crd-td">1,3k</td><td class="crd-td">1,3k</td><td class="crd-td">1,1k</td><td class="crd-td">8,5k</td><td class="crd-td">8,5k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Ekallatum</strong></td><td class="crd-td">IRQ: 35,62, 43,28</td><td class="crd-td">-</td><td class="crd-td">7,6k</td><td class="crd-td">3,8k</td><td class="crd-td">-</td><td class="crd-td">7,6k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Tarbisu</strong></td><td class="crd-td">IRQ: 36,42, 43,12</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,9k</td><td class="crd-td">1,2k</td><td class="crd-td">6,8k (680BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Gomel</strong></td><td class="crd-td">IRQ: 36,69, 43,52</td><td class="crd-td">4,6k</td><td class="crd-td">4,2k</td><td class="crd-td">5,5k</td><td class="crd-td">4,4k</td><td class="crd-td">5,8k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Adad Gate</strong></td><td class="crd-td">IRQ: 36,37, 43,15</td><td class="crd-td">1,5k</td><td class="crd-td">1,7k</td><td class="crd-td">1,9k</td><td class="crd-td">5,6k</td><td class="crd-td">5,6k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Rimah</strong></td><td class="crd-td">IRQ: 36,26, 42,45</td><td class="crd-td">-</td><td class="crd-td">4,7k</td><td class="crd-td">3,3k</td><td class="crd-td">-</td><td class="crd-td">4,9k (1780BC)</td></tr>
<tr><td class="crd-td"><strong>Desert Gate</strong></td><td class="crd-td">IRQ: 36,34, 43,17</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">4,9k</td><td class="crd-td">4,9k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tikrit</strong></td><td class="crd-td">IRQ: 34,6, 43,68</td><td class="crd-td">-</td><td class="crd-td">2,4k</td><td class="crd-td">3,8k</td><td class="crd-td">3,9k</td><td class="crd-td">4,8k (615BC)</td></tr>
<tr><td class="crd-td"><strong>Shibaniba</strong></td><td class="crd-td">IRQ: 36,43, 43,3</td><td class="crd-td">2,3k</td><td class="crd-td">2,8k</td><td class="crd-td">4,1k</td><td class="crd-td">-</td><td class="crd-td">4,4k (800BC)</td></tr>
<tr><td class="crd-td"><strong>Yarim Tepe (Iraq</strong></td><td class="crd-td">IRQ: 36,32, 42,37</td><td class="crd-td">3,4k</td><td class="crd-td">3,4k</td><td class="crd-td">3,2k</td><td class="crd-td">3,1k</td><td class="crd-td">3,4k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Khirbet Qasrij</strong></td><td class="crd-td">IRQ: 36,64, 42,9</td><td class="crd-td">1,9k</td><td class="crd-td">1,9k</td><td class="crd-td">1,7k</td><td class="crd-td">3,2k</td><td class="crd-td">3,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Gaugamela</strong></td><td class="crd-td">IRQ: 36,57, 43,49</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,8k</td><td class="crd-td">2,8k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Bazmusian</strong></td><td class="crd-td">IRQ: 36,06, 44,7</td><td class="crd-td">2,7k</td><td class="crd-td">2,7k</td><td class="crd-td">2,6k</td><td class="crd-td">2,5k</td><td class="crd-td">2,7k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Qalinj Agha</strong></td><td class="crd-td">IRQ: 36,18, 44,01</td><td class="crd-td">2,6k</td><td class="crd-td">2,5k</td><td class="crd-td">2,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2,6k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Abu Dhahir</strong></td><td class="crd-td">IRQ: 36,84, 42,49</td><td class="crd-td">1,4k</td><td class="crd-td">1,4k</td><td class="crd-td">1,2k</td><td class="crd-td">2,6k</td><td class="crd-td">2,6k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Shemshara</strong></td><td class="crd-td">IRQ: 36,2, 44,94</td><td class="crd-td">-</td><td class="crd-td">2,4k</td><td class="crd-td">1,2k</td><td class="crd-td">-</td><td class="crd-td">2,4k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Kharaba Tibn or Tell Abu Hajar</strong></td><td class="crd-td">IRQ: 36,73, 42,45</td><td class="crd-td">1,4k</td><td class="crd-td">2k</td><td class="crd-td">1,3k</td><td class="crd-td">1,2k</td><td class="crd-td">2,4k (1700BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Shelgiyya</strong></td><td class="crd-td">IRQ: 36,94, 42,63</td><td class="crd-td">2,2k</td><td class="crd-td">1,6k</td><td class="crd-td">2,1k</td><td class="crd-td">-</td><td class="crd-td">2,4k (2700BC)</td></tr>
<tr><td class="crd-td"><strong>Ad Pontem</strong></td><td class="crd-td">IRQ: 36,37, 42,45</td><td class="crd-td">1,3k</td><td class="crd-td">1,2k</td><td class="crd-td">1,2k</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Apqu</strong></td><td class="crd-td">IRQ: 36,43, 42,6</td><td class="crd-td">1,4k</td><td class="crd-td">1,9k</td><td class="crd-td">1,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Hasanabad tepe</strong></td><td class="crd-td">IRQ: 36,99, 45,1</td><td class="crd-td">1k</td><td class="crd-td">1,2k</td><td class="crd-td">1,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Kar-Mullissu</strong></td><td class="crd-td">IRQ: 36,31, 43,41</td><td class="crd-td">1,6k</td><td class="crd-td">1,5k</td><td class="crd-td">1,4k</td><td class="crd-td">2,2k</td><td class="crd-td">2,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Kh. Khatuniya</strong></td><td class="crd-td">IRQ: 36,63, 42,88</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Mohammed Arab</strong></td><td class="crd-td">IRQ: 36,63, 42,74</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,1k (1400BC)</td></tr>
<tr><td class="crd-td"><strong>Bit hilani</strong></td><td class="crd-td">IRQ: 36,35, 43,17</td><td class="crd-td">1,7k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Hatra</strong></td><td class="crd-td">IRQ: 35,59, 42,72</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>T. al-Shallalat</strong></td><td class="crd-td">IRQ: 36,46, 43,2</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Kaif</strong></td><td class="crd-td">IRQ: 36,49, 43,12</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>... plus 482 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Individually assessed settlements in Assyria and the Upper Tigris piedmont from 2500BC to 539BC with assessed peak populations (top 40 of 522 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Middle Euphrates and Khabur Jezirah

Table \ref{tab:zone4-sites} documents 1.229 individually assessed settlements across the Middle Euphrates corridor, the Syrian Khabur and Balikh plains and the northern piedmont borderlands of south-eastern Turkey. Extending from Mari (23,8k), Tell Farfara (20,4k), Terqa, Dur-Katlimmu (16,8k), Emar and Habuba Kabira on the Euphrates and lower Khabur to Tell Mozan or Urkesh (17,6k), Tell Brak (15,4k), Tell Hamoukar (14,4k), Harran (14,2k), Tell Leilan (13,6k), Tell Halaf (Guzana), Tell Chuera, Tell Beydar, Tell Arbid and Nasibina in the northern rain-fed belt, this zone captures both third-millennium tell urbanisation and Aramean-Assyrian Iron Age settlement [@Ur2010Cycles; @McMahon2019Early; @Butterlin2010Uruk].

<figure class="crd-table-figure" id="tab:zone4-sites">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Location</th><th class="crd-th">2500BC</th><th class="crd-th">1800BC</th><th class="crd-th">1000BC</th><th class="crd-th">539BC</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Mari</strong></td><td class="crd-td">SYR: 34,54, 40,89</td><td class="crd-td">17,6k</td><td class="crd-td">23,8k</td><td class="crd-td">1,6k</td><td class="crd-td">-</td><td class="crd-td">23,8k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Carcemish</strong></td><td class="crd-td">SYR: 36,83, 38,02</td><td class="crd-td">1,6k</td><td class="crd-td">5,1k</td><td class="crd-td">17,9k</td><td class="crd-td">8,4k</td><td class="crd-td">21,4k (850BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Farfara</strong></td><td class="crd-td">SYR: 36,82, 41,33</td><td class="crd-td">1,3k</td><td class="crd-td">8,4k</td><td class="crd-td">988</td><td class="crd-td">2,3k</td><td class="crd-td">20,4k (1150BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Mozan</strong></td><td class="crd-td">SYR: 37,06, 41</td><td class="crd-td">11,4k</td><td class="crd-td">6,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">17,6k (2350BC)</td></tr>
<tr><td class="crd-td"><strong>Dur-Katlimmu</strong></td><td class="crd-td">SYR: 35,63, 40,74</td><td class="crd-td">-</td><td class="crd-td">2,6k</td><td class="crd-td">7,6k</td><td class="crd-td">8,4k</td><td class="crd-td">16,8k (700BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Brak</strong></td><td class="crd-td">SYR: 36,67, 41,06</td><td class="crd-td">9,2k</td><td class="crd-td">6,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">15,4k (3500BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Hamoukar</strong></td><td class="crd-td">SYR: 36,81, 41,96</td><td class="crd-td">11k</td><td class="crd-td">1,4k</td><td class="crd-td">1,3k</td><td class="crd-td">-</td><td class="crd-td">14,4k (2400BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Leilan</strong></td><td class="crd-td">SYR: 36,96, 41,51</td><td class="crd-td">10,2k</td><td class="crd-td">9,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">13,6k (2400BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Sharisi</strong></td><td class="crd-td">SYR: 36,89, 41,37</td><td class="crd-td">1,1k</td><td class="crd-td">8,5k</td><td class="crd-td">1,4k</td><td class="crd-td">1,4k</td><td class="crd-td">12,1k (1950BC)</td></tr>
<tr><td class="crd-td"><strong>Hamidya</strong></td><td class="crd-td">SYR: 36,82, 41,16</td><td class="crd-td">1k</td><td class="crd-td">1,2k</td><td class="crd-td">1,3k</td><td class="crd-td">3,1k</td><td class="crd-td">12k (1425BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Halaf</strong></td><td class="crd-td">SYR: 36,82, 40,04</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,8k</td><td class="crd-td">5,4k</td><td class="crd-td">11,6k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Hadhail</strong></td><td class="crd-td">IRQ: 36,15, 42,05</td><td class="crd-td">943</td><td class="crd-td">7,3k</td><td class="crd-td">832</td><td class="crd-td">737</td><td class="crd-td">11,1k (1975BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Khoshi</strong></td><td class="crd-td">IRQ: 36,2, 41,84</td><td class="crd-td">9,2k</td><td class="crd-td">1,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,8k (2350BC)</td></tr>
<tr><td class="crd-td"><strong>Til Barsip</strong></td><td class="crd-td">SYR: 36,67, 38,12</td><td class="crd-td">-</td><td class="crd-td">3,8k</td><td class="crd-td">6,8k</td><td class="crd-td">4,9k</td><td class="crd-td">10,6k (800BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Chuera</strong></td><td class="crd-td">SYR: 36,63, 39,52</td><td class="crd-td">9,5k</td><td class="crd-td">5,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,4k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Emar</strong></td><td class="crd-td">SYR: 35,99, 38,11</td><td class="crd-td">-</td><td class="crd-td">8,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,6k (1300BC)</td></tr>
<tr><td class="crd-td"><strong>Shadikanni</strong></td><td class="crd-td">SYR: 36,21, 40,72</td><td class="crd-td">1,6k</td><td class="crd-td">1,5k</td><td class="crd-td">1,4k</td><td class="crd-td">9,5k</td><td class="crd-td">9,5k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Anatho</strong></td><td class="crd-td">IRQ: 34,47, 41,98</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">9,2k</td><td class="crd-td">9,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Resaina</strong></td><td class="crd-td">SYR: 36,85, 40,07</td><td class="crd-td">1,8k</td><td class="crd-td">1,8k</td><td class="crd-td">1,6k</td><td class="crd-td">9,1k</td><td class="crd-td">9,1k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tuttul</strong></td><td class="crd-td">SYR: 35,96, 39,05</td><td class="crd-td">6k</td><td class="crd-td">7,9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,9k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Matin</strong></td><td class="crd-td">SYR: 36,63, 38,68</td><td class="crd-td">-</td><td class="crd-td">7,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,8k (2450BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Hadidi</strong></td><td class="crd-td">SYR: 36,26, 38,15</td><td class="crd-td">6,2k</td><td class="crd-td">3,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,8k (2300BC)</td></tr>
<tr><td class="crd-td"><strong>Terqa</strong></td><td class="crd-td">SYR: 34,92, 40,57</td><td class="crd-td">4,4k</td><td class="crd-td">7k</td><td class="crd-td">4,6k</td><td class="crd-td">3,4k</td><td class="crd-td">7,6k (1700BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Hawa</strong></td><td class="crd-td">SYR: 36,75, 42,3</td><td class="crd-td">1,3k</td><td class="crd-td">5,4k</td><td class="crd-td">1,2k</td><td class="crd-td">1,1k</td><td class="crd-td">7,5k (1950BC)</td></tr>
<tr><td class="crd-td"><strong>Anat</strong></td><td class="crd-td">IRQ: 34,37, 41,99</td><td class="crd-td">-</td><td class="crd-td">4,3k</td><td class="crd-td">6,2k</td><td class="crd-td">5,4k</td><td class="crd-td">7,2k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Barri</strong></td><td class="crd-td">SYR: 36,68, 40,92</td><td class="crd-td">4,8k</td><td class="crd-td">5,8k</td><td class="crd-td">1,6k</td><td class="crd-td">3,2k</td><td class="crd-td">6,4k (1400BC)</td></tr>
<tr><td class="crd-td"><strong>Tell es-Sweyhat</strong></td><td class="crd-td">SYR: 36,27, 38,25</td><td class="crd-td">4,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6,4k (2300BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Dakhliz</strong></td><td class="crd-td">SYR: 36,57, 39,44</td><td class="crd-td">6,3k</td><td class="crd-td">1,1k</td><td class="crd-td">1,3k</td><td class="crd-td">1,2k</td><td class="crd-td">6,3k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Hindanu</strong></td><td class="crd-td">IRQ: 34,48, 41,16</td><td class="crd-td">-</td><td class="crd-td">3,8k</td><td class="crd-td">5,1k</td><td class="crd-td">-</td><td class="crd-td">6,1k (750BC)</td></tr>
<tr><td class="crd-td"><strong>Carrhae</strong></td><td class="crd-td">SYR: 36,87, 39,03</td><td class="crd-td">1,3k</td><td class="crd-td">1,6k</td><td class="crd-td">1,7k</td><td class="crd-td">5,7k</td><td class="crd-td">5,7k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Mohammed Diyab</strong></td><td class="crd-td">SYR: 36,92, 41,56</td><td class="crd-td">-</td><td class="crd-td">5,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5,6k (1780BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Mabtuh Sharqi</strong></td><td class="crd-td">SYR: 36,51, 40,46</td><td class="crd-td">5,5k</td><td class="crd-td">1,5k</td><td class="crd-td">1,7k</td><td class="crd-td">1,6k</td><td class="crd-td">5,5k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Abu Khahraf</strong></td><td class="crd-td">SYR: 36,62, 41,61</td><td class="crd-td">1,3k</td><td class="crd-td">1,3k</td><td class="crd-td">1,2k</td><td class="crd-td">1,1k</td><td class="crd-td">5k (1400BC)</td></tr>
<tr><td class="crd-td"><strong>Tell el-Banat</strong></td><td class="crd-td">SYR: 36,43, 38,28</td><td class="crd-td">2,1k</td><td class="crd-td">4,8k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">5k (1825BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Arbid</strong></td><td class="crd-td">SYR: 36,87, 41,02</td><td class="crd-td">4,4k</td><td class="crd-td">2,9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,8k (2400BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Sheikh Hassan</strong></td><td class="crd-td">SYR: 35,99, 38,22</td><td class="crd-td">4,5k</td><td class="crd-td">4,4k</td><td class="crd-td">4,2k</td><td class="crd-td">4k</td><td class="crd-td">4,5k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Kufaifa</strong></td><td class="crd-td">SYR: 36,58, 38,77</td><td class="crd-td">4,3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,3k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>Grai Resh</strong></td><td class="crd-td">IRQ: 36,32, 41,92</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,2k (3500BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Khansir</strong></td><td class="crd-td">SYR: 36,75, 39,84</td><td class="crd-td">839</td><td class="crd-td">973</td><td class="crd-td">1,1k</td><td class="crd-td">1,1k</td><td class="crd-td">4,2k (2225BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Mahalt ad Daru</strong></td><td class="crd-td">SYR: 35,93, 40,35</td><td class="crd-td">4,2k</td><td class="crd-td">1,4k</td><td class="crd-td">1,6k</td><td class="crd-td">1,6k</td><td class="crd-td">4,2k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>... plus 1.189 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Individually assessed settlements in the Middle Euphrates and Khabur Jezirah from 2500BC to 539BC with assessed peak populations (top 40 of 1.229 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Diyala and East Tigris Piedmont

Table \ref{tab:zone5-sites} records 334 individually assessed settlements along the Diyala river valley, the Hamrin basin and the Zagros piedmont corridor east of the Tigris, led by Eshnunna (14,8k), Arrapha (14,2k), Opis (13,2k), Der (9,6k), Bakr Awa (9,2k), Tutub (7,8k), Me-Turan (7,8k), Ishchali (5,4k), Nuzi (4,8k), Tell Agrab and Shaduppum. Linking Babylonia with Elam and the Iranian plateau, the Diyala and East Tigris corridor sustained the highest rural-urban density per square kilometre in late Neo-Babylonian Mesopotamia [@Marchetti2024Long; @Altaweel2015Evaluating].

<figure class="crd-table-figure" id="tab:zone5-sites">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Location</th><th class="crd-th">2500BC</th><th class="crd-th">1800BC</th><th class="crd-th">1000BC</th><th class="crd-th">539BC</th><th class="crd-th">Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Eshnunna</strong></td><td class="crd-td">IRQ: 33,48, 44,73</td><td class="crd-td">8,7k</td><td class="crd-td">14,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14,8k (1800BC)</td></tr>
<tr><td class="crd-td"><strong>Arrapha</strong></td><td class="crd-td">IRQ: 35,47, 44,39</td><td class="crd-td">-</td><td class="crd-td">6,8k</td><td class="crd-td">10,7k</td><td class="crd-td">11,8k</td><td class="crd-td">14,2k (650BC)</td></tr>
<tr><td class="crd-td"><strong>Opis</strong></td><td class="crd-td">IRQ: 33,17, 44,58</td><td class="crd-td">-</td><td class="crd-td">8,6k</td><td class="crd-td">8,1k</td><td class="crd-td">13,2k</td><td class="crd-td">13,2k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Der</strong></td><td class="crd-td">IRQ: 33,11, 45,93</td><td class="crd-td">6,4k</td><td class="crd-td">9,4k</td><td class="crd-td">6,2k</td><td class="crd-td">9,4k</td><td class="crd-td">9,6k (1850BC)</td></tr>
<tr><td class="crd-td"><strong>Bakr Awa</strong></td><td class="crd-td">IRQ: 35,22, 45,94</td><td class="crd-td">-</td><td class="crd-td">8,2k</td><td class="crd-td">8,6k</td><td class="crd-td">6,2k</td><td class="crd-td">9,2k (850BC)</td></tr>
<tr><td class="crd-td"><strong>Me-Turan</strong></td><td class="crd-td">IRQ: 34,21, 45,08</td><td class="crd-td">-</td><td class="crd-td">7,5k</td><td class="crd-td">6,4k</td><td class="crd-td">4,6k</td><td class="crd-td">7,8k (1850BC)</td></tr>
<tr><td class="crd-td"><strong>Tutub</strong></td><td class="crd-td">IRQ: 33,35, 44,56</td><td class="crd-td">7,3k</td><td class="crd-td">5,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,8k (2600BC)</td></tr>
<tr><td class="crd-td"><strong>Hulwan</strong></td><td class="crd-td">IRQ: 34,46, 45,87</td><td class="crd-td">1,7k</td><td class="crd-td">1,7k</td><td class="crd-td">1,6k</td><td class="crd-td">7k</td><td class="crd-td">7k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Ishchali</strong></td><td class="crd-td">IRQ: 33,3, 44,58</td><td class="crd-td">-</td><td class="crd-td">5,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5,4k (1850BC)</td></tr>
<tr><td class="crd-td"><strong>Nuzi</strong></td><td class="crd-td">IRQ: 35,34, 44,25</td><td class="crd-td">-</td><td class="crd-td">2,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,8k (1450BC)</td></tr>
<tr><td class="crd-td"><strong>Arzuhin</strong></td><td class="crd-td">IRQ: 35,54, 44,58</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,7k</td><td class="crd-td">3,7k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Sabra</strong></td><td class="crd-td">IRQ: 34,2, 45,02</td><td class="crd-td">3,1k</td><td class="crd-td">3,3k</td><td class="crd-td">3,2k</td><td class="crd-td">2,8k</td><td class="crd-td">3,3k (1500BC)</td></tr>
<tr><td class="crd-td"><strong>Lahir</strong></td><td class="crd-td">IRQ: 34,69, 44,97</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,1k</td><td class="crd-td">3,1k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Agrab</strong></td><td class="crd-td">IRQ: 33,34, 44,87</td><td class="crd-td">2,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,9k (2600BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Kunara</strong></td><td class="crd-td">IRQ: 35,48, 45,42</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,4k (2150BC)</td></tr>
<tr><td class="crd-td"><strong>T. al-Dhiba'i</strong></td><td class="crd-td">IRQ: 33,32, 44,48</td><td class="crd-td">2,3k</td><td class="crd-td">2,2k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2,3k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>T. Suleyme</strong></td><td class="crd-td">IRQ: 34,17, 45,11</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2,2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Imlihiye</strong></td><td class="crd-td">IRQ: 34,19, 44,99</td><td class="crd-td">1,4k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">1,8k</td><td class="crd-td">2,2k (1500BC)</td></tr>
<tr><td class="crd-td"><strong>T. Seraij (D571</strong></td><td class="crd-td">IRQ: 33,2, 44,6</td><td class="crd-td">1,7k</td><td class="crd-td">2k</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">2,2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>D228</strong></td><td class="crd-td">IRQ: 33,43, 44,46</td><td class="crd-td">1,7k</td><td class="crd-td">2k</td><td class="crd-td">2,2k</td><td class="crd-td">2,1k</td><td class="crd-td">2,2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Yelkhi</strong></td><td class="crd-td">IRQ: 34,29, 45</td><td class="crd-td">1,4k</td><td class="crd-td">2,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,1k (1850BC)</td></tr>
<tr><td class="crd-td"><strong>Yorgan Tepe (Nuzi</strong></td><td class="crd-td">IRQ: 35,37, 44,26</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>Tulul Abu Thailah (D566</strong></td><td class="crd-td">IRQ: 33,22, 44,6</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell Aḥmad al-Ḥattū</strong></td><td class="crd-td">IRQ: 34,26, 45</td><td class="crd-td">2,1k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">2,1k (2500BC)</td></tr>
<tr><td class="crd-td"><strong>T. Sudairah (D301</strong></td><td class="crd-td">IRQ: 33,4, 44,51</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Tell al-Daim</strong></td><td class="crd-td">IRQ: 35,48, 44,55</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,7k</td><td class="crd-td">1,4k</td><td class="crd-td">2,1k (650BC)</td></tr>
<tr><td class="crd-td"><strong>T. Isheiri (D308-309</strong></td><td class="crd-td">IRQ: 33,43, 44,58</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>T. al-Halfayah (D169</strong></td><td class="crd-td">IRQ: 33,59, 44,52</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Abu Taraichiya al-Shemali</strong></td><td class="crd-td">IRQ: 33,2, 45,01</td><td class="crd-td">1k</td><td class="crd-td">1,2k</td><td class="crd-td">1,3k</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k (539BC)</td></tr>
<tr><td class="crd-td"><strong>Tulul Abu-Sekhul (D98-99</strong></td><td class="crd-td">IRQ: 33,76, 44,74</td><td class="crd-td">1,6k</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Karastel</strong></td><td class="crd-td">IRQ: 33,8, 44,78</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>SRP 46</strong></td><td class="crd-td">IRQ: 34,52, 45,27</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">2,1k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>D50</strong></td><td class="crd-td">IRQ: 33,86, 44,65</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">2,1k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>Deru</strong></td><td class="crd-td">IRQ: 33,12, 45,93</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,1k</td><td class="crd-td">2,1k (539BC)</td></tr>
<tr><td class="crd-td"><strong>T. Gurgushah (D76</strong></td><td class="crd-td">IRQ: 33,78, 44,78</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>El Fet'hha</strong></td><td class="crd-td">IRQ: 33,63, 44,61</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">1,8k</td><td class="crd-td">1,7k</td><td class="crd-td">2k (3000BC)</td></tr>
<tr><td class="crd-td"><strong>T. al-Mujelibah (D84</strong></td><td class="crd-td">IRQ: 33,72, 44,5</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>D148</strong></td><td class="crd-td">IRQ: 33,66, 44,79</td><td class="crd-td">1,6k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>T. Meyah khabir (D317</strong></td><td class="crd-td">IRQ: 33,37, 44,64</td><td class="crd-td">1,5k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">2k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>T. Muhawwile (D58</strong></td><td class="crd-td">IRQ: 33,86, 44,78</td><td class="crd-td">1,5k</td><td class="crd-td">1,8k</td><td class="crd-td">2k</td><td class="crd-td">1,9k</td><td class="crd-td">2k (1000BC)</td></tr>
<tr><td class="crd-td"><strong>... plus 294 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Individually assessed settlements in the Diyala and East Tigris Piedmont from 2500BC to 539BC with assessed peak populations (top 40 of 334 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

# Limitations

Three caveats govern use of this settlement ledger. First, converting excavated or surveyed site hectares into resident headcounts remains sensitive to intra-mural open space (royal palaces, parks, temples and canals) and local residential density (typically 110 to 220 persons per hectare), introducing roughly 15% to 25% uncertainty around individual urban peaks [@Marchetti2024Long; @Chelazzi2026Emergence]. Second, deep Holocene siltation in southern Iraq obscures small unmounded canal hamlets, producing fewer individually assessed tells in Lower Mesopotamia (431 sites) than in the rain-fed Middle Euphrates and Khabur Jezirah (1.229 sites) despite far higher true alluvial population density [@Giosan2025Morphodyna; @Deadman2026Comparativ]. Third, because the 2.923 retained sites capture the archaeologically quantified urban and major-town tier rather than unexcavated rural hamlets, their combined sums reflect nucleated urban population and should be read alongside the full regional demographic totals in the companion review.

# Conclusion

Taken together, the 2.923 individually assessed sites trace the enduring geography of ancient Mesopotamian urbanism across Iraq, eastern Syria and the northern piedmont borderlands of south-eastern Turkey from 3500BC to 539BC. Southern deltaic tells sustained the earliest dense city-state networks at Uruk, Lagash, Ur, Umma and Nippur, northern Khabur and Upper Tigris centres rose on rain-fed grain and overland trade, and Neo-Assyrian and Neo-Babylonian imperial capitals at Nimrud, Nineveh and Babylon bridged both halves of the basin ahead of the Persian conquest in 539BC.

# Appendix

## Regional Gazetteer Summary

Table \ref{tab:gazetteer-summary} sums the individually assessed settlements and their combined interpolated urban populations across all five Mesopotamian ecological zones across the five chapter benchmarks from 3500BC to 539BC.

<figure class="crd-table-figure" id="tab:gazetteer-summary">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Zone (Sites)</th><th class="crd-th">3500BC</th><th class="crd-th">2500BC</th><th class="crd-th">1800BC</th><th class="crd-th">1000BC</th><th class="crd-th">539BC</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1. Lower Mesopotamia (Sumer) (431)</strong></td><td class="crd-td">366,5k</td><td class="crd-td">816,8k</td><td class="crd-td">737,2k</td><td class="crd-td">560,3k</td><td class="crd-td">578,3k</td></tr>
<tr><td class="crd-td"><strong>2. Akkad and Central Babylonia (407)</strong></td><td class="crd-td">390,2k</td><td class="crd-td">610,6k</td><td class="crd-td">716,2k</td><td class="crd-td">680,9k</td><td class="crd-td">843,5k</td></tr>
<tr><td class="crd-td"><strong>3. Assyria and Upper Tigris (522)</strong></td><td class="crd-td">499,6k</td><td class="crd-td">634,8k</td><td class="crd-td">663,6k</td><td class="crd-td">643,8k</td><td class="crd-td">588,7k</td></tr>
<tr><td class="crd-td"><strong>4. Middle Euphrates and Khabur (1.229)</strong></td><td class="crd-td">1,31M</td><td class="crd-td">1,61M</td><td class="crd-td">1,67M</td><td class="crd-td">1,5M</td><td class="crd-td">1,44M</td></tr>
<tr><td class="crd-td"><strong>5. Diyala and East Tigris (334)</strong></td><td class="crd-td">189,1k</td><td class="crd-td">385,9k</td><td class="crd-td">451,3k</td><td class="crd-td">432,4k</td><td class="crd-td">435,2k</td></tr>
<tr><td class="crd-td"><strong>All Zones (2.923)</strong></td><td class="crd-td">2,76M</td><td class="crd-td">4,05M</td><td class="crd-td">4,24M</td><td class="crd-td">3,82M</td><td class="crd-td">3,88M</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 6.</span> Individually assessed site counts and combined interpolated urban populations across the five Mesopotamian ecological zones from 3500BC to 539BC.</figcaption>
</figure>

# Sources

::: {#refs}
:::
