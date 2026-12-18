Studies on Population
================
Aust Kätzchen
20 November 2026



- [Abstract](#abstract)
- [Background](#background)
- [Methodology](#methodology)
  - [Spatial Scope, Territorial Regimes and Hierarchical
    Masking](#spatial-scope-territorial-regimes-and-hierarchical-masking)
  - [Archaeological Substrata and Non-Stationary Matérn
    Kriging](#archaeological-substrata-and-non-stationary-matérn-kriging)
  - [Historical Settlement Gazetteers and Dasymetric
    Allocation](#historical-settlement-gazetteers-and-dasymetric-allocation)
- [Testing and Validation](#testing-and-validation)
  - [Variogram Calibration, Catchment Diagnostics and
    Cross-Validation](#variogram-calibration-catchment-diagnostics-and-cross-validation)
  - [Comparison with Global
    Baselines](#comparison-with-global-baselines)
- [Results](#results)
  - [Holocene Foragers and Pre-Harappan Settlement
    (10000BC-2600BC)](#holocene-foragers-and-pre-harappan-settlement-10000bc-2600bc)
  - [Mature Harappan Urbanism and Contraction
    (2600BC-1500BC)](#mature-harappan-urbanism-and-contraction-2600bc-1500bc)
  - [Gangetic Iron Age and the Mauryan Climax
    (1500BC-185BC)](#gangetic-iron-age-and-the-mauryan-climax-1500bc-185bc)
  - [Classical Polities and Sangam Tamilakam
    (185BC-1206AD)](#classical-polities-and-sangam-tamilakam-185bc-1206ad)
  - [Delhi Sultanate, Vijayanagara and Mughal Peak
    (1206AD-1757AD)](#delhi-sultanate-vijayanagara-and-mughal-peak-1206ad-1757ad)
  - [Colonial Rule, Famines and the Census Era
    (1757AD-1947AD)](#colonial-rule-famines-and-the-census-era-1757ad-1947ad)
  - [Partition, Independence and Urban Growth
    (1947AD-2026AD)](#partition-independence-and-urban-growth-1947ad-2026ad)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Sources](#sources)

# Abstract

Reconstructing the long-run demographic history of South Asia requires
integrating prehistoric archaeological site registers, epigraphic and
numismatic records, mediaeval administrative chronicles, early modern
revenue surveys and modern census statistics
[\[1\]](#ref-McEvedyJones1978)[\[2\]](#ref-KleinGoldewijk2017). Global
historical demographic datasets such as HYDE disaggregate national
totals onto 5-arcminute grids primarily through environmental
suitability weights and contemporary population distributions
[\[2\]](#ref-KleinGoldewijk2017). Across the Indian subcontinent, where
settlement geography underwent major realignments over the Holocene from
the Bronze Age Indus basin to the Gangetic plain, the Deccan plateau,
the southern river deltas and the Himalayan foothills, backward
projections from modern distributions misallocate historical inhabitants
[\[3\]](#ref-Petrie2017Adaptation)[\[4\]](#ref-Fuller2011Pathways).
INDUS offers a bottom-up reconstruction spanning all seven sovereign
states of South Asia (India, Pakistan, Bangladesh, Sri Lanka, Nepal,
Bhutan and Maldives) across 4,38M km² from 10000BC to 2026AD. The
reconstruction harmonises 24 constituent regional studies, coupling
16.212 period-weighted domestic archaeological site-complex units (drawn
from 8.761 domestic and 1.730 frontier multi-repository records across
23 repositories) in 3.078 domestic catchments (2.971 active) and 290
frontier buffer catchments with 405.723 settlement-chapter records
across 24 gazetteers (44.825 deduplicated settlements across all epochs;
42.914 contemporary modern settlements). Geostatistical interpolation
applies a non-stationary Matérn ($\nu = 3/2$) kernel ($\tau_1 = 1,35$,
$\tau_2 = 2,90$) scaled by local geodesic Voronoi catchment radii
(median 19,67 km, 90th percentile 26,53 km) across 62.811 valid
5-arcminute land cells, generating continuous habitation surfaces
without administrative seam artefacts
[\[5\]](#ref-PaciorekSchervish2006). Pre-modern subcontinental
population expanded from 250k in 10000BC (0,057/km²) to 1,4M in 5000BC,
6,2M during the Mature Harappan climax (2500BC), 16,5M in 1000BC, 46M
under the Mauryan Empire (300BC), 55M at 1AD, 75M in 1000AD, 138M under
Akbar (1600AD) and 244M at the onset of Crown rule in 1857AD
[\[6\]](#ref-Maddison2001)[\[7\]](#ref-Moosvi1987Economy). Over the
census era, decennial enumerations and vital registries trace growth
from 268M in 1881AD to 424M in 1947AD despite severe famine and epidemic
shocks, accelerating after independence to 1,10B in 1991AD and 1,95B by
2026AD, distributed across India (1,47B), Pakistan (254M), Bangladesh
(175M) and Sri Lanka, Nepal, Bhutan and Maldives (55M)
[\[8\]](#ref-Dyson2001Prelimin)[\[9\]](#ref-Roy2014Geography).

<img src="figures/fig1_indus_macro_zones.png" width="100%" style="display: block; margin: auto;" />

# Background

Quantitative demographic reconstruction for South Asia poses problems
quite distinct from those encountered in Western Europe or East Asia.
For half a century, global historical demographies have leaned heavily
on the continental aggregates of McEvedy and Jones (1978) and Maddison
(2001) [\[1\]](#ref-McEvedyJones1978)[\[6\]](#ref-Maddison2001). Those
benchmarks placed subcontinental numbers at roughly 100k in 10000BC, 35M
at 1AD, 105M in 1500AD, 165M in 1700AD and 232M in 1850AD. In HYDE 3.1
and HYDE 3.2, Kees Klein Goldewijk and colleagues advanced spatial
demography by allocating national series onto a 5-arcminute raster (~9
km at the equator), combining urban point weights with rural suitability
masks built from coastlines, rivers, soils, terrain slopes and climate
[\[2\]](#ref-KleinGoldewijk2017).

Three structural features of South Asian settlement history complicate
national-scale downscaling across this subcontinent. Most fundamentally,
the demographic centre of gravity migrated repeatedly over the Holocene.
During the third millennium BC, dense urban and village settlement
clustered in the semi-arid northwestern basins of the Indus,
Ghaggar-Hakra and coastal Gujarat, anchoring planned centres such as
Mohenjo-daro, Harappa, Dholavira and Rakhigarhi
[\[3\]](#ref-Petrie2017Adaptation)[\[10\]](#ref-Orengo2020Automated)[\[11\]](#ref-GarciaMolsosa2023Reconstruc).
Following abrupt mid-second-millennium monsoonal weakening and river
channel avulsion
[\[12\]](#ref-dixit2014abrupt)[\[13\]](#ref-singh2017counter)[\[14\]](#ref-Neogi2019Geoarchaeo),
settlement weight shifted eastward across the Indo-Gangetic divide into
the Middle Ganga plain and the Bengal delta, where the Second
Urbanisation emerged after 600BC
[\[4\]](#ref-Fuller2011Pathways)[\[15\]](#ref-Kumar2023Second)[\[16\]](#ref-hawken2021long).
Subsequent millennia saw parallel agrarian and urban growth across
peninsular India, notably in the Kaveri, Krishna and Godavari deltas of
Sangam Tamilakam and the Deccan, as well as the hydraulic tank
landscapes of the Sri Lankan Dry Zone
[\[17\]](#ref-Stein1966Land)[\[18\]](#ref-Coningham2021Urban)[\[19\]](#ref-Abeywardana2018Ancient)[\[20\]](#ref-KingwellBanham2019Rainfed).
Projecting modern population densities backward starves ancient
northwestern and peninsular cores while overpopulating modern industrial
belts.

Political frontiers shifted just as sharply as river courses. The seven
sovereign states established in the mid-twentieth century (India,
Pakistan, Bangladesh, Sri Lanka, Nepal, Bhutan and Maldives) bisect
ancient and mediaeval cultural corridors. The 1947 Partition of British
India cut through the demographic cores of Punjab and Bengal, uprooting
14M to 15M refugees, and was followed in 1971 by the Bangladesh
Liberation War
[\[21\]](#ref-Spate1947Partitio)[\[22\]](#ref-Brooks1947Partitio)[\[23\]](#ref-Chattha2022Communal)[\[24\]](#ref-Pardesi2019Violent)[\[25\]](#ref-BANGASH2021Implemen).
Time series bound to post-1947 borders cannot capture the demographic
coherence of the Mauryan, Gupta, Delhi Sultanate, Mughal or British
domains, nor can they follow long-term exchange across the Himalayan
piedmont and Indian Ocean littoral.

Documentary evidence is equally fragmented across disciplinary
boundaries. Prehistoric and proto-historic estimates rest on systematic
mound surveys, site-area measurements, archaeobotany and isotopic
mobility studies
[\[26\]](#ref-Petrie2016Feeding)[\[27\]](#ref-Valentine2015Evidence)[\[28\]](#ref-Sarkar2016Oxygen)[\[29\]](#ref-petrie2025hidden)[\[30\]](#ref-Hawkes2020Back).
Early historic and mediaeval figures depend upon epigraphic charters,
Ashokan edicts, fortified town circuits, temple endowments and military
levies
[\[31\]](#ref-Thapar1981Indian)[\[32\]](#ref-Kulke2009Bibliograp)[\[33\]](#ref-Smith2016Finding)[\[34\]](#ref-Bes2022Heirs)[\[35\]](#ref-shaw2013archaeolog).
Early modern numbers derive from Mughal fiscal cadasters, above all Abu
al-Fazl’s Ain-i-Akbari (1595AD), supplemented by regional agrarian
accounts and Dutch, Portuguese and English factory registers
[\[36\]](#ref-Eaton2019India)[\[37\]](#ref-Guha2011Forms)[\[38\]](#ref-Chandra2025Akbar)[\[39\]](#ref-Datta2013Governin)[\[40\]](#ref-Carvalhal2025Beyond).
From 1871-1881AD onward, decennial Indian censuses and successor
national statistical offices provide systematic headcounts through
2026AD
[\[8\]](#ref-Dyson2001Prelimin)[\[9\]](#ref-Roy2014Geography)[\[41\]](#ref-Walby2012Caste).

To reconcile these divergent archives, INDUS assembles archaeological
site distributions, coordinate-anchored settlement gazetteers, fiscal
surveys and census enumerations across 24 regional modules and five
chronological-thematic groups from 10000BC to 2026AD.

# Methodology

## Spatial Scope, Territorial Regimes and Hierarchical Masking

To ensure sub-regional accounting integrity across shifting historical
boundaries, INDUS organises its domain of 4,38M km² into a multi-tier
hierarchical masking system spanning 24 constituent research modules and
five regional groups (Table 1 and Figure 1).

The geographic domain encompasses the entire Indian subcontinent and
adjacent islands, including the Republic of India, the Islamic Republic
of Pakistan, the People’s Republic of Bangladesh, the Democratic
Socialist Republic of Sri Lanka, the Federal Democratic Republic of
Nepal, the Kingdom of Bhutan, and the Republic of Maldives. Cartographic
projections follow an upright Lambert Azimuthal Equal-Area projection
centred at 21,0°N, 79,0°E, with dedicated equal-area inset framing for
the Maldives and the Andaman-Nicobar archipelago.

The hierarchy operates across four priority tiers. Priority Tier 1
establishes continuous spatial baselines across macro-regions
characterised by early distinct trajectories: the Indus Valley
Civilisation in the northwest (1,62M km²), Sangam Tamilakam in the south
(167k km²), Sri Lanka and the Maldives (64k km²), and the Himalayan
kingdoms of Nepal and Bhutan (184k km²). Priority Tier 2 encompasses
regional dynastic and thematic regimes across northern, central and
peninsular India from the Vedic era to the British Raj, including the
Vedic Period, the Greco-Roman trading network, the Mahajanapadas, the
Nanda and Maurya empires, the Gupta classical era, northern polities to
1206AD, the Delhi Sultanate, the Mughal, Vijayanagara and Maratha
empires, European trading factories, and regional southern and western
transitions.

Priority Tier 3 tracks sovereign post-colonial developments across
administrative units from 1947 to 2026AD, including independent India
across its states and union territories (3,13M km²), sovereign
Bangladesh after 1971 (134k km²), the post-independence trajectories of
Nepal, Sri Lanka, Bhutan and Maldives (247k km²), and the political and
military crises connecting Pakistan, India and Bangladesh (982k km²).
Priority Tier 4 isolates high-intensity regional conflict zones, notably
the Northern and Eastern provinces of Sri Lanka during the civil war
(1983-2009AD, 17,8k km²).

| Constituent Module | Period | Gazetteer | Area (km²) | Population Trajectory | Primary Archival & Archaeological Substrata |
|:---|:--:|---:|---:|:---|:---|
| 1\. Ancient: Indus Valley Civilisation | 10000BC-1300BC | 3.018 records | 1.621.984 | 140k (10000BC) to 2,7M (1300BC) | ASI site surveys, Harappan gazetteers, radiocarbon series |
| 1\. Ancient: Vedic Period & Gangetic Iron Age | 1500BC-500BC | 14.067 records | 2.013.529 | 5,2M (1500BC) to 18,5M (500BC) | PGW and NBPW surveys, Vedic toponymy, Gangetic excavations |
| 1\. Ancient: Greco-Roman Settlements & Ports | 327BC-500AD | 11.669 records | 2.119.704 | 11,2M (327BC) to 20,5M (500AD) | Periplus of Erythraean Sea, Ptolemy, Sangam ports, Roman coin hoards |
| 1\. Ancient: Sixteen Mahajanapadas | 600BC-345BC | 15.458 records | 2.558.835 | 21M (600BC) to 32,5M (345BC) | Buddhist and Jain canonical texts, Mahajanapada urban ramparts |
| 1\. Ancient: Nanda Empire | 345BC-321BC | 12.668 records | 2.543.071 | 32M (345BC) to 34,5M (321BC) | Puranic dynastic chronicles, Nanda military and treasury rolls |
| 1\. Ancient: Maurya Empire & Ashokan Provinces | 322BC-185BC | 16.894 records | 3.938.787 | 39M (322BC) to 46,5M (185BC) | Ashokan rock and pillar edicts, Megasthenes Indika, Arthaśāstra |
| 1\. Ancient: Gupta Empire & Later Guptas | 319AD-750AD | 30.537 records | 3.938.787 | 52M (319AD) to 64M (750AD) | Gupta inscriptions, copper plates, Faxian and Xuanzang travelogues |
| 1\. Ancient: Northern India to Ghurid Conquest | 750AD-1206AD | 29.767 records | 2.651.426 | 49M (750AD) to 63,5M (1206AD) | Rajput genealogies, Gurjara-Pratihara and Pala land grants |
| 2\. Mediaeval: Sultanate of Delhi & Successors | 1206AD-1526AD | 34.652 records | 3.938.787 | 74M (1206AD) to 97M (1526AD) | Tarikh-i Firuz Shahi, Delhi court chronicles, Ibn Battuta |
| 2\. Mediaeval: Mughal, Vijayanagara & Maratha | 1526AD-1757AD | 43.564 records | 4.106.288 | 108M (1526AD) to 178M (1757AD) | Ain-i-Akbari, Mughal revenue ledgers, Vijayanagara epigraphy |
| 2\. Mediaeval: Colonial Trading Settlements | 1498AD-1757AD | 18.853 records | 1.316.175 | 44M (1498AD) to 71M (1757AD) | VOC, Portuguese Estado da India and EIC factory records |
| 3\. Southern: Tamil Nadu & Kerala to Sangam | 10000BC-300AD | 2.346 records | 167.458 | 35k (10000BC) to 5,1M (300AD) | Sangam corpus, megalithic burials, Adichanallur excavations |
| 3\. Southern: Tamil Nadu & Kerala to Mughal Era | 300AD-1526AD | 3.223 records | 167.458 | 5,1M (300AD) to 12,8M (1526AD) | Imperial Chola temple inscriptions, Pandyan grants, Chera rolls |
| 3\. Southern: Tamil Nadu & Kerala to British Raj | 1526AD-1801AD | 3.172 records | 167.458 | 12,8M (1526AD) to 20,5M (1801AD) | Nayak revenue rolls, Poligar records, EIC Madras surveys |
| 3\. Peripheral: Sri Lanka & Maldives to British | 10000BC-1796AD | 2.416 records | 63.718 | 12k (10000BC) to 1,98M (1796AD) | Mahavamsa, Culavamsa, Dutch VOC censuses, Maldivian tarikhs |
| 3\. Peripheral: Pakistan to British Rule | 10000BC-1849AD | 10.201 records | 847.968 | 85k (10000BC) to 15,2M (1849AD) | Punjab settlement reports, Sikh darbar rolls, Sindh gazetteers |
| 3\. Peripheral: Nepal & Bhutan to British Rule | 10000BC-1816AD | 3.875 records | 183.712 | 15k (10000BC) to 3,65M (1816AD) | Lalitpur and Kathmandu inscriptions, Gorkha tax and guthi rolls |
| 4\. British India: Plassey to 1857 Mutiny | 1757AD-1857AD | 47.529 records | 4.353.693 | 185M (1757AD) to 244M (1857AD) | EIC Fifth Report, decennial district revenues, Buchanan surveys |
| 4\. British India: 1857 Raj to Partition | 1857AD-1947AD | 48.166 records | 4.358.484 | 244M (1857AD) to 424M (1947AD) | Imperial Gazetteer of India, Census of India 1871-1941 rounds |
| 5\. Contemporary: Republic of India | 1947AD-2026AD | 29.377 records | 3.129.521 | 344M (1947AD) to 1,47B (2026AD) | Census of India 1951-2011, SRS vital registration, 2026 estimates |
| 5\. Contemporary: Bangladesh Post-1971 | 1971AD-2026AD | 4.480 records | 133.590 | 67,5M (1971AD) to 174,5M (2026AD) | BBS decennial censuses (1974-2022), vital statistics, 2026 update |
| 5\. Contemporary: Nepal, Sri Lanka, Bhutan, Maldives | 1947AD-2026AD | 5.319 records | 247.430 | 15,1M (1947AD) to 54,5M (2026AD) | CBS Nepal, Sri Lanka DCS, Bhutan NSB, Maldives NBS census rounds |
| 5\. Contemporary: Indo-Pakistani Wars & 1971 | 1947AD-2026AD | 13.631 records | 981.558 | 73M (1947AD) to 254M (2026AD) | Pakistan PBS censuses (1951-2023), UNHCR refugee registers |
| 5\. Contemporary: Sri Lankan Civil War Zone | 1983AD-2026AD | 841 records | 17.754 | 2,15M (1983AD) to 2,92M (2026AD) | Sri Lanka DCS district tallies, UNHCR conflict displacement data |

Structure of the 24 constituent research modules of INDUS, showing
chronological spans, gazetteer record counts, spatial areas, population
trajectories and primary evidentiary foundations.

## Archaeological Substrata and Non-Stationary Matérn Kriging

Prior to the late nineteenth century, national census series are absent
across South Asia, making backward projection from modern distributions
unreliable across shifting riverine and agrarian frontiers
[\[2\]](#ref-KleinGoldewijk2017)[\[3\]](#ref-Petrie2017Adaptation).
INDUS constructs a continuous 5-arcminute (4.320 x 2.160 global grid,
WGS84) archaeological habitation intensity surface across 62.811 valid
terrestrial cells inside the subcontinental domain.

The primary substrata database harmonises 23 archaeological,
radiocarbon, epigraphic and heritage repositories into 8.761 domestic
and 1.730 frontier assigned site records, yielding 16.212
period-weighted domestic site-complex units across 3.078 domestic
catchments (2.971 active) and 290 frontier buffer catchments (3.368
catchment nodes in total), supplemented by 4.865 documented site pixels
(Figure 2). Observations span ten chronological horizons:
Palaeolithic-Mesolithic (01), Pre-Harappan and Neolithic (02), Mature
Harappan (03), Late Harappan and Vedic (04), Mahajanapadas and Maurya
(05), Indo-Greek and Sangam (06), Gupta and Classical (07), Early
Mediaeval Tripartite and Chola (08), Delhi Sultanate and Vijayanagara
(09) and Mughal, Maratha and Early Colonial (10).

To convert raw site counts into continuous habitation surfaces, INDUS
applies a five-stage geostatistical workflow
[\[5\]](#ref-PaciorekSchervish2006). Raw site counts within each
catchment are first normalised by geodesic Voronoi catchment area
(median radius 19,67 km, 90th percentile 26,53 km) and stabilised via
the Freeman-Tukey square-root transformation. Empirical Bayes shrinkage
with urban-salvage debiasing and arid-zone taphonomic correction next
dampens modern salvage clustering around metropolitan infrastructure
while recovering buried floodplain signals
[\[11\]](#ref-GarciaMolsosa2023Reconstruc)[\[29\]](#ref-petrie2025hidden)[\[42\]](#ref-green2019discoverin).
A non-stationary Matérn ($\nu = 3/2$) kernel is then calibrated on
geodesic inter-catchment separations scaled by local Voronoi radii,
decomposing into a short-range riverine clustering parameter
($\tau_1 = 1,35$, weight 0,80, corresponding to effective physical
ranges of 28,88 to 32,19 km across horizons) and a macro-ecological
parameter ($\tau_2 = 2,90$, exact 2,9025, weight 0,20).

In the fourth stage, dual kriging enforces strictly positive habitation
intensities across all 62.811 valid cells. Finally, weighted
least-squares log-linear residual kriging couples the kriged surface
with physical covariates (habitability, natural biome productivity,
ecological suitability, fluvial proximity and coastal access) alongside
a 3-cell urban mask buffer around 2.553 documented historical
settlements.

<img src="figures/fig2_indus_kriging_diagnostics.png" width="100%" style="display: block; margin: auto;" />

## Historical Settlement Gazetteers and Dasymetric Allocation

Disaggregating demographic totals solely through rural archaeological
densities risks dispersing compact urban populations across adjacent
agrarian hinterlands
[\[16\]](#ref-hawken2021long)[\[43\]](#ref-bettencourt2021introducti).
Every constituent chapter in INDUS therefore integrates a
coordinate-anchored historical settlement gazetteer. Across all 24
gazetteers, INDUS compiles 405.723 settlement-chapter records, resolving
into 44.825 deduplicated settlements across all epochs and 42.914
contemporary modern settlements calibrated against primary historical
demography rather than synthetic single-peak extrapolations
[\[7\]](#ref-Moosvi1987Economy)[\[44\]](#ref-Habib1982Atlas)[\[45\]](#ref-Hambly1982Towns)[\[46\]](#ref-Bayly1983Rulers).

Each settlement record carries time-stamped population estimates
alongside functional classification and primary documentation across
four evidentiary regimes. For prehistoric settlements (10000BC to
600BC), estimates derive from geomagnetic site plans, mounded hectare
extents, Indian Archaeology Review Palaeolithic corpora and house-floor
density multipliers of 100 to 200 persons per hectare for nucleated
mud-brick settlements
[\[3\]](#ref-Petrie2017Adaptation)[\[47\]](#ref-Orengo2017Large)[\[48\]](#ref-Possehl1999IndusAge)[\[49\]](#ref-Kenoyer1998AncientCities)[\[50\]](#ref-Parikh2019Inheritors)[\[51\]](#ref-Petrie2019Revisiting).
For early historic and classical cities (600BC to 1200AD), estimates
draw upon excavated rampart circuits, suburb extents, guild and monastic
capacities and Ashokan geographical networks
[\[15\]](#ref-Kumar2023Second)[\[31\]](#ref-Thapar1981Indian)[\[33\]](#ref-Smith2016Finding)[\[35\]](#ref-shaw2013archaeolog)[\[52\]](#ref-Erdosy1988Urbanisation)[\[53\]](#ref-Allchin1995Archaeology)[\[54\]](#ref-Champakalakshmi1996Trade)[\[55\]](#ref-Chattopadhyaya1994Making).

For mediaeval and early modern metropolises (1200AD to 1800AD),
populations derive from court chronicles, military mobilisation rolls,
fiscal *mahal* and *qasba* registers from the Ain-i-Akbari, European
factory correspondence and temple endowments, anchoring major imperial
and regional capitals directly to scholarly series while scaling
secondary *pargana* and *nadu* seats to subcontinental urban-share
elasticities (roughly 15% urban under Akbar in 1595AD and 11% to 13% in
1800AD)
[\[7\]](#ref-Moosvi1987Economy)[\[39\]](#ref-Datta2013Governin)[\[40\]](#ref-Carvalhal2025Beyond)[\[44\]](#ref-Habib1982Atlas)[\[45\]](#ref-Hambly1982Towns)[\[46\]](#ref-Bayly1983Rulers)[\[56\]](#ref-Blake1991Shahjahanabad)[\[57\]](#ref-Stein1989Vijayanagara)[\[58\]](#ref-Eaton1993Rise)[\[59\]](#ref-Naqvi1968Urbanisation)[\[60\]](#ref-sheikh2004state).
Planned colonial cantonments, hill stations, canal colonies, railway
junctions and post-independence industrial cities are excluded from
earlier epochs by foundation-year and chronological toponymy filters.
From 1800AD to 2026AD, urban series draw upon municipal counts, the
Imperial Gazetteer of India (1908), all six Census of India Table A-04
urban classes (1901-2011AD) and Pakistan PBS, Bangladesh BBS, Sri Lanka
DCS, Nepal CBS, Bhutan NSB and Maldives NBS enumerations through 2026AD
[\[8\]](#ref-Dyson2001Prelimin)[\[9\]](#ref-Roy2014Geography)[\[41\]](#ref-Walby2012Caste)[\[61\]](#ref-ImperialGazetteer1908)[\[62\]](#ref-Slusser1982NepalMandala)[\[63\]](#ref-Phuntsho2013HistoryBhutan).

During dasymetric downscaling at each target horizon, point urban
populations inside a territorial mask are allocated directly to their
host 5-arcminute cells. The remaining rural population envelope is then
distributed across non-urban cells proportionally to the calibrated
archaeological and environmental surface.

# Testing and Validation

## Variogram Calibration, Catchment Diagnostics and Cross-Validation

Table 2 compiles the fitted geostatistical parameters across the ten
chronological horizons from the South Asian kriging calibration.

| Archaeological Horizon | Chronology | Support Nodes | Short Scale (τ₁) | Macro Scale (τ₂) | Range (km) | Nugget/Sill | Skill (R²) | Coastal (β₄) |
|:---|:--:|:--:|---:|---:|---:|---:|---:|---:|
| 01\. Palaeolithic-Mesolithic | 10000BC-2600BC | 3.078 domestic | 1,35 | 2,90 | 31,58 | 0,04 | 0,9989 | 0,1030 |
| 02\. Pre-Harappan & Neolithic | 7000BC-2600BC | 3.078 domestic | 1,35 | 2,90 | 32,09 | 0,04 | 0,9988 | 0,0818 |
| 03\. Mature Harappan | 2600BC-1900BC | 3.078 domestic | 1,35 | 2,90 | 32,19 | 0,04 | 0,9990 | 0,0100 |
| 04\. Late Harappan & Vedic | 1900BC-600BC | 3.078 domestic | 1,35 | 2,90 | 30,91 | 0,04 | 0,9987 | 0,0100 |
| 05\. Mahajanapadas & Maurya | 600BC-185BC | 3.078 domestic | 1,35 | 2,90 | 31,36 | 0,04 | 0,9988 | 0,0100 |
| 06\. Indo-Greek & Sangam | 185BC-300AD | 3.078 domestic | 1,35 | 2,90 | 29,76 | 0,04 | 0,9988 | 0,0100 |
| 07\. Gupta & Classical | 319AD-750AD | 3.078 domestic | 1,35 | 2,90 | 30,50 | 0,04 | 0,9988 | 0,0100 |
| 08\. Tripartite & Imperial Chola | 750AD-1206AD | 3.078 domestic | 1,35 | 2,90 | 29,68 | 0,04 | 0,9988 | 0,0100 |
| 09\. Delhi Sultanate & Vijayanagara | 1206AD-1526AD | 3.078 domestic | 1,35 | 2,90 | 30,47 | 0,04 | 0,9989 | 0,0100 |
| 10\. Mughal & Early Colonial | 1526AD-1757AD | 3.078 domestic | 1,35 | 2,90 | 28,88 | 0,04 | 0,9989 | 0,0100 |

Geostatistical parameters, semivariogram calibration, effective short
ranges, nugget-to-sill ratios and residual skill for the non-stationary
Matérn archaeological kriging mosaic across all ten chronological
horizons (3.078 domestic catchments and 290 frontier nodes).

Three diagnostic properties emerge from this calibration. When
inter-catchment geodesic separations are normalised by local Voronoi
support radii (median 19,67 km, 90th percentile 26,53 km), empirical
semivariances collapse onto stable dimensionless correlation scales
(Figure 2, Panel B). The short-range riverine clustering parameter
settles at $\tau_1 = 1,35$ (weight 0,80), translating into effective
physical correlation ranges between 28,88 km in the Mughal-Early
Colonial horizon and 32,19 km during the Mature Harappan period, while
the macro-ecological scale remains at $\tau_2 = 2,90$ (exact 2,9025,
weight 0,20). Across all ten horizons, the calibrated nugget-to-sill
ratio holds at 0,04 and residual $R^2$ ranges from 0,9987 to 0,9990,
showing that roughly 96% of variance in transformed site intensity
reflects genuine catchment-scale structure rather than survey noise
[\[5\]](#ref-PaciorekSchervish2006)[\[14\]](#ref-Neogi2019Geoarchaeo).

Coastal covariate weights ($\beta_4$) capture shifting littoral
visibility across epochs. In the Palaeolithic-Mesolithic (01) and
Pre-Harappan (02) horizons, coastal weighting stands at 0,1030 and
0,0818, reflecting early foraging sites, Sri Lankan coastal caves and
littoral shell-midden networks
[\[64\]](#ref-Coningham2025Village)[\[65\]](#ref-Roberts2015Local). From
the Mature Harappan horizon (03) onward, $\beta_4$ converges to its
regularised floor of 0,0100 as alluvial riverine corridors and the 2.553
documented urban settlement anchors carry the main spatial signal, while
later maritime ports along the Malabar, Coromandel and Gujarat littorals
enter directly through point settlement allocations
[\[66\]](#ref-Lakshminarayan2018Great)[\[67\]](#ref-BurtonPage2008Documentat)[\[68\]](#ref-Subrahmanyam1989Coromandel)[\[69\]](#ref-Abraham2023Recent).

Because the 3.078 domestic catchments and 290 frontier buffer nodes
follow hydrological basin divides rather than post-1947 international
borders, the kriged surface crosses modern frontiers without boundary
seam cliffs, linking Pakistani and Indian Punjab as well as West Bengal
and Bangladesh smoothly (Figure 2, Panels C and D).

## Comparison with Global Baselines

Figure 3 (Panel A) and Table 3 compare the subcontinental population
trajectory of INDUS against the classical baselines of McEvedy and Jones
(1978), Maddison (2001) and HYDE 3.2
[\[1\]](#ref-McEvedyJones1978)[\[2\]](#ref-KleinGoldewijk2017)[\[6\]](#ref-Maddison2001).

| Benchmark | INDUS Reconstructed | McEvedy & Jones | HYDE 3.2 | Maddison | Mean Density |
|:----------|--------------------:|----------------:|---------:|---------:|-------------:|
| 10000BC   |                250k |            100k |     172k |       \- |     0,06/km² |
| 5000BC    |               1,40M |            700k |    1,15M |       \- |     0,32/km² |
| 2500BC    |               6,20M |           4,00M |    4,80M |       \- |     1,42/km² |
| 1000BC    |              16,50M |          12,00M |   14,20M |       \- |     3,77/km² |
| 300BC     |              46,00M |          30,00M |   38,50M |       \- |    10,50/km² |
| 1AD       |              55,00M |          35,00M |   42,00M |   55,00M |    12,56/km² |
| 500AD     |              63,00M |          50,00M |   54,00M |       \- |    14,38/km² |
| 1000AD    |              75,00M |          79,00M |   72,00M |   75,00M |    17,12/km² |
| 1500AD    |             106,00M |         105,00M |  102,00M |  110,00M |    24,20/km² |
| 1600AD    |             138,00M |         135,00M |  132,00M |  135,00M |    31,51/km² |
| 1700AD    |             168,00M |         165,00M |  160,00M |  165,00M |    38,36/km² |
| 1800AD    |             204,00M |         190,00M |  188,00M |       \- |    46,58/km² |
| 1857AD    |             244,00M |         232,00M |  238,00M |       \- |    55,71/km² |

Comparison of long-run subcontinental population estimates between
INDUS, McEvedy and Jones (1978), HYDE 3.2 (Klein Goldewijk et al. 2017)
and Maddison (2001) across pre-modern benchmarks from 10000BC to 1857AD.

<img src="figures/fig3_indus_long_run_trajectories.png" width="100%" style="display: block; margin: auto;" />

At the subcontinental scale, INDUS agrees broadly with earlier
benchmarks across major historical markers: the turn of the era (55M in
INDUS and Maddison against 35M in McEvedy and Jones), the mediaeval
baseline at 1000AD (75M in INDUS and Maddison against 79M in McEvedy and
Jones) and the Mughal peak at 1600AD (138M in INDUS against 135M in
McEvedy and Jones and Maddison).

Three substantial divergences nonetheless separate INDUS from global
top-down baselines. During the Bronze Age Mature Harappan climax
(2600-1900BC), INDUS places the subcontinental population at 6,2M, with
the Greater Indus basin, Cholistan and Gujarat supporting roughly 3,4M
to 4,5M inhabitants. This exceeds McEvedy and Jones’ 4,0M total because
satellite remote sensing and pedestrian surveys have revealed dense
multi-tier rural and urban hierarchies across northwest India and
Pakistan
[\[3\]](#ref-Petrie2017Adaptation)[\[10\]](#ref-Orengo2020Automated)[\[50\]](#ref-Parikh2019Inheritors).
During the Second Urbanisation and the Mauryan Empire (600-185BC), INDUS
records an earlier Gangetic acceleration to 46M by 300BC, above McEvedy
and Jones’ 30M figure, reflecting the carrying capacity of wet-rice
transplantation, iron forest clearance and monumental centres such as
Pataliputra and Sisupalgarh
[\[4\]](#ref-Fuller2011Pathways)[\[70\]](#ref-Sharma2018Mauryan)[\[71\]](#ref-shaw2003ancient).
Finally, INDUS tracks autonomous agrarian growth in peninsular South
Asia and Sri Lanka, capturing Sangam Tamilakam (5,1M by 300AD) and the
irrigation tank networks of the Cholas, Vijayanagara and the Dry Zone,
where southern India alone exceeded 20M inhabitants by the sixteenth
century
[\[17\]](#ref-Stein1966Land)[\[19\]](#ref-Abeywardana2018Ancient)[\[20\]](#ref-KingwellBanham2019Rainfed)[\[34\]](#ref-Bes2022Heirs).

# Results

## Holocene Foragers and Pre-Harappan Settlement (10000BC-2600BC)

At the transition to the Holocene (10000BC), human population across the
4,38M km² South Asian domain stood at roughly 250k, or 0,057
inhabitants/km² (Table 3). Late Palaeolithic and Mesolithic forager
bands clustered along Vindhyan and central Indian rock shelters (such as
Bhimbetka), limestone caves in Sri Lanka (Fa-Hien Lena and
Batadombalena) and the *teri* sand dunes of coastal Tamil Nadu and
Kerala
[\[64\]](#ref-Coningham2025Village)[\[72\]](#ref-Jha2025Geoarchaeo). The
Indus basin held roughly 140k inhabitants, peninsular South Asia 35k,
the Sri Lankan and Maldivian littoral 12k, the Himalayan foothills 15k
and the Gangetic-peninsular woodlands the remainder.

During the Holocene climatic optimum (8000-5000BC), stronger southwest
monsoonal rains expanded perennial river regimes and supported early
agro-pastoral villages
[\[73\]](#ref-Saraswat1991Archaeobot)[\[74\]](#ref-Lemmen2013Simulation).
At Mehrgarh in the Kachi plain of Balochistan, aceramic and ceramic
Neolithic strata (7000-5000BC) preserve zebu cattle (*Bos indicus*),
naked barley and emmer wheat alongside mud-brick granaries, while
peninsular ash-mound settlements developed local millet-pulse
pastoralism
[\[26\]](#ref-Petrie2016Feeding)[\[65\]](#ref-Roberts2015Local)[\[75\]](#ref-Khan2021Hydro)[\[76\]](#ref-Johansen2023Social).
Subcontinental numbers climbed to 1,4M by 5000BC (0,32/km²).

Between 4000BC and 2600BC, farming villages proliferated across the
floodplains of the Indus, Ghaggar-Hakra and Sarasvati drainages.
Regional traditions including Kot Diji, Amri, Sothi-Siswal and Hakra
Wares established nucleated settlements with specialised ceramic kilns
and copper metallurgy
[\[77\]](#ref-Angourakis2020Downsize)[\[78\]](#ref-Kumari2025Late)[\[79\]](#ref-Pathak2018Genetic).
Subcontinental population surpassed 3,5M around 3000BC and reached 6,2M
by 2500BC (1,42/km²).

## Mature Harappan Urbanism and Contraction (2600BC-1500BC)

The Mature Harappan era (2600-1900BC) marks South Asia’s first urban
climax. Spanning more than 1,6M km² across Pakistan and northwestern
India, the Indus Valley Civilisation built a planned urban hierarchy led
by five metropolises: Mohenjo-daro (Sindh), Harappa (Punjab), Rakhigarhi
(Haryana), Dholavira (Kachchh) and Ganweriwala (Cholistan), linked to
fortified secondary towns such as Lothal, Kalibangan, Chanhudaro and
Banawali and over a thousand rural villages
[\[3\]](#ref-Petrie2017Adaptation)[\[10\]](#ref-Orengo2020Automated)[\[50\]](#ref-Parikh2019Inheritors)[\[51\]](#ref-Petrie2019Revisiting).
Around 2200BC, the Greater Indus basin held roughly 4,5M inhabitants,
with Mohenjo-daro and Rakhigarhi housing 40k to 42k people each and
Harappa 35k
[\[48\]](#ref-Possehl1999IndusAge)[\[49\]](#ref-Kenoyer1998AncientCities).

Civic infrastructure relied on baked-brick housing, orthogonal street
grids, public baths, lined wells, covered drains, standardised weights
and maritime trade with Dilmun (Bahrain), Magan (Oman) and Mesopotamia
[\[27\]](#ref-Valentine2015Evidence)[\[80\]](#ref-Khan2013Bricks).
Archaeobotanical and isotopic evidence indicates that Mature Harappan
cultivators buffered monsoonal variability by pairing winter wheat and
barley with summer millets and rice
[\[14\]](#ref-Neogi2019Geoarchaeo)[\[26\]](#ref-Petrie2016Feeding)[\[28\]](#ref-Sarkar2016Oxygen).

Between 1900BC and 1300BC, abrupt weakening of the southwest summer
monsoon around 4100BP and hydrographic shifts along the Ghaggar-Hakra
system disrupted urban integration
[\[12\]](#ref-dixit2014abrupt)[\[13\]](#ref-singh2017counter).
Monumental civic structures and script fell out of use as rural
populations relocated eastward into the upper Yamuna-Ganga interfluve
and southward into Gujarat, contracting the Indus regional mask to 2,7M
by 1300BC while Gangetic village numbers grew.

## Gangetic Iron Age and the Mauryan Climax (1500BC-185BC)

From 1500BC to 600BC, South Asia’s demographic weight shifted decisively
into northern and eastern India. Iron metallurgy after 1200BC
accelerated clearance across the monsoonal forests of the Indo-Gangetic
divide and the Middle Ganga plain
[\[78\]](#ref-Kumari2025Late)[\[81\]](#ref-Witzel2008Developmen).
Painted Grey Ware (PGW) settlements multiplied along river bluffs in
Punjab, Haryana and western Uttar Pradesh, raising regional numbers from
5,2M in 1500BC to 18,5M in 500BC (Table 1).

From 600BC onward, wet-rice transplantation (*ropana*) in Bihar and
eastern Uttar Pradesh generated reliable agrarian surpluses for the
Second Urbanisation
[\[4\]](#ref-Fuller2011Pathways)[\[15\]](#ref-Kumar2023Second)[\[16\]](#ref-hawken2021long).
The Northern Black Polished Ware (NBPW) horizon saw the rise of the
sixteen Mahajanapadas, including Magadha, Kosala, Vatsa and Kuru
[\[82\]](#ref-Dwivedi2019Early). Ramparted capitals expanded at
Pataliputra, Rajgir, Kausambi, Varanasi, Ujjain, Sravasti, Ayodhya and
Champa, with Pataliputra growing over 1.500 hectares to house 150k to
250k inhabitants; subcontinental population rose from 21M in 600BC to
32,5M in 345BC.

Under the Nanda dynasty (345-321BC) and the Maurya Empire (322-185BC) of
Chandragupta Maurya and Ashoka, political integration spanned almost the
entire subcontinent into eastern Afghanistan
[\[31\]](#ref-Thapar1981Indian)[\[70\]](#ref-Sharma2018Mauryan). Ashokan
rock and pillar edicts traced major arterial corridors along the
*Uttarapatha* from Taxila to Tamralipti in the Bengal delta,
complemented by central Indian monastic and irrigation landscapes
[\[33\]](#ref-Smith2016Finding)[\[35\]](#ref-shaw2013archaeolog)[\[71\]](#ref-shaw2003ancient).
By 300BC, subcontinental population reached 46M (10,50/km²), with 39M
inside the Mauryan core.

## Classical Polities and Sangam Tamilakam (185BC-1206AD)

Following Mauryan fragmentation around 185BC, regional trade and
agrarian expansion accelerated across multiple corridors. In the
northwest, Indo-Greek, Indo-Scythian and Kushan polities linked Central
Asia to the Gangetic basin via Gandhara, sustaining dense urban life at
Taxila, Barikot, Mathura and Peshawar
[\[83\]](#ref-Fauconnier2015Occidente)[\[84\]](#ref-Kumar2026Environmen)[\[85\]](#ref-Mairs2020Graeco)[\[86\]](#ref-Iori2023Urban)[\[87\]](#ref-Ali2002Exploratio)[\[88\]](#ref-Spengler2020Southern).
In the Deccan, the Satavahanas developed interior and coastal market
towns at Pratishthana, Amaravati and Junnar tied to western Indian Ocean
commerce
[\[89\]](#ref-Reden2019Handbook)[\[90\]](#ref-Shimada2012Early)[\[91\]](#ref-Seland2014Archaeolog).

In the south, the Sangam era (300BC-300AD) saw classical urbanism
flourish under the Chera, Chola and Pandya kingdoms
[\[92\]](#ref-Abraham2003Chera). Emporia such as Muziris (Pattanam),
Poompuhar (Kaveripattinam), Korkai and Arikamedu traded black pepper,
textiles, beryls and pearls for Roman bullion, glassware and wine
[\[18\]](#ref-Coningham2021Urban)[\[66\]](#ref-Lakshminarayan2018Great)[\[69\]](#ref-Abraham2023Recent)[\[93\]](#ref-Tomber2007Rome)[\[94\]](#ref-Cobb2015Balancing)[\[95\]](#ref-cobb2018black)[\[96\]](#ref-Simmons2023Behind).
By 300AD, the Tamil Nadu and Kerala mask held 5,1M inhabitants, lifting
the subcontinental total to 55M at 1AD and 63M by 500AD.

Under the Gupta Empire (319-550AD) and Harsha (606-647AD), royal
*brahmadeya* and *devadana* grants extended plough cultivation into
forest margins across northern and central India
[\[32\]](#ref-Kulke2009Bibliograp)[\[97\]](#ref-Thapar1979Indian).
Between 750AD and 1206AD, tripartite rivalry among the
Gurjara-Pratiharas, Palas and Rashtrakutas unfolded alongside Ghaznavid
raids in the northwest [\[98\]](#ref-Anooshahr2021Ghaznavi). In the
peninsula and Sri Lanka, Imperial Chola stone anicuts in the Kaveri
delta and monumental Dry Zone reservoirs anchored dense rice-growing
populations, while atolls of the Maldives entered wider Indian Ocean
exchange
[\[17\]](#ref-Stein1966Land)[\[19\]](#ref-Abeywardana2018Ancient)[\[54\]](#ref-Champakalakshmi1996Trade)[\[99\]](#ref-Bebermeier2023Domesticat)[\[100\]](#ref-Feener2021Maldives).
Subcontinental numbers reached 75M in 1000AD and 97M by 1206AD.

## Delhi Sultanate, Vijayanagara and Mughal Peak (1206AD-1757AD)

The founding of the Delhi Sultanate in 1206AD introduced monetised
*iqta* revenue assignments that stimulated urban crafts and garrison
towns across Delhi (reaching 340k in 1350AD), Daulatabad, Jaunpur, Gaur
(220k) and Lahore
[\[36\]](#ref-Eaton2019India)[\[58\]](#ref-Eaton1993Rise)[\[60\]](#ref-sheikh2004state)[\[101\]](#ref-Aamir2026Slave).
Sultan Firuz Shah Tughlaq (1351-1388AD) cut canals across the
Yamuna-Sutlej interfluve, expanding cultivation in Haryana and eastern
Punjab. In southern India, the Vijayanagara Empire (1336-1565AD) built
stone fortifications and irrigation reservoirs at Hampi sustaining an
urban core of 420k to 450k
[\[34\]](#ref-Bes2022Heirs)[\[57\]](#ref-Stein1989Vijayanagara). Domain
population rose from 74M in 1206AD to 106M in 1500AD.

Established by Babur in 1526AD and consolidated under Akbar
(1556-1605AD), the Mughal Empire erected one of the most detailed
agrarian fiscal administrations in early modern Afro-Eurasia
[\[7\]](#ref-Moosvi1987Economy)[\[36\]](#ref-Eaton2019India)[\[38\]](#ref-Chandra2025Akbar)[\[39\]](#ref-Datta2013Governin)[\[44\]](#ref-Habib1982Atlas).
Akbar’s *zabt* system surveyed arable acreage in *bighas*, graded soil
yields and assessed cash revenue across fifteen *subahs*, as recorded in
the Ain-i-Akbari (1595AD).

Under Jahangir, Shah Jahan and Aurangzeb, Mughal urbanism attained a
remarkable scale. Delhi (Shahjahanabad) housed 500k inhabitants by
1700AD, Agra peaked at 500k to 550k in 1620-1650AD and Lahore reached
350k, while textile and commercial hubs such as Ahmedabad (240k),
Vijayapura (220k), Hyderabad (220k), Surat (200k), Patna (200k), Dhaka
(180k-200k) and Burhanpur (145k) anchored dense artisanal networks
[\[37\]](#ref-Guha2011Forms)[\[40\]](#ref-Carvalhal2025Beyond)[\[45\]](#ref-Hambly1982Towns)[\[56\]](#ref-Blake1991Shahjahanabad)[\[59\]](#ref-Naqvi1968Urbanisation)[\[67\]](#ref-BurtonPage2008Documentat)[\[102\]](#ref-Riello2009India).
Subcontinental population rose from 108M in 1526AD to 138M in 1600AD
(31,51/km²), 168M in 1700AD (38,36/km²) and 178M by 1757AD. Meanwhile,
European companies established coastal factories at Goa, Daman, Diu,
Cochin, Pulicat, Pondicherry, Chandernagore, Madras (1639), Bombay
(1668) and Calcutta (1690) [\[68\]](#ref-Subrahmanyam1989Coromandel).

## Colonial Rule, Famines and the Census Era (1757AD-1947AD)

The East India Company’s victory at Plassey (1757AD) and acquisition of
the Bengal *Diwani* (1765AD) initiated British territorial rule,
extended over the next century across the Maratha Confederacy, Mysore,
Punjab and Kandy. Rigid colonial land settlements (the Permanent
Settlement in Bengal in 1793, Ryotwari in Madras and Bombay and
Mahalwari in the North-Western Provinces) interacted with export
commercialisation and climatic shocks to heighten agrarian vulnerability
[\[9\]](#ref-Roy2014Geography)[\[103\]](#ref-Frykenberg1967Studies)[\[104\]](#ref-CHAKRABARTI2016Agrarian)[\[105\]](#ref-Major2020British).
The Great Bengal Famine of 1770 killed roughly 10M people (a third of
Bengal’s population), and artisanal textile de-industrialisation
combined with regional dearths kept growth between 1757AD and 1857AD to
0,27% per annum (185M to 244M)
[\[106\]](#ref-Roy2007Globalisat)[\[107\]](#ref-Roy2018State)[\[108\]](#ref-Clingingsmith2017Deindustri).

After 1857, Crown rule expanded railways (65.000 km by 1947) and Punjab
canal colonies (reclaiming over 4M hectares)
[\[21\]](#ref-Spate1947Partitio). The decennial Imperial Census of
India, begun in 1871-1881AD, established systematic population counts
across British provinces and princely states (Table 4)
[\[41\]](#ref-Walby2012Caste).

| Census Horizon | Republic of India | Pakistan | Bangladesh | Other 4 Polities | INDUS Total | Mean Density |
|:---|---:|---:|---:|---:|---:|---:|
| 1881AD (First Synchronous) | 212,0M | 16,0M | 25,0M | 15,0M | 268,0M | 61,19/km² |
| 1901AD (Early Imperial) | 238,0M | 17,0M | 29,0M | 11,0M | 295,0M | 67,35/km² |
| 1921AD (Interwar Post-Flu) | 251,0M | 21,0M | 33,0M | 10,0M | 315,0M | 71,92/km² |
| 1941AD (Pre-Partition Peak) | 319,0M | 28,0M | 42,0M | 11,0M | 400,0M | 91,32/km² |
| 1951AD (Post-Partition Base) | 361,0M | 34,0M | 44,0M | 16,0M | 455,0M | 103,88/km² |
| 1971AD (Pre-Bangladesh War) | 548,0M | 65,0M | 68,0M | 25,0M | 706,0M | 161,19/km² |
| 1991AD (Post-Colonial Climax) | 846,0M | 114,0M | 106,0M | 37,0M | 1.103,0M | 251,83/km² |
| 2011AD (Contemporary Census) | 1.211,0M | 185,0M | 144,0M | 48,0M | 1.588,0M | 362,56/km² |
| 2026AD (INDUS Benchmark) | 1.465,0M | 254,0M | 175,0M | 55,0M | 1.949,0M | 444,98/km² |

Decennial census trajectory and contemporary population expansion across
the constituent sovereign polities of South Asia from the first
synchronous imperial census in 1881AD to 2026AD.

However, the late nineteenth century was scarred by catastrophic
mortality crises (Table 5). The Great Famine of 1876-1878 caused between
6M and 10M excess deaths across Madras, Mysore and Bombay, while the
double famine of 1896-1897 and 1899-1900 claimed a further 4M to 8M
lives. In 1918-1919, the global influenza pandemic swept through South
Asia, killing approximately 17M to 20M people (roughly 5% of the total
population), resulting in an absolute subcontinental demographic
stagnation between 1911 and 1921AD (growing from 303M to only 315M)
[\[8\]](#ref-Dyson2001Prelimin).

During the Second World War, the 1943 Bengal Famine claimed 2,1M to 3,0M
lives amid wartime grain denials, Japanese occupation of Burma,
inflation and administrative failure [\[109\]](#ref-Mallik2022Colonial).
On the eve of independence in 1947, subcontinental population stood at
424M.

| Historical Shock Event | Time Horizon | Estimated Impact | Demographic Significance |
|:---|:--:|:---|:---|
| Great Bengal Famine of 1770 | 1769-1773AD | ~10M excess deaths (one-third of Bengal) | Mass depopulation of western Bengal; jungle encroachment |
| Chalisa and Doji Bara Famines | 1783-1792AD | ~11M excess deaths across northern and western India | Severe rural desertion in Rajasthan, Mewat and Maratha lands |
| Great Famine of 1876-1878 | 1876-1878AD | 6,1M to 10,3M excess deaths (El Niño drought) | Creation of Famine Codes; sharp fertility troughs in Madras |
| Indian Famines of 1896-1900 | 1896-1900AD | 4,5M to 8,0M excess deaths | First recorded census contraction in Bombay and Central Provinces |
| Third Plague Pandemic (Bombay) | 1896-1914AD | ~10M plague deaths across western and northern India | Urban flight from Bombay; port quarantine measures |
| Influenza Pandemic of 1918-1919 | 1918-1919AD | 17M to 20M excess deaths (~5% of subcontinental population) | The Great Divide (1921): transition from high to low mortality |
| Bengal Famine of 1943 | 1943-1944AD | 2,1M to 3,0M excess deaths in rural Bengal | Severe rural destitution; urban displacement into Calcutta |
| Partition of India (1947) | 1947-1948AD | ~1M deaths, 14M to 15M forced cross-border refugees | Demographic polarisation of Punjab and Bengal into two states |
| Bangladesh Liberation War (1971) | 1971AD | 1,5M to 3M deaths, 10M refugees to India | Creation of sovereign Bangladesh; massive cross-border return |
| Sri Lankan Civil War (1983-2009) | 1983-2009AD | 80k to 100k deaths, 800k displaced Tamils | Depopulation of Northern Province; international diaspora |
| Indian Ocean Tsunami (2004) | December 2004 | ~45k deaths across Sri Lanka, India and Maldives | Coastal relocation; devastation of fishing communities |
| COVID-19 Pandemic (2020-2022) | 2020-2022AD | 3,5M to 5,0M estimated excess mortality | Temporary life expectancy decline; urban-to-rural reverse migration |

Major demographic crises, catastrophic famines, pandemics, partitions
and conflict dislocations across South Asia from 1770AD to 2026AD.

## Partition, Independence and Urban Growth (1947AD-2026AD)

The Partition of British India in August 1947 created the sovereign
dominions of India and Pakistan (comprising West and East Pakistan),
triggering communal violence and forced migration that uprooted 14M to
15M people across the Punjab and Bengal frontiers with 500k to 1M deaths
[\[21\]](#ref-Spate1947Partitio)[\[22\]](#ref-Brooks1947Partitio)[\[23\]](#ref-Chattha2022Communal)[\[25\]](#ref-BANGASH2021Implemen)[\[110\]](#ref-Iqbal2026Forced).

In 1971, the Bangladesh Liberation War and military operations in East
Pakistan caused 1,5M to 3M deaths and drove over 10M refugees into
eastern India before independence, followed closely by the 1974-1975
Bangladesh famine
[\[24\]](#ref-Pardesi2019Violent)[\[111\]](#ref-Sarkar2024Indian)[\[112\]](#ref-Eskander2024Famine).
In Sri Lanka, a 26-year civil war (1983-2009AD) claimed 80k to 100k
lives and displaced hundreds of thousands from the Northern and Eastern
provinces
[\[113\]](#ref-Manogaran1987Ethnic)[\[114\]](#ref-Sarvananthan2016Pains)[\[115\]](#ref-Orjuela2005Civil).

Despite these shocks, post-colonial public health campaigns, malaria
control, maternal and child health interventions, vaccination and Green
Revolution agriculture drove rapid demographic expansion
[\[8\]](#ref-Dyson2001Prelimin)[\[116\]](#ref-Muhuri1995Health)[\[117\]](#ref-Chowdhury2009Causes)[\[118\]](#ref-Abeykoon2000Fertilit)[\[119\]](#ref-Jain2025Populati).
Subcontinental population surged from 455M in 1951AD to 706M in 1971AD,
1,10B in 1991AD, 1,59B in 2011AD and 1,95B by 2026AD (Table 4 and Figure
3, Panel B).

India rose from 361M in 1951AD to 1,47B in 2026AD, becoming the world’s
most populous state. Over the same span, Pakistan grew from 34M to 254M,
Bangladesh from 44M to 175M, Nepal to 31M, Sri Lanka to 22,5M, Bhutan to
790k and Maldives to 525k.

Contemporary South Asian settlement displays marked metropolitan
concentration. Fitting a Pareto rank-size curve to cities above 20k
inhabitants within the contemporary settlement gazetteer (42.914
post-independence geocoded settlements, evaluated on the
41.599-settlement core plotted in Figure 4, Panel A) yields a Zipf
exponent of $\alpha = 0,92$ ($R^2 = 1,00$)
[\[43\]](#ref-bettencourt2021introducti).

<img src="figures/fig4_indus_urban_hierarchy.png" width="100%" style="display: block; margin: auto;" />

Table 6 details the twelve largest contemporary metropolitan
agglomerations in INDUS, headed by Dhaka (23,80M), Mumbai (22,35M),
Delhi National Capital Region (19,86M), Karachi (19,65M) and Kolkata
(17,08M).

| Rank | Metropolitan Agglomeration | Polity | Population (2025) | Economic & Spatial Specialisation |
|:--:|:---|:---|---:|:---|
| 1 | Dhaka | Bangladesh | 23,80M | National capital of Bangladesh; manufacturing, garments and delta financial core |
| 2 | Mumbai | India | 22,35M | Commercial and financial capital of India; banking, film industry and deepwater port |
| 3 | Delhi NCR | India | 19,86M | National capital; political, industrial and service centre of northern India |
| 4 | Karachi | Pakistan | 19,65M | Maritime gateway and industrial financial capital of Pakistan; Arabian Sea port |
| 5 | Kolkata | India | 17,08M | Historic colonial capital; industrial, maritime and literary hub of eastern India |
| 6 | Lahore | Pakistan | 13,55M | Cultural and historic capital of Punjab; academic and industrial centre |
| 7 | Chennai | India | 10,51M | Gateway to South India; automobile manufacturing, software and medical hub |
| 8 | Bengaluru | India | 10,35M | Silicon Plateau; information technology, aerospace and biotechnology hub |
| 9 | Hyderabad | India | 9,33M | Pharmaceutical manufacturing, IT services and historic Deccan core |
| 10 | Ahmedabad | India | 7,72M | Textile, chemical and financial metropolis of Gujarat; Sabarmati corridor |
| 11 | Pune | India | 6,14M | Automotive manufacturing, education, defence and software engineering centre |
| 12 | Surat | India | 5,58M | Global diamond cutting and synthetic textile manufacturing centre |

The twelve largest contemporary metropolitan agglomerations in INDUS,
showing rank, sovereign polity, contemporary population (2025) and
economic specialisation.

# Limitations

Four structural uncertainties govern any quantitative demographic
synthesis of South Asia across twelve millennia. Prehistoric and
proto-historic totals before 600BC depend on archaeological survey
coverage, mound preservation and ethnographic house-floor density
multipliers. Across the Indus, Sindh, Bengal and Gangetic floodplains,
Holocene river avulsion and alluviation have buried or eroded
settlements beneath metres of silt, whereas semi-arid margins such as
Cholistan and Saurashtra retain dense surface visibility
[\[3\]](#ref-Petrie2017Adaptation)[\[11\]](#ref-GarciaMolsosa2023Reconstruc)[\[47\]](#ref-Orengo2017Large).
Even after Matérn kriging and empirical Bayes shrinkage, absolute totals
carry uncertainty margins of ±35% to 45% in the third millennium BC,
narrowing to ±20% to 25% across the Classical and Mediaeval eras (Figure
3, Panel A).

Chronological attribution across the archaeological substrata also
retains coarse phase boundaries. Within the 8.761 domestic and 1.730
frontier multi-repository site records (16.212 period-weighted
site-complex units across 3.078 domestic catchments), roughly 18%
represent multi-period mounds whose transitions between successive
horizons (such as Late Harappan and early PGW) remain subject to ongoing
stratigraphic revision
[\[51\]](#ref-Petrie2019Revisiting)[\[78\]](#ref-Kumari2025Late).

Early modern fiscal registers require conversion from cultivated acreage
and revenue assessments to resident population. In the Ain-i-Akbari
(1595AD), assessments appear in *bighas* and *dams* rather than
headcounts
[\[7\]](#ref-Moosvi1987Economy)[\[36\]](#ref-Eaton2019India)[\[38\]](#ref-Chandra2025Akbar)[\[39\]](#ref-Datta2013Governin).
Assumptions concerning mean household size (5,5 to 6,2 persons), tax
incidence and uncultivated waste yield an uncertainty band of roughly
±10% to 15% around the 138M estimate for 1600AD.

Finally, wartime and partition mortality estimates remain contested
because rapid refugee movements disrupted civil registration. Published
estimates range from 500k to 1,5M deaths in the 1947 Partition and from
1,5M to 3M excess deaths during the 1971 Bangladesh Liberation War
[\[21\]](#ref-Spate1947Partitio)[\[24\]](#ref-Pardesi2019Violent)[\[25\]](#ref-BANGASH2021Implemen)[\[111\]](#ref-Sarkar2024Indian).
INDUS adopts mid-point demographic reconciliations consistent with
intercensal cohort survival bounds.

# Conclusion

Over twelve millennia, South Asian population growth reflected repeated
shifts between hydrological opportunity, agrarian technology and
political integration. At the Pleistocene-Holocene transition (10000BC),
roughly 250k foragers occupied the subcontinent at 0,057
inhabitants/km². Early farming in the Balochistan piedmont and Indus
plains expanded into the Mature Harappan urban network (2600-1900BC),
raising subcontinental numbers to 6,2M across planned cities, coastal
ports and rural hamlets.

Mid-Holocene aridification prompted eastward and peninsular settlement
realignment, underpinning the Gangetic Second Urbanisation (600-300BC).
Wet-rice transplantation, iron forest clearance and Mauryan territorial
integration lifted population to 46M by 300BC and 55M at 1AD. Classical
and early mediaeval polities across northern India, the Deccan, Sangam
Tamilakam and the Sri Lankan Dry Zone consolidated this agrarian base to
reach 75M by 1000AD.

Under the Delhi Sultanate, Vijayanagara and the Mughal Empire, monetised
land revenue, canal works and export textile manufacturing lifted
subcontinental totals to 138M in 1600AD and 178M in 1757AD. Colonial
administration subsequently paired railway integration, Punjab canal
irrigation and decennial census enumeration with rigid revenue demands
and export exposure that exacerbated mortality crises from 1770 to 1943,
holding population growth to modest rates until the interwar mortality
decline.

Following 1947, public health interventions, infectious-disease control
and Green Revolution grain yields reduced infant and adult mortality
across all seven sovereign states. Between 1951 and 2026AD, South Asian
population quadrupled from 455M to 1,95B, concentrating in twelve
multi-million-inhabitant urban agglomerations while preserving the
riverine and deltaic settlement axes traced throughout INDUS.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-McEvedyJones1978" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">McEvedy, Colin, and Richard Jones.
*<span class="nocase">Atlas of World Population History</span>*. Penguin
Books, 1978,
<https://archive.org/details/atlasofworldpopu0000mcev>.</span>

</div>

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“<span class="nocase">Anthropogenic land use estimates for the Holocene
– HYDE 3.2</span>.” *Earth System Science Data*, vol. 9, 2017, pp.
927-53, <https://doi.org/10.5194/essd-9-927-2017>.</span>

</div>

<div id="ref-Petrie2017Adaptation" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">Petrie, Cameron A., et al.
“<span class="nocase">Adaptation to Variable Environments, Resilience to
Climate Change: Investigating Land, Water and Settlement in Indus
Northwest India</span>.” *Current Anthropology*, 2017,
<https://doi.org/10.1086/690112>.</span>

</div>

<div id="ref-Fuller2011Pathways" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">Fuller, Dorian Q.
“<span class="nocase">Pathways to Asian Civilizations: Tracing the
Origins and Spread of Rice and Rice Cultures</span>.” *Rice*, 2011,
<https://doi.org/10.1007/s12284-011-9078-7>.</span>

</div>

<div id="ref-PaciorekSchervish2006" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">Paciorek, Christopher J., and Mark
J. Schervish. “<span class="nocase">Spatial modelling using a new class
of nonstationary covariance functions</span>.” *Environmetrics*, vol.
17, no. 5, 2006, pp. 483-506, <https://doi.org/10.1002/env.785>.</span>

</div>

<div id="ref-Maddison2001" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Maddison, Angus. *The World
Economy: A Millennial Perspective*. OECD Publishing, 2001,
<https://doi.org/10.1787/9789264189980-en>.</span>

</div>

<div id="ref-Moosvi1987Economy" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Moosvi, Shireen.
*<span class="nocase">The Economy of the Mughal Empire c. 1595: A
Statistical Study</span>*. Oxford University Press, 1987,
<https://archive.org/details/economyofmughale0000moos>.</span>

</div>

<div id="ref-Dyson2001Prelimin" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">Dyson, Tim. “The Preliminary
Demography of the 2001 Census of India.” *Population and Development
Review*, vol. 27, 2001, pp. 341-56,
<https://doi.org/10.1111/j.1728-4457.2001.00341.x>.</span>

</div>

<div id="ref-Roy2014Geography" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Roy, Tirthankar.
“<span class="nocase">Geography or politics? Regional inequality in
colonial India</span>.” *European Review of Economic History*, 2014,
<https://doi.org/10.1093/ereh/heu009>.</span>

</div>

<div id="ref-Orengo2020Automated" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">Orengo, Héctor A., et al.
“<span class="nocase">Automated detection of archaeological mounds using
machine-learning classification of multisensor and multitemporal
satellite data</span>.” *Proceedings of the National Academy of
Sciences*, 2020, <https://doi.org/10.1073/pnas.2005583117>.</span>

</div>

<div id="ref-GarciaMolsosa2023Reconstruc" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">Garcia-Molsosa, Arnau, et al.
“<span class="nocase">Reconstructing long-term settlement histories on
complex alluvial floodplains by integrating historical map analysis and
remote-sensing: an archaeological analysis of the landscape of the Indus
River Basin</span>.” *Heritage Science*, 2023,
<https://doi.org/10.1186/s40494-023-00985-6>.</span>

</div>

<div id="ref-dixit2014abrupt" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Dixit, Yama, et al.
“<span class="nocase">Abrupt weakening of the summer monsoon in
northwest India 4100 yr ago</span>.” *Geology*, 2014,
<https://doi.org/10.1130/g35236.1>.</span>

</div>

<div id="ref-singh2017counter" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">Singh, Ajit, et al.
“<span class="nocase">Counter-intuitive influence of Himalayan river
morphodynamics on Indus Civilisation urban settlements</span>.” *Nature
Communications*, 2017,
<https://doi.org/10.1038/s41467-017-01643-9>.</span>

</div>

<div id="ref-Neogi2019Geoarchaeo" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Neogi, Sayantani, et al.
“<span class="nocase">Geoarchaeological insights into the location of
Indus settlements on the plains of northwest India</span>.” *Quaternary
Research*, 2019, <https://doi.org/10.1017/qua.2019.70>.</span>

</div>

<div id="ref-Kumar2023Second" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Kumar, Vikas.
“<span class="nocase">Second Urbanisation and the Facets of
Socio-economic Change in the Gangetic Valley</span>.” *Indian Historical
Review*, 2023, <https://doi.org/10.1177/03769836231173219>.</span>

</div>

<div id="ref-hawken2021long" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Hawken, Scott, and Roland J.
Fletcher. “<span class="nocase">A Long-Term Archaeological Reappraisal
of Low-Density Urbanism: Implications for Contemporary Cities</span>.”
*Journal of Urban Archaeology*, 2021,
<https://doi.org/10.1484/j.jua.5.123674>.</span>

</div>

<div id="ref-Stein1966Land" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline">Stein, Burton, and Dharma Kumar.
“Land and Caste in South India; Agricultural Labour in the Madras
Presidency During the Nineteenth Century.” *The Economic History
Review*, vol. 19, 1966, p. 456,
<https://doi.org/10.2307/2592292>.</span>

</div>

<div id="ref-Coningham2021Urban" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Coningham, Robin A. E., and Lisa
J. Lucero. “<span class="nocase">Urban infrastructure, climate change,
disaster and risk: lessons from the past for the future</span>.”
*Journal of the British Academy*, 2021,
<https://doi.org/10.5871/jba/009s8.079>.</span>

</div>

<div id="ref-Abeywardana2018Ancient" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Abeywardana, Nuwan, et al.
“<span class="nocase">Ancient Water Management and Governance in the Dry
Zone of Sri Lanka Until Abandonment, and the Influence of Colonial
Politics during Reclamation</span>.” *Water*, 2018,
<https://doi.org/10.3390/w10121746>.</span>

</div>

<div id="ref-KingwellBanham2019Rainfed" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Kingwell-Banham, Eleanor.
“<span class="nocase">Dry, rainfed or irrigated? Reevaluating the role
and development of rice agriculture in Iron Age-Early Historic South
India using archaeobotanical approaches</span>.” *Archaeological and
Anthropological Sciences*, 2019,
<https://doi.org/10.1007/s12520-019-00795-7>.</span>

</div>

<div id="ref-Spate1947Partitio" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Spate, O. H. K. “The Partition of
the Punjab and of Bengal.” *The Geographical Journal*, vol. 110, 1947,
p. 201, <https://doi.org/10.2307/1789950>.</span>

</div>

<div id="ref-Brooks1947Partitio" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Brooks, Leonard, et al. “The
Partition of the Punjab and of Bengal: Discussion.” *The Geographical
Journal*, vol. 110, 1947, p. 218,
<https://doi.org/10.2307/1789951>.</span>

</div>

<div id="ref-Chattha2022Communal" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Chattha, Ilyas. “Communalized
Force: The 1947 Partition Violence in Punjab and Role of Law Enforcers.”
*India Review*, vol. 21, 2022, pp. 1-20,
<https://doi.org/10.1080/14736489.2021.2018201>.</span>

</div>

<div id="ref-Pardesi2019Violent" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Pardesi, Manjeet S., and Sumit
Ganguly. “Violent Punjab, Quiescent Bengal, and the Partition of India.”
*Commonwealth & Comparative Politics*, vol. 57, 2019, pp. 1-30,
<https://doi.org/10.1080/14662043.2019.1554232>.</span>

</div>

<div id="ref-BANGASH2021Implemen" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">KHAN BANGASH, YAQOOB.
“Implementing Partition: Proceedings of the Punjab Partition Committee,
July–August, 1947.” *Modern Asian Studies*, vol. 55, 2021, pp. 1883-925,
<https://doi.org/10.1017/s0026749x20000505>.</span>

</div>

<div id="ref-Petrie2016Feeding" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Petrie, Cameron A., et al.
“<span class="nocase">Feeding ancient cities in South Asia: dating the
adoption of rice, millet and tropical pulses in the Indus
civilisation</span>.” *Antiquity*, 2016,
<https://doi.org/10.15184/aqy.2016.210>.</span>

</div>

<div id="ref-Valentine2015Evidence" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Valentine, Benjamin, et al.
“<span class="nocase">Evidence for Patterns of Selective Urban Migration
in the Greater Indus Valley (2600-1900 BC): A Lead and Strontium Isotope
Mortuary Analysis</span>.” *PLoS ONE*, 2015,
<https://doi.org/10.1371/journal.pone.0123103>.</span>

</div>

<div id="ref-Sarkar2016Oxygen" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Sarkar, Anindya, et al.
“<span class="nocase">Oxygen isotope in archaeological bioapatites from
India: Implications to climate change and decline of Bronze Age Harappan
civilization</span>.” *Scientific Reports*, 2016,
<https://doi.org/10.1038/srep26555>.</span>

</div>

<div id="ref-petrie2025hidden" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Petrie, Cameron A., et al.
“<span class="nocase">Hidden in Plain Sight: The Unrecognized
Contribution of the Survey of India in the Documentation of Ancient
Settlements in Pakistan and India</span>.” *Journal of Field
Archaeology*, 2025,
<https://doi.org/10.1080/00934690.2025.2572881>.</span>

</div>

<div id="ref-Hawkes2020Back" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Hawkes, Jason, and Anne Casile.
“<span class="nocase">Back to basics: returning to the evidence and
mapping knowledge in south Asian archaeology</span>.” *Asian
Archaeology*, 2020, <https://doi.org/10.1007/s41826-020-00032-4>.</span>

</div>

<div id="ref-Thapar1981Indian" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Thapar, B. K. *Indian Archaeology
1978-79 – A Review*. Zenodo (CERN European Organization for Nuclear
Research), 1981, <https://doi.org/10.5281/zenodo.3367248>.</span>

</div>

<div id="ref-Kulke2009Bibliograp" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">Kulke, Hermann.
“<span class="nocase">Bibliography of India History up to 1750</span>.”
*CrossAsia-Repository (Universität Heidelberg)*, 2009,
<https://doi.org/10.11588/xarep.00000780>.</span>

</div>

<div id="ref-Smith2016Finding" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Smith, Mónica L., et al.
“<span class="nocase">Finding history: the locational geography of
Ashokan inscriptions in the Indian subcontinent</span>.” *Antiquity*,
2016, <https://doi.org/10.15184/aqy.2016.6>.</span>

</div>

<div id="ref-Bes2022Heirs" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Bes, Lennart.
*<span class="nocase">The Heirs of Vijayanagara. Court Politics in Early
Modern South India</span>*. Leiden University Press eBooks, 2022,
<https://doi.org/10.24415/9789087283711>.</span>

</div>

<div id="ref-shaw2013archaeolog" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Shaw, Julia.
“<span class="nocase">Archaeologies of Buddhist propagation in ancient
India: ‘ritual’ and ‘practical’ models of religious change</span>.”
*World Archaeology*, 2013,
<https://doi.org/10.1080/00438243.2013.778132>.</span>

</div>

<div id="ref-Eaton2019India" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Eaton, Richard M.
*<span class="nocase">India in the Persianate Age</span>*. University of
California Press eBooks, 2019,
<https://doi.org/10.1525/9780520974234>.</span>

</div>

<div id="ref-Guha2011Forms" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Guha, Sumit, et al.
*<span class="nocase">Forms of Knowledge in Early Modern Asia:
Explorations in the Intellectual History of India and Tibet,
1500–1800</span>*. Duke University Press eBooks, 2011,
<https://doi.org/10.2307/j.ctv11cw6b7>.</span>

</div>

<div id="ref-Chandra2025Akbar" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Bharti, Ritesh Chandra. “AKBAR :
The Great Mughal Emperor.” *Zenodo Scholarly Repository*, 2025,
<https://doi.org/10.5281/zenodo.23894803>.</span>

</div>

<div id="ref-Datta2013Governin" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">Datta, Rajat. “Governing Agrarian
Diversities.” *The Medieval History Journal*, vol. 16, 2013, pp. 473-99,
<https://doi.org/10.1177/0971945813515018>.</span>

</div>

<div id="ref-Carvalhal2025Beyond" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Carvalhal, Hélder, and Jan
Lucassen. “<span class="nocase">Beyond the Great Divergence: Household
Income in the Indian Subcontinent, 1500–1870</span>.” *International
Review of Social History*, 2025,
<https://doi.org/10.1017/s0020859025000100>.</span>

</div>

<div id="ref-Walby2012Caste" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Walby, Kevin, and Michael Haan.
“Caste Confusion and Census Enumeration in Colonial India, 1871–1921.”
*Histoire Sociale / Social History*, vol. 45, 2012, pp. 301-18,
<https://doi.org/10.1353/his.2012.0026>.</span>

</div>

<div id="ref-green2019discoverin" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">Green, Adam S., et al.
“<span class="nocase">Re-Discovering Ancient Landscapes: Archaeological
Survey of Mound Features from Historical Maps in Northwest India and
Implications for Investigating the Large-Scale Distribution of Cultural
Heritage Sites in South Asia</span>.” *Remote Sensing*, 2019,
<https://doi.org/10.3390/rs11182089>.</span>

</div>

<div id="ref-bettencourt2021introducti" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline">Bettencourt, Luís M. A.
*<span class="nocase">Introduction to Urban Science: Evidence and Theory
of Cities as Complex Systems</span>*. The MIT Press eBooks, 2021,
<https://doi.org/10.7551/mitpress/13909.001.0001>.</span>

</div>

<div id="ref-Habib1982Atlas" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Habib, Irfan.
*<span class="nocase">An Atlas of the Mughal Empire: Political and
Economic Maps with Detailed Notes, Bibliography and Index</span>*.
Oxford University Press, 1982,
<https://archive.org/details/mughalempire0000unse>.</span>

</div>

<div id="ref-Hambly1982Towns" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Hambly, Gavin R. G.
“<span class="nocase">Towns and Cities: Mughal India</span>.”
*<span class="nocase">The Cambridge Economic History of India, Volume 1:
c. 1200–c. 1750</span>*, edited by Tapan Raychaudhuri and Irfan Habib,
Cambridge University Press, 1982, pp. 434-51,
<https://doi.org/10.1017/CHOL9780521226929.014>.</span>

</div>

<div id="ref-Bayly1983Rulers" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Bayly, Christopher Alan.
*<span class="nocase">Rulers, Townsmen and Bazaars: North Indian Society
in the Age of British Expansion, 1770–1870</span>*. Cambridge University
Press, 1983,
<https://doi.org/10.1093/acprof:oso/9780198077466.001.0001>.</span>

</div>

<div id="ref-Orengo2017Large" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">Orengo, Héctor A., and Cameron A.
Petrie. “<span class="nocase">Large-Scale, Multi-Temporal Remote Sensing
of Palaeo-River Networks: A Case Study from Northwest India and its
Implications for the Indus Civilisation</span>.” *Remote Sensing*, 2017,
<https://doi.org/10.3390/rs9070735>.</span>

</div>

<div id="ref-Possehl1999IndusAge" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Possehl, Gregory L. *Indus Age:
The Beginnings*. University of Pennsylvania Press, 1999,
<https://archive.org/details/indusagebeginnin0000poss>.</span>

</div>

<div id="ref-Kenoyer1998AncientCities" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Kenoyer, Jonathan Mark.
*<span class="nocase">Ancient Cities of the Indus Valley
Civilization</span>*. Oxford University Press, 1998,
<https://archive.org/details/ancientcitiesofi0000keno>.</span>

</div>

<div id="ref-Parikh2019Inheritors" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Parikh, Danika, and Cameron A.
Petrie. “<span class="nocase">‘We are inheritors of a rural
civilisation’: rural complexity and the ceramic economy in the Indus
Civilisation in northwest India</span>.” *World Archaeology*, 2019,
<https://doi.org/10.1080/00438243.2019.1601463>.</span>

</div>

<div id="ref-Petrie2019Revisiting" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline">Petrie, Cameron A., and Frank
Lynam. “<span class="nocase">Revisiting Settlement Contemporaneity and
Exploring Stability and Instability: Case Studies from the Indus
Civilization</span>.” *Journal of Field Archaeology*, 2019,
<https://doi.org/10.1080/00934690.2019.1664848>.</span>

</div>

<div id="ref-Erdosy1988Urbanisation" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">Erdosy, George.
*<span class="nocase">Urbanisation in Early Historic India</span>*.
British Archaeological Reports, 1988,
<https://doi.org/10.30861/9780860545576>.</span>

</div>

<div id="ref-Allchin1995Archaeology" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Allchin, F. Raymond.
*<span class="nocase">The Archaeology of Early Historic South Asia: The
Emergence of Cities and States</span>*. Cambridge University Press,
1995, <https://doi.org/10.1017/CBO9780511558221>.</span>

</div>

<div id="ref-Champakalakshmi1996Trade" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Champakalakshmi, Radha.
*<span class="nocase">Trade, Ideology and Urbanization: South India 300
BC to AD 1300</span>*. Oxford University Press, 1996,
<https://archive.org/details/2015.532800.trade-ideology>.</span>

</div>

<div id="ref-Chattopadhyaya1994Making" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Chattopadhyaya, Brajadulal.
*<span class="nocase">The Making of Early Medieval India</span>*. Oxford
University Press, 1994,
<https://doi.org/10.1093/acprof:oso/9780198077251.001.0001>.</span>

</div>

<div id="ref-Blake1991Shahjahanabad" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Blake, Stephen P.
*<span class="nocase">Shahjahanabad: The Sovereign City in Mughal India,
1639–1739</span>*. Cambridge University Press, 1991,
<https://doi.org/10.1017/CBO9780511563225>.</span>

</div>

<div id="ref-Stein1989Vijayanagara" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Stein, Burton. *Vijayanagara*.
Cambridge University Press, 1989,
<https://doi.org/10.1017/CHOL9780521266932>.</span>

</div>

<div id="ref-Eaton1993Rise" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">Eaton, Richard M.
*<span class="nocase">The Rise of Islam and the Bengal Frontier,
1204–1760</span>*. University of California Press, 1993,
<https://doi.org/10.1525/9780520917774>.</span>

</div>

<div id="ref-Naqvi1968Urbanisation" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">Naqvi, Hameeda Khatoon.
*<span class="nocase">Urban Centres and Industries in Upper India,
1556–1803</span>*. Asia Publishing House, 1968,
<https://archive.org/details/urbancentresindu0000naqv>.</span>

</div>

<div id="ref-sheikh2004state" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Sheikh, Samira.
“<span class="nocase">State and society in Gujarat, c.
1200-1500</span>.” *Oxford University Research Archive (ORA) (University
of Oxford)*, 2004, <https://doi.org/10.5287/ora-g21bdrjvo>.</span>

</div>

<div id="ref-ImperialGazetteer1908" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Secretary of State for India in
Council. *<span class="nocase">The Imperial Gazetteer of India</span>*.
Clarendon Press, 1908,
<https://dsal.uchicago.edu/reference/gazetteer/>.</span>

</div>

<div id="ref-Slusser1982NepalMandala" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Slusser, Mary Shepherd.
*<span class="nocase">Nepal Mandala: A Cultural Study of the Kathmandu
Valley</span>*. Princeton University Press, 1982,
<https://archive.org/details/nepalmandalacult0001slus>.</span>

</div>

<div id="ref-Phuntsho2013HistoryBhutan" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Phuntsho, Karma.
*<span class="nocase">The History of Bhutan</span>*. Random House India,
2013, <https://archive.org/details/historyofbhutan0000phun>.</span>

</div>

<div id="ref-Coningham2025Village" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Coningham, Robin A. E., et al.
“<span class="nocase">From village to state, and back again: cycles of
de-urbanization and adaptation in Early Historic and Medieval Sri
Lanka</span>.” *World Archaeology*, 2025,
<https://doi.org/10.1080/00438243.2026.2664414>.</span>

</div>

<div id="ref-Roberts2015Local" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline">Roberts, Patrick, et al.
“<span class="nocase">Local diversity in settlement, demography and
subsistence across the southern Indian Neolithic-Iron Age transition:
site growth and abandonment at Sanganakallu-Kupgal</span>.”
*Archaeological and Anthropological Sciences*, 2015,
<https://doi.org/10.1007/s12520-015-0240-9>.</span>

</div>

<div id="ref-Lakshminarayan2018Great" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Lakshminarayan, Srivatsan. “The
Great Transformation in the Madras Presidency: A Polanyian Critique of
Agrarian Crisis Under Late Colonialism.” *SSRN Electronic Journal*,
2018, <https://doi.org/10.2139/ssrn.3201539>.</span>

</div>

<div id="ref-BurtonPage2008Documentat" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">Burton-Page, John, and George B.
Michell. “Documentation.” *BRILL eBooks*, 2008,
<https://doi.org/10.1163/ej.9789004163393.i-258.55>.</span>

</div>

<div id="ref-Subrahmanyam1989Coromandel" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Subrahmanyam, Sanjay.
“<span class="nocase">The coromandel trade of the Danish East India
Company, 1618–1649</span>.” *Scandinavian Economic History Review*,
1989, <https://doi.org/10.1080/03585522.1989.10408131>.</span>

</div>

<div id="ref-Abraham2023Recent" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Abraham, Shinu Anna.
“<span class="nocase">Recent Developments in the Archaeology of
Long-Distance Connections Across the Ancient Indian Ocean</span>.”
*Annual Review of Anthropology*, 2023,
<https://doi.org/10.1146/annurev-anthro-101819-110124>.</span>

</div>

<div id="ref-Sharma2018Mauryan" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">Sharma, Avantika.
“<span class="nocase">Mauryan Intervention in the Deccan: A Study of
Archaeological Data</span>.” *Journal of Advances and Scholarly
Researches in Allied Education*, 2018,
<https://doi.org/10.29070/jasrae.v14.i2.2018.1-6>.</span>

</div>

<div id="ref-shaw2003ancient" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">SHAW, JULIA, and John V.
Sutcliffe. “<span class="nocase">Ancient dams, settlement archaeology
and Buddhist propagation in central India: the hydrological
background</span>.” *Hydrological Sciences Journal*, 2003,
<https://doi.org/10.1623/hysj.48.2.277.44695>.</span>

</div>

<div id="ref-Jha2025Geoarchaeo" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Jha, Deepak Kumar, et al.
“<span class="nocase">A geoarchaeological timeline of India</span>.”
*Quaternary Environments and Humans*, 2025,
<https://doi.org/10.1016/j.qeh.2025.100089>.</span>

</div>

<div id="ref-Saraswat1991Archaeobot" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Saraswat, Kapila.
“<span class="nocase">Archaeobotanical Remains in Ancient Cultural and
Socioeconomical Dynamics of the Indian Subcontinent</span>.” *The
Palaeobotanist*, 1991, <https://doi.org/10.54991/jop.1991.1797>.</span>

</div>

<div id="ref-Lemmen2013Simulation" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Lemmen, Carsten, and Aurangzeb
Khan. “<span class="nocase">A Simulation of the Neolithic Transition in
the Indus Valley</span>.” *Geophysical Monograph*, 2013,
<https://doi.org/10.1029/2012gm001217>.</span>

</div>

<div id="ref-Khan2021Hydro" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Khan, Saifullah, et al.
“<span class="nocase">Hydro-Technologies of Mehrgarh, Baluchistan and
Indus Valley Civilizations, Punjab, Pakistan (ca. 7000–1500 BC)</span>.”
*Water*, 2021, <https://doi.org/10.3390/w13202813>.</span>

</div>

<div id="ref-Johansen2023Social" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Johansen, Peter, and Andrew M.
Bauer. “<span class="nocase">Social distinctions during the south Indian
Neolithic: changing mortuary practices in a late prehistoric cemetery at
Maski</span>.” *Antiquity*, 2023,
<https://doi.org/10.15184/aqy.2023.81>.</span>

</div>

<div id="ref-Angourakis2020Downsize" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Angourakis, Andreas, et al.
“<span class="nocase">How to ‘downsize’ a complex society: an
agent-based modelling approach to assess the resilience of Indus
Civilisation settlements to past climate change</span>.” *Environmental
Research Letters*, 2020,
<https://doi.org/10.1088/1748-9326/abacf9>.</span>

</div>

<div id="ref-Kumari2025Late" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Kumari, Aakanksha, et al.
“<span class="nocase">Late-Holocene climate change and cultural
evolution in Northwest India</span>.” *Quaternary Science Reviews*,
2025, <https://doi.org/10.1016/j.quascirev.2025.109309>.</span>

</div>

<div id="ref-Pathak2018Genetic" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">Pathak, Ajai Kumar, et al.
“<span class="nocase">The Genetic Ancestry of Modern Indus Valley
Populations from Northwest India</span>.” *The American Journal of Human
Genetics*, 2018, <https://doi.org/10.1016/j.ajhg.2018.10.022>.</span>

</div>

<div id="ref-Khan2013Bricks" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">Khan, Aurangzeb, and Carsten
Lemmen. “<span class="nocase">Bricks and urbanism in the Indus Valley
rise and decline</span>.” *Helmholtz-Zentrum Geesthacht Zentrum Für
Materialforschung Und Kustenforschung (The Helmholtz Center
Geesthacht)*, 2013, <https://doi.org/10.48550/arxiv.1303.1426>.</span>

</div>

<div id="ref-Witzel2008Developmen" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Witzel, Michael E. J.
“<span class="nocase">The development of the Vedic canon and its
schools: the social and political milieu</span>.” *CrossAsia-Repository
(Universität Heidelberg)*, 2008,
<https://doi.org/10.11588/xarep.00000110>.</span>

</div>

<div id="ref-Dwivedi2019Early" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Dwivedi, Mamta. “3. Early Historic
South Asia.” *De Gruyter eBooks*, 2019,
<https://doi.org/10.1515/9783110607741-005>.</span>

</div>

<div id="ref-Fauconnier2015Occidente" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Fauconnier, Bram.
“<span class="nocase">Ex Occidente imperium. Alexander the Great and the
Mauryan Empire</span>.” *Histos*, 2015,
<https://doi.org/10.29173/histos288>.</span>

</div>

<div id="ref-Kumar2026Environmen" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Kumar, Manoj.
“<span class="nocase">Environmental resources and economic life in
post-Mauryan India (200 BCE-300 CE)</span>.” *International Journal of
History*, 2026,
<https://doi.org/10.22271/27069109.2026.v8.i1a.618>.</span>

</div>

<div id="ref-Mairs2020Graeco" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Mairs, Rachel.
*<span class="nocase">The Graeco-Bactrian and Indo-Greek World</span>*.
Routledge eBooks, 2020, <https://doi.org/10.4324/9781315108513>.</span>

</div>

<div id="ref-Iori2023Urban" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Iori, Elisa.
“<span class="nocase">An Urban Approach to the Archaeology of Buddhism
in Gandhara: The Case of Barikot (Swat, Pakistan)</span>.” *South Asian
Studies*, 2023, <https://doi.org/10.1080/02666030.2023.2231671>.</span>

</div>

<div id="ref-Ali2002Exploratio" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">Ali, Ihsan, et al.
“<span class="nocase">New exploration in the Chitral Valley, Pakistan:
an extension of the Gandharan Grave culture</span>.” *Antiquity*, 2002,
<https://doi.org/10.1017/s0003598x00091055>.</span>

</div>

<div id="ref-Spengler2020Southern" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Spengler, Robert Nicholas, et al.
“<span class="nocase">The southern Central Asian mountains as an ancient
agricultural mixing zone: new archaeobotanical data from Barikot in the
Swat valley of Pakistan</span>.” *Vegetation History and Archaeobotany*,
2020, <https://doi.org/10.1007/s00334-020-00798-8>.</span>

</div>

<div id="ref-Reden2019Handbook" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Reden, Sitta von, et al.
*<span class="nocase">Handbook of Ancient Afro-Eurasian Economies:
Volume 1: Contexts</span>*. De Gruyter eBooks, 2019,
<https://doi.org/10.1515/9783110607741>.</span>

</div>

<div id="ref-Shimada2012Early" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">Shimada, Akira.
*<span class="nocase">Early Buddhist Architecture in Context: The Great
Stūpa at Amarāvatī (ca. 300 BCE-300 CE)</span>*. BRILL eBooks, 2012,
<https://doi.org/10.1163/9789004233263>.</span>

</div>

<div id="ref-Seland2014Archaeolog" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Seland, Eivind Heldaas.
“<span class="nocase">Archaeology of Trade in the Western Indian Ocean,
300 BC–AD 700</span>.” *Journal of Archaeological Research*, 2014,
<https://doi.org/10.1007/s10814-014-9075-7>.</span>

</div>

<div id="ref-Abraham2003Chera" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Abraham, Shinu Anna.
“<span class="nocase">Chera, Chola, Pandya: Using Archaeological
Evidence to Identify the Tamil Kingdoms of Early Historic South
India</span>.” *Asian Perspectives*, 2003,
<https://doi.org/10.1353/asi.2003.0031>.</span>

</div>

<div id="ref-Tomber2007Rome" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">Tomber, Roberta.
“<span class="nocase">Rome and Mesopotamia – importers into India in the
first millennium AD</span>.” *Antiquity*, 2007,
<https://doi.org/10.1017/s0003598x00096058>.</span>

</div>

<div id="ref-Cobb2015Balancing" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Cobb, Matthew Adam.
“<span class="nocase">Balancing the Trade: Roman Cargo Shipments to I
ndia</span>.” *Oxford Journal of Archaeology*, 2015,
<https://doi.org/10.1111/ojoa.12055>.</span>

</div>

<div id="ref-cobb2018black" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Cobb, Matthew Adam.
“<span class="nocase">Black Pepper Consumption in the Roman
Empire</span>.” *Journal of the Economic and Social History of the
Orient*, 2018, <https://doi.org/10.1163/15685209-12341462>.</span>

</div>

<div id="ref-Simmons2023Behind" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Simmons, Jeremy A.
“<span class="nocase">Behind gold for pepper: The players and the game
of Indo-Mediterranean trade</span>.” *Journal of Global History*, 2023,
<https://doi.org/10.1017/s1740022823000165>.</span>

</div>

<div id="ref-Thapar1979Indian" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Thapar, B. K. *Indian Archaeology
1975-76 – A Review*. Zenodo (CERN European Organization for Nuclear
Research), 1979, <https://doi.org/10.5281/zenodo.3386793>.</span>

</div>

<div id="ref-Anooshahr2021Ghaznavi" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Anooshahr, Ali. “The Ghaznavid
Empire of India.” *The Indian Economic & Social History Review*, vol.
58, 2021, pp. 441-76,
<https://doi.org/10.1177/00194646211041162>.</span>

</div>

<div id="ref-Bebermeier2023Domesticat" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Bebermeier, Wiebke, et al.
“<span class="nocase">Domestication of water: Management of water
resources in the dry zone of Sri Lanka as living cultural
heritage</span>.” *Wiley Interdisciplinary Reviews Water*, 2023,
<https://doi.org/10.1002/wat2.1642>.</span>

</div>

<div id="ref-Feener2021Maldives" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Feener, R. Michael, et al. “The
Maldives Heritage Survey.” *Antiquity*, 2021,
<https://doi.org/10.15184/aqy.2021.45>.</span>

</div>

<div id="ref-Aamir2026Slave" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">Aamir, Sana.
“<span class="nocase">The Slave Mamluk: Role of Qutbuddin Aibak</span>.”
*International Journal of Interdisciplinary and Multidisciplinary
Research*, 2026, <https://doi.org/10.54121/2021111483>.</span>

</div>

<div id="ref-Riello2009India" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Riello, Giorgio, and Tirthankar
Roy. *<span class="nocase">How India Clothed the World: The World of
South Asian Textiles, 1500-1850</span>*. BRILL eBooks, 2009,
<https://doi.org/10.1163/ej.9789004176539.i-490>.</span>

</div>

<div id="ref-Frykenberg1967Studies" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline">Frykenberg, Robert Eric. “Studies
of Land Control in Indian HistoryThe Agrarian System of Mughal India:
1556-1717. Irfan HabibAgrarian Relations and Early British Rule in
India: A Case Study of Ceded and Conquered Provinces (Uttar Pradesh),
1801-1833. Sulekh Chandra GuptaThe Rytowari System in Madras. 1792-1827.
Nilmani MukherjeeLand and Caste in South India: A Study of Agricultural
Labour in the Madras Presidency During the Nineteenth Century. Dharma
Kumar.” *Economic Development and Cultural Change*, vol. 15, 1967, pp.
347-53, <https://doi.org/10.1086/450236>.</span>

</div>

<div id="ref-CHAKRABARTI2016Agrarian" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">CHAKRABARTI, UPAL. “Agrarian
Localities: Political Economy as Local Power in Early Nineteenth-Century
British India.” *Modern Asian Studies*, vol. 50, 2016, pp. 898-933,
<https://doi.org/10.1017/s0026749x15000128>.</span>

</div>

<div id="ref-Major2020British" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Major, Andrea.
“<span class="nocase">British Humanitarian Political Economy and Famine
in India, 1838–1842</span>.” *Journal of British Studies*, 2020,
<https://doi.org/10.1017/jbr.2019.293>.</span>

</div>

<div id="ref-Roy2007Globalisat" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">Roy, Tirthankar. “GLOBALISATION,
FACTOR PRICES, AND POVERTY IN COLONIAL INDIA.” *Asia-Pacific Economic
History Review*, 2007,
<https://doi.org/10.1111/j.1467-8446.2006.00197.x>.</span>

</div>

<div id="ref-Roy2018State" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Roy, Tirthankar.
“<span class="nocase">State Capacity and the Economic History of
Colonial India</span>.” *Asia-Pacific Economic History Review*, 2018,
<https://doi.org/10.1111/aehr.12166>.</span>

</div>

<div id="ref-Clingingsmith2017Deindustri" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">Clingingsmith, David Lawrence, and
Jeffrey Gale Williamson. “<span class="nocase">Deindustrialization in
18th and 19th Century India: Mughal Decline, Climate Shocks and British
Industrial Ascent</span>.” *SocArXiv (OSF Preprints)*, 2017,
<https://doi.org/10.31235/osf.io/jy7u8>.</span>

</div>

<div id="ref-Mallik2022Colonial" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">Mallik, Senjuti.
“<span class="nocase">Colonial Biopolitics and the Great Bengal Famine
of 1943</span>.” *GeoJournal*, 2022,
<https://doi.org/10.1007/s10708-022-10803-4>.</span>

</div>

<div id="ref-Iqbal2026Forced" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Iqbal, Pervaiz, and Dr. Muhammad
Dilshad Mohabbat. “FORCED MIGRATION, COMMUNAL VIOLENCE AND REFUGEE
CHALLENGES IN WEST PUNJAB AFTER THE PARTITION OF 1947.” *JOURNAL OF
SOCIAL SCIENCES DEVELOPMENT*, vol. 5, 2026, pp. 457-70,
<https://doi.org/10.59075/jssd.v5i7.323>.</span>

</div>

<div id="ref-Sarkar2024Indian" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Sarkar, Dibyadyuti.
“<span class="nocase">Indian Strategy in the Liberation War of
Bangladesh</span>.” *Zenodo Scholarly Repository*, 2024,
<https://doi.org/10.5281/zenodo.10776056>.</span>

</div>

<div id="ref-Eskander2024Famine" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">Eskander, Shaikh, and Edward B.
Barbier. “<span class="nocase">Famine at birth: long-term health effects
of the 1974–75 Bangladesh famine</span>.” *Environment and Development
Economics*, 2024, <https://doi.org/10.1017/s1355770x24000305>.</span>

</div>

<div id="ref-Manogaran1987Ethnic" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Manogaran, Chelvadurai.
*<span class="nocase">Ethnic Conflict and Reconciliation in Sri
Lanka</span>*. University of Hawaii Press eBooks, 1987,
<https://doi.org/10.1515/9780824844981>.</span>

</div>

<div id="ref-Sarvananthan2016Pains" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">Sarvananthan, Muttukrishna. “The
Pains of Labour in the Post-Civil War Development in the City of Jaffna,
Northern Province, Sri Lanka.” *SSRN Electronic Journal*, 2016,
<https://doi.org/10.2139/ssrn.2821196>.</span>

</div>

<div id="ref-Orjuela2005Civil" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Orjuela, Camilla. “Civil Society
in Civil War: The Case of Sri Lanka.” *Civil Wars*, vol. 7, 2005, pp.
120-37, <https://doi.org/10.1080/13698280500422884>.</span>

</div>

<div id="ref-Muhuri1995Health" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">Muhuri, Pradip K. “Health
Programs, Maternal Education, and Differential Child Mortality in
Matlab, Bangladesh.” *Population and Development Review*, vol. 21, 1995,
p. 813, <https://doi.org/10.2307/2137775>.</span>

</div>

<div id="ref-Chowdhury2009Causes" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">Chowdhury, Mahbub Elahi, et al.
“Causes of Maternal Mortality Decline in Matlab, Bangladesh.” *Journal
of Health, Population and Nutrition*, vol. 27, 2009,
<https://doi.org/10.3329/jhpn.v27i2.3325>.</span>

</div>

<div id="ref-Abeykoon2000Fertilit" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">Abeykoon, A. T. P. L. “Fertility
Transition in Sri Lanka: Programme and Non-Programme Factors.”
*Asia-Pacific Population Journal*, vol. 15, 2000, pp. 55-62,
<https://doi.org/10.18356/462db439-en>.</span>

</div>

<div id="ref-Jain2025Populati" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">Jain, Neha, et al. “Population Age
Structural Transition, Demographic Dividend and Economic Growth in
India.” *Humanities and Social Sciences Communications*, vol. 12, 2025,
<https://doi.org/10.1057/s41599-025-05042-0>.</span>

</div>

</div>
