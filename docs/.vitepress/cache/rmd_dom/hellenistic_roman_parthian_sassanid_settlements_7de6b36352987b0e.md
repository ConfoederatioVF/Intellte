---
title: "Hellenistic, Roman and Parthian-Sassanid Eras"
subtitle: "Settlement Gazetteer of 15.862 Individually Assessed Classical Settlements, 539BC-632AD"
date: "22 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: hellenistic_roman_parthian_sassanid_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_hellenistic_roman_parthian_sassanid_spatial.png"
hero_caption: "Spatial distribution of 15.862 individually assessed classical settlements across eleven classical subregions from 539BC to 632AD."
hero_label: "fig:hero-hellenistic-roman-parthian-sassanid-settlements"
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

This gazetteer compiles coordinates, occupation spans and case-by-case evidence-assessed populations for 15.862 classical and late-antique settlements across North Africa, Southwest Asia, Iran, Afghanistan and Caucasia between 539BC and 632AD. Compiled out of 16.112 evaluated candidates after excluding 250 architectural sub-loci, fortification gates, sanctuary fragments and duplicate records with zero crowd-sourced fallback entries, the enriched catalogue anchors the spatial distribution of HANDBOOK across 24 modern countries and eleven classical subregions. Ranked by volume, the six geographic blocks comprise the Levant and Arabian Peninsula (5.317 settlements), Anatolia and Cyprus (3.367 settlements), Mesopotamia and Iran (3.006 settlements), Egypt (1.788 settlements), Carthage, the Maghreb and Libya (1.691 settlements) and Classical Caucasia alongside Greco-Bactrian and Kushan Afghanistan (389 settlements). Across all 15.862 individually assessed settlements, peak populations span 54 to 465k inhabitants (Roman Alexandria), followed by Ctesiphon (415k), Antioch-on-the-Orontes (348k), Carthage (312k), Seleucia-on-the-Tigris (286k), Ephesus (192k), Babylon (146k), Pergamon (142k), Smyrna (126k), Antiochia (111,7k), Apamea (108k) and Tarsus (88,5k). Together with regional census papyri, epigraphic municipal registers, Matérn ($\nu = 3/2$) kriging surfaces and pycnophylactic subadministrative boundaries from geoBoundaries [@Runfola2020GeoBoundaries], these urban trajectories chart the rise of Hellenistic *poleis*, Roman provincial *municipia* and Sassanid hydraulic capitals prior to the Justinianic Plague and the transitions of 632AD.

# Background

Archaeological and documentary evidence for classical urbanism across the Near East and North Africa exhibits profound regional contrasts in preservation and survey coverage. In Egypt, dry-climate papyri from the Arsinoite, Oxyrhynchite and Hermopolite nomes record individual villages, tax rosters and household compositions down to named streets and canals [@Bagnall2020Missing; @Abdelwahed2019Alabanthis; @Hoogendijk2023Greek]. Along the Mediterranean rim of Tunisia, Libya, Syria and western Anatolia, monumental stone architecture, civic inscriptions and intensive regional field surveys permit dense mapping of Hellenistic and Roman urban hierarchies [@Mrozewicz2013Flavian; @Fabian2021Economic; @Carlsen2022Roman].

East of the Euphrates and across the Iranian plateau, Bactria and Caucasia, mudbrick architecture and deep alluvial burial demand reliance on regional canal surveys, fort inventories and strategic trade-corridor excavations [@Farrokh2023Survey; @Spengler2021Journey; @Zakrzewski2025Defining]. In arid interior basins such as Roman Palmyra and Garamantian Fezzan, oasis archaeology demonstrates how engineered qanats, cisterns and wadi dams sustained sizeable urban nuclei in hyper-arid landscapes [@Jimenez2022Food; @Mattingly2020Introducti; @Anonymous2020Urbanisati]. This gazetteer brings those disparate regional registers into a single uniform schema spanning 539BC to 632AD.

# Methodology

## Evidence-Based Selection and Provenance Filtering

Every settlement in this gazetteer was assessed from primary archaeological and historical evidence—harmonising baseline monograph estimates with the OXREP Roman Cities Database (Hanson 2016), the Stanford POLIS Greek *poleis* inventory, the Egypt Exploration Society (EES) Delta Survey, From Villages to Empires (Titolo and Palmisano 2025), the Near East Holocene Urban Settlement Database (Palmisano et al. 2021), the Near East Radiocarbon Database (NERD), the C-Turkey chronometric register, DARMC and Euratlas—anchored to excavated walled intramural footprints, period urban density schedules, theatre and amphitheatre capacities, Roman Egyptian census papyri, civic grain-dole rolls and regional excavation monographs [@Reden2019Documentar; @Reden2021Economic; @Capponi2024Augustus]. Candidate auditing of 16.112 evaluated records removed 250 non-settlement architectural fragments (isolated gates, shrines, necropolises, palaces and insulae) and coordinate duplicates, yielding 15.862 individually assessed classical settlements across all eleven subregions and 24 modern countries with 0% reliance on crowd-sourced fallback databases.

Longitudinal series track each city across its documented occupation window between 539BC and 632AD, incorporating historical foundation dates (such as Alexandria in 331BC, Antioch-on-the-Orontes and Apamea in 300BC, Seleucia-on-the-Tigris in 305BC, Ctesiphon in 129BC, Antinoopolis in 130AD, Gor in 220AD, Gundeshapur in 271AD, Dvin in 335AD and Tbilisi in 458AD) alongside major sieges, earthquakes, harbour silting and abandonment horizons, verified for spatial containment against geoBoundaries polygons [@Runfola2020GeoBoundaries].

## Urban Assessment, Kriging Integration and Grouping

Instead of compressing cities beneath an artificial uniform ceiling, each catalogued entry represents a coherent classical settlement assessed on its own historical and archaeological footprint, spanning 54 to 465k at Alexandria. These urban anchors complement HANDBOOK's continuous 5-arcminute population surfaces constructed from 27.539 horizon-specific archaeological records via metric-isotropic radial geodesic distance fields and non-stationary Matérn ($\nu = 3/2$) kriging ($\tau_1 = 1,35$, $\tau_2 = 2,9025$, $c_0 = 0,04$, $R^2 = 0,9993$), while pycnophylactic disaggregation enforces exact mass conservation across 29 historical and 2.629 modern subadministrative units [@Runfola2020GeoBoundaries].

For presentation in the tables below, the 15.862 settlements are grouped into six geographic blocks matching the regional demographic narrative: Anatolia and Cyprus (3.367 settlements); Carthage, the Maghreb and Libya (1.691 settlements); Egypt (1.788 settlements); the Levant and Arabian Peninsula (5.317 settlements); Mesopotamia and Iran (3.006 settlements); and Classical Caucasia alongside Greco-Bactrian and Kushan Afghanistan (389 settlements). Within each table, entries are ordered descending by peak assessed population and alphabetically by site name.

# Testing and Validation

To verify internal consistency across the full 15.862-settlement corpus, rank-size behaviour was evaluated across all eleven classical subregions. Figure \ref{fig:gazetteer-ranksize} displays the resulting log-log rank-size curve alongside the twelve largest cities by peak population: Alexandria (465k), Ctesiphon (415k), Antioch-on-the-Orontes (348k), Carthage (312k), Seleucia-on-the-Tigris (286k), Ephesus (192k), Babylon (146k), Pergamon (142k), Smyrna (126k), Antiochia (111,7k), Apamea (108k) and Tarsus (88,5k). Removing non-settlement fragments and integrating surveyed Delta towns, Greek *poleis* and OXREP municipal areas yields a steep OLS rank-size slope of $\alpha = 1,32$ ($R^2 = 0,80$), reflecting a polycentric trans-imperial hierarchy stretching from small coastal and oasis towns to Mediterranean, Nilotic, Mesopotamian, Iranian and Kushan metropolises.

Temporal occupancy checks show 10.396 active settlements at the 539BC Achaemenid baseline, expanding to 11.051 by 300BC during the Hellenistic urban wave, 14.146 in 200AD at the Roman-Parthian-Kushan apogee and 10.915 in 500AD following Sassanid and Late Antique royal foundations, before easing to 6.216 in 632AD after the abandonment of Red Sea, Euphrates and Arabian caravan sites such as Myos Hormos, Berenike, Dura-Europos, Hatra, Hegra, Qaryat al-Faw, Thaj and Sumhuram. Coordinate integrity checks confirm 100% spatial containment within the classical domain mask and zero duplicate coordinate-name collisions.

<figure class="crd-figure-block" id="fig:gazetteer-ranksize">
<img class="crd-figure-img" src="/artefacts/project_handbook/1.0-hellenistic-roman-parthian-sassanid-settlements/fig4_hellenistic_roman_parthian_sassanid_settlements.png" alt="fig:gazetteer-ranksize" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Rank-size curve across all 15.862 individually assessed classical settlements and top twelve cities by peak population.</figcaption>
</figure>

# Results

## Anatolia and Cyprus

Table \ref{tab:gaz-anatolia} catalogues 3.367 individually assessed settlements across Turkey (3.146) and Cyprus (221), spanning Ionian, Bithynian, Lydian, Pamphylian, Cilician, Cappadocian, Pontic and Cypriot landscapes (including Antioch-on-the-Orontes and Upper Mesopotamian border cities Edessa, Nisibis, Amida, Carrhae and Tigranocerta within modern Turkey) [@Fabian2021Economic; @Carlsen2022Roman]. Major coastal metropoleis—Antioch-on-the-Orontes (348k), Ephesus (192k), Pergamon (142k), Smyrna (126k), Tarsus (88,5k), Nicomedia (82,5k), Alexandria Troas (71,2k), Chios (68k), Kalchedon (63,4k), Cyzicus (58,5k), Salamis Cyprus (57,4k) and Miletus (48,5k)—sit alongside inland crossroads including Sardis (78k), Ancyra (54,2k), Nicaea (52,4k), Caesarea Mazaca (48,6k), Laodicea on the Lycus (44,8k) and Aphrodisias (22,8k).

<figure class="crd-table-figure" id="tab:gaz-anatolia">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">Span</th><th class="crd-th">Peak Year</th><th class="crd-th">Peak Pop</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Antioch-on-the-Orontes</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,2; 36,16</td><td class="crd-td">300BC-632AD</td><td class="crd-td">164AD</td><td class="crd-td">339k</td></tr>
<tr><td class="crd-td"><strong>Ephesus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,94; 27,34</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">192k</td></tr>
<tr><td class="crd-td"><strong>Pergamon</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,13; 27,18</td><td class="crd-td">400BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">142k</td></tr>
<tr><td class="crd-td"><strong>Smyrna</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,42; 27,13</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">126k</td></tr>
<tr><td class="crd-td"><strong>Tarsus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,92; 34,9</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">88,5k</td></tr>
<tr><td class="crd-td"><strong>Nicomedia</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,77; 29,92</td><td class="crd-td">264BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">82,5k</td></tr>
<tr><td class="crd-td"><strong>Sardis</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,49; 28,04</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">78k</td></tr>
<tr><td class="crd-td"><strong>Alexandria</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,76; 26,15</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">71,2k</td></tr>
<tr><td class="crd-td"><strong>Chios</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,38; 26,13</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">68k</td></tr>
<tr><td class="crd-td"><strong>Kalchedon</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,98; 29,03</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">63,4k</td></tr>
<tr><td class="crd-td"><strong>Cyzicus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,38; 27,88</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">58,5k</td></tr>
<tr><td class="crd-td"><strong>Lampsakos</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,35; 26,7</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">58,5k</td></tr>
<tr><td class="crd-td"><strong>Salamis Cyprus</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">35,18; 33,9</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">57,4k</td></tr>
<tr><td class="crd-td"><strong>Edessa</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,16; 38,79</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">56,8k</td></tr>
<tr><td class="crd-td"><strong>Ancyra</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,94; 32,86</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">54,2k</td></tr>
<tr><td class="crd-td"><strong>Nicaea</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,43; 29,72</td><td class="crd-td">316BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">52,4k</td></tr>
<tr><td class="crd-td"><strong>Parion</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,42; 27,07</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">48,8k</td></tr>
<tr><td class="crd-td"><strong>Caesarea Mazaca</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,72; 35,48</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">48,6k</td></tr>
<tr><td class="crd-td"><strong>Miletus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,53; 27,28</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">48,5k</td></tr>
<tr><td class="crd-td"><strong>Nisibis</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,08; 41,22</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">46,8k</td></tr>
<tr><td class="crd-td"><strong>Tigranocerta</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,13; 41</td><td class="crd-td">77BC-632AD</td><td class="crd-td">77BC</td><td class="crd-td">45k</td></tr>
<tr><td class="crd-td"><strong>Laodicea on the Lycus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,84; 29,11</td><td class="crd-td">261BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">44,8k</td></tr>
<tr><td class="crd-td"><strong>Amida</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,91; 40,24</td><td class="crd-td">200BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">44,5k</td></tr>
<tr><td class="crd-td"><strong>Byzantium</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,01; 28,97</td><td class="crd-td">539BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">40,6k</td></tr>
<tr><td class="crd-td"><strong>Apollonia</strong></td><td class="crd-td">Turkey</td><td class="crd-td">41,22; 30,26</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">40,5k</td></tr>
<tr><td class="crd-td"><strong>Kios</strong></td><td class="crd-td">Turkey</td><td class="crd-td">40,43; 29,16</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">40,5k</td></tr>
<tr><td class="crd-td"><strong>Skepsis</strong></td><td class="crd-td">Turkey</td><td class="crd-td">39,83; 26,69</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">40,5k</td></tr>
<tr><td class="crd-td"><strong>Paphos</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">34,71; 32,58</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">38k</td></tr>
<tr><td class="crd-td"><strong>Anazarbus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,26; 35,91</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">36,8k</td></tr>
<tr><td class="crd-td"><strong>Halicarnassus</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,04; 27,42</td><td class="crd-td">539BC-632AD</td><td class="crd-td">350BC</td><td class="crd-td">36,5k</td></tr>
<tr><td class="crd-td"><strong>Sinope</strong></td><td class="crd-td">Turkey</td><td class="crd-td">42,03; 35,15</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">34,6k</td></tr>
<tr><td class="crd-td"><strong>Zeugma</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,06; 37,87</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">34,4k</td></tr>
<tr><td class="crd-td"><strong>Marion</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">35,04; 32,44</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">33,9k</td></tr>
<tr><td class="crd-td"><strong>Side</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,77; 31,39</td><td class="crd-td">500BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">32,6k</td></tr>
<tr><td class="crd-td"><strong>Samosata</strong></td><td class="crd-td">Turkey</td><td class="crd-td">37,58; 38,48</td><td class="crd-td">300BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">32,4k</td></tr>
<tr><td class="crd-td"><strong>Karpasia</strong></td><td class="crd-td">Cyprus</td><td class="crd-td">35,63; 34,37</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">31,4k</td></tr>
<tr><td class="crd-td"><strong>Erythrae</strong></td><td class="crd-td">Turkey</td><td class="crd-td">38,38; 26,48</td><td class="crd-td">539BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">30,4k</td></tr>
<tr><td class="crd-td"><strong>Perge</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,96; 30,85</td><td class="crd-td">400BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">29,4k</td></tr>
<tr><td class="crd-td"><strong>Cos</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,89; 27,29</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">27,6k</td></tr>
<tr><td class="crd-td"><strong>Carrhae</strong></td><td class="crd-td">Turkey</td><td class="crd-td">36,86; 39,03</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">26,4k</td></tr>
<tr><td class="crd-td"><strong>... plus 3.327 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Individually assessed classical settlements across Anatolia and Cyprus from 539BC to 632AD (3.367 settlements) (top 40 of 3.367 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Carthage, Maghreb and Libya

Table \ref{tab:gaz-maghreb} lists 1.691 individually assessed settlements across Tunisia (606), Libya (503), Algeria (455) and Morocco (127). Leading metropoleis and provincial capitals—Carthage (312k), Lepcis Magna (78,5k), Cyrene (58,2k), Hadrumetum (56,2k), Caesarea Mauretaniae (46,8k), Cirta (42,6k), Utica (42,5k), Thysdrus (38,6k), Ptolemais Cyrenaica (34,6k), Oea (28,8k), Hippo Regius (28,6k), Tingis (22,8k) and Volubilis (17,8k)—chart Flavian-Severan municipal urbanisation, olive-oil exports and *limes* garrisons [@Mrozewicz2013Flavian; @Toumi2025Agricultur; @Zakrzewski2025Defining], complementing Saharan oasis networks across interior Libya [@Mattingly2020Introducti; @Anonymous2020Urbanisati].

<figure class="crd-table-figure" id="tab:gaz-maghreb">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">Span</th><th class="crd-th">Peak Year</th><th class="crd-th">Peak Pop</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Carthage</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,85; 10,32</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">312k</td></tr>
<tr><td class="crd-td"><strong>Lepcis Magna</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,64; 14,29</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">78,5k</td></tr>
<tr><td class="crd-td"><strong>Cyrene</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,82; 21,86</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">58,2k</td></tr>
<tr><td class="crd-td"><strong>Hadrumetum</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,83; 10,64</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">56,2k</td></tr>
<tr><td class="crd-td"><strong>Caesarea Mauretaniae</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,61; 2,19</td><td class="crd-td">500BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">46,8k</td></tr>
<tr><td class="crd-td"><strong>Cirta</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,37; 6,61</td><td class="crd-td">400BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">42,6k</td></tr>
<tr><td class="crd-td"><strong>Utica</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">37,06; 10,06</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">42,5k</td></tr>
<tr><td class="crd-td"><strong>Thelepte</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">34,98; 8,59</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">39,9k</td></tr>
<tr><td class="crd-td"><strong>Thysdrus</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,3; 10,71</td><td class="crd-td">200BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">38,6k</td></tr>
<tr><td class="crd-td"><strong>Ptolemais Cyrenaica</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,71; 20,95</td><td class="crd-td">250BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">34,6k</td></tr>
<tr><td class="crd-td"><strong>Sicca Veneria</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,17; 8,71</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">28,9k</td></tr>
<tr><td class="crd-td"><strong>Oea</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,9; 13,18</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">28,8k</td></tr>
<tr><td class="crd-td"><strong>Hippo Regius</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,88; 7,75</td><td class="crd-td">500BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">28,6k</td></tr>
<tr><td class="crd-td"><strong>Rusicada</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,88; 6,9</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">28,1k</td></tr>
<tr><td class="crd-td"><strong>Uthina</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,61; 10,17</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">27,6k</td></tr>
<tr><td class="crd-td"><strong>Lambaesis</strong></td><td class="crd-td">Algeria</td><td class="crd-td">35,49; 6,26</td><td class="crd-td">81AD-632AD</td><td class="crd-td">200AD</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Sabratha</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,81; 12,48</td><td class="crd-td">500BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Tingis</strong></td><td class="crd-td">Morocco</td><td class="crd-td">35,79; -5,81</td><td class="crd-td">500BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Berenice Cyrenaica</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,12; 20,07</td><td class="crd-td">500BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">21,8k</td></tr>
<tr><td class="crd-td"><strong>Barke</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,5; 20,87</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">20,4k</td></tr>
<tr><td class="crd-td"><strong>Mactaris</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,85; 9,21</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">19,5k</td></tr>
<tr><td class="crd-td"><strong>Tipasa</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,59; 2,44</td><td class="crd-td">400BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">19,4k</td></tr>
<tr><td class="crd-td"><strong>Tacapae</strong></td><td class="crd-td">Libya</td><td class="crd-td">32,5; 14,5</td><td class="crd-td">1AD-600AD</td><td class="crd-td">300AD</td><td class="crd-td">18,4k</td></tr>
<tr><td class="crd-td"><strong>Volubilis</strong></td><td class="crd-td">Morocco</td><td class="crd-td">34,07; -5,55</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">17,8k</td></tr>
<tr><td class="crd-td"><strong>Numluli</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,52; 9,21</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">16,5k</td></tr>
<tr><td class="crd-td"><strong>Thignica</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,52; 9,36</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">16,3k</td></tr>
<tr><td class="crd-td"><strong>Thamugadi</strong></td><td class="crd-td">Algeria</td><td class="crd-td">35,48; 6,47</td><td class="crd-td">100AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">15,6k</td></tr>
<tr><td class="crd-td"><strong>Banasa</strong></td><td class="crd-td">Morocco</td><td class="crd-td">34,6; -6,12</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">15,3k</td></tr>
<tr><td class="crd-td"><strong>Ammaedara</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,57; 8,46</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">15,2k</td></tr>
<tr><td class="crd-td"><strong>Theveste</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,4; 8,12</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">14,9k</td></tr>
<tr><td class="crd-td"><strong>Bulla Regia</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,56; 8,76</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">14,6k</td></tr>
<tr><td class="crd-td"><strong>Cartenna</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,51; 1,31</td><td class="crd-td">300BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">12,6k</td></tr>
<tr><td class="crd-td"><strong>Icosium</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,77; 3,05</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">12,4k</td></tr>
<tr><td class="crd-td"><strong>Thugga</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,42; 9,22</td><td class="crd-td">400BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">12,2k</td></tr>
<tr><td class="crd-td"><strong>Althiburos</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,94; 8,83</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">12,2k</td></tr>
<tr><td class="crd-td"><strong>Thibilis</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,38; 7,25</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">12k</td></tr>
<tr><td class="crd-td"><strong>Cillium</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">35,17; 8,8</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,9k</td></tr>
<tr><td class="crd-td"><strong>Vaga</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">36,73; 9,18</td><td class="crd-td">400BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,9k</td></tr>
<tr><td class="crd-td"><strong>Saldae</strong></td><td class="crd-td">Algeria</td><td class="crd-td">36,76; 5,08</td><td class="crd-td">300BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>Gigthis</strong></td><td class="crd-td">Tunisia</td><td class="crd-td">33,54; 10,68</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>... plus 1.651 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Individually assessed classical settlements across Carthage, the Maghreb and Libya from 539BC to 632AD (1.691 settlements) (top 40 of 1.691 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Ptolemaic and Roman Egypt

Table \ref{tab:gaz-egypt} records 1.788 individually assessed Egyptian settlements stretching from Mediterranean and Delta ports through Memphis and the reclaimed Arsinoite Fayum basin to Upper Egypt and the Red Sea [@Dogaer2023Property; @Capponi2024Augustus; @Abdelwahed2019Alabanthis; @Choat2019Egypt]. Alexandria (465k) leads the urban hierarchy above Memphis (73k), Sais (51,5k), Arsinoe (43,8k), Hermopolis Magna (42,4k), Oxyrhynchus (35,6k), Antinoopolis (33,2k), Tanis (31,8k), Pelusium (29,6k), Ptolemais Hermiou (29,2k), Coptos (22,6k), Syene (16,9k) and the Indo-Roman Red Sea ports Berenike (8,9k) and Myos Hormos (6,2k), enriched with EES Delta Survey sites and cross-checked against surviving nome census and house-register papyri [@Bagnall2020Missing; @Winkler2025Cavalrymen].

<figure class="crd-table-figure" id="tab:gaz-egypt">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">Span</th><th class="crd-th">Peak Year</th><th class="crd-th">Peak Pop</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Alexandria</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,2; 29,92</td><td class="crd-td">331BC-632AD</td><td class="crd-td">164AD</td><td class="crd-td">445k</td></tr>
<tr><td class="crd-td"><strong>Memphis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,84; 31,25</td><td class="crd-td">539BC-632AD</td><td class="crd-td">539BC</td><td class="crd-td">73k</td></tr>
<tr><td class="crd-td"><strong>Sais</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,96; 30,77</td><td class="crd-td">539BC-632AD</td><td class="crd-td">539BC</td><td class="crd-td">51,5k</td></tr>
<tr><td class="crd-td"><strong>Arsinoe</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,31; 30,84</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">43,8k</td></tr>
<tr><td class="crd-td"><strong>Hermopolis Magna</strong></td><td class="crd-td">Egypt</td><td class="crd-td">27,78; 30,8</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">42,4k</td></tr>
<tr><td class="crd-td"><strong>Athribis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,47; 31,18</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">41,7k</td></tr>
<tr><td class="crd-td"><strong>Oxyrhynchus</strong></td><td class="crd-td">Egypt</td><td class="crd-td">28,54; 30,65</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">35,6k</td></tr>
<tr><td class="crd-td"><strong>Elephantine</strong></td><td class="crd-td">Egypt</td><td class="crd-td">24,08; 32,93</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">35k</td></tr>
<tr><td class="crd-td"><strong>Antinoopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">27,81; 30,88</td><td class="crd-td">130AD-632AD</td><td class="crd-td">400AD</td><td class="crd-td">33,2k</td></tr>
<tr><td class="crd-td"><strong>Tanis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,98; 31,88</td><td class="crd-td">539BC-632AD</td><td class="crd-td">539BC</td><td class="crd-td">31,8k</td></tr>
<tr><td class="crd-td"><strong>Heracleopolis Magna</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,09; 30,93</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">31k</td></tr>
<tr><td class="crd-td"><strong>Pelusium</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,04; 32,55</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">29,6k</td></tr>
<tr><td class="crd-td"><strong>Ptolemais Hermiou</strong></td><td class="crd-td">Egypt</td><td class="crd-td">26,48; 31,8</td><td class="crd-td">300BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">29,2k</td></tr>
<tr><td class="crd-td"><strong>Bubastis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,58; 31,51</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">28,3k</td></tr>
<tr><td class="crd-td"><strong>Aphroditopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,37; 32,47</td><td class="crd-td">300BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">25,1k</td></tr>
<tr><td class="crd-td"><strong>Coptos</strong></td><td class="crd-td">Egypt</td><td class="crd-td">26; 32,82</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">22,6k</td></tr>
<tr><td class="crd-td"><strong>Heliopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,13; 31,28</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">17,4k</td></tr>
<tr><td class="crd-td"><strong>Syene</strong></td><td class="crd-td">Egypt</td><td class="crd-td">24,09; 32,9</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">16,9k</td></tr>
<tr><td class="crd-td"><strong>Diospolis Magna</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,69; 32,64</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">16,6k</td></tr>
<tr><td class="crd-td"><strong>Thmuis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,94; 31,52</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">16,3k</td></tr>
<tr><td class="crd-td"><strong>Diospolis Inferior</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,27; 31,57</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">15,3k</td></tr>
<tr><td class="crd-td"><strong>Leontopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,68; 31,35</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">14,3k</td></tr>
<tr><td class="crd-td"><strong>Mendes</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,96; 31,52</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">12,2k</td></tr>
<tr><td class="crd-td"><strong>Lykopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">27,18; 31,18</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,9k</td></tr>
<tr><td class="crd-td"><strong>Diospolis Mikra</strong></td><td class="crd-td">Egypt</td><td class="crd-td">26; 32,31</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,9k</td></tr>
<tr><td class="crd-td"><strong>Hibis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,48; 30,56</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,9k</td></tr>
<tr><td class="crd-td"><strong>Antaiopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">26,9; 31,52</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,7k</td></tr>
<tr><td class="crd-td"><strong>Bouto</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,2; 30,74</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,7k</td></tr>
<tr><td class="crd-td"><strong>Rinokoloura</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,11; 33,8</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,6k</td></tr>
<tr><td class="crd-td"><strong>Pathyris</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,48; 32,48</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,5k</td></tr>
<tr><td class="crd-td"><strong>Tamiathis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,43; 31,82</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,4k</td></tr>
<tr><td class="crd-td"><strong>Apollonopolis Parva</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,92; 32,75</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,3k</td></tr>
<tr><td class="crd-td"><strong>Eileithyiopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,12; 32,8</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Mothis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">25,49; 28,98</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Krokodilopolis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,32; 30,84</td><td class="crd-td">539BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Antiphrai</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,82; 29,01</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">10,9k</td></tr>
<tr><td class="crd-td"><strong>Tebtunis</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,76; 29,11</td><td class="crd-td">300BC-600AD</td><td class="crd-td">100AD</td><td class="crd-td">10,9k</td></tr>
<tr><td class="crd-td"><strong>Heracleopolis Parva</strong></td><td class="crd-td">Egypt</td><td class="crd-td">30,98; 32,17</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">10,8k</td></tr>
<tr><td class="crd-td"><strong>Ammon</strong></td><td class="crd-td">Egypt</td><td class="crd-td">29,21; 25,54</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">10,6k</td></tr>
<tr><td class="crd-td"><strong>Kanopos</strong></td><td class="crd-td">Egypt</td><td class="crd-td">31,32; 30,06</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">10,6k</td></tr>
<tr><td class="crd-td"><strong>... plus 1.748 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Individually assessed Ptolemaic, Roman and Late Antique settlements in Egypt from 539BC to 632AD (1.788 settlements) (top 40 of 1.788 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Seleucid and Roman Levant and Arabian Peninsula

Table \ref{tab:gaz-levant} presents 5.317 individually assessed settlements spanning Syria (2.245), Israel (1.645), Jordan (378), Lebanon (278), Oman (206), Yemen (198), Saudi Arabia (193), Palestine (111), Qatar (21), United Arab Emirates (15), Kuwait (14) and Bahrain (13). Highlights include Seleucid and Roman Levantine hubs such as Antiochia (111,7k), Apamea (108k), Jerusalem (72,5k), Damascus (64,8k), Palmyra (64,5k), Caesarea Maritima (58,4k), Tyre (57,2k), Berytus (46,8k), Laodicea ad Mare (45,6k), Emesa (44,5k), Gaza (38,6k), Sidon (38,4k), Scythopolis (36,8k) and Bostra (36,8k), alongside Nabataean, Himyarite and Gulf caravan-maritime centres including Ma'rib (34,8k), Petra (31,8k), Sanaa (29,2k), Zafar (28,6k), Yathrib (22,8k), Najran (21,8k), Thaj (18,6k), Sohar (15,4k), Qal'at al-Bahrain (12,9k) and Sumhuram (4,4k) [@Jimenez2022Food; @Reden2021Economic; @Dolganov2025Archives].

<figure class="crd-table-figure" id="tab:gaz-levant">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">Span</th><th class="crd-th">Peak Year</th><th class="crd-th">Peak Pop</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Antiochia</strong></td><td class="crd-td">Syria</td><td class="crd-td">36,21; 36,17</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">111,7k</td></tr>
<tr><td class="crd-td"><strong>Apamea</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,42; 36,4</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">108k</td></tr>
<tr><td class="crd-td"><strong>Jerusalem</strong></td><td class="crd-td">Palestine</td><td class="crd-td">31,78; 35,23</td><td class="crd-td">539BC-632AD</td><td class="crd-td">66AD</td><td class="crd-td">72,5k</td></tr>
<tr><td class="crd-td"><strong>Damascus</strong></td><td class="crd-td">Syria</td><td class="crd-td">33,51; 36,31</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">64,8k</td></tr>
<tr><td class="crd-td"><strong>Palmyra</strong></td><td class="crd-td">Syria</td><td class="crd-td">34,55; 38,27</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">64,5k</td></tr>
<tr><td class="crd-td"><strong>Caesarea Maritima</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,5; 34,89</td><td class="crd-td">22BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">58,4k</td></tr>
<tr><td class="crd-td"><strong>Tyre</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,27; 35,2</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">57,2k</td></tr>
<tr><td class="crd-td"><strong>Laodicea</strong></td><td class="crd-td">Syria</td><td class="crd-td">35,56; 35,78</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">54,1k</td></tr>
<tr><td class="crd-td"><strong>Aelia Capitolina</strong></td><td class="crd-td">Israel</td><td class="crd-td">31,78; 35,24</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">49,3k</td></tr>
<tr><td class="crd-td"><strong>Berytus</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,89; 35,5</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">46,8k</td></tr>
<tr><td class="crd-td"><strong>Emesa</strong></td><td class="crd-td">Syria</td><td class="crd-td">34,73; 36,72</td><td class="crd-td">200BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">44,5k</td></tr>
<tr><td class="crd-td"><strong>Gaza</strong></td><td class="crd-td">Palestine</td><td class="crd-td">31,5; 34,47</td><td class="crd-td">539BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">38,6k</td></tr>
<tr><td class="crd-td"><strong>Sidon</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">33,56; 35,38</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">38,4k</td></tr>
<tr><td class="crd-td"><strong>Bostra</strong></td><td class="crd-td">Syria</td><td class="crd-td">32,52; 36,48</td><td class="crd-td">200BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">36,8k</td></tr>
<tr><td class="crd-td"><strong>Scythopolis</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,5; 35,5</td><td class="crd-td">300BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">36,8k</td></tr>
<tr><td class="crd-td"><strong>Beroea</strong></td><td class="crd-td">Syria</td><td class="crd-td">36,2; 37,16</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">36,4k</td></tr>
<tr><td class="crd-td"><strong>Ma'rib</strong></td><td class="crd-td">Yemen</td><td class="crd-td">15,43; 45,34</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200BC</td><td class="crd-td">34,8k</td></tr>
<tr><td class="crd-td"><strong>Petra</strong></td><td class="crd-td">Jordan</td><td class="crd-td">30,33; 35,44</td><td class="crd-td">300BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">31,8k</td></tr>
<tr><td class="crd-td"><strong>Sanaa</strong></td><td class="crd-td">Yemen</td><td class="crd-td">15,35; 44,21</td><td class="crd-td">1AD-632AD</td><td class="crd-td">632AD</td><td class="crd-td">29,2k</td></tr>
<tr><td class="crd-td"><strong>Ashkelon</strong></td><td class="crd-td">Israel</td><td class="crd-td">31,67; 34,55</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">28,8k</td></tr>
<tr><td class="crd-td"><strong>Zafar</strong></td><td class="crd-td">Yemen</td><td class="crd-td">14,21; 44,4</td><td class="crd-td">110BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">28,6k</td></tr>
<tr><td class="crd-td"><strong>Capitolias</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,6; 35,86</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">26,2k</td></tr>
<tr><td class="crd-td"><strong>Philadelphia</strong></td><td class="crd-td">Jordan</td><td class="crd-td">31,95; 35,93</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Neapolis</strong></td><td class="crd-td">Palestine</td><td class="crd-td">32,22; 35,26</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">24,4k</td></tr>
<tr><td class="crd-td"><strong>Tiberias</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,79; 35,54</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">23,8k</td></tr>
<tr><td class="crd-td"><strong>Yathrib</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">24,47; 39,61</td><td class="crd-td">400BC-632AD</td><td class="crd-td">632AD</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Najran</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">17,49; 44,13</td><td class="crd-td">500BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">21,8k</td></tr>
<tr><td class="crd-td"><strong>Sepphoris</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,75; 35,28</td><td class="crd-td">200BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">21,6k</td></tr>
<tr><td class="crd-td"><strong>Gerasa</strong></td><td class="crd-td">Jordan</td><td class="crd-td">32,28; 35,89</td><td class="crd-td">200BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">21,4k</td></tr>
<tr><td class="crd-td"><strong>Acce</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,92; 35,07</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">20,7k</td></tr>
<tr><td class="crd-td"><strong>Thaj</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">26,87; 48,72</td><td class="crd-td">400BC-400AD</td><td class="crd-td">100BC</td><td class="crd-td">18,6k</td></tr>
<tr><td class="crd-td"><strong>Agrippias</strong></td><td class="crd-td">Israel</td><td class="crd-td">31,54; 34,48</td><td class="crd-td">300BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">18,4k</td></tr>
<tr><td class="crd-td"><strong>Philippopolis</strong></td><td class="crd-td">Syria</td><td class="crd-td">32,85; 36,63</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">17,8k</td></tr>
<tr><td class="crd-td"><strong>Samaria</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,28; 35,19</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">17,6k</td></tr>
<tr><td class="crd-td"><strong>Heliopolis</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">34,01; 36,2</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">17k</td></tr>
<tr><td class="crd-td"><strong>Abila</strong></td><td class="crd-td">Israel</td><td class="crd-td">32,68; 35,87</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">16,8k</td></tr>
<tr><td class="crd-td"><strong>Tripolis</strong></td><td class="crd-td">Lebanon</td><td class="crd-td">34,45; 35,82</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">16,5k</td></tr>
<tr><td class="crd-td"><strong>Qaryat al-Faw</strong></td><td class="crd-td">Saudi Arabia</td><td class="crd-td">19,79; 45,15</td><td class="crd-td">300BC-400AD</td><td class="crd-td">100AD</td><td class="crd-td">16,4k</td></tr>
<tr><td class="crd-td"><strong>Tyrus</strong></td><td class="crd-td">Israel</td><td class="crd-td">33,27; 35,19</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">16,2k</td></tr>
<tr><td class="crd-td"><strong>Sohar</strong></td><td class="crd-td">Oman</td><td class="crd-td">24,36; 56,75</td><td class="crd-td">1AD-632AD</td><td class="crd-td">632AD</td><td class="crd-td">15,4k</td></tr>
<tr><td class="crd-td"><strong>... plus 5.277 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Individually assessed classical settlements across the Levant and Arabian Peninsula from 539BC to 632AD (5.317 settlements) (top 40 of 5.317 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Parthian and Sassanid Mesopotamia and Iran

Table \ref{tab:gaz-meso} brings together 3.006 individually assessed settlements across Iraq (1.704) and Iran (1.302). Prominent imperial and hydraulic capitals include Ctesiphon (415k), Seleucia-on-the-Tigris (286k), Babylon (146k), Susa (82,5k), Istakhr (68,5k), Gundeshapur (66,4k), Rhagae (64,8k), Ecbatana (58,5k), Charax Spasinu (52,4k), Hatra (51,5k), Nishapur (51,4k), Bishapur (48,6k), Hecatompylos (44,2k), Arbela (42,8k), Gor (42,6k), Jayy (42,6k) and Al-Hira (38,6k) [@Farrokh2023Survey; @Panaino2020Conceptual; @Spengler2021Journey].

<figure class="crd-table-figure" id="tab:gaz-meso">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">Span</th><th class="crd-th">Peak Year</th><th class="crd-th">Peak Pop</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Ctesiphon</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,09; 44,58</td><td class="crd-td">129BC-632AD</td><td class="crd-td">600AD</td><td class="crd-td">415k</td></tr>
<tr><td class="crd-td"><strong>Seleucia-on-the-Tigris</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,09; 44,52</td><td class="crd-td">305BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">286k</td></tr>
<tr><td class="crd-td"><strong>Babylon</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,54; 44,42</td><td class="crd-td">539BC-632AD</td><td class="crd-td">539BC</td><td class="crd-td">146k</td></tr>
<tr><td class="crd-td"><strong>Susa</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,19; 48,26</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">82,5k</td></tr>
<tr><td class="crd-td"><strong>Istakhr</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,98; 52,91</td><td class="crd-td">300BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">68,5k</td></tr>
<tr><td class="crd-td"><strong>Gundeshapur</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,28; 48,52</td><td class="crd-td">200AD-632AD</td><td class="crd-td">600AD</td><td class="crd-td">66,4k</td></tr>
<tr><td class="crd-td"><strong>Rhagae</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,6; 51,43</td><td class="crd-td">539BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">64,8k</td></tr>
<tr><td class="crd-td"><strong>Ecbatana</strong></td><td class="crd-td">Iran</td><td class="crd-td">34,81; 48,52</td><td class="crd-td">539BC-632AD</td><td class="crd-td">539BC</td><td class="crd-td">58,5k</td></tr>
<tr><td class="crd-td"><strong>Charax Spasinu</strong></td><td class="crd-td">Iraq</td><td class="crd-td">30,89; 47,58</td><td class="crd-td">324BC-632AD</td><td class="crd-td">100AD</td><td class="crd-td">52,4k</td></tr>
<tr><td class="crd-td"><strong>Hatra</strong></td><td class="crd-td">Iraq</td><td class="crd-td">35,59; 42,72</td><td class="crd-td">539BC-600AD</td><td class="crd-td">200AD</td><td class="crd-td">51,5k</td></tr>
<tr><td class="crd-td"><strong>Nishapur</strong></td><td class="crd-td">Iran</td><td class="crd-td">36,17; 58,84</td><td class="crd-td">200AD-632AD</td><td class="crd-td">600AD</td><td class="crd-td">51,4k</td></tr>
<tr><td class="crd-td"><strong>Bishapur</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,78; 51,57</td><td class="crd-td">200AD-632AD</td><td class="crd-td">400AD</td><td class="crd-td">48,6k</td></tr>
<tr><td class="crd-td"><strong>Hecatompylos</strong></td><td class="crd-td">Iran</td><td class="crd-td">35,96; 54,05</td><td class="crd-td">300BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">44,2k</td></tr>
<tr><td class="crd-td"><strong>Arbela</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,19; 44,01</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">42,8k</td></tr>
<tr><td class="crd-td"><strong>Gor</strong></td><td class="crd-td">Iran</td><td class="crd-td">28,85; 52,53</td><td class="crd-td">200AD-632AD</td><td class="crd-td">400AD</td><td class="crd-td">42,6k</td></tr>
<tr><td class="crd-td"><strong>Jayy</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,63; 51,72</td><td class="crd-td">539BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">42,6k</td></tr>
<tr><td class="crd-td"><strong>Al-Hira</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,88; 44,45</td><td class="crd-td">200AD-632AD</td><td class="crd-td">600AD</td><td class="crd-td">38,6k</td></tr>
<tr><td class="crd-td"><strong>Shushtar</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,05; 48,86</td><td class="crd-td">300BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">34,8k</td></tr>
<tr><td class="crd-td"><strong>Darabgird</strong></td><td class="crd-td">Iran</td><td class="crd-td">28,71; 54,49</td><td class="crd-td">200BC-632AD</td><td class="crd-td">400AD</td><td class="crd-td">32,4k</td></tr>
<tr><td class="crd-td"><strong>Veh-Ardashir Kerman</strong></td><td class="crd-td">Iran</td><td class="crd-td">30,28; 57,08</td><td class="crd-td">539BC-632AD</td><td class="crd-td">600AD</td><td class="crd-td">31,2k</td></tr>
<tr><td class="crd-td"><strong>Singara</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,32; 41,88</td><td class="crd-td">100BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">18,6k</td></tr>
<tr><td class="crd-td"><strong>Yazd</strong></td><td class="crd-td">Iran</td><td class="crd-td">31,9; 54,36</td><td class="crd-td">400BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">18,6k</td></tr>
<tr><td class="crd-td"><strong>Siraf</strong></td><td class="crd-td">Iran</td><td class="crd-td">27,66; 52,34</td><td class="crd-td">200AD-632AD</td><td class="crd-td">632AD</td><td class="crd-td">14,4k</td></tr>
<tr><td class="crd-td"><strong>Hazza</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,1; 43,9</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">12,2k</td></tr>
<tr><td class="crd-td"><strong>Borsippa</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,39; 44,34</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">12,2k</td></tr>
<tr><td class="crd-td"><strong>Rishahr</strong></td><td class="crd-td">Iran</td><td class="crd-td">28,91; 50,84</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>Forat</strong></td><td class="crd-td">Iraq</td><td class="crd-td">30,78; 47,71</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>Hurmizd Ardashir</strong></td><td class="crd-td">Iran</td><td class="crd-td">31,32; 48,68</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>Eran-Khurra- Shapur</strong></td><td class="crd-td">Iran</td><td class="crd-td">32,33; 48,12</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>Uri</strong></td><td class="crd-td">Iraq</td><td class="crd-td">30,96; 46,1</td><td class="crd-td">539BC-632AD</td><td class="crd-td">539BC</td><td class="crd-td">11,7k</td></tr>
<tr><td class="crd-td"><strong>Vologesias</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,05; 44,54</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,7k</td></tr>
<tr><td class="crd-td"><strong>Nippur</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,13; 45,23</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,7k</td></tr>
<tr><td class="crd-td"><strong>Misiche</strong></td><td class="crd-td">Iraq</td><td class="crd-td">33,38; 43,72</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,5k</td></tr>
<tr><td class="crd-td"><strong>Bechchouphrein</strong></td><td class="crd-td">Iraq</td><td class="crd-td">34,38; 42,09</td><td class="crd-td">1AD-300AD</td><td class="crd-td">100AD</td><td class="crd-td">11,3k</td></tr>
<tr><td class="crd-td"><strong>Uruk</strong></td><td class="crd-td">Iraq</td><td class="crd-td">31,32; 45,64</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Balad</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,51; 42,74</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Kalhu</strong></td><td class="crd-td">Iraq</td><td class="crd-td">36,1; 43,33</td><td class="crd-td">539BC-632AD</td><td class="crd-td">400BC</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Kish</strong></td><td class="crd-td">Iraq</td><td class="crd-td">32,55; 44,59</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Qasr-i Abu Nasr</strong></td><td class="crd-td">Iran</td><td class="crd-td">29,62; 52,53</td><td class="crd-td">539BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">11k</td></tr>
<tr><td class="crd-td"><strong>Arrapha</strong></td><td class="crd-td">Iraq</td><td class="crd-td">35,47; 44,4</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">11k</td></tr>
<tr><td class="crd-td"><strong>... plus 2.966 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Individually assessed Parthian and Sassanid settlements in Mesopotamia and Iran from 539BC to 632AD (3.006 settlements) (top 40 of 3.006 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Classical Caucasia and Kushan Afghanistan

Table \ref{tab:gaz-cauc} details 389 individually assessed settlements across Georgia (191), Azerbaijan (138) and Armenia (60), anchoring Greco-Bactrian, Kushan, Armenian, Iberian, Lazic and Caucasian Albanian corridors along the Oxus-Hindu Kush, Araxes, Kura and Black Sea routes: Bactra (85,5k), Artaxata (62,4k), Dvin (54,4k), Kapisa (49,2k), Alexandria in Aria (44,8k), Partaw (38,8k), Alexandria in Arachosia (36,4k), Vagharshapat (34,6k), Nagarahara (32,8k), Ai-Khanoum (32,4k), Mtskheta (32,4k), Zaranj (29,4k), Kunduz (28,6k), Qabala (28,4k) and Tbilisi (23,8k) [@Spengler2021Journey; @Arts2011Violets; @Kwon2009West; @Liu2026Research].

<figure class="crd-table-figure" id="tab:gaz-cauc">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Country</th><th class="crd-th">Coordinates</th><th class="crd-th">Span</th><th class="crd-th">Peak Year</th><th class="crd-th">Peak Pop</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Artaxata</strong></td><td class="crd-td">Armenia</td><td class="crd-td">39,88; 44,58</td><td class="crd-td">176BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">62,4k</td></tr>
<tr><td class="crd-td"><strong>Dvin</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40; 44,58</td><td class="crd-td">200AD-632AD</td><td class="crd-td">600AD</td><td class="crd-td">54,4k</td></tr>
<tr><td class="crd-td"><strong>Partaw</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,37; 47,13</td><td class="crd-td">200AD-632AD</td><td class="crd-td">600AD</td><td class="crd-td">38,8k</td></tr>
<tr><td class="crd-td"><strong>Vagharshapat</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40,17; 44,29</td><td class="crd-td">200BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">34,6k</td></tr>
<tr><td class="crd-td"><strong>Mtskheta</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,85; 44,72</td><td class="crd-td">400BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">32,4k</td></tr>
<tr><td class="crd-td"><strong>Qabala</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,89; 47,71</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">28,4k</td></tr>
<tr><td class="crd-td"><strong>Tbilisi</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,69; 44,8</td><td class="crd-td">200AD-632AD</td><td class="crd-td">600AD</td><td class="crd-td">23,8k</td></tr>
<tr><td class="crd-td"><strong>Phasis</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,15; 41,67</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">14,4k</td></tr>
<tr><td class="crd-td"><strong>Dioscurias</strong></td><td class="crd-td">Georgia</td><td class="crd-td">43; 41,02</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">12,9k</td></tr>
<tr><td class="crd-td"><strong>Archaeopolis</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,36; 42,2</td><td class="crd-td">300BC-632AD</td><td class="crd-td">500AD</td><td class="crd-td">11,6k</td></tr>
<tr><td class="crd-td"><strong>Sarapanis</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,1; 43,07</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Apsaros</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,57; 41,57</td><td class="crd-td">539BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">11k</td></tr>
<tr><td class="crd-td"><strong>Rhodopolis</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,15; 42,72</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">10,6k</td></tr>
<tr><td class="crd-td"><strong>Gyenos</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,75; 41,42</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">9,9k</td></tr>
<tr><td class="crd-td"><strong>Gorneae</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40,11; 44,73</td><td class="crd-td">539BC-632AD</td><td class="crd-td">100BC</td><td class="crd-td">9,6k</td></tr>
<tr><td class="crd-td"><strong>Harmozike</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,83; 44,67</td><td class="crd-td">300BC-632AD</td><td class="crd-td">200AD</td><td class="crd-td">8,6k</td></tr>
<tr><td class="crd-td"><strong>Kotais</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,27; 42,7</td><td class="crd-td">539BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">8,1k</td></tr>
<tr><td class="crd-td"><strong>Baku</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,37; 49,83</td><td class="crd-td">539BC-632AD</td><td class="crd-td">600AD</td><td class="crd-td">3,9k</td></tr>
<tr><td class="crd-td"><strong>Sarkine</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,85; 44,64</td><td class="crd-td">300BC-300AD</td><td class="crd-td">1AD</td><td class="crd-td">3,7k</td></tr>
<tr><td class="crd-td"><strong>Kholm Vereshchagina</strong></td><td class="crd-td">Georgia</td><td class="crd-td">43,07; 40,93</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,6k</td></tr>
<tr><td class="crd-td"><strong>Shaki</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">41,2; 47,2</td><td class="crd-td">300BC-632AD</td><td class="crd-td">600AD</td><td class="crd-td">3,6k</td></tr>
<tr><td class="crd-td"><strong>Tigranakert</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,07; 46,91</td><td class="crd-td">539BC-632AD</td><td class="crd-td">300AD</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Balanrot</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">39,46; 48,55</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Gol tepe</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">38,88; 45,6</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Dzhrarat</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40,56; 44,76</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Naxouana</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">39,21; 45,37</td><td class="crd-td">1AD-632AD</td><td class="crd-td">100AD</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Tqvarcheli</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,85; 41,69</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Dedoplis gora</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,12; 43,77</td><td class="crd-td">300BC-300AD</td><td class="crd-td">1AD</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Nakhchivan</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">39,2; 45,41</td><td class="crd-td">539BC-632AD</td><td class="crd-td">600AD</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Sagarejo</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,73; 45,33</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Skandis</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,3; 43,08</td><td class="crd-td">539BC-632AD</td><td class="crd-td">1AD</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Verahram Qal'eh</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">39,48; 44,86</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Ad Fontem Felicem</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,83; 43,38</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Onogouris</strong></td><td class="crd-td">Georgia</td><td class="crd-td">42,31; 42,28</td><td class="crd-td">1AD-632AD</td><td class="crd-td">300AD</td><td class="crd-td">3,3k</td></tr>
<tr><td class="crd-td"><strong>Nyudi</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">40,69; 47,79</td><td class="crd-td">300BC-300AD</td><td class="crd-td">1AD</td><td class="crd-td">3,3k</td></tr>
<tr><td class="crd-td"><strong>Kamo</strong></td><td class="crd-td">Armenia</td><td class="crd-td">40,38; 45,13</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,3k</td></tr>
<tr><td class="crd-td"><strong>Akhul-Abaa</strong></td><td class="crd-td">Georgia</td><td class="crd-td">43,03; 41,04</td><td class="crd-td">539BC-200AD</td><td class="crd-td">300BC</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>Gumbati</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,56; 46,15</td><td class="crd-td">539BC-400BC</td><td class="crd-td">539BC</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>Mzetamze</strong></td><td class="crd-td">Georgia</td><td class="crd-td">41,79; 43,48</td><td class="crd-td">539BC-600AD</td><td class="crd-td">400BC</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>Arxata</strong></td><td class="crd-td">Azerbaijan</td><td class="crd-td">39,38; 45,05</td><td class="crd-td">300BC-300AD</td><td class="crd-td">1AD</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>... plus 349 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 6.</span> Individually assessed classical settlements across Classical Caucasia and Kushan Afghanistan from 539BC to 632AD (389 settlements) (top 40 of 389 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

# Limitations

Three structural constraints affect this settlement gazetteer. First, archaeological excavation intensity varies across modern jurisdictions: the largest national concentrations lie in Turkey (3.146), Syria (2.245), Egypt (1.788) and Iraq (1.704), whereas smaller littoral and frontier territories such as Bahrain (13), Kuwait (14), United Arab Emirates (15) and Qatar (21) contribute fewer individually assessed settlements. Second, while excluding 250 architectural fragments, gates and sub-loci restores coherent urban centroids and yields a steep classical rank-size slope ($\alpha = 1,32$, $R^2 = 0,80$), walled-area and documentary estimates still carry ±20% to ±30% uncertainty for metropoleis with extensive extramural suburbs or multi-storey residential blocks. Third, alluvial sedimentation in lower Iraq and the Nile Delta conceals small unfortified classical farmsteads, making the continuous Matérn kriging surface essential for estimating rural biomass beyond urban nuclei.

# Conclusion

Across 15.862 individually assessed classical settlements and 24 modern national territories, this gazetteer documents the polycentric expansion of Hellenistic, Roman, Parthian, Sassanid and Kushan urban networks between 539BC and 632AD. Tracking 10.396 active settlements at the 539BC Achaemenid baseline, 11.051 by 300BC, 14.146 during the 200AD Roman-Parthian-Kushan apogee, 10.915 in 500AD following Sassanid royal foundations and 6.216 on the eve of the Islamic conquests in 632AD, the spatial record captures both the Mediterranean municipal boom and the eastward hydraulic surge under the Sassanids, supplying the urban foundation for HANDBOOK's continuous demographic surfaces and subadministrative audits.

# Appendix

Table \ref{tab:gaz-summary} summarises the 15.862 individually assessed classical settlements aggregated by modern country, reporting site counts, earliest active year, latest active year, median peak population and maximum peak population.

<figure class="crd-table-figure" id="tab:gaz-summary">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Country</th><th class="crd-th">Sites</th><th class="crd-th">Earliest</th><th class="crd-th">Latest</th><th class="crd-th">Median Peak</th><th class="crd-th">Max Peak</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Turkey</strong></td><td class="crd-td">3.146</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">2k</td><td class="crd-td">339k</td></tr>
<tr><td class="crd-td"><strong>Syria</strong></td><td class="crd-td">2.245</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,2k</td><td class="crd-td">111,7k</td></tr>
<tr><td class="crd-td"><strong>Egypt</strong></td><td class="crd-td">1.788</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,6k</td><td class="crd-td">445k</td></tr>
<tr><td class="crd-td"><strong>Iraq</strong></td><td class="crd-td">1.704</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,3k</td><td class="crd-td">415k</td></tr>
<tr><td class="crd-td"><strong>Israel</strong></td><td class="crd-td">1.645</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,1k</td><td class="crd-td">58,4k</td></tr>
<tr><td class="crd-td"><strong>Iran</strong></td><td class="crd-td">1.302</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,2k</td><td class="crd-td">82,5k</td></tr>
<tr><td class="crd-td"><strong>Tunisia</strong></td><td class="crd-td">606</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">2,7k</td><td class="crd-td">312k</td></tr>
<tr><td class="crd-td"><strong>Libya</strong></td><td class="crd-td">503</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,5k</td><td class="crd-td">78,5k</td></tr>
<tr><td class="crd-td"><strong>Algeria</strong></td><td class="crd-td">455</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">2,5k</td><td class="crd-td">46,8k</td></tr>
<tr><td class="crd-td"><strong>Jordan</strong></td><td class="crd-td">378</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,4k</td><td class="crd-td">31,8k</td></tr>
<tr><td class="crd-td"><strong>Lebanon</strong></td><td class="crd-td">278</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,5k</td><td class="crd-td">57,2k</td></tr>
<tr><td class="crd-td"><strong>Cyprus</strong></td><td class="crd-td">221</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,7k</td><td class="crd-td">57,4k</td></tr>
<tr><td class="crd-td"><strong>Oman</strong></td><td class="crd-td">206</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,4k</td><td class="crd-td">15,4k</td></tr>
<tr><td class="crd-td"><strong>Yemen</strong></td><td class="crd-td">198</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,6k</td><td class="crd-td">34,8k</td></tr>
<tr><td class="crd-td"><strong>Saudi Arabia</strong></td><td class="crd-td">193</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,5k</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Georgia</strong></td><td class="crd-td">191</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,7k</td><td class="crd-td">32,4k</td></tr>
<tr><td class="crd-td"><strong>Azerbaijan</strong></td><td class="crd-td">138</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,6k</td><td class="crd-td">38,8k</td></tr>
<tr><td class="crd-td"><strong>Morocco</strong></td><td class="crd-td">127</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,2k</td><td class="crd-td">22,8k</td></tr>
<tr><td class="crd-td"><strong>Palestine</strong></td><td class="crd-td">111</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">840</td><td class="crd-td">72,5k</td></tr>
<tr><td class="crd-td"><strong>Armenia</strong></td><td class="crd-td">60</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,4k</td><td class="crd-td">62,4k</td></tr>
<tr><td class="crd-td"><strong>Qatar</strong></td><td class="crd-td">21</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,4k</td><td class="crd-td">1,8k</td></tr>
<tr><td class="crd-td"><strong>United Arab Emirates</strong></td><td class="crd-td">15</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,6k</td><td class="crd-td">3,7k</td></tr>
<tr><td class="crd-td"><strong>Kuwait</strong></td><td class="crd-td">14</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,5k</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Bahrain</strong></td><td class="crd-td">13</td><td class="crd-td">539BC</td><td class="crd-td">632AD</td><td class="crd-td">1,4k</td><td class="crd-td">12,9k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 7.</span> Country-level summary of the 15.862 individually assessed classical settlements between 539BC and 632AD.</figcaption>
</figure>

# Sources


## Territorial Scope Note (Project SARAY Transfer)

In the Operation Viscount regional harmonisation, all settlements and sub-regional areal masks falling inside Afghanistan have been transferred out of Project HANDBOOK into Project SARAY with mass-conserving kriged scaling across cross-border Iranian and Khorasani frontier catchments.
