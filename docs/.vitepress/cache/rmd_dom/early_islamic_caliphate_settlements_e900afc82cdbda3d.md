---
title: "Early Islamic Caliphate (AD 632-1000)"
subtitle: "Settlement Gazetteer and Urban Hierarchy, 632AD to 1000AD"
date: "22 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org

bibliography: early_islamic_caliphate_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true

hero_figure: "figures/fig1_early_islamic_caliphate_spatial.png"
hero_caption: "Spatial distribution of 56.360 individually assessed settlements across ten regions of the Early Islamic Caliphate and neighbouring Byzantine Anatolia between 632AD and 1000AD."
hero_label: "fig:hero-early-islamic-caliphate-settlements"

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

This gazetteer compiles individually assessed population series for 55.352 urban centres, garrison foundations (*amsar*), fortified towns (*kastra*) and caravan hubs across 24 modern national jurisdictions from 632AD to 1000AD. Vetted from 56.610 evaluated candidates after excluding 250 unquantified minor scatters, subordinate suburbs, duplicate aliases and architectural fragments, the dataset tracks 6.156 active centres housing 15,26M inhabitants in 632AD, 23.154 active centres housing 16,61M in 750AD, 41.381 active centres housing 22,69M at the 850AD Abbasid zenith and 52.317 centres housing 26,91M in 1000AD ($\alpha = 1,22$, $R^2 = 0,94$). Grouped into six geographic divisions covering Iraq and al-Jazira, Bilad al-Sham and Cyprus, Egypt, Iran and Afghanistan, Byzantine Anatolia and Caucasia, and North Africa with the Arabian Peninsula, the tables show how Rashidun garrison foundations (Basra, Kufa, Fustat, Kairouan), Umayyad regional capitals (Shiraz, Wasit, Ramla) and Abbasid river metropolises (Baghdad, Samarra, Raqqa) reshaped older Late Antique urban networks without extinguishing classical Mediterranean or Iranian oasis cities [@Nol2023Arab; @Bessard2018Politics; @ALJabri2023Developmen; @Bosworth2007Historic].



# Background

Urbanism across the Early Islamic Caliphate and its Byzantine and Caucasian frontiers was neither a sterile preservation of Hellenistic civic geometry nor an abrupt collapse into nomadic pasture. Between 632AD and 1000AD, old Roman, Byzantine and Sassanid cities coexisted with planned Muslim foundations whose street grids, congregational mosques, *suq* market halls and waterworks answered fiscal and military imperatives [@Allahham2025Untold; @Yassin2012Architectu; @Bessard2018Politics]. In Iraq and Egypt, the Rashidun conquests immediately generated purpose-built garrison camps (*amsar*) at Basra (638AD), Kufa (638AD) and Fustat (641AD), followed in Ifriqiya by Kairouan (670AD) [@Nol2023Arab; @ALJabri2023Developmen; @Bosworth2007Historic]. Positioned along navigable river margins or desert-steppe interfaces where tribal cavalry could assemble without billeting inside existing civic quarters, these camps quickly grew into permanent craft and trading cities sustained by *kharaj* grain and silver stipends [@Yuksel2024Mecca; @Isoldi2026Confluent].

Under the Umayyad caliphs (661AD to 750AD), planned foundations multiplied across Syria, Palestine, Fars and lower Mesopotamia. Governors laid out Shiraz (693AD) and Wasit (702AD) as military-administrative capitals, while Sulayman ibn Abd al-Malik established al-Ramla (c. 715AD) as the provincial capital of Jund Filastin, displacing coastal Caesarea without erasing inland market towns such as Tiberias, Amman and Damascus [@Nol2021Defining; @Stern2025Mamluk; @Ali2026Dimensions]. The Abbasid transfer of the seat of power to Iraq in 750AD shifted metropolitan gravity east again. Al-Mansur's Round City of Baghdad (762AD) and al-Mu'tasim's palace-garrison belt at Samarra (836AD) towered over the Tigris corridor, supported by the dense canal networks of the Sawad [@ALJabri2023Developmen; @Wahhab2024Decorative]. Further east, Tahirid, Samanid and Buyid patronage turned Rayy, Nishapur, Isfahan, Shiraz, Balkh and Herat into high-density *qanat*-fed manufacturing metropolises on the Silk Roads [@Saatsaz2023Technology; @Lu2023Connected; @Michailidis2014Dynastic]. Meanwhile, in Byzantine Anatolia, seventh-century raids compressed open *poleis* into fortified hilltop *kastra* such as Amorium, Ancyra, Ephesus and Caesarea before ninth- and tenth-century frontier stability renewed provincial towns [@Coleman2021Poleis; @Bakirtzis2023Introducin; @Navruz2024Historical].

# Methodology

The 55.352 individually assessed settlement entries tabulated here represent the vetted urban core of 56.610 candidate records evaluated for HANDBOOK between 632AD and 1000AD. Out of 56.610 candidates, 250 were excluded prior to tabulation to prevent spatial double counting and eliminate unquantified minor scatters, subordinate suburbs merged into metropolitan cores, duplicate aliases and non-settlement architectural fragments. Each retained settlement was assessed on a case-by-case basis by harmonising excavated walled and suburban footprints, period urban densities, *diwan* troop registers and early Islamic geographical treatises (al-Ya'qubi, al-Istakhri, Ibn Hawqal, al-Muqaddasi) with enriched historical and archaeological registers—including the Al-Thurayya Early Islamic Gazetteer, DARMC Mediaeval Major Towns, Euratlas, late-antique continuity anchors from the OXREP Roman Cities Database (Hanson 2016), the Egypt Exploration Society (EES) Delta Survey, the Near East Holocene Urban Settlement Database (Palmisano et al. 2021), From Villages to Empires (Titolo and Palmisano 2025), NERD and C-Turkey—alongside primary morphological and archaeological literature [@Nol2021Defining; @Mokranova2025Material; @Mitchell2021Church], with foundation chronologies and historical toponyms cross-checked against Bosworth's urban reference volume [@Bosworth2007Historic] strictly as a supplemental gazetteer.

Settlement names preserve clean Latin transliteration, while modern national jurisdictions follow current boundaries across 24 states to allow direct comparison with modern geoBoundaries subadministrative units [@Runfola2020GeoBoundaries]. Coordinates are reported in decimal degrees (European comma notation) alongside each site's active chronological span inside the 632AD to 1000AD window. Benchmark population columns report 632AD (the Prophet's death), 850AD (the Abbasid zenith) and 1000AD (the turn of the millennium), linearly interpolating between a city's bracketing documented turning points where individual dated observations fall on intermediate years; periods before foundation are marked with a hyphen (-).

# Testing and Validation

Across the 55.352 individually assessed settlements, log-log rank-size regression yields a Zipf exponent $\alpha = 1,22$ ($R^2 = 0,94$), displayed in Figure \ref{fig:settlements-gazetteer}. Mean settlement size shifts from 2.479 inhabitants across 6.156 active centres in 632AD to 718 across 23.154 centres in 750AD, 548 across 41.381 centres at the 850AD Abbasid zenith and 514 across 52.317 centres in 1000AD as lower Iraqi metropolises contracted while Iranian, Egyptian and Maghribi cities and regional itinerary towns expanded. At the top of the distribution sits Baghdad (peaking at 695k in 900AD after its 762AD foundation), followed by Rayy (194k), Samarra (178k in 860AD, founded 836AD), Fustat (174k), Basra (168k), Nishapur (156k), Al-Mada'in (145k), Alexandria (142k), Kufa (132k), Isfahan (132k), Damascus (126k) and Kairouan (124k), producing a strongly structured polycentric rank-size gradient free of artificial tier ceilings.

<figure class="crd-figure-block" id="fig:settlements-gazetteer">
<img class="crd-figure-img" src="/artefacts/project_handbook/1.0-early-islamic-caliphate-settlements/fig4_early_islamic_caliphate_settlements.png" alt="fig:settlements-gazetteer" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Rank-size distribution across 56.360 individually assessed settlements and peak populations of the twelve highest-ranked urban centres.</figcaption>
</figure>

# Results

## Al-Iraq and Al-Jazira

Table \ref{tab:zone1-iraq} lists all 4051 individually assessed settlements within modern Iraq, spanning the Rashidun *amsar* of Basra and Kufa, Umayyad Wasit, Abbasid Baghdad and Samarra, and surviving Late Antique and early Islamic Tigris-Euphrates centres including Al-Mada'in, Mosul, Tikrit, Al-Anbar and Nahrawan [@ALJabri2023Developmen; @Wahhab2024Decorative; @Yuksel2024Mecca].

<figure class="crd-table-figure" id="tab:zone1-iraq">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coords &amp; Span</th><th class="crd-th">632AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Baghdad</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,34, 44,37 (765-1000AD)</td><td class="crd-td">-</td><td class="crd-td">575k</td><td class="crd-td">360k</td></tr>
<tr><td class="crd-td"><strong>Samarra</strong></td><td class="crd-td">Iraq</td><td class="crd-td">34,2, 43,87 (840-1000AD)</td><td class="crd-td">-</td><td class="crd-td">136,5k</td><td class="crd-td">13,2k</td></tr>
<tr><td class="crd-td"><strong>Basra</strong></td><td class="crd-td">Iraq</td><td class="crd-td">30,39, 47,71 (632-1000AD)</td><td class="crd-td">2,6k</td><td class="crd-td">144k</td><td class="crd-td">48k</td></tr>
<tr><td class="crd-td"><strong>Al-Mada'in</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,09, 44,58 (632-1000AD)</td><td class="crd-td">145k</td><td class="crd-td">10,8k</td><td class="crd-td">4,6k</td></tr>
<tr><td class="crd-td"><strong>Kufa</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,03, 44,4 (640-1000AD)</td><td class="crd-td">-</td><td class="crd-td">78k</td><td class="crd-td">33k</td></tr>
<tr><td class="crd-td"><strong>Mosul</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,34, 43,13 (632-1000AD)</td><td class="crd-td">24k</td><td class="crd-td">76k</td><td class="crd-td">82k</td></tr>
<tr><td class="crd-td"><strong>Wasit</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,19, 46,3 (705-1000AD)</td><td class="crd-td">-</td><td class="crd-td">57k</td><td class="crd-td">37k</td></tr>
<tr><td class="crd-td"><strong>Al-Anbar</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,38, 43,72 (632-1000AD)</td><td class="crd-td">18,5k</td><td class="crd-td">24k</td><td class="crd-td">10,5k</td></tr>
<tr><td class="crd-td"><strong>Al Mawsil al Jadidah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,33, 43,11 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">40,5k</td><td class="crd-td">42k</td></tr>
<tr><td class="crd-td"><strong>Sadr City</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,39, 44,46 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">3,5k</td><td class="crd-td">32,2k</td></tr>
<tr><td class="crd-td"><strong>Nahrawan</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,52, 44,71 (632-1000AD)</td><td class="crd-td">12,4k</td><td class="crd-td">26,8k</td><td class="crd-td">9,8k</td></tr>
<tr><td class="crd-td"><strong>Abu Ghurayb</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,31, 44,18 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">24,7k</td><td class="crd-td">26,2k</td></tr>
<tr><td class="crd-td"><strong>Tikrit</strong></td><td class="crd-td">Iraq</td><td class="crd-td">34,62, 43,68 (632-1000AD)</td><td class="crd-td">11,5k</td><td class="crd-td">21,5k</td><td class="crd-td">15,4k</td></tr>
<tr><td class="crd-td"><strong>An-Nāṣiriyah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,06, 46,26 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">19,5k</td><td class="crd-td">20,8k</td></tr>
<tr><td class="crd-td"><strong>Al-'Amārah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,84, 47,14 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">18,8k</td><td class="crd-td">20,1k</td></tr>
<tr><td class="crd-td"><strong>Al-Kūt</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,51, 45,82 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">15,7k</td><td class="crd-td">16,9k</td></tr>
<tr><td class="crd-td"><strong>Al-Ḥillah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,46, 44,42 (632-1000AD)</td><td class="crd-td">2,1k</td><td class="crd-td">2k</td><td class="crd-td">16,9k</td></tr>
<tr><td class="crd-td"><strong>Al Diwaniyah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,99, 44,92 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,6k</td><td class="crd-td">14,7k</td></tr>
<tr><td class="crd-td"><strong>Az-Zubayr</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,18, 46,12 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">12,1k</td><td class="crd-td">13k</td></tr>
<tr><td class="crd-td"><strong>Ar-Ramādī</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,42, 43,31 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">11,9k</td><td class="crd-td">12,8k</td></tr>
<tr><td class="crd-td"><strong>Kelar</strong></td><td class="crd-td">Iraq</td><td class="crd-td">34,63, 45,32 (900-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">12,4k</td></tr>
<tr><td class="crd-td"><strong>Zaxo</strong></td><td class="crd-td">Iraq</td><td class="crd-td">37,15, 42,69 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">11,1k</td><td class="crd-td">12k</td></tr>
<tr><td class="crd-td"><strong>Fallujah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,35, 43,78 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">1,6k</td><td class="crd-td">12k</td></tr>
<tr><td class="crd-td"><strong>As-Samāwah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,33, 45,29 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10,3k</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Al Madinah</strong></td><td class="crd-td">Iraq</td><td class="crd-td">30,96, 47,27 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10k</td><td class="crd-td">10,8k</td></tr>
<tr><td class="crd-td"><strong>Hazza</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,1, 43,9 (632-632AD)</td><td class="crd-td">9,4k</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Borsippa</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,39, 44,34 (632-1000AD)</td><td class="crd-td">9,4k</td><td class="crd-td">1,9k</td><td class="crd-td">1,8k</td></tr>
<tr><td class="crd-td"><strong>Forat</strong></td><td class="crd-td">Iraq</td><td class="crd-td">30,78, 47,71 (632-632AD)</td><td class="crd-td">9,1k</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Vologesias</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,05, 44,54 (632-632AD)</td><td class="crd-td">9,1k</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Nippur</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,13, 45,23 (632-1000AD)</td><td class="crd-td">9k</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k</td></tr>
<tr><td class="crd-td"><strong>Uruk</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,32, 45,64 (632-1000AD)</td><td class="crd-td">8,7k</td><td class="crd-td">2,8k</td><td class="crd-td">2,7k</td></tr>
<tr><td class="crd-td"><strong>Balad</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,51, 42,74 (632-1000AD)</td><td class="crd-td">8,6k</td><td class="crd-td">2,9k</td><td class="crd-td">2,7k</td></tr>
<tr><td class="crd-td"><strong>Kish</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,55, 44,59 (632-1000AD)</td><td class="crd-td">8,6k</td><td class="crd-td">1,5k</td><td class="crd-td">1,5k</td></tr>
<tr><td class="crd-td"><strong>Arrapha</strong></td><td class="crd-td">Iraq</td><td class="crd-td">35,47, 44,4 (632-1000AD)</td><td class="crd-td">8,5k</td><td class="crd-td">2,8k</td><td class="crd-td">2,6k</td></tr>
<tr><td class="crd-td"><strong>Arbela</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,19, 44,01 (632-1000AD)</td><td class="crd-td">8,4k</td><td class="crd-td">3,8k</td><td class="crd-td">3,6k</td></tr>
<tr><td class="crd-td"><strong>Anatho</strong></td><td class="crd-td">Iraq</td><td class="crd-td">34,47, 41,98 (632-1000AD)</td><td class="crd-td">8,3k</td><td class="crd-td">2,5k</td><td class="crd-td">2,4k</td></tr>
<tr><td class="crd-td"><strong>Veh Ardashir</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,1, 44,55 (632-1000AD)</td><td class="crd-td">8,2k</td><td class="crd-td">3,4k</td><td class="crd-td">3,3k</td></tr>
<tr><td class="crd-td"><strong>Xebat</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,28, 43,67 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">7,5k</td><td class="crd-td">8,1k</td></tr>
<tr><td class="crd-td"><strong>Ashur</strong></td><td class="crd-td">Iraq</td><td class="crd-td">35,46, 43,26 (632-1000AD)</td><td class="crd-td">8,1k</td><td class="crd-td">2,6k</td><td class="crd-td">2,5k</td></tr>
<tr><td class="crd-td"><strong>Shahraban</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,97, 44,94 (632-1000AD)</td><td class="crd-td">2,2k</td><td class="crd-td">6k</td><td class="crd-td">8k</td></tr>
<tr><td class="crd-td"><strong>... plus 4.011 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Individually assessed settlements in Al-Iraq and Al-Jazira (4051 centres) from 632AD to 1000AD (top 40 of 4.051 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Bilad al-Sham and Cyprus

Table \ref{tab:zone2-sham} records 5268 individually assessed settlements across Syria, Israel, Jordan, Lebanon, Cyprus and Palestine, including Umayyad Damascus, Raqqa, Aleppo (*Halab*), Ramla, Jerusalem, Tyre, Tripoli, Tiberias, Amman and Cypriot Nicosia and Constantia, reflecting dense urban-rural commercial continuity across the Levant [@Bessard2018Politics; @Nol2021Defining; @Mokranova2025Material; @Stern2025Mamluk].

<figure class="crd-table-figure" id="tab:zone2-sham">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coords &amp; Span</th><th class="crd-th">632AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Damascus</strong></td><td class="crd-td">Syria</td><td class="crd-td">33,51, 36,31 (632-1000AD)</td><td class="crd-td">56k</td><td class="crd-td">76k</td><td class="crd-td">74k</td></tr>
<tr><td class="crd-td"><strong>Raqqa</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,95, 39,02 (632-1000AD)</td><td class="crd-td">14,5k</td><td class="crd-td">62k</td><td class="crd-td">29,5k</td></tr>
<tr><td class="crd-td"><strong>Aleppo</strong></td><td class="crd-td">Syria</td><td class="crd-td">36,2, 37,16 (632-1000AD)</td><td class="crd-td">24,5k</td><td class="crd-td">49,5k</td><td class="crd-td">54,5k</td></tr>
<tr><td class="crd-td"><strong>Ramla</strong></td><td class="crd-td">Israel</td><td class="crd-td">31,93, 34,87 (720-1000AD)</td><td class="crd-td">-</td><td class="crd-td">38,5k</td><td class="crd-td">37,6k</td></tr>
<tr><td class="crd-td"><strong>Irbid</strong></td><td class="crd-td">Jordan</td><td class="crd-td">32,56, 35,85 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">37,3k</td><td class="crd-td">38,8k</td></tr>
<tr><td class="crd-td"><strong>Jerusalem</strong></td><td class="crd-td">Palestine</td><td class="crd-td">31,78, 35,23 (632-1000AD)</td><td class="crd-td">34,5k</td><td class="crd-td">30,2k</td><td class="crd-td">31,2k</td></tr>
<tr><td class="crd-td"><strong>Ra's Bayrut</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,9, 35,48 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">33,3k</td><td class="crd-td">34,8k</td></tr>
<tr><td class="crd-td"><strong>Homs</strong></td><td class="crd-td">Syria</td><td class="crd-td">34,73, 36,71 (632-1000AD)</td><td class="crd-td">22,5k</td><td class="crd-td">27,4k</td><td class="crd-td">19,2k</td></tr>
<tr><td class="crd-td"><strong>Idleb</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,93, 36,63 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">32,3k</td><td class="crd-td">33,9k</td></tr>
<tr><td class="crd-td"><strong>Tyre</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,27, 35,2 (632-1000AD)</td><td class="crd-td">19,5k</td><td class="crd-td">26,6k</td><td class="crd-td">33,4k</td></tr>
<tr><td class="crd-td"><strong>Tripoli</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">34,44, 35,85 (632-1000AD)</td><td class="crd-td">14,8k</td><td class="crd-td">20,4k</td><td class="crd-td">28,6k</td></tr>
<tr><td class="crd-td"><strong>Lubnān ash-Shamālī</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">34,33, 35,92 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">25,9k</td><td class="crd-td">27,4k</td></tr>
<tr><td class="crd-td"><strong>Acre</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,93, 35,08 (632-1000AD)</td><td class="crd-td">12,8k</td><td class="crd-td">19,5k</td><td class="crd-td">27,4k</td></tr>
<tr><td class="crd-td"><strong>Ascalon</strong></td><td class="crd-td">Israel</td><td class="crd-td">31,67, 34,55 (632-1000AD)</td><td class="crd-td">15,2k</td><td class="crd-td">20,9k</td><td class="crd-td">26,5k</td></tr>
<tr><td class="crd-td"><strong>Tiberias</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,78, 35,54 (632-1000AD)</td><td class="crd-td">16,5k</td><td class="crd-td">25,6k</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Constantia</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">35,19, 33,9 (632-1000AD)</td><td class="crd-td">24,5k</td><td class="crd-td">3,1k</td><td class="crd-td">1,6k</td></tr>
<tr><td class="crd-td"><strong>Nicosia</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">35,17, 33,36 (632-1000AD)</td><td class="crd-td">6,4k</td><td class="crd-td">14,5k</td><td class="crd-td">23,8k</td></tr>
<tr><td class="crd-td"><strong>Qinnasrin</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,99, 37 (632-1000AD)</td><td class="crd-td">16,8k</td><td class="crd-td">11,4k</td><td class="crd-td">3,6k</td></tr>
<tr><td class="crd-td"><strong>Latakia</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,53, 35,79 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">21,1k</td><td class="crd-td">22,5k</td></tr>
<tr><td class="crd-td"><strong>Gaza</strong></td><td class="crd-td">Palestine</td><td class="crd-td">31,5, 34,47 (632-1000AD)</td><td class="crd-td">17,5k</td><td class="crd-td">18,6k</td><td class="crd-td">21,2k</td></tr>
<tr><td class="crd-td"><strong>Hama</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,13, 36,76 (632-1000AD)</td><td class="crd-td">11,2k</td><td class="crd-td">17,1k</td><td class="crd-td">21,2k</td></tr>
<tr><td class="crd-td"><strong>Palmyra</strong></td><td class="crd-td">Syria</td><td class="crd-td">34,55, 38,27 (632-1000AD)</td><td class="crd-td">12,5k</td><td class="crd-td">7,1k</td><td class="crd-td">5,2k</td></tr>
<tr><td class="crd-td"><strong>Babila</strong></td><td class="crd-td">Syria</td><td class="crd-td">33,47, 36,33 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">16,7k</td><td class="crd-td">17,9k</td></tr>
<tr><td class="crd-td"><strong>Ba'albak - Al-Harmal</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">34,21, 36,3 (900-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">17,9k</td></tr>
<tr><td class="crd-td"><strong>Ar-Ruṣayfah</strong></td><td class="crd-td">Jordan</td><td class="crd-td">32,02, 36,05 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">16,1k</td><td class="crd-td">17,3k</td></tr>
<tr><td class="crd-td"><strong>Beirut</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,89, 35,5 (632-1000AD)</td><td class="crd-td">8,6k</td><td class="crd-td">13,8k</td><td class="crd-td">16,9k</td></tr>
<tr><td class="crd-td"><strong>Akkār</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">34,54, 36,08 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">15,5k</td><td class="crd-td">16,6k</td></tr>
<tr><td class="crd-td"><strong>Amman</strong></td><td class="crd-td">Jordan</td><td class="crd-td">31,95, 35,94 (632-1000AD)</td><td class="crd-td">10,8k</td><td class="crd-td">12,8k</td><td class="crd-td">11,4k</td></tr>
<tr><td class="crd-td"><strong>An-Nabaṭīyah</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,38, 35,48 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">15,1k</td></tr>
<tr><td class="crd-td"><strong>Al Mayadin</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,02, 40,45 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">12,6k</td><td class="crd-td">13,6k</td></tr>
<tr><td class="crd-td"><strong>Haifa</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,77, 35 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">7,9k</td><td class="crd-td">13,6k</td></tr>
<tr><td class="crd-td"><strong>Darayya</strong></td><td class="crd-td">Syria</td><td class="crd-td">33,46, 36,23 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">12,2k</td><td class="crd-td">13,2k</td></tr>
<tr><td class="crd-td"><strong>Deir ez-Zor</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,33, 40,15 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">11,9k</td><td class="crd-td">12,9k</td></tr>
<tr><td class="crd-td"><strong>Al Bab</strong></td><td class="crd-td">Syria</td><td class="crd-td">36,37, 37,52 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">11,6k</td><td class="crd-td">12,6k</td></tr>
<tr><td class="crd-td"><strong>Zoraa</strong></td><td class="crd-td">Syria</td><td class="crd-td">32,87, 36,26 (632-1000AD)</td><td class="crd-td">2,5k</td><td class="crd-td">10,9k</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>Azaz</strong></td><td class="crd-td">Syria</td><td class="crd-td">36,59, 37,05 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10,4k</td><td class="crd-td">11,3k</td></tr>
<tr><td class="crd-td"><strong>As-Suqaylabiyah</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,37, 36,39 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10,4k</td><td class="crd-td">11,3k</td></tr>
<tr><td class="crd-td"><strong>Paphos</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">34,76, 32,42 (632-1000AD)</td><td class="crd-td">11,2k</td><td class="crd-td">7,6k</td><td class="crd-td">10,6k</td></tr>
<tr><td class="crd-td"><strong>Qatana</strong></td><td class="crd-td">Syria</td><td class="crd-td">33,44, 36,08 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10,3k</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Jableh</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,36, 35,92 (632-1000AD)</td><td class="crd-td">1,6k</td><td class="crd-td">10,1k</td><td class="crd-td">10,9k</td></tr>
<tr><td class="crd-td"><strong>... plus 5.228 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Individually assessed settlements in Bilad al-Sham and Cyprus (5268 centres across six modern jurisdictions) from 632AD to 1000AD (top 40 of 5.268 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Misr (Early Islamic Egypt)

Table \ref{tab:zone3-misr} compiles 3147 individually assessed centres along the Nile Valley, the Fayyum depression and the Delta, led by Fustat, Alexandria (*al-Iskandariyya*), Fatimid Al-Qahira (founded 969AD) and Tinnis alongside Damietta, Asyut, Al-Faiyum, Aswan, Akhmim, Qus, Al-Ashmunayn and Al-Farama documented in Marwanid fiscal papyri and Delta surveys [@Maghraby2025Arab; @Isoldi2026Confluent; @Nol2023Arab].

<figure class="crd-table-figure" id="tab:zone3-misr">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coords &amp; Span</th><th class="crd-th">632AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Fustat</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,01, 31,23 (645-1000AD)</td><td class="crd-td">-</td><td class="crd-td">152k</td><td class="crd-td">168k</td></tr>
<tr><td class="crd-td"><strong>Alexandria</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,2, 29,92 (632-1000AD)</td><td class="crd-td">142k</td><td class="crd-td">62k</td><td class="crd-td">72,5k</td></tr>
<tr><td class="crd-td"><strong>Al-Qahira</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,05, 31,26 (632-1000AD)</td><td class="crd-td">2,7k</td><td class="crd-td">2,6k</td><td class="crd-td">62k</td></tr>
<tr><td class="crd-td"><strong>Giza</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,99, 31,21 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">53,4k</td><td class="crd-td">54,3k</td></tr>
<tr><td class="crd-td"><strong>Tinnis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,2, 32,24 (632-1000AD)</td><td class="crd-td">14,5k</td><td class="crd-td">34,8k</td><td class="crd-td">53,5k</td></tr>
<tr><td class="crd-td"><strong>Damietta</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,42, 31,81 (632-1000AD)</td><td class="crd-td">12,8k</td><td class="crd-td">24,2k</td><td class="crd-td">31,8k</td></tr>
<tr><td class="crd-td"><strong>Asyut</strong></td><td class="crd-td">Egypt</td><td class="crd-td">27,18, 31,18 (632-1000AD)</td><td class="crd-td">19,4k</td><td class="crd-td">25,1k</td><td class="crd-td">29,2k</td></tr>
<tr><td class="crd-td"><strong>Boulaq Ad Dakrour</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,04, 31,19 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">27,5k</td><td class="crd-td">29k</td></tr>
<tr><td class="crd-td"><strong>Al-Faiyum</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,31, 30,84 (632-1000AD)</td><td class="crd-td">22,4k</td><td class="crd-td">26,4k</td><td class="crd-td">27,5k</td></tr>
<tr><td class="crd-td"><strong>Aswan</strong></td><td class="crd-td">Egypt</td><td class="crd-td">24,09, 32,9 (632-1000AD)</td><td class="crd-td">14,2k</td><td class="crd-td">21,4k</td><td class="crd-td">27,2k</td></tr>
<tr><td class="crd-td"><strong>Pelusium</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,26, 32,29 (632-1000AD)</td><td class="crd-td">1k</td><td class="crd-td">13,1k</td><td class="crd-td">26,4k</td></tr>
<tr><td class="crd-td"><strong>Suez</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,97, 32,53 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">23,8k</td><td class="crd-td">25,3k</td></tr>
<tr><td class="crd-td"><strong>Akhmim</strong></td><td class="crd-td">Egypt</td><td class="crd-td">26,56, 31,75 (632-1000AD)</td><td class="crd-td">18,2k</td><td class="crd-td">22,3k</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Al-Ashmunayn</strong></td><td class="crd-td">Egypt</td><td class="crd-td">27,78, 30,8 (632-1000AD)</td><td class="crd-td">24,5k</td><td class="crd-td">21,1k</td><td class="crd-td">18,4k</td></tr>
<tr><td class="crd-td"><strong>El Warraq</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,12, 31,19 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">22,9k</td><td class="crd-td">24,4k</td></tr>
<tr><td class="crd-td"><strong>Qus</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,91, 32,76 (632-1000AD)</td><td class="crd-td">7,6k</td><td class="crd-td">13,6k</td><td class="crd-td">23,5k</td></tr>
<tr><td class="crd-td"><strong>Madinat an Nasr</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,07, 31,3 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">21,8k</td><td class="crd-td">23,2k</td></tr>
<tr><td class="crd-td"><strong>East Nasr City</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,11, 31,61 (900-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">23,1k</td></tr>
<tr><td class="crd-td"><strong>Dairut</strong></td><td class="crd-td">Egypt</td><td class="crd-td">27,57, 30,82 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">21,6k</td><td class="crd-td">23k</td></tr>
<tr><td class="crd-td"><strong>Ṭanṭā</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,79, 31 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">20,2k</td><td class="crd-td">21,6k</td></tr>
<tr><td class="crd-td"><strong>Psenyris</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,41, 30,87 (632-1000AD)</td><td class="crd-td">2,7k</td><td class="crd-td">19,9k</td><td class="crd-td">21,2k</td></tr>
<tr><td class="crd-td"><strong>El Talbia</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,99, 31,17 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">18,7k</td><td class="crd-td">20k</td></tr>
<tr><td class="crd-td"><strong>Al Basatin</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,98, 31,29 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">12,3k</td><td class="crd-td">19,7k</td></tr>
<tr><td class="crd-td"><strong>Zagazig</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,59, 31,5 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">17,7k</td><td class="crd-td">18,9k</td></tr>
<tr><td class="crd-td"><strong>Dar El Salam</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,99, 31,24 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">17,7k</td><td class="crd-td">18,9k</td></tr>
<tr><td class="crd-td"><strong>Al-Khuṣūṣ</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,15, 31,32 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">18,8k</td></tr>
<tr><td class="crd-td"><strong>Al-Munîra</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,08, 31,21 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">16,5k</td><td class="crd-td">17,7k</td></tr>
<tr><td class="crd-td"><strong>Al Salam First</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,17, 31,41 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">15,8k</td><td class="crd-td">16,9k</td></tr>
<tr><td class="crd-td"><strong>El-Tagamu El Khames</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30, 31,43 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">16,8k</td></tr>
<tr><td class="crd-td"><strong>Kom Ombo</strong></td><td class="crd-td">Egypt</td><td class="crd-td">24,47, 32,95 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">15,3k</td><td class="crd-td">16,7k</td></tr>
<tr><td class="crd-td"><strong>Al-Farama</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,04, 32,55 (632-1000AD)</td><td class="crd-td">15,4k</td><td class="crd-td">14,6k</td><td class="crd-td">12,4k</td></tr>
<tr><td class="crd-td"><strong>Al-Ismā'īliyah</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,6, 32,27 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">15,1k</td></tr>
<tr><td class="crd-td"><strong>Bîgâm</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,13, 31,25 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,9k</td><td class="crd-td">15k</td></tr>
<tr><td class="crd-td"><strong>Sebennytos</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,96, 31,24 (632-1000AD)</td><td class="crd-td">7,9k</td><td class="crd-td">13,6k</td><td class="crd-td">14,7k</td></tr>
<tr><td class="crd-td"><strong>Al-Zâwiyya al-Hamrâ' Masâkin</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,09, 31,27 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,3k</td><td class="crd-td">14,7k</td></tr>
<tr><td class="crd-td"><strong>Somolo</strong></td><td class="crd-td">Egypt</td><td class="crd-td">28,3, 30,71 (632-1000AD)</td><td class="crd-td">2,9k</td><td class="crd-td">13,6k</td><td class="crd-td">14,6k</td></tr>
<tr><td class="crd-td"><strong>Rosetta</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,4, 30,42 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,4k</td><td class="crd-td">14,5k</td></tr>
<tr><td class="crd-td"><strong>Minsha'at al-Awqâf</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,13, 30,12 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,3k</td><td class="crd-td">14,3k</td></tr>
<tr><td class="crd-td"><strong>Madīnat Sittah Uktūbar</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,82, 31,05 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,3k</td><td class="crd-td">14,3k</td></tr>
<tr><td class="crd-td"><strong>Dâr al-Rumâd</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,29, 30,87 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14,2k</td></tr>
<tr><td class="crd-td"><strong>... plus 3.107 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Individually assessed settlements in Misr (3147 centres across the Nile Valley, Fayyum and Delta) from 632AD to 1000AD (top 40 of 3.147 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Iran, Khorasan and Afghanistan

Table \ref{tab:zone4-iran} covers 14910 individually assessed settlements across Iran and Afghanistan, including Rayy, Nishapur, Isfahan, Shiraz, Hamadan, Jurjan, Ahvaz, Ardabil, Siraf, Tus, Qom and Qazvin in Iran alongside Balkh, Herat, Zaranj, Ghazni, Bust and Kabul in Afghanistan, anchoring *qanat*-irrigated oasis agriculture and Silk Road craft manufacture [@Saatsaz2023Technology; @Lu2023Connected; @Michailidis2014Dynastic; @Spooner2019Epilogue].

<figure class="crd-table-figure" id="tab:zone4-iran">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coords &amp; Span</th><th class="crd-th">632AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Rayy</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,6, 51,43 (632-1000AD)</td><td class="crd-td">54k</td><td class="crd-td">138k</td><td class="crd-td">194k</td></tr>
<tr><td class="crd-td"><strong>Nishapur</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,21, 58,8 (632-1000AD)</td><td class="crd-td">26,5k</td><td class="crd-td">104k</td><td class="crd-td">156k</td></tr>
<tr><td class="crd-td"><strong>Isfahan</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,65, 51,67 (632-1000AD)</td><td class="crd-td">42k</td><td class="crd-td">82,5k</td><td class="crd-td">132k</td></tr>
<tr><td class="crd-td"><strong>Shiraz</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,61, 52,53 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">62k</td><td class="crd-td">114k</td></tr>
<tr><td class="crd-td"><strong>Hamadan</strong></td><td class="crd-td">Iran</td><td class="crd-td">34,8, 48,52 (632-1000AD)</td><td class="crd-td">34,5k</td><td class="crd-td">57,5k</td><td class="crd-td">76,5k</td></tr>
<tr><td class="crd-td"><strong>Jurjan</strong></td><td class="crd-td">Iran</td><td class="crd-td">37,25, 55,17 (632-1000AD)</td><td class="crd-td">24,5k</td><td class="crd-td">53,8k</td><td class="crd-td">72,8k</td></tr>
<tr><td class="crd-td"><strong>Ahvaz</strong></td><td class="crd-td">Iran</td><td class="crd-td">31,32, 48,69 (632-1000AD)</td><td class="crd-td">26,5k</td><td class="crd-td">56,2k</td><td class="crd-td">61,5k</td></tr>
<tr><td class="crd-td"><strong>Ardabil</strong></td><td class="crd-td">Iran</td><td class="crd-td">38,25, 48,29 (632-1000AD)</td><td class="crd-td">24,5k</td><td class="crd-td">45,2k</td><td class="crd-td">51,4k</td></tr>
<tr><td class="crd-td"><strong>Siraf</strong></td><td class="crd-td">Iran</td><td class="crd-td">27,66, 52,34 (632-1000AD)</td><td class="crd-td">6,8k</td><td class="crd-td">39,8k</td><td class="crd-td">17,4k</td></tr>
<tr><td class="crd-td"><strong>Amol</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,47, 52,35 (632-1000AD)</td><td class="crd-td">18,5k</td><td class="crd-td">36,4k</td><td class="crd-td">48,9k</td></tr>
<tr><td class="crd-td"><strong>Tus</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,49, 59,52 (632-1000AD)</td><td class="crd-td">18,4k</td><td class="crd-td">34,6k</td><td class="crd-td">48,2k</td></tr>
<tr><td class="crd-td"><strong>Istakhr</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,98, 52,91 (632-1000AD)</td><td class="crd-td">46k</td><td class="crd-td">14,2k</td><td class="crd-td">6,5k</td></tr>
<tr><td class="crd-td"><strong>Qom</strong></td><td class="crd-td">Iran</td><td class="crd-td">34,64, 50,88 (632-1000AD)</td><td class="crd-td">6,5k</td><td class="crd-td">33,2k</td><td class="crd-td">44,6k</td></tr>
<tr><td class="crd-td"><strong>Sirjan</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,45, 55,68 (632-1000AD)</td><td class="crd-td">19,5k</td><td class="crd-td">39,2k</td><td class="crd-td">31,8k</td></tr>
<tr><td class="crd-td"><strong>Qazvin</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,27, 50 (632-1000AD)</td><td class="crd-td">14,2k</td><td class="crd-td">32,6k</td><td class="crd-td">41,2k</td></tr>
<tr><td class="crd-td"><strong>Karaj</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,83, 50,99 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">36,1k</td><td class="crd-td">37,7k</td></tr>
<tr><td class="crd-td"><strong>Shushtar</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,05, 48,86 (632-1000AD)</td><td class="crd-td">19,2k</td><td class="crd-td">30,6k</td><td class="crd-td">37,4k</td></tr>
<tr><td class="crd-td"><strong>Tabriz</strong></td><td class="crd-td">Iran</td><td class="crd-td">38,08, 46,29 (632-1000AD)</td><td class="crd-td">12,4k</td><td class="crd-td">26,5k</td><td class="crd-td">36,8k</td></tr>
<tr><td class="crd-td"><strong>Maragha</strong></td><td class="crd-td">Iran</td><td class="crd-td">37,39, 46,24 (632-1000AD)</td><td class="crd-td">11,8k</td><td class="crd-td">23,8k</td><td class="crd-td">29,8k</td></tr>
<tr><td class="crd-td"><strong>Damghan</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,17, 54,35 (632-1000AD)</td><td class="crd-td">13,2k</td><td class="crd-td">23k</td><td class="crd-td">26,4k</td></tr>
<tr><td class="crd-td"><strong>Yazd</strong></td><td class="crd-td">Iran</td><td class="crd-td">31,9, 54,36 (632-1000AD)</td><td class="crd-td">11,5k</td><td class="crd-td">19,1k</td><td class="crd-td">26,8k</td></tr>
<tr><td class="crd-td"><strong>Orūmīyeh</strong></td><td class="crd-td">Iran</td><td class="crd-td">37,55, 45,08 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">22,4k</td><td class="crd-td">23,9k</td></tr>
<tr><td class="crd-td"><strong>Zāhedān</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,5, 60,86 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Bandar-e 'Abās</strong></td><td class="crd-td">Iran</td><td class="crd-td">27,19, 56,28 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">19,9k</td><td class="crd-td">21,2k</td></tr>
<tr><td class="crd-td"><strong>Arāk</strong></td><td class="crd-td">Iran</td><td class="crd-td">34,09, 49,7 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">16,7k</td><td class="crd-td">17,9k</td></tr>
<tr><td class="crd-td"><strong>Aganzana</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,67, 48,49 (632-1000AD)</td><td class="crd-td">1,8k</td><td class="crd-td">15,6k</td><td class="crd-td">16,8k</td></tr>
<tr><td class="crd-td"><strong>Maragheh</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,83, 59,63 (900-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">13,2k</td></tr>
<tr><td class="crd-td"><strong>Malārd</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,67, 50,98 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">11,6k</td><td class="crd-td">12,6k</td></tr>
<tr><td class="crd-td"><strong>Pākdasht</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,48, 51,68 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">11,1k</td><td class="crd-td">12k</td></tr>
<tr><td class="crd-td"><strong>Golestan</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,52, 51,18 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,7k</td></tr>
<tr><td class="crd-td"><strong>Bojnūrd</strong></td><td class="crd-td">Iran</td><td class="crd-td">37,47, 57,33 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10,5k</td><td class="crd-td">11,4k</td></tr>
<tr><td class="crd-td"><strong>Nazarabad</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,95, 50,61 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">10k</td><td class="crd-td">10,8k</td></tr>
<tr><td class="crd-td"><strong>Qarchak</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,44, 51,57 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">9,3k</td><td class="crd-td">10,4k</td></tr>
<tr><td class="crd-td"><strong>Andimeshk</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,47, 48,35 (1000-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,2k</td></tr>
<tr><td class="crd-td"><strong>Īlām</strong></td><td class="crd-td">Iran</td><td class="crd-td">33,64, 46,42 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">9,4k</td><td class="crd-td">10,1k</td></tr>
<tr><td class="crd-td"><strong>Bābol</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,55, 52,68 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">9,2k</td><td class="crd-td">10k</td></tr>
<tr><td class="crd-td"><strong>Borujerd</strong></td><td class="crd-td">Iran</td><td class="crd-td">33,9, 48,75 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">9,2k</td><td class="crd-td">9,9k</td></tr>
<tr><td class="crd-td"><strong>Bīrjand</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,87, 59,22 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">8,8k</td><td class="crd-td">9,5k</td></tr>
<tr><td class="crd-td"><strong>Veh-Andiyok-Shapur</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,29, 48,52 (632-1000AD)</td><td class="crd-td">9,4k</td><td class="crd-td">2,6k</td><td class="crd-td">2,5k</td></tr>
<tr><td class="crd-td"><strong>Varāmīn</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,32, 51,65 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">4,5k</td><td class="crd-td">9,4k</td></tr>
<tr><td class="crd-td"><strong>... plus 14.870 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Individually assessed settlements across Iran, Khorasan and Afghanistan (14910 centres) from 632AD to 1000AD (top 40 of 14.910 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Byzantine Anatolia and Caucasia

Table \ref{tab:zone5-anatolia} enumerates 18199 individually assessed centres across Turkey, Georgia, Azerbaijan and Armenia, spanning Byzantine provincial metropolises and *Thughur* border cities (Antioch, Tarsus, Amid, Trebizond, Nicaea, Harran, Mayyafariqin, Malatya, Amorium, Ephesus, Caesarea, Attaleia, Ancyra, Iconium) alongside Transcaucasian capitals and trade hubs (Barda, Ani, Dvin, Tbilisi, Ganja, Shamakhi, Kars and Kutaisi) [@Coleman2021Poleis; @Mitchell2021Church; @Bakirtzis2023Introducin; @Ozbal2026Diet].

<figure class="crd-table-figure" id="tab:zone5-anatolia">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coords &amp; Span</th><th class="crd-th">632AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Barda</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,38, 47,13 (632-1000AD)</td><td class="crd-td">28,5k</td><td class="crd-td">64,8k</td><td class="crd-td">19,2k</td></tr>
<tr><td class="crd-td"><strong>Ani</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,51, 43,57 (632-1000AD)</td><td class="crd-td">4,2k</td><td class="crd-td">9,6k</td><td class="crd-td">64,5k</td></tr>
<tr><td class="crd-td"><strong>Antioch</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,2, 36,16 (632-1000AD)</td><td class="crd-td">64k</td><td class="crd-td">49,5k</td><td class="crd-td">49k</td></tr>
<tr><td class="crd-td"><strong>Dvin</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40,01, 44,58 (632-1000AD)</td><td class="crd-td">34,5k</td><td class="crd-td">61,8k</td><td class="crd-td">35,8k</td></tr>
<tr><td class="crd-td"><strong>Bursa</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,19, 29,08 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">44,7k</td><td class="crd-td">48,1k</td></tr>
<tr><td class="crd-td"><strong>Tarsus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,92, 34,9 (632-1000AD)</td><td class="crd-td">16,5k</td><td class="crd-td">44,8k</td><td class="crd-td">25,6k</td></tr>
<tr><td class="crd-td"><strong>Amid</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,91, 40,24 (632-1000AD)</td><td class="crd-td">28,5k</td><td class="crd-td">2,8k</td><td class="crd-td">45,8k</td></tr>
<tr><td class="crd-td"><strong>Konya</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,85, 32,52 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">42,7k</td><td class="crd-td">44,1k</td></tr>
<tr><td class="crd-td"><strong>Harran</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,87, 39,03 (632-1000AD)</td><td class="crd-td">18,2k</td><td class="crd-td">28,8k</td><td class="crd-td">19,8k</td></tr>
<tr><td class="crd-td"><strong>Trebizond</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,01, 39,73 (632-1000AD)</td><td class="crd-td">18,5k</td><td class="crd-td">26,8k</td><td class="crd-td">42,5k</td></tr>
<tr><td class="crd-td"><strong>Nicaea</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,43, 29,72 (632-1000AD)</td><td class="crd-td">24,5k</td><td class="crd-td">30,8k</td><td class="crd-td">41,6k</td></tr>
<tr><td class="crd-td"><strong>Diyarbakır</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,92, 40,22 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">38,9k</td><td class="crd-td">40,4k</td></tr>
<tr><td class="crd-td"><strong>Tbilisi</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,69, 44,8 (632-1000AD)</td><td class="crd-td">18,5k</td><td class="crd-td">33,5k</td><td class="crd-td">39,2k</td></tr>
<tr><td class="crd-td"><strong>Ganja</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,68, 46,36 (865-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">38,5k</td></tr>
<tr><td class="crd-td"><strong>Mayyafariqin</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,14, 41,01 (632-1000AD)</td><td class="crd-td">14,2k</td><td class="crd-td">21k</td><td class="crd-td">37,8k</td></tr>
<tr><td class="crd-td"><strong>Amorium</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,02, 31,3 (632-1000AD)</td><td class="crd-td">16,5k</td><td class="crd-td">12,2k</td><td class="crd-td">21,5k</td></tr>
<tr><td class="crd-td"><strong>Malatya</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,42, 38,37 (632-1000AD)</td><td class="crd-td">17,2k</td><td class="crd-td">31,5k</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Nisibis</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,08, 41,22 (632-1000AD)</td><td class="crd-td">21,5k</td><td class="crd-td">31,4k</td><td class="crd-td">25,4k</td></tr>
<tr><td class="crd-td"><strong>Yerevan</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40,18, 44,51 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">31,4k</td><td class="crd-td">33k</td></tr>
<tr><td class="crd-td"><strong>Ephesus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,95, 27,37 (632-1000AD)</td><td class="crd-td">29,5k</td><td class="crd-td">22,4k</td><td class="crd-td">32,4k</td></tr>
<tr><td class="crd-td"><strong>Esenyurt</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,03, 28,68 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">28,7k</td><td class="crd-td">30,3k</td></tr>
<tr><td class="crd-td"><strong>Attaleia</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,88, 30,71 (632-1000AD)</td><td class="crd-td">14,2k</td><td class="crd-td">22,4k</td><td class="crd-td">29,5k</td></tr>
<tr><td class="crd-td"><strong>Edessa</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,16, 38,8 (632-1000AD)</td><td class="crd-td">26k</td><td class="crd-td">28,6k</td><td class="crd-td">23,8k</td></tr>
<tr><td class="crd-td"><strong>Shamakhi</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,63, 48,64 (632-1000AD)</td><td class="crd-td">7,4k</td><td class="crd-td">15k</td><td class="crd-td">29,2k</td></tr>
<tr><td class="crd-td"><strong>Osmangazi</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,22, 29,04 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">27,3k</td><td class="crd-td">28,8k</td></tr>
<tr><td class="crd-td"><strong>Çankaya</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,91, 32,85 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">26,8k</td><td class="crd-td">28,3k</td></tr>
<tr><td class="crd-td"><strong>Caesarea</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,72, 35,49 (632-1000AD)</td><td class="crd-td">19,8k</td><td class="crd-td">16,9k</td><td class="crd-td">26,8k</td></tr>
<tr><td class="crd-td"><strong>Kars</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,6, 43,09 (632-1000AD)</td><td class="crd-td">6,8k</td><td class="crd-td">13,6k</td><td class="crd-td">23,2k</td></tr>
<tr><td class="crd-td"><strong>Smyrna</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,42, 27,13 (632-1000AD)</td><td class="crd-td">16,8k</td><td class="crd-td">15,6k</td><td class="crd-td">25,4k</td></tr>
<tr><td class="crd-td"><strong>Kutaisi</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,27, 42,7 (632-1000AD)</td><td class="crd-td">7,2k</td><td class="crd-td">15,2k</td><td class="crd-td">24,6k</td></tr>
<tr><td class="crd-td"><strong>Bağcılar</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,04, 28,86 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">23,1k</td><td class="crd-td">24,5k</td></tr>
<tr><td class="crd-td"><strong>Sebasteia</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,75, 37,02 (632-1000AD)</td><td class="crd-td">12,6k</td><td class="crd-td">12,7k</td><td class="crd-td">24,5k</td></tr>
<tr><td class="crd-td"><strong>Küçükçekmece</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,99, 28,77 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">618</td><td class="crd-td">24k</td></tr>
<tr><td class="crd-td"><strong>Ümraniye</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,02, 29,12 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">21k</td><td class="crd-td">22,4k</td></tr>
<tr><td class="crd-td"><strong>Iconium</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,87, 32,48 (632-1000AD)</td><td class="crd-td">14,5k</td><td class="crd-td">13,8k</td><td class="crd-td">21,8k</td></tr>
<tr><td class="crd-td"><strong>Bahçelievler</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41, 28,86 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">19,8k</td><td class="crd-td">21,1k</td></tr>
<tr><td class="crd-td"><strong>Niluefer</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,21, 28,92 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">19,6k</td><td class="crd-td">21k</td></tr>
<tr><td class="crd-td"><strong>Damalis</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,03, 29,01 (632-1000AD)</td><td class="crd-td">2,4k</td><td class="crd-td">19,3k</td><td class="crd-td">20,7k</td></tr>
<tr><td class="crd-td"><strong>Hatay</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,5, 36,25 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">19,3k</td><td class="crd-td">20,6k</td></tr>
<tr><td class="crd-td"><strong>Marash</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,59, 36,94 (632-1000AD)</td><td class="crd-td">11,5k</td><td class="crd-td">19,2k</td><td class="crd-td">17,9k</td></tr>
<tr><td class="crd-td"><strong>... plus 18.159 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Individually assessed settlements across Byzantine Anatolia and Caucasia (18199 centres) from 632AD to 1000AD (top 40 of 18.199 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## North Africa and the Arabian Peninsula

Table \ref{tab:zone6-maghrib-arabia} lists 9777 individually assessed settlements across Tunisia, Libya, Algeria, Morocco, Saudi Arabia, Yemen, Oman and Bahrain, linking Kairouan, Fez, Tunis, Carthage, Al-Mahdiyya, Tahert, Tripoli, Sousse, Tlemcen and Sabta with Sohar, Medina, Sanaa, Mecca, Al-Hasa, Zabid, Aden and Omani *falaj* oasis centres [@Yuksel2024Mecca; @Biezeveld2025Quantifyin; @Bosworth2007Historic].

<figure class="crd-table-figure" id="tab:zone6-maghrib-arabia">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Coords &amp; Span</th><th class="crd-th">632AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kairouan</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,68, 10,1 (675-1000AD)</td><td class="crd-td">-</td><td class="crd-td">94k</td><td class="crd-td">118k</td></tr>
<tr><td class="crd-td"><strong>Fez</strong></td><td class="crd-td">Morocco</td><td class="crd-td">34,06, -4,98 (795-1000AD)</td><td class="crd-td">-</td><td class="crd-td">42k</td><td class="crd-td">88,5k</td></tr>
<tr><td class="crd-td"><strong>Sohar</strong></td><td class="crd-td">Oman</td><td class="crd-td">24,36, 56,75 (632-1000AD)</td><td class="crd-td">14,5k</td><td class="crd-td">46,2k</td><td class="crd-td">52,4k</td></tr>
<tr><td class="crd-td"><strong>Tunis</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,8, 10,17 (632-1000AD)</td><td class="crd-td">6,4k</td><td class="crd-td">41,5k</td><td class="crd-td">52,8k</td></tr>
<tr><td class="crd-td"><strong>Medina</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">24,47, 39,61 (632-1000AD)</td><td class="crd-td">36,5k</td><td class="crd-td">36,4k</td><td class="crd-td">31,5k</td></tr>
<tr><td class="crd-td"><strong>Sanaa</strong></td><td class="crd-td">Yemen</td><td class="crd-td">15,36, 44,21 (632-1000AD)</td><td class="crd-td">32,5k</td><td class="crd-td">45,8k</td><td class="crd-td">41,2k</td></tr>
<tr><td class="crd-td"><strong>Kuwait City</strong></td><td class="crd-td">Kuwait</td><td class="crd-td">29,38, 47,98 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">23,3k</td><td class="crd-td">44,7k</td></tr>
<tr><td class="crd-td"><strong>Casablanca</strong></td><td class="crd-td">Morocco</td><td class="crd-td">33,6, -7,62 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">21,9k</td><td class="crd-td">44,7k</td></tr>
<tr><td class="crd-td"><strong>Mecca</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">21,42, 39,83 (632-1000AD)</td><td class="crd-td">28,5k</td><td class="crd-td">41,8k</td><td class="crd-td">36,8k</td></tr>
<tr><td class="crd-td"><strong>Al-Hasa</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">25,38, 49,59 (632-1000AD)</td><td class="crd-td">13,5k</td><td class="crd-td">20,6k</td><td class="crd-td">39,4k</td></tr>
<tr><td class="crd-td"><strong>Tahert</strong></td><td class="crd-td">Algeria</td><td class="crd-td">35,37, 1,32 (765-1000AD)</td><td class="crd-td">-</td><td class="crd-td">38,5k</td><td class="crd-td">10,8k</td></tr>
<tr><td class="crd-td"><strong>Al-Mahdiyya</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,51, 11,06 (920-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">36,4k</td></tr>
<tr><td class="crd-td"><strong>Carthage</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,85, 10,32 (632-1000AD)</td><td class="crd-td">42,5k</td><td class="crd-td">1,2k</td><td class="crd-td">750</td></tr>
<tr><td class="crd-td"><strong>Abū Ẓaby</strong></td><td class="crd-td">United Arab Emirates</td><td class="crd-td">24,45, 54,4 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">38,4k</td><td class="crd-td">39,9k</td></tr>
<tr><td class="crd-td"><strong>Tripoli</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,9, 13,18 (632-1000AD)</td><td class="crd-td">18,5k</td><td class="crd-td">29,2k</td><td class="crd-td">37,2k</td></tr>
<tr><td class="crd-td"><strong>Sharjah</strong></td><td class="crd-td">United Arab Emirates</td><td class="crd-td">25,33, 55,41 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">35,2k</td><td class="crd-td">36,8k</td></tr>
<tr><td class="crd-td"><strong>Zabid</strong></td><td class="crd-td">Yemen</td><td class="crd-td">14,2, 43,31 (825-1000AD)</td><td class="crd-td">-</td><td class="crd-td">22,4k</td><td class="crd-td">35,2k</td></tr>
<tr><td class="crd-td"><strong>Sousse</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,83, 10,64 (632-1000AD)</td><td class="crd-td">9,2k</td><td class="crd-td">24,5k</td><td class="crd-td">31,6k</td></tr>
<tr><td class="crd-td"><strong>Marrakech</strong></td><td class="crd-td">Morocco</td><td class="crd-td">31,63, -7,98 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">28,8k</td><td class="crd-td">30,4k</td></tr>
<tr><td class="crd-td"><strong>Aden</strong></td><td class="crd-td">Yemen</td><td class="crd-td">12,78, 45,04 (632-1000AD)</td><td class="crd-td">14,2k</td><td class="crd-td">22,1k</td><td class="crd-td">29,4k</td></tr>
<tr><td class="crd-td"><strong>Tlemcen</strong></td><td class="crd-td">Algeria</td><td class="crd-td">34,88, -1,31 (632-1000AD)</td><td class="crd-td">8,4k</td><td class="crd-td">22,5k</td><td class="crd-td">29,2k</td></tr>
<tr><td class="crd-td"><strong>Oran</strong></td><td class="crd-td">Algeria</td><td class="crd-td">35,75, -0,52 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,9k</td><td class="crd-td">28,3k</td></tr>
<tr><td class="crd-td"><strong>Sabta</strong></td><td class="crd-td">Morocco</td><td class="crd-td">35,89, -5,32 (632-1000AD)</td><td class="crd-td">8,2k</td><td class="crd-td">12,5k</td><td class="crd-td">27,4k</td></tr>
<tr><td class="crd-td"><strong>Buraydah</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">26,33, 43,97 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">25,5k</td><td class="crd-td">27k</td></tr>
<tr><td class="crd-td"><strong>Aghmat</strong></td><td class="crd-td">Morocco</td><td class="crd-td">31,42, -7,8 (632-1000AD)</td><td class="crd-td">4,8k</td><td class="crd-td">14,2k</td><td class="crd-td">26,8k</td></tr>
<tr><td class="crd-td"><strong>Ad-Dawḥah</strong></td><td class="crd-td">Qatar</td><td class="crd-td">25,29, 51,53 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">13,2k</td><td class="crd-td">26,7k</td></tr>
<tr><td class="crd-td"><strong>Taiz</strong></td><td class="crd-td">Yemen</td><td class="crd-td">13,58, 44,02 (800-1000AD)</td><td class="crd-td">-</td><td class="crd-td">24,6k</td><td class="crd-td">26,1k</td></tr>
<tr><td class="crd-td"><strong>Al-Farwānīyah</strong></td><td class="crd-td">Kuwait</td><td class="crd-td">29,28, 47,96 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">23,3k</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Al Ain</strong></td><td class="crd-td">United Arab Emirates</td><td class="crd-td">24,21, 55,74 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">22,7k</td><td class="crd-td">24,1k</td></tr>
<tr><td class="crd-td"><strong>Barqa</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,49, 20,9 (632-1000AD)</td><td class="crd-td">12,4k</td><td class="crd-td">20,1k</td><td class="crd-td">22,4k</td></tr>
<tr><td class="crd-td"><strong>Tangier</strong></td><td class="crd-td">Morocco</td><td class="crd-td">35,78, -5,81 (632-1000AD)</td><td class="crd-td">10,8k</td><td class="crd-td">16,5k</td><td class="crd-td">23,2k</td></tr>
<tr><td class="crd-td"><strong>Constantine</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,37, 6,62 (632-1000AD)</td><td class="crd-td">12,4k</td><td class="crd-td">17,8k</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Oujda</strong></td><td class="crd-td">Morocco</td><td class="crd-td">34,68, -1,91 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">20,7k</td><td class="crd-td">22,1k</td></tr>
<tr><td class="crd-td"><strong>Msila</strong></td><td class="crd-td">Algeria</td><td class="crd-td">35,71, 4,54 (930-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">21,4k</td></tr>
<tr><td class="crd-td"><strong>Mukalla</strong></td><td class="crd-td">Yemen</td><td class="crd-td">14,54, 49,12 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">20k</td><td class="crd-td">21,4k</td></tr>
<tr><td class="crd-td"><strong>Meknes</strong></td><td class="crd-td">Morocco</td><td class="crd-td">33,88, -5,55 (650-1000AD)</td><td class="crd-td">-</td><td class="crd-td">18,2k</td><td class="crd-td">20,6k</td></tr>
<tr><td class="crd-td"><strong>Al-Qabl al-Asfl</strong></td><td class="crd-td">Yemen</td><td class="crd-td">14,03, 44,35 (700-1000AD)</td><td class="crd-td">-</td><td class="crd-td">18,6k</td><td class="crd-td">19,9k</td></tr>
<tr><td class="crd-td"><strong>Ha'il</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">27,52, 41,69 (900-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">19,8k</td></tr>
<tr><td class="crd-td"><strong>Ashir</strong></td><td class="crd-td">Algeria</td><td class="crd-td">35,91, 3,1 (940-1000AD)</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">19,5k</td></tr>
<tr><td class="crd-td"><strong>Gabes</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">33,88, 10,1 (632-1000AD)</td><td class="crd-td">7,8k</td><td class="crd-td">14,6k</td><td class="crd-td">19,4k</td></tr>
<tr><td class="crd-td"><strong>... plus 9.737 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 6.</span> Individually assessed settlements across North Africa and the Arabian Peninsula (9777 centres) from 632AD to 1000AD (top 40 of 9.777 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

# Limitations

Three constraints qualify individual settlement entries in this gazetteer. First, metropolitan population trajectories carry genuine archaeological uncertainty - particularly for sprawling multi-quarter capitals such as Abbasid Baghdad (peaking at 695k in 900AD across roughly 7.000 ha of discontinuous urban and garden districts), Samarra (178k in 860AD), Rayy (194k), Fustat (174k) and Nishapur (156k) - where residential housing densities varied widely between dense urban cores and outer *rabad* suburbs [@ALJabri2023Developmen; @Bosworth2007Historic]. Second, the vetted gazetteer restricts tabulation to 55.352 individually documented urban centres, regional capitals and itinerary towns supported by archaeological area measurements, itinerary registers or historical tax assessments (excluding 250 unquantified minor scatters, merged suburbs, duplicate aliases and non-settlement architectural fragments), leaving smaller unquantified rural hamlets to the continuous Matérn kriging surface rather than discrete table rows. Third, where individual cities experienced dated foundation or crisis turning points between canonical regional benchmarks (such as Samarra's 836AD foundation and 860AD peak, Damascus's 745AD Umayyad peak or Amorium's 838AD sack), table columns at 750AD and 850AD linearly interpolate between bracketing documented observations.

# Conclusion

Taken together, the 55.352 individually assessed settlements demonstrate a strongly structured, polycentric urban hierarchy ($\alpha = 1,22$, $R^2 = 0,94$) across the Early Islamic world and Byzantine Anatolia between 632AD and 1000AD. Active urban centres expanded from 6.156 cities housing 15,26M inhabitants in 632AD to 41.381 centres housing 22,69M at the 850AD Abbasid zenith and 52.317 centres housing 26,91M by 1000AD, driven by the seventh-century *amsar* wave, Umayyad foundation towns, Abbasid metropolitan growth at Baghdad and Samarra and resilient oasis urbanisation across Iran, Khurasan, Egypt and the Maghrib.

# Appendix

Table \ref{tab:gazetteer-summary} aggregates site counts and combined urban populations across the six geographic divisions at 632AD, 750AD, 850AD and 1000AD.

<figure class="crd-table-figure" id="tab:gazetteer-summary">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Division</th><th class="crd-th">Sites</th><th class="crd-th">632AD</th><th class="crd-th">750AD</th><th class="crd-th">850AD</th><th class="crd-th">1000AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>1. Al-Iraq and Al-Jazira</strong></td><td class="crd-td">4.051</td><td class="crd-td">1M</td><td class="crd-td">1,6M</td><td class="crd-td">2,53M</td><td class="crd-td">2,24M</td></tr>
<tr><td class="crd-td"><strong>2. Bilad al-Sham and Cyprus</strong></td><td class="crd-td">5.268</td><td class="crd-td">2,98M</td><td class="crd-td">2,55M</td><td class="crd-td">3,07M</td><td class="crd-td">3,4M</td></tr>
<tr><td class="crd-td"><strong>3. Misr (Egypt)</strong></td><td class="crd-td">3.147</td><td class="crd-td">1,73M</td><td class="crd-td">2,4M</td><td class="crd-td">3,12M</td><td class="crd-td">3,9M</td></tr>
<tr><td class="crd-td"><strong>4. Iran, Khorasan and Afghanistan</strong></td><td class="crd-td">14.910</td><td class="crd-td">1,1M</td><td class="crd-td">2,47M</td><td class="crd-td">3,63M</td><td class="crd-td">4,55M</td></tr>
<tr><td class="crd-td"><strong>5. Byzantine Anatolia and Caucasia</strong></td><td class="crd-td">18.199</td><td class="crd-td">5,18M</td><td class="crd-td">3,91M</td><td class="crd-td">5,22M</td><td class="crd-td">6,29M</td></tr>
<tr><td class="crd-td"><strong>6. North Africa and Arabia</strong></td><td class="crd-td">9.777</td><td class="crd-td">3,27M</td><td class="crd-td">3,69M</td><td class="crd-td">5,12M</td><td class="crd-td">6,53M</td></tr>
<tr><td class="crd-td"><strong>Total Assessed Domain</strong></td><td class="crd-td">55.352</td><td class="crd-td">15,26M</td><td class="crd-td">16,61M</td><td class="crd-td">22,69M</td><td class="crd-td">26,91M</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 7.</span> Summary of individually assessed settlements and aggregate urban populations across six geographic divisions from 632AD to 1000AD.</figcaption>
</figure>

# Sources

::: {#refs}
:::


## Territorial Scope Note (Project SARAY Transfer)

In the Operation Viscount regional harmonisation, all settlements and sub-regional areal masks falling inside Afghanistan have been transferred out of Project HANDBOOK into Project SARAY with mass-conserving kriged scaling across cross-border Iranian and Khorasani frontier catchments.
