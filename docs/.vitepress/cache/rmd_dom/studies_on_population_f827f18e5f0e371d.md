---
title: "Studies on Population"
subtitle: "INDUS: South Asia, 10000BC-2026AD"
date: "20 November 2026"
author: "Aust Kätzchen"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
hero_figure: "figures/fig1_indus_macro_zones.png"
hero_caption: "Historical macro-zones, major river corridors and principal urban centres of INDUS across the seven sovereign states of South Asia from 10000BC to 2026AD."
hero_label: "fig:hero-indus"
bibliography: studies_on_population.bib
csl: ../_intellte/crd-mla-numeric.csl
link-citations: true
output:
  pdf_document:
    latex_engine: xelatex
    template: ../_intellte/template.tex
    keep_tex: false
  github_document:
    html_preview: false
    toc: true
    toc_depth: 3
header-includes:
  - \AtBeginDocument{\pretocmd{\abscontent}{\crdneedspace{135pt}}{}{}}
---



# Abstract

Reconstructing the long-run demographic history of South Asia requires integrating prehistoric archaeological site registers, epigraphic and numismatic records, mediaeval administrative chronicles, early modern revenue surveys and modern census statistics [@McEvedyJones1978; @KleinGoldewijk2017]. Global historical demographic datasets such as HYDE disaggregate national totals onto 5-arcminute grids primarily through environmental suitability weights and contemporary population distributions [@KleinGoldewijk2017]. Across the Indian subcontinent, where settlement geography underwent major realignments over the Holocene from the Bronze Age Indus basin to the Gangetic plain, the Deccan plateau, the southern river deltas and the Himalayan foothills, backward projections from modern distributions misallocate historical inhabitants [@Petrie2017Adaptation; @Fuller2011Pathways]. INDUS offers a bottom-up reconstruction spanning all seven sovereign states of South Asia (India, Pakistan, Bangladesh, Sri Lanka, Nepal, Bhutan and Maldives) across 4,38M km² from 10000BC to 2026AD. The reconstruction harmonises 24 constituent regional studies, coupling 16.212 period-weighted domestic archaeological site-complex units (drawn from 8.761 domestic and 1.730 frontier multi-repository records across 23 repositories) in 3.078 domestic catchments (2.971 active) and 290 frontier buffer catchments with 405.723 settlement-chapter records across 24 gazetteers (44.825 deduplicated settlements across all epochs; 42.914 contemporary modern settlements). Geostatistical interpolation applies a non-stationary Matérn ($\nu = 3/2$) kernel ($\tau_1 = 1,35$, $\tau_2 = 2,90$) scaled by local geodesic Voronoi catchment radii (median 19,67 km, 90th percentile 26,53 km) across 62.811 valid 5-arcminute land cells, generating continuous habitation surfaces without administrative seam artefacts [@PaciorekSchervish2006]. Pre-modern subcontinental population expanded from 250k in 10000BC (0,057/km²) to 1,4M in 5000BC, 6,2M during the Mature Harappan climax (2500BC), 16,5M in 1000BC, 46M under the Mauryan Empire (300BC), 55M at 1AD, 75M in 1000AD, 138M under Akbar (1600AD) and 244M at the onset of Crown rule in 1857AD [@Maddison2001; @Moosvi1987Economy]. Over the census era, decennial enumerations and vital registries trace growth from 268M in 1881AD to 424M in 1947AD despite severe famine and epidemic shocks, accelerating after independence to 1,1B in 1991AD and 1,95B by 2026AD, distributed across India (1,47B), Pakistan (254M), Bangladesh (175M) and Sri Lanka, Nepal, Bhutan and Maldives (55M) [@Dyson2001Prelimin; @Roy2014Geography].



# Background

Quantitative demographic reconstruction for South Asia poses problems quite distinct from those encountered in Western Europe or East Asia. For half a century, global historical demographies have leaned heavily on the continental aggregates of McEvedy and Jones (1978) and Maddison (2001) [@McEvedyJones1978; @Maddison2001]. Those benchmarks placed subcontinental numbers at roughly 100k in 10000BC, 35M at 1AD, 105M in 1500AD, 165M in 1700AD and 232M in 1850AD. In HYDE 3.1 and HYDE 3.2, Kees Klein Goldewijk and colleagues advanced spatial demography by allocating national series onto a 5-arcminute raster (~9 km at the equator), combining urban point weights with rural suitability masks built from coastlines, rivers, soils, terrain slopes and climate [@KleinGoldewijk2017].

Three structural features of South Asian settlement history complicate national-scale downscaling across this subcontinent. Most fundamentally, the demographic centre of gravity migrated repeatedly over the Holocene. During the third millennium BC, dense urban and village settlement clustered in the semi-arid northwestern basins of the Indus, Ghaggar-Hakra and coastal Gujarat, anchoring planned centres such as Mohenjo-daro, Harappa, Dholavira and Rakhigarhi [@Petrie2017Adaptation; @Orengo2020Automated; @GarciaMolsosa2023Reconstruc]. Following abrupt mid-second-millennium monsoonal weakening and river channel avulsion [@dixit2014abrupt; @singh2017counter; @Neogi2019Geoarchaeo], settlement weight shifted eastward across the Indo-Gangetic divide into the Middle Ganga plain and the Bengal delta, where the Second Urbanisation emerged after 600BC [@Fuller2011Pathways; @Kumar2023Second; @hawken2021long]. Subsequent millennia saw parallel agrarian and urban growth across peninsular India, notably in the Kaveri, Krishna and Godavari deltas of Sangam Tamilakam and the Deccan, as well as the hydraulic tank landscapes of the Sri Lankan Dry Zone [@Stein1966Land; @Coningham2021Urban; @Abeywardana2018Ancient; @KingwellBanham2019Rainfed]. Projecting modern population densities backward starves ancient northwestern and peninsular cores while overpopulating modern industrial belts.

Political frontiers shifted just as sharply as river courses. The seven sovereign states established in the mid-twentieth century (India, Pakistan, Bangladesh, Sri Lanka, Nepal, Bhutan and Maldives) bisect ancient and mediaeval cultural corridors. The 1947 Partition of British India cut through the demographic cores of Punjab and Bengal, uprooting 14M to 15M refugees, and was followed in 1971 by the Bangladesh Liberation War [@Spate1947Partitio; @Brooks1947Partitio; @Chattha2022Communal; @Pardesi2019Violent; @BANGASH2021Implemen]. Time series bound to post-1947 borders cannot capture the demographic coherence of the Mauryan, Gupta, Delhi Sultanate, Mughal or British domains, nor can they follow long-term exchange across the Himalayan piedmont and Indian Ocean littoral.

Documentary evidence is equally fragmented across disciplinary boundaries. Prehistoric and proto-historic estimates rest on systematic mound surveys, site-area measurements, archaeobotany and isotopic mobility studies [@Petrie2016Feeding; @Valentine2015Evidence; @Sarkar2016Oxygen; @petrie2025hidden; @Hawkes2020Back]. Early historic and mediaeval figures depend upon epigraphic charters, Ashokan edicts, fortified town circuits, temple endowments and military levies [@Thapar1981Indian; @Kulke2009Bibliograp; @Smith2016Finding; @Bes2022Heirs; @shaw2013archaeolog]. Early modern numbers derive from Mughal fiscal cadasters, above all Abu al-Fazl's Ain-i-Akbari (1595AD), supplemented by regional agrarian accounts and Dutch, Portuguese and English factory registers [@Eaton2019India; @Guha2011Forms; @Chandra2025Akbar; @Datta2013Governin; @Carvalhal2025Beyond]. From 1871-1881AD onward, decennial Indian censuses and successor national statistical offices provide systematic headcounts through 2026AD [@Roy2014Geography; @Dyson2001Prelimin; @Walby2012Caste].

To reconcile these divergent archives, INDUS assembles archaeological site distributions, coordinate-anchored settlement gazetteers, fiscal surveys and census enumerations across 24 regional modules and five chronological-thematic groups from 10000BC to 2026AD.

# Methodology

## Spatial Scope, Territorial Regimes and Hierarchical Masking

To ensure sub-regional accounting integrity across shifting historical boundaries, INDUS organises its domain of 4,38M km² into a multi-tier hierarchical masking system spanning 24 constituent research modules and five regional groups (Table 1 and Figure 1).

The geographic domain encompasses the entire Indian subcontinent and adjacent islands, including the Republic of India, the Islamic Republic of Pakistan, the People's Republic of Bangladesh, the Democratic Socialist Republic of Sri Lanka, the Federal Democratic Republic of Nepal, the Kingdom of Bhutan, and the Republic of Maldives. Cartographic projections follow an upright Lambert Azimuthal Equal-Area projection centred at 21°N, 79°E, with dedicated equal-area inset framing for the Maldives and the Andaman-Nicobar archipelago.

The hierarchy operates across four priority tiers. Priority Tier 1 establishes continuous spatial baselines across macro-regions characterised by early distinct trajectories: the Indus Valley Civilisation in the northwest (1,62M km²), Sangam Tamilakam in the south (167k km²), Sri Lanka and the Maldives (64k km²), and the Himalayan kingdoms of Nepal and Bhutan (184k km²). Priority Tier 2 encompasses regional dynastic and thematic regimes across northern, central and peninsular India from the Vedic era to the British Raj, including the Vedic Period, the Greco-Roman trading network, the Mahajanapadas, the Nanda and Maurya empires, the Gupta classical era, northern polities to 1206AD, the Delhi Sultanate, the Mughal, Vijayanagara and Maratha empires, European trading factories, and regional southern and western transitions.

Priority Tier 3 tracks sovereign post-colonial developments across administrative units from 1947 to 2026AD, including independent India across its states and union territories (3,13M km²), sovereign Bangladesh after 1971 (134k km²), the post-independence trajectories of Nepal, Sri Lanka, Bhutan and Maldives (247k km²), and the political and military crises connecting Pakistan, India and Bangladesh (982k km²). Priority Tier 4 isolates high-intensity regional conflict zones, notably the Northern and Eastern provinces of Sri Lanka during the civil war (1983-2009AD, 17,8k km²).



<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Constituent Module</th><th class="crd-th">Period</th><th class="crd-th">Gazetteer</th><th class="crd-th">Area (km²)</th><th class="crd-th">Population Trajectory</th><th class="crd-th">Primary Archival &amp; Archaeological Substrata</th></tr></thead>
<tbody>
<tr><td class="crd-td">1. Ancient: Indus Valley Civilisation</td><td class="crd-td">10000BC-1300BC</td><td class="crd-td">3.018 records</td><td class="crd-td">1.621.984</td><td class="crd-td">140k (10000BC) to 2,7M (1300BC)</td><td class="crd-td">ASI site surveys, Harappan gazetteers, radiocarbon series</td></tr>
<tr><td class="crd-td">1. Ancient: Vedic Period &amp; Gangetic Iron Age</td><td class="crd-td">1500BC-500BC</td><td class="crd-td">14.067 records</td><td class="crd-td">2.013.529</td><td class="crd-td">5,2M (1500BC) to 18,5M (500BC)</td><td class="crd-td">PGW and NBPW surveys, Vedic toponymy, Gangetic excavations</td></tr>
<tr><td class="crd-td">1. Ancient: Greco-Roman Settlements &amp; Ports</td><td class="crd-td">327BC-500AD</td><td class="crd-td">11.669 records</td><td class="crd-td">2.119.704</td><td class="crd-td">11,2M (327BC) to 20,5M (500AD)</td><td class="crd-td">Periplus of Erythraean Sea, Ptolemy, Sangam ports, Roman coin hoards</td></tr>
<tr><td class="crd-td">1. Ancient: Sixteen Mahajanapadas</td><td class="crd-td">600BC-345BC</td><td class="crd-td">15.458 records</td><td class="crd-td">2.558.835</td><td class="crd-td">21M (600BC) to 32,5M (345BC)</td><td class="crd-td">Buddhist and Jain canonical texts, Mahajanapada urban ramparts</td></tr>
<tr><td class="crd-td">1. Ancient: Nanda Empire</td><td class="crd-td">345BC-321BC</td><td class="crd-td">12.668 records</td><td class="crd-td">2.543.071</td><td class="crd-td">32M (345BC) to 34,5M (321BC)</td><td class="crd-td">Puranic dynastic chronicles, Nanda military and treasury rolls</td></tr>
<tr><td class="crd-td">1. Ancient: Maurya Empire &amp; Ashokan Provinces</td><td class="crd-td">322BC-185BC</td><td class="crd-td">16.894 records</td><td class="crd-td">3.938.787</td><td class="crd-td">39M (322BC) to 46,5M (185BC)</td><td class="crd-td">Ashokan rock and pillar edicts, Megasthenes Indika, Arthaśāstra</td></tr>
<tr><td class="crd-td">1. Ancient: Gupta Empire &amp; Later Guptas</td><td class="crd-td">319AD-750AD</td><td class="crd-td">30.537 records</td><td class="crd-td">3.938.787</td><td class="crd-td">52M (319AD) to 64M (750AD)</td><td class="crd-td">Gupta inscriptions, copper plates, Faxian and Xuanzang travelogues</td></tr>
<tr><td class="crd-td">1. Ancient: Northern India to Ghurid Conquest</td><td class="crd-td">750AD-1206AD</td><td class="crd-td">29.767 records</td><td class="crd-td">2.651.426</td><td class="crd-td">49M (750AD) to 63,5M (1206AD)</td><td class="crd-td">Rajput genealogies, Gurjara-Pratihara and Pala land grants</td></tr>
<tr><td class="crd-td">2. Mediaeval: Sultanate of Delhi &amp; Successors</td><td class="crd-td">1206AD-1526AD</td><td class="crd-td">34.652 records</td><td class="crd-td">3.938.787</td><td class="crd-td">74M (1206AD) to 97M (1526AD)</td><td class="crd-td">Tarikh-i Firuz Shahi, Delhi court chronicles, Ibn Battuta</td></tr>
<tr><td class="crd-td">2. Mediaeval: Mughal, Vijayanagara &amp; Maratha</td><td class="crd-td">1526AD-1757AD</td><td class="crd-td">43.564 records</td><td class="crd-td">4.106.288</td><td class="crd-td">108M (1526AD) to 178M (1757AD)</td><td class="crd-td">Ain-i-Akbari, Mughal revenue ledgers, Vijayanagara epigraphy</td></tr>
<tr><td class="crd-td">2. Mediaeval: Colonial Trading Settlements</td><td class="crd-td">1498AD-1757AD</td><td class="crd-td">18.853 records</td><td class="crd-td">1.316.175</td><td class="crd-td">44M (1498AD) to 71M (1757AD)</td><td class="crd-td">VOC, Portuguese Estado da India and EIC factory records</td></tr>
<tr><td class="crd-td">3. Southern: Tamil Nadu &amp; Kerala to Sangam</td><td class="crd-td">10000BC-300AD</td><td class="crd-td">2.346 records</td><td class="crd-td">167.458</td><td class="crd-td">35k (10000BC) to 5,1M (300AD)</td><td class="crd-td">Sangam corpus, megalithic burials, Adichanallur excavations</td></tr>
<tr><td class="crd-td">3. Southern: Tamil Nadu &amp; Kerala to Mughal Era</td><td class="crd-td">300AD-1526AD</td><td class="crd-td">3.223 records</td><td class="crd-td">167.458</td><td class="crd-td">5,1M (300AD) to 12,8M (1526AD)</td><td class="crd-td">Imperial Chola temple inscriptions, Pandyan grants, Chera rolls</td></tr>
<tr><td class="crd-td">3. Southern: Tamil Nadu &amp; Kerala to British Raj</td><td class="crd-td">1526AD-1801AD</td><td class="crd-td">3.172 records</td><td class="crd-td">167.458</td><td class="crd-td">12,8M (1526AD) to 20,5M (1801AD)</td><td class="crd-td">Nayak revenue rolls, Poligar records, EIC Madras surveys</td></tr>
<tr><td class="crd-td">3. Peripheral: Sri Lanka &amp; Maldives to British</td><td class="crd-td">10000BC-1796AD</td><td class="crd-td">2.416 records</td><td class="crd-td">63.718</td><td class="crd-td">12k (10000BC) to 1,98M (1796AD)</td><td class="crd-td">Mahavamsa, Culavamsa, Dutch VOC censuses, Maldivian tarikhs</td></tr>
<tr><td class="crd-td">3. Peripheral: Pakistan to British Rule</td><td class="crd-td">10000BC-1849AD</td><td class="crd-td">10.201 records</td><td class="crd-td">847.968</td><td class="crd-td">85k (10000BC) to 15,2M (1849AD)</td><td class="crd-td">Punjab settlement reports, Sikh darbar rolls, Sindh gazetteers</td></tr>
<tr><td class="crd-td">3. Peripheral: Nepal &amp; Bhutan to British Rule</td><td class="crd-td">10000BC-1816AD</td><td class="crd-td">3.875 records</td><td class="crd-td">183.712</td><td class="crd-td">15k (10000BC) to 3,65M (1816AD)</td><td class="crd-td">Lalitpur and Kathmandu inscriptions, Gorkha tax and guthi rolls</td></tr>
<tr><td class="crd-td">4. British India: Plassey to 1857 Mutiny</td><td class="crd-td">1757AD-1857AD</td><td class="crd-td">47.529 records</td><td class="crd-td">4.353.693</td><td class="crd-td">185M (1757AD) to 244M (1857AD)</td><td class="crd-td">EIC Fifth Report, decennial district revenues, Buchanan surveys</td></tr>
<tr><td class="crd-td">4. British India: 1857 Raj to Partition</td><td class="crd-td">1857AD-1947AD</td><td class="crd-td">48.166 records</td><td class="crd-td">4.358.484</td><td class="crd-td">244M (1857AD) to 424M (1947AD)</td><td class="crd-td">Imperial Gazetteer of India, Census of India 1871-1941 rounds</td></tr>
<tr><td class="crd-td">5. Contemporary: Republic of India</td><td class="crd-td">1947AD-2026AD</td><td class="crd-td">29.377 records</td><td class="crd-td">3.129.521</td><td class="crd-td">344M (1947AD) to 1,47B (2026AD)</td><td class="crd-td">Census of India 1951-2011, SRS vital registration, 2026 estimates</td></tr>
<tr><td class="crd-td">5. Contemporary: Bangladesh Post-1971</td><td class="crd-td">1971AD-2026AD</td><td class="crd-td">4.480 records</td><td class="crd-td">133.590</td><td class="crd-td">67,5M (1971AD) to 174,5M (2026AD)</td><td class="crd-td">BBS decennial censuses (1974-2022), vital statistics, 2026 update</td></tr>
<tr><td class="crd-td">5. Contemporary: Nepal, Sri Lanka, Bhutan, Maldives</td><td class="crd-td">1947AD-2026AD</td><td class="crd-td">5.319 records</td><td class="crd-td">247.430</td><td class="crd-td">15,1M (1947AD) to 54,5M (2026AD)</td><td class="crd-td">CBS Nepal, Sri Lanka DCS, Bhutan NSB, Maldives NBS census rounds</td></tr>
<tr><td class="crd-td">5. Contemporary: Indo-Pakistani Wars &amp; 1971</td><td class="crd-td">1947AD-2026AD</td><td class="crd-td">13.631 records</td><td class="crd-td">981.558</td><td class="crd-td">73M (1947AD) to 254M (2026AD)</td><td class="crd-td">Pakistan PBS censuses (1951-2023), UNHCR refugee registers</td></tr>
<tr><td class="crd-td">5. Contemporary: Sri Lankan Civil War Zone</td><td class="crd-td">1983AD-2026AD</td><td class="crd-td">841 records</td><td class="crd-td">17.754</td><td class="crd-td">2,15M (1983AD) to 2,92M (2026AD)</td><td class="crd-td">Sri Lanka DCS district tallies, UNHCR conflict displacement data</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Structure of the 24 constituent research modules of INDUS, showing chronological spans, gazetteer record counts, spatial areas, population trajectories and primary evidentiary foundations.</figcaption>
</figure>



## Archaeological Substrata and Non-Stationary Matérn Kriging

Prior to the late nineteenth century, national census series are absent across South Asia, making backward projection from modern distributions unreliable across shifting riverine and agrarian frontiers [@KleinGoldewijk2017; @Petrie2017Adaptation]. INDUS constructs a continuous 5-arcminute (4.320 x 2.160 global grid, WGS84) archaeological habitation intensity surface across 62.811 valid terrestrial cells inside the subcontinental domain.

The primary substrata database harmonises 23 archaeological, radiocarbon, epigraphic and heritage repositories into 8.761 domestic and 1.730 frontier assigned site records, yielding 16.212 period-weighted domestic site-complex units across 3.078 domestic catchments (2.971 active) and 290 frontier buffer catchments (3.368 catchment nodes in total), supplemented by 4.865 documented site pixels (Figure 2). Observations span ten chronological horizons: Palaeolithic-Mesolithic (01), Pre-Harappan and Neolithic (02), Mature Harappan (03), Late Harappan and Vedic (04), Mahajanapadas and Maurya (05), Indo-Greek and Sangam (06), Gupta and Classical (07), Early Mediaeval Tripartite and Chola (08), Delhi Sultanate and Vijayanagara (09) and Mughal, Maratha and Early Colonial (10).

To convert raw site counts into continuous habitation surfaces, INDUS applies a five-stage geostatistical workflow [@PaciorekSchervish2006]. Raw site counts within each catchment are first normalised by geodesic Voronoi catchment area (median radius 19,67 km, 90th percentile 26,53 km) and stabilised via the Freeman-Tukey square-root transformation. Empirical Bayes shrinkage with urban-salvage debiasing and arid-zone taphonomic correction next dampens modern salvage clustering around metropolitan infrastructure while recovering buried floodplain signals [@green2019discoverin; @GarciaMolsosa2023Reconstruc; @petrie2025hidden]. A non-stationary Matérn ($\nu = 3/2$) kernel is then calibrated on geodesic inter-catchment separations scaled by local Voronoi radii, decomposing into a short-range riverine clustering parameter ($\tau_1 = 1,35$, weight 0,8, corresponding to effective physical ranges of 28,88 to 32,19 km across horizons) and a macro-ecological parameter ($\tau_2 = 2,90$, exact 2,9025, weight 0,2).

In the fourth stage, dual kriging enforces strictly positive habitation intensities across all 62.811 valid cells. Finally, weighted least-squares log-linear residual kriging couples the kriged surface with physical covariates (habitability, natural biome productivity, ecological suitability, fluvial proximity and coastal access) alongside a 3-cell urban mask buffer around 2.553 documented historical settlements.

<figure class="crd-figure-block" id="fig:kriging-diagnostics">
<img class="crd-figure-img" src="/artefacts/project_indus/1.0/fig2_indus_kriging_diagnostics.png" alt="fig:kriging-diagnostics" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Archaeological substrata and non-stationary Matérn $(\nu = 3/2)$ kriging across South Asia. Panels show multi-repository archaeological catchments (A), normalised semivariogram calibration (B), Mature Harappan habitation intensity (C) and the 1600AD Mughal-era dasymetric surface (D).</figcaption>
</figure>

## Historical Settlement Gazetteers and Dasymetric Allocation

Disaggregating demographic totals solely through rural archaeological densities risks dispersing compact urban populations across adjacent agrarian hinterlands [@bettencourt2021introducti; @hawken2021long]. Every constituent chapter in INDUS therefore integrates a coordinate-anchored historical settlement gazetteer. Across all 24 gazetteers, INDUS compiles 405.723 settlement-chapter records, resolving into 44.825 deduplicated settlements across all epochs and 42.914 contemporary modern settlements calibrated against primary historical demography rather than synthetic single-peak extrapolations [@Habib1982Atlas; @Moosvi1987Economy; @Hambly1982Towns; @Bayly1983Rulers].

Each settlement record carries time-stamped population estimates alongside functional classification and primary documentation across four evidentiary regimes. For prehistoric settlements (10000BC to 600BC), estimates derive from geomagnetic site plans, mounded hectare extents, Indian Archaeology Review Palaeolithic corpora and house-floor density multipliers of 100 to 200 persons per hectare for nucleated mud-brick settlements [@Petrie2017Adaptation; @Orengo2017Large; @Possehl1999IndusAge; @Kenoyer1998AncientCities; @Parikh2019Inheritors; @Petrie2019Revisiting]. For early historic and classical cities (600BC to 1200AD), estimates draw upon excavated rampart circuits, suburb extents, guild and monastic capacities and Ashokan geographical networks [@Erdosy1988Urbanisation; @Allchin1995Archaeology; @Champakalakshmi1996Trade; @Chattopadhyaya1994Making; @Kumar2023Second; @Thapar1981Indian; @Smith2016Finding; @shaw2013archaeolog].

For mediaeval and early modern metropolises (1200AD to 1800AD), populations derive from court chronicles, military mobilisation rolls, fiscal *mahal* and *qasba* registers from the Ain-i-Akbari, European factory correspondence and temple endowments, anchoring major imperial and regional capitals directly to scholarly series while scaling secondary *pargana* and *nadu* seats to subcontinental urban-share elasticities (roughly 15% urban under Akbar in 1595AD and 11% to 13% in 1800AD) [@Habib1982Atlas; @Moosvi1987Economy; @Hambly1982Towns; @Blake1991Shahjahanabad; @Stein1989Vijayanagara; @Eaton1993Rise; @Naqvi1968Urbanisation; @Bayly1983Rulers; @sheikh2004state; @Datta2013Governin; @Carvalhal2025Beyond]. Planned colonial cantonments, hill stations, canal colonies, railway junctions and post-independence industrial cities are excluded from earlier epochs by foundation-year and chronological toponymy filters. From 1800AD to 2026AD, urban series draw upon municipal counts, the Imperial Gazetteer of India (1908), all six Census of India Table A-04 urban classes (1901-2011AD) and Pakistan PBS, Bangladesh BBS, Sri Lanka DCS, Nepal CBS, Bhutan NSB and Maldives NBS enumerations through 2026AD [@ImperialGazetteer1908; @Roy2014Geography; @Dyson2001Prelimin; @Slusser1982NepalMandala; @Phuntsho2013HistoryBhutan; @Walby2012Caste].

During dasymetric downscaling at each target horizon, point urban populations inside a territorial mask are allocated directly to their host 5-arcminute cells. The remaining rural population envelope is then distributed across non-urban cells proportionally to the calibrated archaeological and environmental surface.

# Testing and Validation

## Variogram Calibration, Catchment Diagnostics and Cross-Validation

Table 2 compiles the fitted geostatistical parameters across the ten chronological horizons from the South Asian kriging calibration.



<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Archaeological Horizon</th><th class="crd-th">Chronology</th><th class="crd-th">Support Nodes</th><th class="crd-th">Short Scale (τ₁)</th><th class="crd-th">Macro Scale (τ₂)</th><th class="crd-th">Range (km)</th><th class="crd-th">Nugget/Sill</th><th class="crd-th">Skill (R²)</th><th class="crd-th">Coastal (β₄)</th></tr></thead>
<tbody>
<tr><td class="crd-td">01. Palaeolithic-Mesolithic</td><td class="crd-td">10000BC-2600BC</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">31,58</td><td class="crd-td">0,04</td><td class="crd-td">0,9989</td><td class="crd-td">0,103</td></tr>
<tr><td class="crd-td">02. Pre-Harappan &amp; Neolithic</td><td class="crd-td">7000BC-2600BC</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">32,09</td><td class="crd-td">0,04</td><td class="crd-td">0,9988</td><td class="crd-td">0,0818</td></tr>
<tr><td class="crd-td">03. Mature Harappan</td><td class="crd-td">2600BC-1900BC</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">32,19</td><td class="crd-td">0,04</td><td class="crd-td">0,999</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">04. Late Harappan &amp; Vedic</td><td class="crd-td">1900BC-600BC</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">30,91</td><td class="crd-td">0,04</td><td class="crd-td">0,9987</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">05. Mahajanapadas &amp; Maurya</td><td class="crd-td">600BC-185BC</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">31,36</td><td class="crd-td">0,04</td><td class="crd-td">0,9988</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">06. Indo-Greek &amp; Sangam</td><td class="crd-td">185BC-300AD</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">29,76</td><td class="crd-td">0,04</td><td class="crd-td">0,9988</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">07. Gupta &amp; Classical</td><td class="crd-td">319AD-750AD</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">30,5</td><td class="crd-td">0,04</td><td class="crd-td">0,9988</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">08. Tripartite &amp; Imperial Chola</td><td class="crd-td">750AD-1206AD</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">29,68</td><td class="crd-td">0,04</td><td class="crd-td">0,9988</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">09. Delhi Sultanate &amp; Vijayanagara</td><td class="crd-td">1206AD-1526AD</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">30,47</td><td class="crd-td">0,04</td><td class="crd-td">0,9989</td><td class="crd-td">0,01</td></tr>
<tr><td class="crd-td">10. Mughal &amp; Early Colonial</td><td class="crd-td">1526AD-1757AD</td><td class="crd-td">3.078 domestic</td><td class="crd-td">1,35</td><td class="crd-td">2,9</td><td class="crd-td">28,88</td><td class="crd-td">0,04</td><td class="crd-td">0,9989</td><td class="crd-td">0,01</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Geostatistical parameters, semivariogram calibration, effective short ranges, nugget-to-sill ratios and residual skill for the non-stationary Matérn archaeological kriging mosaic across all ten chronological horizons (3.078 domestic catchments and 290 frontier nodes).</figcaption>
</figure>



Three diagnostic properties emerge from this calibration. When inter-catchment geodesic separations are normalised by local Voronoi support radii (median 19,67 km, 90th percentile 26,53 km), empirical semivariances collapse onto stable dimensionless correlation scales (Figure 2, Panel B). The short-range riverine clustering parameter settles at $\tau_1 = 1,35$ (weight 0,8), translating into effective physical correlation ranges between 28,88 km in the Mughal-Early Colonial horizon and 32,19 km during the Mature Harappan period, while the macro-ecological scale remains at $\tau_2 = 2,90$ (exact 2,9025, weight 0,2). Across all ten horizons, the calibrated nugget-to-sill ratio holds at 0,04 and residual $R^2$ ranges from 0,9987 to 0,999, showing that roughly 96% of variance in transformed site intensity reflects genuine catchment-scale structure rather than survey noise [@PaciorekSchervish2006; @Neogi2019Geoarchaeo].

Coastal covariate weights ($\beta_4$) capture shifting littoral visibility across epochs. In the Palaeolithic-Mesolithic (01) and Pre-Harappan (02) horizons, coastal weighting stands at 0,103 and 0,0818, reflecting early foraging sites, Sri Lankan coastal caves and littoral shell-midden networks [@Coningham2025Village; @Roberts2015Local]. From the Mature Harappan horizon (03) onward, $\beta_4$ converges to its regularised floor of 0,01 as alluvial riverine corridors and the 2.553 documented urban settlement anchors carry the main spatial signal, while later maritime ports along the Malabar, Coromandel and Gujarat littorals enter directly through point settlement allocations [@Lakshminarayan2018Great; @BurtonPage2008Documentat; @Subrahmanyam1989Coromandel; @Abraham2023Recent].

Because the 3.078 domestic catchments and 290 frontier buffer nodes follow hydrological basin divides rather than post-1947 international borders, the kriged surface crosses modern frontiers without boundary seam cliffs, linking Pakistani and Indian Punjab as well as West Bengal and Bangladesh smoothly (Figure 2, Panels C and D).

## Comparison with Global Baselines

Figure 3 (Panel A) and Table 3 compare the subcontinental population trajectory of INDUS against the classical baselines of McEvedy and Jones (1978), Maddison (2001) and HYDE 3.2 [@McEvedyJones1978; @Maddison2001; @KleinGoldewijk2017].



<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Benchmark</th><th class="crd-th">INDUS Reconstructed</th><th class="crd-th">McEvedy &amp; Jones</th><th class="crd-th">HYDE 3.2</th><th class="crd-th">Maddison</th><th class="crd-th">Mean Density</th></tr></thead>
<tbody>
<tr><td class="crd-td">10000BC</td><td class="crd-td">250k</td><td class="crd-td">100k</td><td class="crd-td">172k</td><td class="crd-td">-</td><td class="crd-td">0,06/km²</td></tr>
<tr><td class="crd-td">5000BC</td><td class="crd-td">1,4M</td><td class="crd-td">700k</td><td class="crd-td">1,15M</td><td class="crd-td">-</td><td class="crd-td">0,32/km²</td></tr>
<tr><td class="crd-td">2500BC</td><td class="crd-td">6,2M</td><td class="crd-td">4M</td><td class="crd-td">4,8M</td><td class="crd-td">-</td><td class="crd-td">1,42/km²</td></tr>
<tr><td class="crd-td">1000BC</td><td class="crd-td">16,5M</td><td class="crd-td">12M</td><td class="crd-td">14,2M</td><td class="crd-td">-</td><td class="crd-td">3,77/km²</td></tr>
<tr><td class="crd-td">300BC</td><td class="crd-td">46M</td><td class="crd-td">30M</td><td class="crd-td">38,5M</td><td class="crd-td">-</td><td class="crd-td">10,5/km²</td></tr>
<tr><td class="crd-td">1AD</td><td class="crd-td">55M</td><td class="crd-td">35M</td><td class="crd-td">42M</td><td class="crd-td">55M</td><td class="crd-td">12,56/km²</td></tr>
<tr><td class="crd-td">500AD</td><td class="crd-td">63M</td><td class="crd-td">50M</td><td class="crd-td">54M</td><td class="crd-td">-</td><td class="crd-td">14,38/km²</td></tr>
<tr><td class="crd-td">1000AD</td><td class="crd-td">75M</td><td class="crd-td">79M</td><td class="crd-td">72M</td><td class="crd-td">75M</td><td class="crd-td">17,12/km²</td></tr>
<tr><td class="crd-td">1500AD</td><td class="crd-td">106M</td><td class="crd-td">105M</td><td class="crd-td">102M</td><td class="crd-td">110M</td><td class="crd-td">24,2/km²</td></tr>
<tr><td class="crd-td">1600AD</td><td class="crd-td">138M</td><td class="crd-td">135M</td><td class="crd-td">132M</td><td class="crd-td">135M</td><td class="crd-td">31,51/km²</td></tr>
<tr><td class="crd-td">1700AD</td><td class="crd-td">168M</td><td class="crd-td">165M</td><td class="crd-td">160M</td><td class="crd-td">165M</td><td class="crd-td">38,36/km²</td></tr>
<tr><td class="crd-td">1800AD</td><td class="crd-td">204M</td><td class="crd-td">190M</td><td class="crd-td">188M</td><td class="crd-td">-</td><td class="crd-td">46,58/km²</td></tr>
<tr><td class="crd-td">1857AD</td><td class="crd-td">244M</td><td class="crd-td">232M</td><td class="crd-td">238M</td><td class="crd-td">-</td><td class="crd-td">55,71/km²</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Comparison of long-run subcontinental population estimates between INDUS, McEvedy and Jones (1978), HYDE 3.2 (Klein Goldewijk et al. 2017) and Maddison (2001) across pre-modern benchmarks from 10000BC to 1857AD.</figcaption>
</figure>



<figure class="crd-figure-block" id="fig:trajectories">
<img class="crd-figure-img" src="/artefacts/project_indus/1.0/fig3_indus_long_run_trajectories.png" alt="fig:trajectories" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 3.</span> Long-run demographic trajectories and comparative baselines across South Asia from 10000BC to 2026AD. Panel A compares INDUS against McEvedy and Jones (1978) and HYDE 3.2 across the pre-modern eras, while Panel B traces modern population growth reaching 1,95B across the seven sovereign states.</figcaption>
</figure>

At the subcontinental scale, INDUS agrees broadly with earlier benchmarks across major historical markers: the turn of the era (55M in INDUS and Maddison against 35M in McEvedy and Jones), the mediaeval baseline at 1000AD (75M in INDUS and Maddison against 79M in McEvedy and Jones) and the Mughal peak at 1600AD (138M in INDUS against 135M in McEvedy and Jones and Maddison).

Three substantial divergences nonetheless separate INDUS from global top-down baselines. During the Bronze Age Mature Harappan climax (2600-1900BC), INDUS places the subcontinental population at 6,2M, with the Greater Indus basin, Cholistan and Gujarat supporting roughly 3,4M to 4,5M inhabitants. This exceeds McEvedy and Jones' 4M total because satellite remote sensing and pedestrian surveys have revealed dense multi-tier rural and urban hierarchies across northwest India and Pakistan [@Petrie2017Adaptation; @Orengo2020Automated; @Parikh2019Inheritors]. During the Second Urbanisation and the Mauryan Empire (600-185BC), INDUS records an earlier Gangetic acceleration to 46M by 300BC, above McEvedy and Jones' 30M figure, reflecting the carrying capacity of wet-rice transplantation, iron forest clearance and monumental centres such as Pataliputra and Sisupalgarh [@Fuller2011Pathways; @Sharma2018Mauryan; @shaw2003ancient]. Finally, INDUS tracks autonomous agrarian growth in peninsular South Asia and Sri Lanka, capturing Sangam Tamilakam (5,1M by 300AD) and the irrigation tank networks of the Cholas, Vijayanagara and the Dry Zone, where southern India alone exceeded 20M inhabitants by the sixteenth century [@Stein1966Land; @Bes2022Heirs; @Abeywardana2018Ancient; @KingwellBanham2019Rainfed].

# Results

## Holocene Foragers and Pre-Harappan Settlement (10000BC-2600BC)

At the transition to the Holocene (10000BC), human population across the 4,38M km² South Asian domain stood at roughly 250k, or 0,057 inhabitants/km² (Table 3). Late Palaeolithic and Mesolithic forager bands clustered along Vindhyan and central Indian rock shelters (such as Bhimbetka), limestone caves in Sri Lanka (Fa-Hien Lena and Batadombalena) and the *teri* sand dunes of coastal Tamil Nadu and Kerala [@Jha2025Geoarchaeo; @Coningham2025Village]. The Indus basin held roughly 140k inhabitants, peninsular South Asia 35k, the Sri Lankan and Maldivian littoral 12k, the Himalayan foothills 15k and the Gangetic-peninsular woodlands the remainder.

During the Holocene climatic optimum (8000-5000BC), stronger southwest monsoonal rains expanded perennial river regimes and supported early agro-pastoral villages [@Saraswat1991Archaeobot; @Lemmen2013Simulation]. At Mehrgarh in the Kachi plain of Balochistan, aceramic and ceramic Neolithic strata (7000-5000BC) preserve zebu cattle (*Bos indicus*), naked barley and emmer wheat alongside mud-brick granaries, while peninsular ash-mound settlements developed local millet-pulse pastoralism [@Khan2021Hydro; @Petrie2016Feeding; @Roberts2015Local; @Johansen2023Social]. Subcontinental numbers climbed to 1,4M by 5000BC (0,32/km²).

Between 4000BC and 2600BC, farming villages proliferated across the floodplains of the Indus, Ghaggar-Hakra and Sarasvati drainages. Regional traditions including Kot Diji, Amri, Sothi-Siswal and Hakra Wares established nucleated settlements with specialised ceramic kilns and copper metallurgy [@Angourakis2020Downsize; @Kumari2025Late; @Pathak2018Genetic]. Subcontinental population surpassed 3,5M around 3000BC and reached 6,2M by 2500BC (1,42/km²).

## Mature Harappan Urbanism and Contraction (2600BC-1500BC)

The Mature Harappan era (2600-1900BC) marks South Asia's first urban climax. Spanning more than 1,6M km² across Pakistan and northwestern India, the Indus Valley Civilisation built a planned urban hierarchy led by five metropolises: Mohenjo-daro (Sindh), Harappa (Punjab), Rakhigarhi (Haryana), Dholavira (Kachchh) and Ganweriwala (Cholistan), linked to fortified secondary towns such as Lothal, Kalibangan, Chanhudaro and Banawali and over a thousand rural villages [@Petrie2017Adaptation; @Orengo2020Automated; @Parikh2019Inheritors; @Petrie2019Revisiting]. Around 2200BC, the Greater Indus basin held roughly 4,5M inhabitants, with Mohenjo-daro and Rakhigarhi housing 40k to 42k people each and Harappa 35k [@Possehl1999IndusAge; @Kenoyer1998AncientCities].

Civic infrastructure relied on baked-brick housing, orthogonal street grids, public baths, lined wells, covered drains, standardised weights and maritime trade with Dilmun (Bahrain), Magan (Oman) and Mesopotamia [@Valentine2015Evidence; @Khan2013Bricks]. Archaeobotanical and isotopic evidence indicates that Mature Harappan cultivators buffered monsoonal variability by pairing winter wheat and barley with summer millets and rice [@Sarkar2016Oxygen; @Petrie2016Feeding; @Neogi2019Geoarchaeo].

Between 1900BC and 1300BC, abrupt weakening of the southwest summer monsoon around 4100BP and hydrographic shifts along the Ghaggar-Hakra system disrupted urban integration [@dixit2014abrupt; @singh2017counter]. Monumental civic structures and script fell out of use as rural populations relocated eastward into the upper Yamuna-Ganga interfluve and southward into Gujarat, contracting the Indus regional mask to 2,7M by 1300BC while Gangetic village numbers grew.

## Gangetic Iron Age and the Mauryan Climax (1500BC-185BC)

From 1500BC to 600BC, South Asia's demographic weight shifted decisively into northern and eastern India. Iron metallurgy after 1200BC accelerated clearance across the monsoonal forests of the Indo-Gangetic divide and the Middle Ganga plain [@Witzel2008Developmen; @Kumari2025Late]. Painted Grey Ware (PGW) settlements multiplied along river bluffs in Punjab, Haryana and western Uttar Pradesh, raising regional numbers from 5,2M in 1500BC to 18,5M in 500BC (Table 1).

From 600BC onward, wet-rice transplantation (*ropana*) in Bihar and eastern Uttar Pradesh generated reliable agrarian surpluses for the Second Urbanisation [@Fuller2011Pathways; @Kumar2023Second; @hawken2021long]. The Northern Black Polished Ware (NBPW) horizon saw the rise of the sixteen Mahajanapadas, including Magadha, Kosala, Vatsa and Kuru [@Dwivedi2019Early]. Ramparted capitals expanded at Pataliputra, Rajgir, Kausambi, Varanasi, Ujjain, Sravasti, Ayodhya and Champa, with Pataliputra growing over 1.500 hectares to house 150k to 250k inhabitants; subcontinental population rose from 21M in 600BC to 32,5M in 345BC.

Under the Nanda dynasty (345-321BC) and the Maurya Empire (322-185BC) of Chandragupta Maurya and Ashoka, political integration spanned almost the entire subcontinent into eastern Afghanistan [@Sharma2018Mauryan; @Thapar1981Indian]. Ashokan rock and pillar edicts traced major arterial corridors along the *Uttarapatha* from Taxila to Tamralipti in the Bengal delta, complemented by central Indian monastic and irrigation landscapes [@Smith2016Finding; @shaw2003ancient; @shaw2013archaeolog]. By 300BC, subcontinental population reached 46M (10,5/km²), with 39M inside the Mauryan core.

## Classical Polities and Sangam Tamilakam (185BC-1206AD)

Following Mauryan fragmentation around 185BC, regional trade and agrarian expansion accelerated across multiple corridors. In the northwest, Indo-Greek, Indo-Scythian and Kushan polities linked Central Asia to the Gangetic basin via Gandhara, sustaining dense urban life at Taxila, Barikot, Mathura and Peshawar [@Fauconnier2015Occidente; @Kumar2026Environmen; @Mairs2020Graeco; @Iori2023Urban; @Ali2002Exploratio; @Spengler2020Southern]. In the Deccan, the Satavahanas developed interior and coastal market towns at Pratishthana, Amaravati and Junnar tied to western Indian Ocean commerce [@Reden2019Handbook; @Shimada2012Early; @Seland2014Archaeolog].

In the south, the Sangam era (300BC-300AD) saw classical urbanism flourish under the Chera, Chola and Pandya kingdoms [@Abraham2003Chera]. Emporia such as Muziris (Pattanam), Poompuhar (Kaveripattinam), Korkai and Arikamedu traded black pepper, textiles, beryls and pearls for Roman bullion, glassware and wine [@Lakshminarayan2018Great; @Coningham2021Urban; @Tomber2007Rome; @Cobb2015Balancing; @cobb2018black; @Simmons2023Behind; @Abraham2023Recent]. By 300AD, the Tamil Nadu and Kerala mask held 5,1M inhabitants, lifting the subcontinental total to 55M at 1AD and 63M by 500AD.

Under the Gupta Empire (319-550AD) and Harsha (606-647AD), royal *brahmadeya* and *devadana* grants extended plough cultivation into forest margins across northern and central India [@Thapar1979Indian; @Kulke2009Bibliograp]. Between 750AD and 1206AD, tripartite rivalry among the Gurjara-Pratiharas, Palas and Rashtrakutas unfolded alongside Ghaznavid raids in the northwest [@Anooshahr2021Ghaznavi]. In the peninsula and Sri Lanka, Imperial Chola stone anicuts in the Kaveri delta and monumental Dry Zone reservoirs anchored dense rice-growing populations, while atolls of the Maldives entered wider Indian Ocean exchange [@Stein1966Land; @Champakalakshmi1996Trade; @Abeywardana2018Ancient; @Bebermeier2023Domesticat; @Feener2021Maldives]. Subcontinental numbers reached 75M in 1000AD and 97M by 1206AD.

## Delhi Sultanate, Vijayanagara and Mughal Peak (1206AD-1757AD)

The founding of the Delhi Sultanate in 1206AD introduced monetised *iqta* revenue assignments that stimulated urban crafts and garrison towns across Delhi (reaching 340k in 1350AD), Daulatabad, Jaunpur, Gaur (220k) and Lahore [@Aamir2026Slave; @Eaton2019India; @Eaton1993Rise; @sheikh2004state]. Sultan Firuz Shah Tughlaq (1351-1388AD) cut canals across the Yamuna-Sutlej interfluve, expanding cultivation in Haryana and eastern Punjab. In southern India, the Vijayanagara Empire (1336-1565AD) built stone fortifications and irrigation reservoirs at Hampi sustaining an urban core of 420k to 450k [@Bes2022Heirs; @Stein1989Vijayanagara]. Domain population rose from 74M in 1206AD to 106M in 1500AD.

Established by Babur in 1526AD and consolidated under Akbar (1556-1605AD), the Mughal Empire erected one of the most detailed agrarian fiscal administrations in early modern Afro-Eurasia [@Chandra2025Akbar; @Eaton2019India; @Habib1982Atlas; @Moosvi1987Economy; @Datta2013Governin]. Akbar's *zabt* system surveyed arable acreage in *bighas*, graded soil yields and assessed cash revenue across fifteen *subahs*, as recorded in the Ain-i-Akbari (1595AD).

Under Jahangir, Shah Jahan and Aurangzeb, Mughal urbanism attained a remarkable scale. Delhi (Shahjahanabad) housed 500k inhabitants by 1700AD, Agra peaked at 500k to 550k in 1620-1650AD and Lahore reached 350k, while textile and commercial hubs such as Ahmedabad (240k), Vijayapura (220k), Hyderabad (220k), Surat (200k), Patna (200k), Dhaka (180k-200k) and Burhanpur (145k) anchored dense artisanal networks [@Hambly1982Towns; @Blake1991Shahjahanabad; @Naqvi1968Urbanisation; @BurtonPage2008Documentat; @Guha2011Forms; @Riello2009India; @Carvalhal2025Beyond]. Subcontinental population rose from 108M in 1526AD to 138M in 1600AD (31,51/km²), 168M in 1700AD (38,36/km²) and 178M by 1757AD. Meanwhile, European companies established coastal factories at Goa, Daman, Diu, Cochin, Pulicat, Pondicherry, Chandernagore, Madras (1639), Bombay (1668) and Calcutta (1690) [@Subrahmanyam1989Coromandel].

## Colonial Rule, Famines and the Census Era (1757AD-1947AD)

The East India Company's victory at Plassey (1757AD) and acquisition of the Bengal *Diwani* (1765AD) initiated British territorial rule, extended over the next century across the Maratha Confederacy, Mysore, Punjab and Kandy. Rigid colonial land settlements (the Permanent Settlement in Bengal in 1793, Ryotwari in Madras and Bombay and Mahalwari in the North-Western Provinces) interacted with export commercialisation and climatic shocks to heighten agrarian vulnerability [@Roy2014Geography; @Frykenberg1967Studies; @CHAKRABARTI2016Agrarian; @Major2020British]. The Great Bengal Famine of 1770 killed roughly 10M people (a third of Bengal's population), and artisanal textile de-industrialisation combined with regional dearths kept growth between 1757AD and 1857AD to 0,27% per annum (185M to 244M) [@Roy2007Globalisat; @Roy2018State; @Clingingsmith2017Deindustri].

After 1857, Crown rule expanded railways (65.000 km by 1947) and Punjab canal colonies (reclaiming over 4M hectares) [@Spate1947Partitio]. The decennial Imperial Census of India, begun in 1871-1881AD, established systematic population counts across British provinces and princely states (Table 4) [@Walby2012Caste].



<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Census Horizon</th><th class="crd-th">Republic of India</th><th class="crd-th">Pakistan</th><th class="crd-th">Bangladesh</th><th class="crd-th">Other 4 Polities</th><th class="crd-th">INDUS Total</th><th class="crd-th">Mean Density</th></tr></thead>
<tbody>
<tr><td class="crd-td">1881AD (First Synchronous)</td><td class="crd-td">212M</td><td class="crd-td">16M</td><td class="crd-td">25M</td><td class="crd-td">15M</td><td class="crd-td">268M</td><td class="crd-td">61,19/km²</td></tr>
<tr><td class="crd-td">1901AD (Early Imperial)</td><td class="crd-td">238M</td><td class="crd-td">17M</td><td class="crd-td">29M</td><td class="crd-td">11M</td><td class="crd-td">295M</td><td class="crd-td">67,35/km²</td></tr>
<tr><td class="crd-td">1921AD (Interwar Post-Flu)</td><td class="crd-td">251M</td><td class="crd-td">21M</td><td class="crd-td">33M</td><td class="crd-td">10M</td><td class="crd-td">315M</td><td class="crd-td">71,92/km²</td></tr>
<tr><td class="crd-td">1941AD (Pre-Partition Peak)</td><td class="crd-td">319M</td><td class="crd-td">28M</td><td class="crd-td">42M</td><td class="crd-td">11M</td><td class="crd-td">400M</td><td class="crd-td">91,32/km²</td></tr>
<tr><td class="crd-td">1951AD (Post-Partition Base)</td><td class="crd-td">361M</td><td class="crd-td">34M</td><td class="crd-td">44M</td><td class="crd-td">16M</td><td class="crd-td">455M</td><td class="crd-td">103,88/km²</td></tr>
<tr><td class="crd-td">1971AD (Pre-Bangladesh War)</td><td class="crd-td">548M</td><td class="crd-td">65M</td><td class="crd-td">68M</td><td class="crd-td">25M</td><td class="crd-td">706M</td><td class="crd-td">161,19/km²</td></tr>
<tr><td class="crd-td">1991AD (Post-Colonial Climax)</td><td class="crd-td">846M</td><td class="crd-td">114M</td><td class="crd-td">106M</td><td class="crd-td">37M</td><td class="crd-td">1.103M</td><td class="crd-td">251,83/km²</td></tr>
<tr><td class="crd-td">2011AD (Contemporary Census)</td><td class="crd-td">1.211M</td><td class="crd-td">185M</td><td class="crd-td">144M</td><td class="crd-td">48M</td><td class="crd-td">1.588M</td><td class="crd-td">362,56/km²</td></tr>
<tr><td class="crd-td">2026AD (INDUS Benchmark)</td><td class="crd-td">1.465M</td><td class="crd-td">254M</td><td class="crd-td">175M</td><td class="crd-td">55M</td><td class="crd-td">1.949M</td><td class="crd-td">444,98/km²</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Decennial census trajectory and contemporary population expansion across the constituent sovereign polities of South Asia from the first synchronous imperial census in 1881AD to 2026AD.</figcaption>
</figure>



However, the late nineteenth century was scarred by catastrophic mortality crises (Table 5). The Great Famine of 1876-1878 caused between 6M and 10M excess deaths across Madras, Mysore and Bombay, while the double famine of 1896-1897 and 1899-1900 claimed a further 4M to 8M lives. In 1918-1919, the global influenza pandemic swept through South Asia, killing approximately 17M to 20M people (roughly 5% of the total population), resulting in an absolute subcontinental demographic stagnation between 1911 and 1921AD (growing from 303M to only 315M) [@Dyson2001Prelimin].

During the Second World War, the 1943 Bengal Famine claimed 2,1M to 3M lives amid wartime grain denials, Japanese occupation of Burma, inflation and administrative failure [@Mallik2022Colonial]. On the eve of independence in 1947, subcontinental population stood at 424M.



<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Historical Shock Event</th><th class="crd-th">Time Horizon</th><th class="crd-th">Estimated Impact</th><th class="crd-th">Demographic Significance</th></tr></thead>
<tbody>
<tr><td class="crd-td">Great Bengal Famine of 1770</td><td class="crd-td">1769-1773AD</td><td class="crd-td">~10M excess deaths (one-third of Bengal)</td><td class="crd-td">Mass depopulation of western Bengal; jungle encroachment</td></tr>
<tr><td class="crd-td">Chalisa and Doji Bara Famines</td><td class="crd-td">1783-1792AD</td><td class="crd-td">~11M excess deaths across northern and western India</td><td class="crd-td">Severe rural desertion in Rajasthan, Mewat and Maratha lands</td></tr>
<tr><td class="crd-td">Great Famine of 1876-1878</td><td class="crd-td">1876-1878AD</td><td class="crd-td">6,1M to 10,3M excess deaths (El Niño drought)</td><td class="crd-td">Creation of Famine Codes; sharp fertility troughs in Madras</td></tr>
<tr><td class="crd-td">Indian Famines of 1896-1900</td><td class="crd-td">1896-1900AD</td><td class="crd-td">4,5M to 8M excess deaths</td><td class="crd-td">First recorded census contraction in Bombay and Central Provinces</td></tr>
<tr><td class="crd-td">Third Plague Pandemic (Bombay)</td><td class="crd-td">1896-1914AD</td><td class="crd-td">~10M plague deaths across western and northern India</td><td class="crd-td">Urban flight from Bombay; port quarantine measures</td></tr>
<tr><td class="crd-td">Influenza Pandemic of 1918-1919</td><td class="crd-td">1918-1919AD</td><td class="crd-td">17M to 20M excess deaths (~5% of subcontinental population)</td><td class="crd-td">The Great Divide (1921): transition from high to low mortality</td></tr>
<tr><td class="crd-td">Bengal Famine of 1943</td><td class="crd-td">1943-1944AD</td><td class="crd-td">2,1M to 3M excess deaths in rural Bengal</td><td class="crd-td">Severe rural destitution; urban displacement into Calcutta</td></tr>
<tr><td class="crd-td">Partition of India (1947)</td><td class="crd-td">1947-1948AD</td><td class="crd-td">~1M deaths, 14M to 15M forced cross-border refugees</td><td class="crd-td">Demographic polarisation of Punjab and Bengal into two states</td></tr>
<tr><td class="crd-td">Bangladesh Liberation War (1971)</td><td class="crd-td">1971AD</td><td class="crd-td">1,5M to 3M deaths, 10M refugees to India</td><td class="crd-td">Creation of sovereign Bangladesh; massive cross-border return</td></tr>
<tr><td class="crd-td">Sri Lankan Civil War (1983-2009)</td><td class="crd-td">1983-2009AD</td><td class="crd-td">80k to 100k deaths, 800k displaced Tamils</td><td class="crd-td">Depopulation of Northern Province; international diaspora</td></tr>
<tr><td class="crd-td">Indian Ocean Tsunami (2004)</td><td class="crd-td">December 2004</td><td class="crd-td">~45k deaths across Sri Lanka, India and Maldives</td><td class="crd-td">Coastal relocation; devastation of fishing communities</td></tr>
<tr><td class="crd-td">COVID-19 Pandemic (2020-2022)</td><td class="crd-td">2020-2022AD</td><td class="crd-td">3,5M to 5M estimated excess mortality</td><td class="crd-td">Temporary life expectancy decline; urban-to-rural reverse migration</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Major demographic crises, catastrophic famines, pandemics, partitions and conflict dislocations across South Asia from 1770AD to 2026AD.</figcaption>
</figure>



## Partition, Independence and Urban Growth (1947AD-2026AD)

The Partition of British India in August 1947 created the sovereign dominions of India and Pakistan (comprising West and East Pakistan), triggering communal violence and forced migration that uprooted 14M to 15M people across the Punjab and Bengal frontiers with 500k to 1M deaths [@Spate1947Partitio; @Brooks1947Partitio; @Chattha2022Communal; @Iqbal2026Forced; @BANGASH2021Implemen].

In 1971, the Bangladesh Liberation War and military operations in East Pakistan caused 1,5M to 3M deaths and drove over 10M refugees into eastern India before independence, followed closely by the 1974-1975 Bangladesh famine [@Sarkar2024Indian; @Pardesi2019Violent; @Eskander2024Famine]. In Sri Lanka, a 26-year civil war (1983-2009AD) claimed 80k to 100k lives and displaced hundreds of thousands from the Northern and Eastern provinces [@Manogaran1987Ethnic; @Sarvananthan2016Pains; @Orjuela2005Civil].

Despite these shocks, post-colonial public health campaigns, malaria control, maternal and child health interventions, vaccination and Green Revolution agriculture drove rapid demographic expansion [@Dyson2001Prelimin; @Muhuri1995Health; @Chowdhury2009Causes; @Abeykoon2000Fertilit; @Jain2025Populati]. Subcontinental population surged from 455M in 1951AD to 706M in 1971AD, 1,1B in 1991AD, 1,59B in 2011AD and 1,95B by 2026AD (Table 4 and Figure 3, Panel B).

India rose from 361M in 1951AD to 1,47B in 2026AD, becoming the world's most populous state. Over the same span, Pakistan grew from 34M to 254M, Bangladesh from 44M to 175M, Nepal to 31M, Sri Lanka to 22,5M, Bhutan to 790k and Maldives to 525k.

Contemporary South Asian settlement displays marked metropolitan concentration. Fitting a Pareto rank-size curve to cities above 20k inhabitants within the contemporary settlement gazetteer (42.914 post-independence geocoded settlements, evaluated on the 41.599-settlement core plotted in Figure 4, Panel A) yields a Zipf exponent of $\alpha = 0,92$ ($R^2 = 1,00$) [@bettencourt2021introducti].

<figure class="crd-figure-block" id="fig:urban-hierarchy">
<img class="crd-figure-img" src="/artefacts/project_indus/1.0/fig4_indus_urban_hierarchy.png" alt="fig:urban-hierarchy" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 4.</span> Settlement hierarchy and contemporary urban rank-size distribution across South Asia. Panel A plots the Pareto rank-size distribution for contemporary geocoded settlements, while Panel B displays the twelve largest contemporary metropolitan agglomerations.</figcaption>
</figure>

Table 6 details the twelve largest contemporary metropolitan agglomerations in INDUS, headed by Dhaka (23,8M), Mumbai (22,35M), Delhi National Capital Region (19,86M), Karachi (19,65M) and Kolkata (17,08M).



<figure class="crd-table-figure">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Rank</th><th class="crd-th">Metropolitan Agglomeration</th><th class="crd-th">Polity</th><th class="crd-th">Population (2025)</th><th class="crd-th">Economic &amp; Spatial Specialisation</th></tr></thead>
<tbody>
<tr><td class="crd-td">1</td><td class="crd-td">Dhaka</td><td class="crd-td">Bangladesh</td><td class="crd-td">23,8M</td><td class="crd-td">National capital of Bangladesh; manufacturing, garments and delta financial core</td></tr>
<tr><td class="crd-td">2</td><td class="crd-td">Mumbai</td><td class="crd-td">India</td><td class="crd-td">22,35M</td><td class="crd-td">Commercial and financial capital of India; banking, film industry and deepwater port</td></tr>
<tr><td class="crd-td">3</td><td class="crd-td">Delhi NCR</td><td class="crd-td">India</td><td class="crd-td">19,86M</td><td class="crd-td">National capital; political, industrial and service centre of northern India</td></tr>
<tr><td class="crd-td">4</td><td class="crd-td">Karachi</td><td class="crd-td">Pakistan</td><td class="crd-td">19,65M</td><td class="crd-td">Maritime gateway and industrial financial capital of Pakistan; Arabian Sea port</td></tr>
<tr><td class="crd-td">5</td><td class="crd-td">Kolkata</td><td class="crd-td">India</td><td class="crd-td">17,08M</td><td class="crd-td">Historic colonial capital; industrial, maritime and literary hub of eastern India</td></tr>
<tr><td class="crd-td">6</td><td class="crd-td">Lahore</td><td class="crd-td">Pakistan</td><td class="crd-td">13,55M</td><td class="crd-td">Cultural and historic capital of Punjab; academic and industrial centre</td></tr>
<tr><td class="crd-td">7</td><td class="crd-td">Chennai</td><td class="crd-td">India</td><td class="crd-td">10,51M</td><td class="crd-td">Gateway to South India; automobile manufacturing, software and medical hub</td></tr>
<tr><td class="crd-td">8</td><td class="crd-td">Bengaluru</td><td class="crd-td">India</td><td class="crd-td">10,35M</td><td class="crd-td">Silicon Plateau; information technology, aerospace and biotechnology hub</td></tr>
<tr><td class="crd-td">9</td><td class="crd-td">Hyderabad</td><td class="crd-td">India</td><td class="crd-td">9,33M</td><td class="crd-td">Pharmaceutical manufacturing, IT services and historic Deccan core</td></tr>
<tr><td class="crd-td">10</td><td class="crd-td">Ahmedabad</td><td class="crd-td">India</td><td class="crd-td">7,72M</td><td class="crd-td">Textile, chemical and financial metropolis of Gujarat; Sabarmati corridor</td></tr>
<tr><td class="crd-td">11</td><td class="crd-td">Pune</td><td class="crd-td">India</td><td class="crd-td">6,14M</td><td class="crd-td">Automotive manufacturing, education, defence and software engineering centre</td></tr>
<tr><td class="crd-td">12</td><td class="crd-td">Surat</td><td class="crd-td">India</td><td class="crd-td">5,58M</td><td class="crd-td">Global diamond cutting and synthetic textile manufacturing centre</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 6.</span> The twelve largest contemporary metropolitan agglomerations in INDUS, showing rank, sovereign polity, contemporary population (2025) and economic specialisation.</figcaption>
</figure>



# Limitations

Four structural uncertainties govern any quantitative demographic synthesis of South Asia across twelve millennia. Prehistoric and proto-historic totals before 600BC depend on archaeological survey coverage, mound preservation and ethnographic house-floor density multipliers. Across the Indus, Sindh, Bengal and Gangetic floodplains, Holocene river avulsion and alluviation have buried or eroded settlements beneath metres of silt, whereas semi-arid margins such as Cholistan and Saurashtra retain dense surface visibility [@Petrie2017Adaptation; @Orengo2017Large; @GarciaMolsosa2023Reconstruc]. Even after Matérn kriging and empirical Bayes shrinkage, absolute totals carry uncertainty margins of ±35% to 45% in the third millennium BC, narrowing to ±20% to 25% across the Classical and Mediaeval eras (Figure 3, Panel A).

Chronological attribution across the archaeological substrata also retains coarse phase boundaries. Within the 8.761 domestic and 1.730 frontier multi-repository site records (16.212 period-weighted site-complex units across 3.078 domestic catchments), roughly 18% represent multi-period mounds whose transitions between successive horizons (such as Late Harappan and early PGW) remain subject to ongoing stratigraphic revision [@Petrie2019Revisiting; @Kumari2025Late].

Early modern fiscal registers require conversion from cultivated acreage and revenue assessments to resident population. In the Ain-i-Akbari (1595AD), assessments appear in *bighas* and *dams* rather than headcounts [@Chandra2025Akbar; @Eaton2019India; @Moosvi1987Economy; @Datta2013Governin]. Assumptions concerning mean household size (5,5 to 6,2 persons), tax incidence and uncultivated waste yield an uncertainty band of roughly ±10% to 15% around the 138M estimate for 1600AD.

Finally, wartime and partition mortality estimates remain contested because rapid refugee movements disrupted civil registration. Published estimates range from 500k to 1,5M deaths in the 1947 Partition and from 1,5M to 3M excess deaths during the 1971 Bangladesh Liberation War [@Spate1947Partitio; @Sarkar2024Indian; @Pardesi2019Violent; @BANGASH2021Implemen]. INDUS adopts mid-point demographic reconciliations consistent with intercensal cohort survival bounds.

# Conclusion

Over twelve millennia, South Asian population growth reflected repeated shifts between hydrological opportunity, agrarian technology and political integration. At the Pleistocene-Holocene transition (10000BC), roughly 250k foragers occupied the subcontinent at 0,057 inhabitants/km². Early farming in the Balochistan piedmont and Indus plains expanded into the Mature Harappan urban network (2600-1900BC), raising subcontinental numbers to 6,2M across planned cities, coastal ports and rural hamlets.

Mid-Holocene aridification prompted eastward and peninsular settlement realignment, underpinning the Gangetic Second Urbanisation (600-300BC). Wet-rice transplantation, iron forest clearance and Mauryan territorial integration lifted population to 46M by 300BC and 55M at 1AD. Classical and early mediaeval polities across northern India, the Deccan, Sangam Tamilakam and the Sri Lankan Dry Zone consolidated this agrarian base to reach 75M by 1000AD.

Under the Delhi Sultanate, Vijayanagara and the Mughal Empire, monetised land revenue, canal works and export textile manufacturing lifted subcontinental totals to 138M in 1600AD and 178M in 1757AD. Colonial administration subsequently paired railway integration, Punjab canal irrigation and decennial census enumeration with rigid revenue demands and export exposure that exacerbated mortality crises from 1770 to 1943, holding population growth to modest rates until the interwar mortality decline.

Following 1947, public health interventions, infectious-disease control and Green Revolution grain yields reduced infant and adult mortality across all seven sovereign states. Between 1951 and 2026AD, South Asian population quadrupled from 455M to 1,95B, concentrating in twelve multi-million-inhabitant urban agglomerations while preserving the riverine and deltaic settlement axes traced throughout INDUS.

# Sources

<div id="refs"></div>
