Studies on Population
================
Aust Kätzchen
23 November 2026















- [Abstract](#abstract)
- [Background](#background)
- [Methodology](#methodology)
  - [Macro-Regional Scope, Seam Exclusions and 16-Chapter
    Architecture](#macro-regional-scope-seam-exclusions-and-16-chapter-architecture)
  - [Non-Anachronistic Areal Masks and 14-Regime Historical GIS
    Stack](#non-anachronistic-areal-masks-and-14-regime-historical-gis-stack)
  - [Institutional Archaeological Corpora and Non-Stationary Matérn
    Kriging](#institutional-archaeological-corpora-and-non-stationary-matérn-kriging)
  - [Settlement Gazetteers and Metropolitan
    Reconciliation](#settlement-gazetteers-and-metropolitan-reconciliation)
- [Testing and Validation](#testing-and-validation)
- [Results](#results)
  - [Long-Run Holocene Demographic Trajectory
    (10000BC-2025)](#long-run-holocene-demographic-trajectory-10000bc-2025)
  - [Colonial Demographic Collapse and Settler-Colony Divergence
    (1788-1945)](#colonial-demographic-collapse-and-settler-colony-divergence-1788-1945)
  - [Post-War Transition and Contemporary Redistribution
    (1945-2025)](#post-war-transition-and-contemporary-redistribution-1945-2025)
  - [Pan-Oceanic Metropolitan Hierarchy and Zipf
    Scaling](#pan-oceanic-metropolitan-hierarchy-and-zipf-scaling)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Appendix](#appendix)
- [Sources](#sources)
- [Footnotes](#footnotes)

# Abstract

Reconstructing human numbers across Oceania from the terminal
Pleistocene to the contemporary census era presents an unusual problem
of scale and discontinuity. Across roughly 9,50M km² of land scattered
over a third of the Earth’s circumference, from the continental shelf of
Sahul (Australia, Tasmania and New Guinea) through the island arcs of
Near Oceania to the remote archipelagos of the central and eastern
Pacific, societies diverged sharply in timing of first settlement,
agricultural carrying capacity and archival survival. Global gridded
inventories such as HYDE 3.2 [\[1\]](#ref-KleinGoldewijk2017) and KK10
[\[2\]](#ref-Kaplan2011), together with classical tabular compendia
[\[3\]](#ref-McEvedyJones1978), supply indispensable planetary
accounting frames, yet their reliance on modern nation-state borders and
uniform environmental suitability weights introduces systematic
distortions across the Pacific. Post-colonial straight lines such as the
141°E meridian slicing New Guinea, the 26°S and 129°E survey grids of
Australia, and the loss of coral atolls below 5-arcminute pixel
resolution obscure Indigenous riverine territories, independent highland
Papuan horticulture, the Lapita and East Polynesian maritime expansions
and the sharp contact-era collapses of the seventeenth to nineteenth
centuries
[\[4\]](#ref-kirch2017road)[\[5\]](#ref-mcarthur1967island)[\[6\]](#ref-rallu1990populations).

AUSTRAL resolves these distortions through a bottom-up reconstruction
organised into 16 regional and chronological chapters across
Pre-Colonial, Colonial and Modern Oceanic modules. The corpus draws on
310 open-access scholarly works, 69.018 primary institutional
archaeological records (with zero crowd-sourced fallback), 35.031
chapter settlement trajectories (26.413 chapter-distinct localities,
25.519 cross-chapter deduplicated entities and 152.483 chronological
observations across 25 territories) and 1.418 consolidated
sub-administrative historical GIS enumerations spanning 14
non-anachronistic boundary regimes across all 118 Common Era HYDE epochs
from 1AD to 2025. Pre-statistical surfaces are modelled by
non-stationary Matérn ($\nu = 3/2$) residual kriging
[\[7\]](#ref-PaciorekSchervish2006) across 1.554 geodesic Voronoi
catchments (1.337 active domestic catchments; 86,04% coverage)
conditioned on eight archaeological horizon slices from Pleistocene
Sahul to early colonial contact, yielding residual variogram fits
between $R^2 = 0,9859$ and $R^2 = 0,9993$ and effective short
correlation ranges of 51,76 to 59,20 km. Post-contact rasters apply
mass-conserving pycnophylactic dasymetric scaling across
period-authentic colonial and national geometries (worst unit relative
discrepancy $4,44 \times 10^{-8}$), while pixel-for-pixel seam
exclusions preserve exact continuity against neighbouring Southeast
Asian, Hawaiian and Pacific rim domains.

In the consolidated series, which reconciles 5-arcminute
continental-insular grids with sub-pixel Micronesian and Polynesian
atoll censuses, AUSTRAL rises from 236,4k inhabitants in 10000BC and
344,7k in 6000BC to 513,1k in 1000BC after Lapita settlement of Remote
Oceania and highland New Guinea agricultural expansion
[\[8\]](#ref-denham2003origins)[\[9\]](#ref-sheppard2011lapita)[\[10\]](#ref-shaw2020emergence).
By 1AD, pan-Oceanic population reaches 2,19M (led by 1,23M in New Guinea
and 600,4k in Australia), climbing through the East Polynesian and
Aotearoa New Zealand voyaging horizons
[\[11\]](#ref-wilmshurst2011high)[\[12\]](#ref-walter2017mass) to a
pre-contact crest of 3,81M around 1780. Introduced epidemics, frontier
conflict and labour displacement then drive a sharp trough of 3,29M in
1820, before British and European immigration in Australia and New
Zealand and twentieth-century public-health transitions across New
Guinea and the Pacific Islands carry totals to 7,43M in 1900, 13,59M in
1950, 28,20M in 1990 and 52,09M in 2025 (51,32M on the 5-arcminute
grid). Across 23.964 reconciled non-suburb localities, the contemporary
urban hierarchy follows a crisp upper-tail Zipf distribution
($\alpha = 0,823$, $R^2 = 0,9601$), headed by Sydney (5,30M), Melbourne
(5,06M), Brisbane (2,57M), Perth (2,19M), Auckland (1,62M), Adelaide
(1,40M) and Port Moresby (756,8k).

<img src="figures/01_austral_overview_map.png" width="100%" style="display: block; margin: auto;" />

# Background

Historical demography in Oceania confronts wider contrasts of chronology
and environment than any comparable sector of Eurasia, Africa or the
Americas. Within one maritime theatre stretching from Wallacea in the
west to Rapa Nui (Easter Island) in the south-east, human settlement
spans more than sixty millennia in northern Sahul yet fewer than eight
centuries in temperate Aotearoa New Zealand and far East Polynesia
[\[13\]](#ref-clarkson2017human)[\[14\]](#ref-bradshaw2021stochastic)[\[15\]](#ref-burley2012high)[\[16\]](#ref-matisoo_smith2026minding).
Between those two chronological extremes stand four distinct demographic
regimes: hunter-gatherer continentality across Pleistocene and Holocene
Australia and Tasmania
[\[17\]](#ref-williams2013population)[\[18\]](#ref-williams2015holocene)[\[19\]](#ref-mulvaney2020prehistory);
an independent, high-density centre of wetland and montane tuber
cultivation in the Central Highlands of New Guinea
[\[8\]](#ref-denham2003origins)[\[20\]](#ref-bergstrom2017neolithic)[\[21\]](#ref-denham2024resonating);
the Austronesian Lapita and Micronesian Neolithic dispersals across Near
and Remote Oceania
[\[4\]](#ref-kirch2017road)[\[9\]](#ref-sheppard2011lapita)[\[22\]](#ref-carson2014first)[\[23\]](#ref-liu2022ancient);
and the modern divergence between heavily urbanised settler democracies
in Australia and New Zealand and rapidly growing, predominantly rural or
archipelagic states across New Guinea, Island Melanesia, Micronesia and
Polynesia
[\[24\]](#ref-borrie1994european)[\[25\]](#ref-pool2026peopling)[\[26\]](#ref-haberkorn2008pacific).

Planetary baselines struggle to hold these four regimes in a single
frame. Classical tabular syntheses [\[3\]](#ref-McEvedyJones1978) and
global Holocene land-use grids
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-Kaplan2011) disaggregate
national totals using modern ISO-3166 boundaries and generic biophysical
suitability curves. When projected onto the Pacific, that architecture
produces four recurring distortions.

First, backward projection of nineteenth-century and twentieth-century
straight-line borders cuts across Indigenous ecological units that never
obeyed survey meridians. In Australia, the 129°E, 138°E and 141°E
meridians and the 26°S and 29°S parallels bisect arid interior basins
and riverine corridors, notably the Murray-Darling system and the Lake
Eyre catchment, where pre-1788 Aboriginal populations were organised
around seasonal waterholes, estuaries and exchange routes
[\[27\]](#ref-tobler2017aboriginal)[\[28\]](#ref-crabtree2021landscape)[\[29\]](#ref-salles2024physiography).
In New Guinea, the 141°E colonial border splits the trans-Fly lowlands
and the central cordillera, separating closely linked highland
horticultural populations between Indonesian Papua and Papua New Guinea
[\[20\]](#ref-bergstrom2017neolithic)[\[21\]](#ref-denham2024resonating)[\[30\]](#ref-barker2023holocene).
Carrying post-1989 New Zealand regional councils or post-2022 Indonesian
Papuan provinces back into earlier centuries introduces artificial
density cliffs across territories that did not yet exist.

Second, generic global suitability surfaces miss the sharp ecological
contrasts of Oceanic carrying capacity. In highland New Guinea, early
wetland drainage at Kuk Swamp and sustained montane cultivation of taro,
banana and later sweet potato supported local densities of 30 to 60
inhabitants/km² in intermontane valleys between 1.400 and 2.200 m
elevation, while malarial lowland swamps remained thinly settled
[\[8\]](#ref-denham2003origins)[\[31\]](#ref-roberts2017persistent)[\[32\]](#ref-gonzalez_buenfil2024genetic)[\[33\]](#ref-denham2026clarifying)[\[34\]](#ref-bourke2009food).
Across Australia, conversely, the arid interior supported sparse mobile
bands while coastal estuaries, mangrove littorals, the Murray-Darling
basin and south-western wetlands maintained dense semi-sedentary
fisheries and plant-processing camps
[\[18\]](#ref-williams2015holocene)[\[35\]](#ref-florin2020first)[\[36\]](#ref-norman2022human).
In Remote Oceania, island carrying capacity turned on geological
substrate, separating fertile high volcanic islands such as Viti Levu,
Upolu, Tahiti and Tongatapu from freshwater-limited coral atolls across
Kiribati, Tuvalu and the Marshall Islands
[\[37\]](#ref-rainbird2004archaeology)[\[38\]](#ref-field2026prey)[\[39\]](#ref-sear2026how)[\[40\]](#ref-andrew2019coastal).

Third, standard 5-arcminute global rasters attenuate low-lying coral
atolls and micro-islands across the central and eastern Pacific. At the
equator, one 5-arcminute cell covers roughly 85 km², exceeding the
emergent land area of Nauru (21 km²), Tuvalu (26 km²), Tokelau (12 km²),
Pitcairn (47 km²) and nearly all individual atolls in the Marshall
Islands, Kiribati and French Polynesia. Conventional continental masks
drop such islands altogether, leaving Micronesia with zero valid cells
and understating archival island censuses by hundreds of thousands of
people. Worse still, unmasked global priors often leak phantom
population into Aotearoa New Zealand and East Polynesia millennia before
human landfall, contradicting high-precision radiocarbon,
uranium-thorium and ancient DNA chronologies
[\[11\]](#ref-wilmshurst2011high)[\[15\]](#ref-burley2012high)[\[16\]](#ref-matisoo_smith2026minding)[\[41\]](#ref-wilmshurst2008dating)[\[42\]](#ref-dinapoli2021approximate).

Fourth, contemporary urban reporting across Oceania conflates municipal
local governments with functional metropolitan labour markets. The City
of Sydney local government area records 241,8k residents within a
Greater Sydney conurbation of 5,30M, while outer suburban councils such
as Blacktown (449,4k), Casey (414,9k), Logan (403,5k) and Moreton Bay
(532,4k) appear in raw census releases as separate administrative
entities despite functioning as integral suburbs of Sydney, Melbourne
and Brisbane [\[43\]](#ref-statistics20222021). Pooling city-proper,
suburban-council and metropolitan rows without scope discipline distorts
pan-Oceanic rank-size scaling and inflates middle-tier city counts.

AUSTRAL corrects all four flaws together. By combining watershed-based
pre-colonial masks with period-authentic colonial and national
historical GIS geometries, 100% primary institutional archaeological
provenance, paired continental-raster and atoll-reconciled population
series, and three-phase metropolitan reconciliation, AUSTRAL builds a
coherent demographic ledger aligned pixel-for-pixel at its western and
north-eastern oceanic seams with neighbouring macro-regional syntheses.

# Methodology

## Macro-Regional Scope, Seam Exclusions and 16-Chapter Architecture

AUSTRAL covers 9,50M km² in its contemporary administrative
configuration (9,46M km² in its pre-colonial watershed partition),
encompassing Australia, Tasmania, Norfolk Island and Lord Howe Island;
Aotearoa New Zealand and the Chatham Islands; the entire island of New
Guinea (Papua New Guinea and Indonesian West New Guinea including Raja
Ampat) together with the Bismarck Archipelago; Island Melanesia (Solomon
Islands, Vanuatu, New Caledonia and Fiji including Rotuma); Micronesia
(Palau, Federated States of Micronesia, Guam, Northern Mariana Islands,
Marshall Islands, Kiribati and Nauru); and Polynesia excluding Hawai’i
and American Samoa (Independent Samoa, Tonga, French Polynesia, Cook
Islands, Niue, Tuvalu, Tokelau, Wallis and Futuna, Pitcairn Islands and
Rapa Nui).

To prevent double-counting or coastal gaps during global compositing
across neighbouring domains, AUSTRAL enforces three pixel-for-pixel seam
exclusions on the shared 4320x2160 equirectangular 5-arcminute reference
grid. On the western Wallacean margin, MANDALA is subtracted
pixel-for-pixel, removing Maluku (Gebe, East Seram, Babar, Tanimbar, Kai
and Aru) and all land west of 129,5°E north of 11,3°S while keeping Raja
Ampat and the Bird’s Head peninsula within New Guinea. Along the central
and north-eastern Pacific seam, CENTAUR is subtracted pixel-for-pixel,
removing the Hawaiian archipelago, Palmyra Atoll and American Samoa east
of 171,25°W while retaining eastern Upolu in Independent Samoa at
171,44°W. Along the northern and far-eastern margins, the Japanese Bonin
and Volcano islands (north of 21°N between 129,5°E and 160°E) and
Clipperton and Mexican Pacific islands (north of 9,5°N between 116°W and
105°W) are excluded to match East Asian and Mesoamerican domains. All
antimeridian-crossing polities (Fiji, Kiribati, Tuvalu, Tonga and the
Chatham Islands) are projected with wrapped geometries so that no 180°
meridian spikes or scanline tears enter the areal masks or map figures.

The macro-region is divided into 16 thematic chapters arranged into
three chronological epochs (Table 1 and Figure 1): five Pre-Colonial
chapters (Chapters 1 to 5), six Colonial chapters (Chapters 6 to 11) and
five Modern census-era chapters (Chapters 12 to 16). Epoch transitions
follow regional historical thresholds rather than a single arbitrary
year: 1788 and 1901 in Australia (First Fleet and Federation); 1840 and
1907 in New Zealand (Treaty of Waitangi and Dominion status); 1884 and
1962/1975 in New Guinea (imperial partition, West New Guinea transfer
and Papua New Guinea independence); 1850 and 1960/1970 in Island
Melanesia; 1668 and 1960/1979 in Micronesia (beginning with Spanish
colonisation of the Mariana Islands); and 1800 and 1960/1962 in
Polynesia. Each chapter pairs a standalone historical demography review
with an evidence-only settlement gazetteer, a coordinate-anchored
trajectory file, a 4320x2160 areal mask, a matched vector partition and
an archival library of 18 to 20 open-access scholarly PDFs (310 archival
PDFs in total).

| Ch. | Regional and Chronological Module | Span | Area (km²) | Zones | Setts | HGIS |
|:---|:---|:---|:---|:---|:---|:---|
| **01** | Pre-1788 Aboriginal Australia and Tasmania | 10000BC-1788 | 7,9M | 11 | 1.608 | 66 |
| **02** | Pre-Colonial New Guinea and Bismarck Archipelago | 10000BC-1884 | 974k | 9 | 382 | 81 |
| **03** | Pre-Colonial Island Melanesia and Micronesia | 10000BC-1850 | 220,9k | 10 | 319 | 112 |
| **04** | Pre-Colonial Polynesia | 1000BC-1800 | 63k | 9 | 206 | 89 |
| **05** | Pre-European New Zealand | 700-1840 | 303,8k | 7 | 1.191 | 46 |
| **06** | Colonial Australia from First Fleet to Federation | 1788-1901 | 7,89M | 6 | 4.961 | 24 |
| **07** | Colonial New Zealand | 1840-1907 | 303,6k | 11 | 2.872 | 44 |
| **08** | Colonial New Guinea | 1884-1975 | 990,3k | 3 | 499 | 38 |
| **09** | Colonial Island Melanesia | 1850-1970 | 152,7k | 4 | 234 | 49 |
| **10** | Colonial Micronesia | 1668-1979 | 52,2k | 9 | 181 | 102 |
| **11** | Colonial Polynesia | 1800-1962 | 63k | 7 | 261 | 122 |
| **12** | Commonwealth of Australia after 1901 | 1901-2026 | 7,91M | 9 | 11.493 | 78 |
| **13** | New Zealand after 1907 | 1907-2026 | 304,6k | 17 | 2.777 | 135 |
| **14** | Papua New Guinea and Indonesian Papua | 1962-2026 | 1,01M | 28 | 5.629 | 122 |
| **15** | Modern Island Melanesia and Micronesia | 1960-2026 | 206,1k | 36 | 1.857 | 216 |
| **16** | Polynesia in the Modern Era | 1960-2026 | 63,2k | 18 | 561 | 108 |

Canonical 16-chapter itinerary of AUSTRAL showing chronological spans,
equal-area footprints, regional partitions, settlement trajectories and
historical GIS sub-administrative rows.

## Non-Anachronistic Areal Masks and 14-Regime Historical GIS Stack

All 16 chapter masks and all 118 Common Era sub-administrative boundary
rasters follow a five-tier provenance hierarchy: official national and
academic historical GIS polygons ($z = 5$, including Australian Bureau
of Statistics ASGS and Esri Historical Australian Colonies, Statistics
New Zealand regional councils and Te Puni Kōkiri *iwi* *rohe*, HDX
COD-AB Papua New Guinea provinces, BPS Indonesian Papua six-province
boundaries and national Pacific ADM1 geometries); OpenHistoricalMap
polities ($z = 4$); CShapes colonial and post-colonial territories
($z = 3$); coastal-matched de jure historical atlases ($z = 2$); and de
facto boundaries ($z = 1$) restricted to unmapped frontiers.
Pre-colonial chapters (Chapters 1, 2 and 5) replace straight colonial
borders with HydroBASINS Level-5 and Level-6 river catchments: 11
ecological basins across mainland Australia and Tasmania, nine watershed
zones bridging the 141°E meridian across New Guinea and the Bismarck
Archipelago, and seven North and South Island watershed regions across
Aotearoa New Zealand.

Across the 118 Common Era HYDE epochs from 1AD to 2025, AUSTRAL deploys
14 distinct historical boundary regimes totalling 1.418 consolidated
sub-administrative census rows across 25 jurisdictions. Every
territorial boundary change is anchored to its actual historical date:
from 1AD through 1780, all 56 units represent pre-colonial Indigenous
watersheds and island polities; the 1790-1820 regime introduces New
South Wales and Van Diemen’s Land east of 135°E against New Holland to
the west (49 units); the 1830 and 1840-1850 regimes register the Swan
River Colony (Western Australia west of 129°E) and South Australia
(132°E to 141°E south of 26°S, 51 to 56 units); the 1860 and 1870-1880
regimes reflect the six pre-Federation Australian colonies (including
New South Wales’s 1859-1863 Northern Territory exclave and South
Australia’s 1863-1910 administration of the Northern Territory)
alongside New Zealand’s ten 1853-1876 provinces (59 to 61 units); the
1890-1910 regimes introduce the tri-colonial partition of New Guinea
into Dutch West New Guinea, German Kaiser-Wilhelmsland and the
Bismarcks, and British-Australian Papua (56 units); the 1920-1950 and
1951-1959 regimes separate the Australian Northern Territory and Capital
Territory after 1911 and track League of Nations and United Nations
trusteeships (57 to 62 units); the 1960-1962 and 1963-2002 regimes
retain a unified West New Guinea province west of 141°E alongside
post-war Pacific and provincial divisions (107 units); the 2003-2021
regime reflects Indonesia’s two-province Papuan split (Papua and Papua
Barat, 107 units); and only the 2022-2025 regime introduces Indonesia’s
six post-2022 Papuan provinces alongside all 22 Papua New Guinea
provinces, nine Australian states and territories, 17 New Zealand
regions and 56 Pacific ADM1 units (110 units in total)
[\[43\]](#ref-statistics20222021)[\[44\]](#ref-statistics2019australian)[\[45\]](#ref-aotearoa20242023)[\[46\]](#ref-guinea20252024)[\[47\]](#ref-indonesia2021hasil).

## Institutional Archaeological Corpora and Non-Stationary Matérn Kriging

Pre-statistical spatial surfaces from 10000BC through early colonial
contact rest on 69.018 unique primary institutional archaeological
records consolidated into 39.897 deduplicated domestic site complexes
across four macro-jurisdictions (Table 2). Unlike syntheses that rely on
crowd-sourced gazetteers to fill sparse zones, AUSTRAL maintains 100,0%
primary institutional and scholarly provenance with 0,0% crowd-sourced
fallback in every jurisdiction.

In Australia (49.176 sites; 42.528 habitation sites and 6.648
monument-only sites), records combine the AustArch and SahulArch OCTOPUS
v2 radiocarbon compendia (2.311 radiocarbon-anchored sites) with state
and commonwealth statutory heritage registers: Western Australia DPLH
Aboriginal Cultural Heritage lodged and registered corpora (33.026
combined records), the Victorian Heritage Inventory (7.161 records),
South Australia Heritage Places (2.290), New South Wales State Heritage
and Aboriginal Places registers (1.852), Queensland Heritage and
Aboriginal Cultural Heritage registers (1.549), the Tasmanian Heritage
Register (577) and Commonwealth and National Heritage lists (410)
[\[13\]](#ref-clarkson2017human)[\[17\]](#ref-williams2013population)[\[18\]](#ref-williams2015holocene)[\[48\]](#ref-hocknull2020extinction)[\[49\]](#ref-bradshaw2023directionall).
In Aotearoa New Zealand (16.668 sites; 16.417 habitation sites), primary
records integrate the Waikato Aotearoa New Zealand Radiocarbon Database
(2.031 sites), NZAA ArchSite regional extractions (9.453 sites across
Far North, Gisborne, Pokeno, Oturu and Bay of Plenty), LINZ 1:50k
fortified *pā* earthworks (2.144 sites), Te Puni Kōkiri *marae*
locations (892), Environment Canterbury and Ngāi Tahu cultural site
registers (1.167), Nelson-Tasman and Waikato heritage registers (590)
and Prickett’s New Zealand Wars fortification corpus (391)
[\[41\]](#ref-wilmshurst2008dating)[\[50\]](#ref-higham1999dating)[\[51\]](#ref-ladefoged2019social).

Across New Guinea and Island Melanesia (1.400 sites; 1.395 habitation
sites) and Polynesia and Micronesia (1.774 sites; 1.359 habitation
sites), where national digital heritage portals are far scarcer, AUSTRAL
integrates pan-Pacific archaeological databases: the Pacific
Archaeological Radiocarbon Database PARD 2025 (1.385 sites), the Pofatu
geochemical artefact database (662 sites), the ANU Kuden Lapita and
post-Lapita pottery corpus (272 sites), French Polynesia’s Te Fenua
heritage inventory (306 sites), the US National Park Service NRHP
Micronesian register (86 sites), the Easter Island Statue Project *ahu*
register (73 sites), Harvard AADR v66 ancient DNA localities (35 sites),
the Academia Sinica Lapita Pottery Online Database (16 sites) and New
Caledonia Province Sud heritage records
[\[9\]](#ref-sheppard2011lapita)[\[52\]](#ref-groube1986huon)[\[53\]](#ref-summerhayes2010human)[\[54\]](#ref-sand1997chronology)[\[55\]](#ref-clark2001pattern)[\[56\]](#ref-bedford2006teouma)[\[57\]](#ref-burley2001origin)[\[58\]](#ref-liston2009cultural)[\[59\]](#ref-mccoy2016nanmadol)[\[60\]](#ref-lipson2018population)[\[61\]](#ref-lipo2025megalithic).

| Macro-Jurisdiction | Total Sites | Registers | Monographs | Radiocarbon | Habitation |
|:---|:---|:---|:---|:---|:---|
| **Australia and Tasmania** | 49.176 | 46.865 | 0 | 2.311 | 42.528 |
| **Aotearoa New Zealand** | 16.668 | 14.246 | 391 | 2.031 | 16.417 |
| **New Guinea and Melanesia** | 1.400 | 7 | 1.393 | 0 | 1.395 |
| **Polynesia and Micronesia** | 1.774 | 392 | 1.382 | 0 | 1.359 |
| **AUSTRAL Total** | 69.018 | 61.510 | 3.166 | 4.342 | 61.699 |

Primary institutional archaeological site provenance across the four
Oceanic macro-jurisdictions (zero crowd-sourced fallback in every
jurisdiction).

These archaeological records are partitioned into eight chronological
horizon layers spanning the Holocene: (1) Pleistocene and Early Holocene
Sahul (911 sites, 918 active catchments), (2) Mid-Holocene
Intensification and Kuk Swamp agriculture (1.716 sites, 990 catchments),
(3) Lapita and Austronesian dispersal (2.228 sites, 1.012 catchments),
(4) Post-Lapita Melanesian and West Polynesian consolidation (2.509
sites, 1.031 catchments), (5) Central and East Polynesian expansion
(2.562 sites, 1.125 catchments), (6) Aotearoa settlement and classic
Pacific chiefdoms (2.450 sites, 1.161 catchments), (7) Classic Māori
*pā* and late pre-contact polities (2.828 sites, 1.123 catchments) and
(8) Contact and early colonial transition (5.982 sites, 1.231
catchments).

To translate discrete archaeological point clusters into continuous
5-arcminute population density priors without over-smoothing sharp
coastal-interior gradients, AUSTRAL implements non-stationary Matérn
($\nu = 3/2$) residual kriging over 1.554 geodesic Voronoi catchments
(median radius 33,1 km, 90th-percentile radius 53,94 km)
[\[7\]](#ref-PaciorekSchervish2006). The local site-density
log-intensity $Z(s)$ at cell $s$ is decomposed into a weighted
least-squares biophysical trend plus a spatially correlated zero-mean
Gaussian field:

$$Z(s) = \beta_0 H(s) + \beta_1 N(s) + \beta_2 E(s) + \beta_3 F(s) + \beta_4 C(s) + \varepsilon(s)$$

where $H(s)$ denotes composite habitability, $N(s)$ natural vegetation
productivity, $E(s)$ ecological suitability, $F(s)$ fluvial proximity
and $C(s)$ coastal littoral accessibility, and $\varepsilon(s)$ follows
a two-component Matérn ($\nu = 3/2$) covariance kernel with nugget ratio
$\eta$ and dimensionless range parameters $\tau_1$ and $\tau_2$ scaled
to local Voronoi catchment geometry:

$$\gamma(u) = c_0 + c_1 \left[1 - \left(1 + \frac{\sqrt{3}\,u}{\tau_1}\right)\exp\left(-\frac{\sqrt{3}\,u}{\tau_1}\right)\right] + c_2 \left[1 - \left(1 + \frac{\sqrt{3}\,u}{\tau_2}\right)\exp\left(-\frac{\sqrt{3}\,u}{\tau_2}\right)\right]$$

with structural weights fixed at $c_1 = 0,80$ and $c_2 = 0,20$ and
regularised correlation ranges $\tau_1 = 1,35$ and $\tau_2 = 2,9025$
(Table 3). Within every post-contact administrative polygon, final cell
counts are generated by pycnophylactic dasymetric scaling that
multiplies the kriged environmental suitability prior by an exact
unit-level normalising factor so that cell sums match recorded archival
enumerations to machine precision.

| Archaeological Horizon | Sites | Catch. | Range (km) | Fluvial b3 | Coastal b4 | Residual R² |
|:---|:---|:---|:---|:---|:---|:---|
| **1. Pleistocene-Early Holocene Sahul** | 911 | 918 | 56,95 | 0,1135 | 0,1075 | 0,9993 |
| **2. Mid-Holocene Intensification & Kuk** | 1.716 | 990 | 56,02 | 0,1117 | 0,103 | 0,9992 |
| **3. Lapita & Austronesian Dispersal** | 2.228 | 1.012 | 54,65 | 0,1058 | 0,0973 | 0,9991 |
| **4. Post-Lapita & West Polynesia** | 2.509 | 1.031 | 52,83 | 0,1022 | 0,0924 | 0,9991 |
| **5. Central-East Polynesia Expansion** | 2.562 | 1.125 | 52,26 | 0,0976 | 0,0882 | 0,999 |
| **6. Aotearoa Settlement & Chiefdoms** | 2.450 | 1.161 | 51,76 | 0,0951 | 0,0854 | 0,9951 |
| **7. Classic Maori Pa & Pacific Polities** | 2.828 | 1.123 | 53,96 | 0,0889 | 0,0809 | 0,9859 |
| **8. Contact & Early Colonial Transition** | 5.982 | 1.231 | 59,2 | 0,0944 | 0,0701 | 0,999 |

Non-stationary Matérn (nu = 3/2) variogram and weighted least-squares
trend parameters across the eight archaeological horizon slices of
AUSTRAL.

## Settlement Gazetteers and Metropolitan Reconciliation

Across all 16 chapters, settlement gazetteers were compiled solely from
documentary, archaeological and official statistical records, excluding
synthetic placeholder centroids, unreferenced gazetteer dumps and
invented back-projections. Pre-colonial settlements draw on
radiocarbon-dated residential complexes, fortified *pā*, ceremonial
*ahu* and *marae* clusters, and ethnohistorical contact villages across
Australia, New Guinea, Island Melanesia, Micronesia and Polynesia
[\[4\]](#ref-kirch2017road)[\[62\]](#ref-leach2005gardens)[\[63\]](#ref-kahn2026morphologica).
Colonial gazetteers digitise early colonial musters, statistical
registers, gold-rush township enumerations, missionary island counts and
colonial administrative reports for Australia (1788-1901), New Zealand
(1840-1907), New Guinea (1884-1975), Island Melanesia (1850-1970),
Micronesia (1668-1979) and Polynesia (1800-1962)
[\[5\]](#ref-mcarthur1967island)[\[64\]](#ref-kippen2004sources)[\[65\]](#ref-nsw1902nsw)[\[66\]](#ref-census1934cbcs)[\[67\]](#ref-nanyocho1937annual)[\[68\]](#ref-zwart1968report)[\[69\]](#ref-groenewegen1972report)[\[70\]](#ref-mcarthur1968condominium)[\[71\]](#ref-mcarthur1964report)[\[72\]](#ref-jupp1958territory).
Contemporary gazetteers ingest Australian Bureau of Statistics Urban
Centres and Localities (UCL), Suburbs and Localities (SAL) and Local
Government Area time series, Statistics New Zealand meshblock, area-unit
and urban-area series, Papua New Guinea NSO ward and LLG and Indonesian
BPS *distrik* censuses, and national statistical office reports across
all 25 territories
[\[46\]](#ref-guinea20252024)[\[73\]](#ref-census1917census)[\[74\]](#ref-statistics1962population)[\[75\]](#ref-census19631960)[\[76\]](#ref-census19731970)[\[77\]](#ref-guinea20132011)[\[78\]](#ref-statistics20182017)[\[79\]](#ref-sinso2023report)[\[80\]](#ref-vnso2021vanuatu)[\[81\]](#ref-isee2020recensement),
yielding 35.031 chapter settlement trajectories, 26.413 chapter-distinct
localities (25.519 cross-chapter deduplicated entities) and 152.483
chronological observations.

To eliminate city-proper versus metropolitan distortion in pan-Oceanic
urban analysis, AUSTRAL applies a three-phase metropolitan
reconciliation protocol. In Phase 1, every locality is classified by
statistical scope into metropolitan statistical areas (55 metros across
Oceania), standalone cities, towns and rural villages (23.909
city-proper localities spanning all 25 territories) and constituent
suburban local government councils and outer-suburban localities (2.449
suburban units embedded within larger Australian and New Zealand
conurbations). In Phase 2, constituent suburban units (such as
Blacktown, Parramatta, Canterbury-Bankstown, Northern Beaches, Liverpool
and Cumberland inside Greater Sydney; Casey, Wyndham, Hume and
Whittlesea inside Greater Melbourne; Moreton Bay, Logan and Ipswich
inside Greater Brisbane; and Stirling and Wanneroo inside Greater Perth)
are tagged as subordinate suburban scopes so they remain available for
intra-metropolitan study yet are excluded from pan-Oceanic rank-size and
Zipf regressions. In Phase 3, core city-proper units are linked to their
parent metropolitan statistical envelopes without double-counting across
overlapping chapter boundaries, producing a reconciled set of 23.964
non-suburb localities for pan-Oceanic Zipf estimation.

# Testing and Validation

Quantitative quality assurance across AUSTRAL rests on four checks:
archaeological variogram and kriging diagnostics, pycnophylactic HGIS
mass conservation, visual mask and seam-exclusion audits, and
pan-Oceanic settlement and Zipf hierarchy checks (Table 4 and Figure 2).

First, across all eight archaeological horizon slices (147.420 valid
terrestrial cells on the 5-arcminute land mask, 73.297 to 84.773 active
kriged cells per horizon, 1.337 active domestic catchments out of 1.554
Voronoi units), the non-stationary Matérn ($\nu = 3/2$) variogram model
achieves residual fits between $R^2 = 0,9859$ (Classic Māori *pā* and
Pacific Polities) and $R^2 = 0,9993$ (Pleistocene and Early Holocene
Sahul). Effective short correlation ranges remain tightly bounded
between 51,76 km and 59,20 km, reflecting the mesoscale spacing of
riverine valleys, coastal estuaries and island clusters. Weighted
least-squares trend coefficients follow expected ecological mechanics:
composite habitability ($\beta_0$) declines gradually from 0,2519 in
Pleistocene Sahul to 0,0924-0,0925 in late pre-contact and contact
horizons as agricultural intensification and maritime voyaging loosened
settlement ties to raw foraging productivity, while fluvial ($\beta_3$
between 0,0889 and 0,1135) and coastal ($\beta_4$ between 0,0701 and
0,1075) weights stay consistently positive across every horizon (Figure
2, Panel A). Comparing kriged pre-statistical priors against HYDE 3.2
yields a log-density correlation of 0,8349 (with urban core median ratio
0,9205 and urban back-projection 95th-percentile ratio 1,4893), showing
broad continental agreement alongside targeted shifts where primary
institutional archaeological registers (69.018 sites with 0,0% crowd
fallback; Figure 2, Panel B) redirect mass away from generic continental
smoothers toward documented highland Papuan valleys, coastal Australian
shell-midden belts and northern Aotearoa *pā* concentrations.

<img src="figures/02_austral_kriging_diagnostics.png" width="100%" style="display: block; margin: auto;" />

Second, automated mass-conservation checks across all 118 Common Era
sub-administrative HGIS rasters (spanning 14 non-anachronistic boundary
regimes from 1AD to 2025) confirm exact pycnophylactic fidelity: the
worst relative discrepancy across every administrative unit in every
scaled year is $4,44 \times 10^{-8}$, and the worst territory-level
relative discrepancy is $2,20 \times 10^{-8}$, more than four orders of
magnitude tighter than the $1,0 \times 10^{-3}$ tolerance ceiling.
Visual cartographic inspection signed off all 16 chapter masks and all
eight benchmark sub-administrative regime crops (1700, 1800, 1840, 1860,
1890, 1910, 1960 and 2025) at 100% land coverage, confirming the removal
of stray coastal slivers in 1800 Western Australia, spurious 135°E
strips in 1840 Australia, interior sliver artefacts in 1890-1910 Papua,
anachronistic pre-2003 West New Guinea splits in 1960, and Kiribati
Phoenix Islands coordinate displacement.

Third, cross-regional seam audits confirm zero pixel overlap against
neighbouring Southeast Asian, Hawaiian and Pacific rim masks, alongside
zero antimeridian polygon tearing across 180°E in Fiji, Kiribati, Tonga,
Tuvalu and the Chatham Islands.

Fourth, settlement hierarchy diagnostics demonstrate the statistical
effect of three-phase metropolitan reconciliation. When raw suburban
units (2.449 units) are pooled with metropolitan statistical areas (55
units) and standalone cities and villages (23.909 units) across all
26.413 unique localities, the upper-tail Zipf exponent ($n = 180$) is
depressed artificially to $\alpha = 0,747$ ($R^2 = 0,9800$) because
large Australian outer-suburban councils crowd ranks 10 through 50.
Removing subordinate suburban units raises the upper-tail fit across the
23.964 non-suburb localities to $\alpha = 0,823$ with $R^2 = 0,9601$
(full-sample slope -1,4941, $R^2 = 0,8920$).

| Audit Pillar | Diagnostic Metric | Observed Outcome |
|:---|:---|:---|
| **Archaeological Provenance** | Primary sites / crowd fallback share | 69.018 sites (0% crowd) |
| **Matérn Kriging Coverage** | Active catchments / median radius | 1.337 of 1.554 (33,1 km) |
| **Matérn Variogram Fit** | Regularised tau1 / residual R² range | 1,35 (0,9859-0,9993) |
| **HGIS Mass Conservation** | Worst unit / territory rel. error (118 yrs) | 4,44e-8 / 2,2e-8 (pass) |
| **HGIS Temporal Regimes** | Distinct boundary regimes / CSV rows | 14 regimes (1.418 rows) |
| **Western & Pacific Seams** | MANDALA & CENTAUR pixel overlap | 0 px bleed; clean 180° wrap |
| **3-Phase Metro Hierarchy** | Metro / city-proper / suburb scopes | 55 / 23.909 / 2449 |
| **Zipf Upper-Tail Fit** | Non-suburb alpha & R² (vs. all-unique) | 0,82, 0,96 (vs. 0,75, 0,98) |

Summary diagnostics for archaeological provenance, Matérn kriging,
pycnophylactic HGIS scaling, cross-regional seam reconciliation and
three-phase metropolitan classification.

# Results

## Long-Run Holocene Demographic Trajectory (10000BC-2025)

Consolidated pan-Oceanic population totals trace five broad demographic
phases between the terminal Pleistocene and 2025 (Figure 3, Table 5 and
Table 6). At 10000BC, shortly after post-glacial sea-level rise flooded
the Carpentaria plain and began severing Tasmania and New Guinea from
mainland Australia, AUSTRAL held an estimated 236,4k inhabitants in the
reconciled series (241,1k on the raw 5-arcminute raster): nearly 87%
across Aboriginal Australia and Tasmania (206,3k), alongside 27,8k in
New Guinea and the Bismarck Archipelago and 2,4k in Near Oceanic Island
Melanesia, while Micronesia, Polynesia and Aotearoa New Zealand remained
uninhabited. This baseline sits within the genetic and
stochastic-demographic envelope established for Late Pleistocene and
early Holocene Sahul following deliberate maritime crossings through
Wallacea around 65.000 to 50.000 years ago
[\[13\]](#ref-clarkson2017human)[\[14\]](#ref-bradshaw2021stochastic)[\[29\]](#ref-salles2024physiography)[\[82\]](#ref-bird2019early)[\[83\]](#ref-shipton2024abrupt)[\[84\]](#ref-gandini2025genomic)[\[85\]](#ref-allen1989human)[\[86\]](#ref-leavesley2002buang)[\[87\]](#ref-wickler1988pleistocene).

During the Early and Mid-Holocene (10000BC-2000BC), continental and
insular trajectories diverged sharply. Across Australia, radiocarbon
summed probability distributions, regional mitogenomic structure and
inland archaeobotanical records indicate modest early Holocene growth to
299,3k around 6000BC, a mid-Holocene reorganisation during arid-zone El
Niño intensification (165,7k at 4000BC and 227,1k at 3000BC), and
subsequent late Holocene intensification across riverine and coastal
fisheries lifting Aboriginal numbers to 326,5k by 1000BC
[\[17\]](#ref-williams2013population)[\[18\]](#ref-williams2015holocene)[\[27\]](#ref-tobler2017aboriginal)[\[88\]](#ref-malaspinas2016genomic)[\[89\]](#ref-florin2021pandanus)[\[90\]](#ref-david2024archaeologic).
Concurrently, in the New Guinea Highlands, persistent montane plant
exploitation documented from 49.000 years ago at Ivane Valley and 40.000
years ago on the Huon Peninsula evolved into independent wetland
mounding and drainage agriculture at Kuk Swamp by 10.000 to 7.000 cal BP
[\[8\]](#ref-denham2003origins)[\[10\]](#ref-shaw2020emergence)[\[33\]](#ref-denham2026clarifying)[\[52\]](#ref-groube1986huon)[\[53\]](#ref-summerhayes2010human)[\[91\]](#ref-fairbairn2006pleistocene)[\[92\]](#ref-denham2011early)[\[93\]](#ref-haberle2007prehistoric)[\[94\]](#ref-anonymous2017ten)[\[95\]](#ref-horrocks2025palaeoecolog).
Highland taro, banana and yam cultivation drove a sustained Neolithic
expansion that lifted New Guinea from 27,8k in 10000BC and 42,5k in
6000BC to 53,8k by 2000BC and 93,7k by 1000BC, while steep topography
preserved deep regional genetic differentiation across highlands and
lowlands
[\[20\]](#ref-bergstrom2017neolithic)[\[30\]](#ref-barker2023holocene)[\[96\]](#ref-quinn2024population)[\[97\]](#ref-shipton2026fluctuating).

<img src="figures/03_austral_secular_trajectory.png" width="100%" style="display: block; margin: auto;" />

The second millennium BC opened Remote Oceania to human habitation
through two distinct Austronesian voyaging pulses
[\[98\]](#ref-gray2009language)[\[99\]](#ref-spriggs2011archaeology).
Around 2000BC-1500BC, seafarers from the northern Philippines crossed
the Philippine Sea to settle the Mariana Islands (Saipan, Tinian and
Guam) and later Palau, establishing early Micronesian communities
represented by 48,5k inhabitants at 2000BC and 52,0k at 1000BC in the
reconciled series
[\[22\]](#ref-carson2014first)[\[23\]](#ref-liu2022ancient)[\[100\]](#ref-clark2009radiocarbon)[\[101\]](#ref-hung2011first)[\[102\]](#ref-fitzpatrick2003early)[\[103\]](#ref-pugach2020ancient).
Shortly thereafter, around 1500BC-1000BC, the Lapita Cultural Complex
emerged in the Bismarck Archipelago, anchored by early dentate-stamped
pottery sites such as Tamuarawai on Emirau Island and obsidian exchange
networks extending from West New Britain across the Southwest Pacific,
before crossing the Near-Remote Oceania boundary into mainland Papua,
Vanuatu, New Caledonia, Fiji, Tonga and Samoa within a few centuries
[\[9\]](#ref-sheppard2011lapita)[\[104\]](#ref-torrence2004pleistocene)[\[105\]](#ref-summerhayes2009tamuarawai)[\[106\]](#ref-david2011lapita)[\[107\]](#ref-specht2014deconstructing)[\[108\]](#ref-gaffney2015earliest)[\[109\]](#ref-david2016ruisasi)[\[110\]](#ref-cochrane2018evolution)[\[111\]](#ref-anonymous2019debating)[\[112\]](#ref-hogg2024lapita)[\[113\]](#ref-ono2025early).
These maritime dispersals lifted reconciled pan-Oceanic population to
513,1k by 1000BC, including 35,7k in founder West Polynesian
archipelagos (Tonga and Samoa) documented at Nukuleka and Mulifanua
alongside rapid avifaunal extinctions on newly settled islands
[\[15\]](#ref-burley2012high)[\[57\]](#ref-burley2001origin)[\[114\]](#ref-steadman1995prehistoric)[\[115\]](#ref-petchey2001radiocarbon)[\[116\]](#ref-burley2010nukuleka)[\[117\]](#ref-petchey2019importance)[\[118\]](#ref-burley2018early).

Between 1AD and 1780, agricultural intensification across New Guinea,
Melanesia and the Pacific Islands combined with the final settlement of
East Polynesia and Aotearoa New Zealand to raise reconciled AUSTRAL
population from 2,19M in 1AD to 2,97M in 1000AD, 3,54M in 1500AD and a
pre-contact crest of 3,81M around 1780 (Table 5). New Guinea remained
the demographic centre of pre-colonial Oceania throughout the Common
Era, expanding from 1,23M in 1AD to 1,73M in 1000AD and 2,20M by 1780
(over half of the entire macro-region), augmented after 1600AD by the
rapid highland adoption of the sweet potato (*Ipomoea batatas*), which
raised carrying capacity in higher-altitude Enga, Wahgi and Baliem
valleys
[\[21\]](#ref-denham2024resonating)[\[119\]](#ref-roullier2013historical)[\[120\]](#ref-barker2025marine).
Australia rose gradually from 600,4k in 1AD to 784,3k on the eve of
British landing at Port Jackson in 1788, consistent with modern
archaeological and economic-demographic revisions of L. R. Smith and N.
G. Butlin’s contact benchmarks
[\[121\]](#ref-anon1984aboriginal)[\[122\]](#ref-thornton1986our)[\[123\]](#ref-hunter2015estimating).
Island Melanesia grew from 213,0k in 1AD to 421,8k by 1780 following
post-Lapita population turnover and intensive inland taro-pondfield
terracing across Fiji, Vanuatu and New Caledonia
[\[60\]](#ref-lipson2018population)[\[124\]](#ref-bedford2008northern)[\[125\]](#ref-anonymous2009early)[\[126\]](#ref-anderson2009faunal)[\[127\]](#ref-irwin2011further)[\[128\]](#ref-bedford2011lapita)[\[129\]](#ref-kinaston2014lapita)[\[130\]](#ref-skoglund2016genomic)[\[131\]](#ref-posth2018language)[\[132\]](#ref-hawkins2026vanuatu)[\[133\]](#ref-liu2022assessing)[\[134\]](#ref-nagele2025impact).

In Micronesia, reconciled totals climbed from 84,5k in 1AD to a
pre-contact peak of 159,0k around 1600AD across Palau, Yap, Chuuk,
Pohnpei, Kosrae, the Marianas, the Marshalls and Kiribati, anchored by
monumental basalt and earthwork architecture at Nan Madol and Palau,
before Spanish conquest and epidemic mortality in the Mariana Islands
after 1668 initiated a sharp regional decline to 92,8k by 1780
[\[37\]](#ref-rainbird2004archaeology)[\[58\]](#ref-liston2009cultural)[\[59\]](#ref-mccoy2016nanmadol)[\[135\]](#ref-fitzpatrick2010critique)[\[136\]](#ref-nunn2010defending)[\[137\]](#ref-underwood1973population).
Across Polynesia, climate-assisted eastward voyaging settled the
Society, Marquesas, Cook, Austral and Mangareva archipelagos as well as
Rapa Nui and Aotearoa New Zealand between 900AD and 1300AD
[\[11\]](#ref-wilmshurst2011high)[\[16\]](#ref-matisoo_smith2026minding)[\[39\]](#ref-sear2026how)[\[42\]](#ref-dinapoli2021approximate)[\[61\]](#ref-lipo2025megalithic)[\[63\]](#ref-kahn2026morphologica)[\[138\]](#ref-kirch2001hawaiki)[\[139\]](#ref-rolett2002voyaging)[\[140\]](#ref-hunt2006late)[\[141\]](#ref-kennett2006prehistoric)[\[142\]](#ref-mulrooney2013island)[\[143\]](#ref-clark2014stone)[\[144\]](#ref-sear2020human)[\[145\]](#ref-ioannidis2020native)[\[146\]](#ref-ioannidis2021paths)[\[147\]](#ref-gallagher2022investigatin).
Reconciled Polynesian numbers (excluding Hawai’i and American Samoa)
tripled from 65,2k in 1AD to 209,3k by 1500AD and 213,6k in 1780, while
Aotearoa New Zealand expanded rapidly from small East Polynesian founder
colonies (239 in the 700AD early-window baseline and 410 at 1200AD
before accelerating sharply after 1250-1300AD) to 18,0k by 1400AD, 43,1k
by 1500AD and 96,6k in 1780 across fortified *pā* landscapes and kūmara
gardens centred on Northland, Auckland, Waikato, Bay of Plenty and East
Coast
[\[12\]](#ref-walter2017mass)[\[16\]](#ref-matisoo_smith2026minding)[\[148\]](#ref-anderson1991chronology)[\[149\]](#ref-mcglone1983polynesian)[\[150\]](#ref-mcwethy2010rapid)[\[151\]](#ref-knapp2012complete)[\[152\]](#ref-kinaston2013first)[\[153\]](#ref-holdaway2014extremely)[\[154\]](#ref-perry2014high)[\[155\]](#ref-hingston2015phylogeograp)[\[156\]](#ref-barber2021archaeologic)[\[157\]](#ref-j_l1980pool).

| Year | Australia | New Zealand | New Guinea | Isl. Melanesia | Micronesia | Polynesia |
|:---|:---|:---|:---|:---|:---|:---|
| **10000BC** | 206,3k | 0 | 27,8k | 2,4k | 0 | 0 |
| **6000BC** | 299,3k | 0 | 42,5k | 2,9k | 0 | 0 |
| **3000BC** | 227,1k | 0 | 44k | 2,3k | 0 | 0 |
| **1000BC** | 326,5k | 0 | 93,7k | 5,2k | 52k | 35,7k |
| **1AD** | 600,4k | 0 | 1,23M | 213k | 84,5k | 65,2k |
| **1000AD** | 697,5k | 342 | 1,73M | 280,8k | 133,6k | 127,8k |
| **1500AD** | 752k | 43,1k | 2,03M | 355,9k | 154,4k | 209,3k |
| **1780** | 784,3k | 96,6k | 2,2M | 421,8k | 92,8k | 213,6k |
| **1800** | 288,4k | 95,5k | 2,21M | 428,6k | 89,2k | 213,9k |
| **1850** | 600,3k | 89,3k | 2,25M | 440,1k | 82,7k | 137k |
| **1900** | 3,86M | 812,8k | 2,2M | 361k | 88,6k | 105,4k |
| **1950** | 8,4M | 1,95M | 2,29M | 527,6k | 180,4k | 234,2k |
| **1970** | 12,81M | 2,79M | 3,41M | 1,1M | 249,5k | 383,2k |
| **1990** | 17,17M | 3,35M | 5,5M | 1,31M | 372,8k | 495,4k |
| **2010** | 22,17M | 4,15M | 12,57M | 1,81M | 465,9k | 597,8k |
| **2025** | 27,79M | 5,1M | 16,03M | 2,08M | 458,1k | 624,8k |

Reconciled secular population trajectories across the six macro-regions
of AUSTRAL from 10000BC to 2025 (excluding Hawai’i and American Samoa).

## Colonial Demographic Collapse and Settler-Colony Divergence (1788-1945)

Between 1788 and the early twentieth century, AUSTRAL underwent one of
the sharpest demographic bifurcations in modern history: catastrophic
Indigenous depopulation from virgin-soil epidemics, frontier violence
and dispossession unfolding alongside rapid European settler growth in
temperate Australia and New Zealand (Figure 3, Panel B).

In Australia, the 1789 smallpox (or varicella-smallpox complex) outbreak
at Port Jackson, subsequent waves across the Murray-Darling basin in the
1820s and 1830s, and pastoral frontier conflict drove continental
population down from 784,3k in 1780 to a nadir of 274,7k by 1820, before
British convict transportation, pastoral expansion and the 1851
Victorian and New South Wales gold rushes inverted the trajectory
entirely
[\[122\]](#ref-thornton1986our)[\[123\]](#ref-hunter2015estimating)[\[158\]](#ref-burke2013archaeology)[\[159\]](#ref-copland2005calculating)[\[160\]](#ref-de_looper2014death).
Australian population surged from 399,0k in 1840 and 600,3k in 1850 to
1,33M in 1860, 2,37M in 1880 and 3,86M on the eve of Federation in 1900
(reaching 3,92M in Chapter 6 by 1901)
[\[161\]](#ref-mcnicoll1996european)[\[162\]](#ref-kippen2016sources)[\[163\]](#ref-finnane2019australia).
Aotearoa New Zealand followed a compressed parallel arc: introduced
respiratory infections, measles and Musket Wars cut Māori numbers from
96,6k in 1780 to 86,3k at the 1840 Treaty of Waitangi (and a Māori nadir
near 42k in the 1896 census), while organised British settlement and
Otago-Westland gold rushes pushed combined New Zealand totals from 89,3k
in 1850 to 312,8k in 1870, 604,0k in 1890 and 812,8k in 1900
[\[25\]](#ref-pool2026peopling)[\[164\]](#ref-pool1973estimates)[\[165\]](#ref-pool2002why)[\[166\]](#ref-telfar_barnard2024rise).

Across tropical Oceania, where settler immigration remained minor
outside New Caledonia and Fiji’s indentured Indo-Fijian plantation
workforce, demographic contraction lasted far longer
[\[5\]](#ref-mcarthur1967island)[\[6\]](#ref-rallu1990populations). In
Polynesia, dysentery, measles, smallpox, tuberculosis, the 1918-1919
influenza pandemic in Western Samoa and Peruvian slave raids on Rapa Nui
and Tokelau slashed reconciled totals by more than half, from 213,9k in
1800 to 137,0k in 1850 and a trough of 104,6k around 1890 (with French
Polynesia, the Marquesas, Cook Islands and Rapa Nui suffering acute
local collapses before twentieth-century recovery)
[\[42\]](#ref-dinapoli2021approximate)[\[167\]](#ref-maude1981slavers)[\[168\]](#ref-tomkins1992influenza)[\[169\]](#ref-rallu1991population)[\[170\]](#ref-rallu2022patterns)[\[171\]](#ref-hooper1973demographic)[\[172\]](#ref-walsh1970population)[\[173\]](#ref-spriggs2017thomas).
Micronesia bottomed out at 82,7k around 1850, down nearly 48% from its
1600AD peak, before Japanese Mandate sugar-and-phosphate migration to
Saipan, Tinian, Palau and Nauru lifted Micronesian numbers to 129,9k in
1930 and 147,6k in 1940, shortly before Second World War combat
devastated the Marianas, Peleliu, Chuuk and Tarawa
[\[67\]](#ref-nanyocho1937annual)[\[174\]](#ref-peattie1988nan)[\[175\]](#ref-hezel1995strangers)[\[176\]](#ref-gorenflo1994evolution)[\[177\]](#ref-gorenflo1996demographic).
Island Melanesia contracted from 440,1k in 1850 to a trough of 353,1k
around 1920 under the combined toll of the 1875 Fijian measles epidemic,
*blackbirding* labour recruitment in Vanuatu and the Solomon Islands,
and colonial land alienation in New Caledonia, even as Indo-Fijian
indenture began reshaping Fiji’s ethnic and spatial demography
[\[178\]](#ref-rivers1922essays)[\[179\]](#ref-lal1983girmitiyas)[\[180\]](#ref-shlomowitz1987mortality)[\[181\]](#ref-shineberg1999people)[\[182\]](#ref-mcarthur1981new)[\[183\]](#ref-bedford1973new).
In New Guinea, coastal contact epidemics and plantation recruitment
nudged totals gently downward from 2,27M in 1880 to 2,14M in 1920, yet
the vast interior Highlands, holding roughly a million cultivators,
remained largely insulated from direct colonial contact until the 1930s
patrols
[\[21\]](#ref-denham2024resonating)[\[96\]](#ref-quinn2024population)[\[184\]](#ref-firth1985german)[\[185\]](#ref-dwyer2020reading)[\[186\]](#ref-minnegal2020reading)[\[187\]](#ref-mathews2008changing).

Taken together, pan-Oceanic population dipped from 3,81M in 1780 to
3,29M in 1820, recovered past its pre-contact level only in the late
1850s (4,36M in 1860), and then climbed rapidly to 7,43M in 1900, 9,49M
in 1920 and 11,74M in 1940, by which date Australia (7,16M) and New
Zealand (1,65M) accounted for 75,0% of the entire macro-region,
reversing their 23,1% pre-contact share in 1780.

## Post-War Transition and Contemporary Redistribution (1945-2025)

Between 1950 and 2025, reconciled AUSTRAL population nearly quadrupled
from 13,59M to 52,09M, driven by two structurally distinct growth
engines: sustained post-war European and Asian immigration into
Australia and New Zealand, and high-fertility public-health transitions
across New Guinea and Island Melanesia (Table 5 and Table 6).

Australia expanded more than threefold from 8,40M in 1950 to 12,81M in
1970, 17,17M in 1990 and 27,79M in 2025, propelled by post-war assisted
migration, the baby boom and subsequent fertility transition, the
post-1973 dismantling of racially selective immigration policies,
Indigenous demographic recovery and twenty-first-century skilled and
student inflows concentrated heavily along the south-eastern coastal arc
from Brisbane to Melbourne plus Perth
[\[24\]](#ref-borrie1994european)[\[188\]](#ref-caldwell1982fertility)[\[189\]](#ref-taylor2011postcolonial)[\[190\]](#ref-hugo2014change)[\[191\]](#ref-bell2015internal)[\[192\]](#ref-mcdonald2017internationa)[\[193\]](#ref-carmichael2019indigenous)[\[194\]](#ref-wilson2020past)[\[195\]](#ref-bernard2024pitfalls)[\[196\]](#ref-hull2007strange).
New Zealand grew from 1,95M in 1950 to 3,35M in 1990 and 5,10M in 2025,
marked by rapid post-war Māori urban migration, substantial Pacific
Islander immigration into Auckland and late-twentieth-century
diversification toward Asian and global migration streams, shifting the
country’s demographic gravity steadily northward toward the
Auckland-Waikato-Bay of Plenty corridor
[\[197\]](#ref-pool1991iwi)[\[198\]](#ref-pool2007new)[\[199\]](#ref-kukutai2011contemporary)[\[200\]](#ref-kukutai2013tracking)[\[201\]](#ref-spoonley2012welcome)[\[202\]](#ref-jackson2019subnational).

Yet the fastest proportional expansion since 1950 occurred in New
Guinea. Antibiotics, malaria control, highway construction across the
Highlands and rapid fertility retention propelled combined Papua New
Guinea and Indonesian Papua totals from 2,29M in 1950 to 3,41M in 1970,
5,50M in 1990, 12,57M in 2010 and 16,03M in 2025 (with Chapter 14
documenting 15,64M across official provincial census baselines and
17,61M at the 2020 peak-enumeration reconciliation before recent
census-base harmonisation)
[\[34\]](#ref-bourke2009food)[\[46\]](#ref-guinea20252024)[\[77\]](#ref-guinea20132011)[\[203\]](#ref-bakker1986mortality)[\[204\]](#ref-tatem2022high).
In western New Guinea, Indonesian *transmigrasi* programmes and resource
extraction around Timika, Sorong, Jayapura and Merauke reshaped coastal
and lowland densities alongside resilient Indigenous highland
populations in Papua Pegunungan and Papua Tengah
[\[47\]](#ref-indonesia2021hasil)[\[205\]](#ref-elmslie2010west)[\[206\]](#ref-pona2012transmigrasi)[\[207\]](#ref-ananta2016statistics).
Consequently, New Guinea’s share of AUSTRAL rebounded from a
twentieth-century low of 16,9% in 1950 to 30,8% by 2025.

Island Melanesia quadrupled from 527,6k in 1950 to 2,08M in 2025, led by
rapid growth in the Solomon Islands and Vanuatu alongside slower,
emigration-moderated growth in Fiji (following post-1987 political
coups) and New Caledonia
[\[26\]](#ref-haberkorn2008pacific)[\[78\]](#ref-statistics20182017)[\[79\]](#ref-sinso2023report)[\[80\]](#ref-vnso2021vanuatu)[\[81\]](#ref-isee2020recensement)[\[208\]](#ref-bedford2010responding).
By contrast, Micronesia and Polynesia experienced a distinctive MIRAB
demographic equilibrium, combining moderate natural increase with heavy
circular and permanent emigration to New Zealand, Australia, the United
States and metropolitan France
[\[209\]](#ref-bertram1985mirab)[\[210\]](#ref-connell2013islands)[\[211\]](#ref-friesen2019beyond)[\[212\]](#ref-fages1974migrations)[\[213\]](#ref-pirie1964geography).
Reconciled Micronesian totals rose from 180,4k in 1950 to 451,2k in 2000
and plateaued around 458,1k in 2025 (as out-migration from the Federated
States of Micronesia, Marshall Islands, Palau and the Northern Marianas
balanced high fertility in Kiribati and growth on Guam)
[\[214\]](#ref-office20212020)[\[215\]](#ref-bureau20222020)[\[216\]](#ref-economicpolicy2022republic)[\[217\]](#ref-statistics2022nauru),
while reconciled Polynesian totals climbed from 234,2k in 1950 to 554,1k
in 2000 and 624,8k in 2025, with resident populations in Niue, the Cook
Islands and Tokelau heavily outnumbered by their diaspora communities in
Auckland and Sydney
[\[218\]](#ref-statistics2022samoa)[\[219\]](#ref-department2022tonga)[\[220\]](#ref-ispf2023recensement)[\[221\]](#ref-mfem2022cook)[\[222\]](#ref-division2018tuvalu)[\[223\]](#ref-niue2023niue)[\[224\]](#ref-office20202019)[\[225\]](#ref-stsee2024recensement).

| Year | Reconciled | 5’ Raster | Inhab./km² | Primary Evidentiary Pillar |
|:---|:---|:---|:---|:---|
| **10000BC** | 236,4k | 241,1k | 0,02 | AustArch/SahulArch radiocarbon, Ivane Valley & Pleistocene Sahul models |
| **6000BC** | 344,7k | 351,4k | 0,04 | Mid-Holocene Australian SPD & Kuk Swamp wetland agricultural onset |
| **1000BC** | 513,1k | 432,8k | 0,05 | Lapita Bismarck-Remote Oceania expansion & Marianas Neolithic dates |
| **1AD** | 2,19M | 2,09M | 0,23 | Highland New Guinea cultivation, Australian regionalism & West Polynesia |
| **1000AD** | 2,97M | 2,77M | 0,31 | Post-Lapita Melanesia, East Polynesian voyaging & early Aotearoa |
| **1500AD** | 3,54M | 3,25M | 0,37 | Classic Maori pa expansion, Pacific chiefdoms & contact precursors |
| **1780** | 3,81M | 3,59M | 0,4 | Pre-contact Oceania crest prior to 1788 Port Jackson landing |
| **1820** | 3,29M | 3,1M | 0,35 | Colonial epidemic trough across Australia, Micronesia & Polynesia |
| **1860** | 4,36M | 4,21M | 0,46 | Australian-NZ gold rushes vs. ongoing Pacific Island depopulation |
| **1900** | 7,43M | 7,29M | 0,78 | Pre-Federation ABS colonial censuses, StatsNZ & tri-colonial NG |
| **1950** | 13,59M | 13,3M | 1,43 | Post-war ABS/StatsNZ censuses, TTPI & colonial Pacific counts |
| **1990** | 28,2M | 27,59M | 2,97 | Full sub-national ADM1 censuses across all 25 Oceanic territories |
| **2025** | 52,09M | 51,32M | 5,48 | Contemporary ABS, StatsNZ, PNG NSO, BPS 6-province Papua & Pacific NSOs |

Comparison of reconciled pan-Oceanic population totals, 5-arcminute
raster sums and mean densities across 9,50M km² from 10000BC to 2025.

## Pan-Oceanic Metropolitan Hierarchy and Zipf Scaling

AUSTRAL’s settlement gazetteer documents one of the sharpest
metropolitan-primacy structures of any world macro-region alongside a
clean pan-Oceanic Zipf scaling law once suburban municipalities are
separated from core agglomerations (Figure 4 and Table 7). Across 23.964
non-suburb localities spanning 25 territories (part of 26.413
chapter-distinct localities led by 13.178 in Australia, 5.025 in Papua
New Guinea, 4.287 in New Zealand, 1.056 in Indonesian Papua, 739 in
Fiji, 312 in Vanuatu, 298 in New Caledonia, 239 in Samoa, 206 in the
Solomon Islands, 193 in French Polynesia, 152 in Tonga, 150 in the
Marshall Islands, 140 in Kiribati, 98 in the Federated States of
Micronesia and 395 across Guam, the Northern Marianas, Cook Islands,
Palau, Tuvalu, Wallis and Futuna, Niue, Rapa Nui, Nauru, Tokelau and
Pitcairn), the upper-tail rank-size distribution ($n = 180$) follows a
tight power law ($\alpha = 0,823$, $R^2 = 0,9601$).

At the apex of the hierarchy sit Oceania’s six million-plus metropolitan
conurbations, all located in temperate and subtropical Australia and
northern New Zealand: Sydney (5,30M), Melbourne (5,06M), Brisbane
(2,57M), Perth (2,19M), Auckland (1,62M) and Adelaide (1,40M). Together,
these six metropolitan systems concentrate 18,14M inhabitants, more than
one-third of the entire 52,09M population of AUSTRAL and over 55% of
combined Australian and New Zealand numbers. Immediately below the
million-plus tier lies a mixed second tier linking Melanesian primate
capitals with secondary Australian and New Zealand coastal and federal
hubs: Port Moresby (756,8k), Gold Coast-Tweed Heads (701,9k),
Christchurch (510,8k), Newcastle-Maitland (510,2k), Canberra-Queanbeyan
(489,2k), Wellington (418,2k), Jayapura (414,9k), Sunshine Coast
(387,5k), Wollongong (306,0k), Sorong (295,8k), Geelong (289,6k) and
Hobart (250,7k).

<img src="figures/04_austral_urban_hierarchy.png" width="100%" style="display: block; margin: auto;" />

Across chapters, Zipf exponents trace the structural shift of Oceanic
urbanism from pre-colonial dispersed village systems to contemporary
primate cities. Pre-colonial chapters exhibit flat rank-size slopes
($\alpha = 0,09$ in Pre-1788 Australia, 0,28 in Pre-European New
Zealand, 0,29 in Pre-Colonial Island Melanesia and Micronesia, 0,32 in
Pre-Colonial New Guinea and 0,61 in Pre-Colonial Polynesia), reflecting
ecological limits on settlement nucleation where chiefdom centres and
seasonal congregations rarely exceeded 2k to 5k persons. Colonial
port-capital foundations inverted those slopes sharply upward to
$\alpha = 1,05$ in Colonial Australia, 1,40 in Colonial New Zealand,
1,03 in Colonial New Guinea and 1,19 in Colonial Micronesia as Sydney,
Melbourne, Auckland, Port Moresby and Koror monopolised maritime trade,
rail heads and administrative functions. In the modern era, polycentric
coastal urban corridors in Australia and secondary highland-coastal
centres in New Guinea moderated chapter slopes to $\alpha = 0,83$ and
0,77 respectively, whereas New Zealand ($\alpha = 0,94$), Modern Island
Melanesia and Micronesia (0,92) and Modern Polynesia (0,96) retained
steeper primate gradients anchored by capital port-towns such as Suva,
Nouméa, Honiara, Port Vila, Papeete, Apia, Nuku’alofa, South Tarawa and
Majuro
[\[40\]](#ref-andrew2019coastal)[\[208\]](#ref-bedford2010responding).

| Rank | Urban Centre | Territory | Scope | Peak Year | Peak Pop. |
|:---|:---|:---|:---|:---|:---|
| **1** | Sydney (Metro) | Australia | Metro | 2020 | 5,3M |
| **2** | Melbourne (Metro) | Australia | Metro | 2020 | 5,06M |
| **3** | Brisbane (Metro) | Australia | Metro | 2021 | 2,57M |
| **4** | Perth (Metro) | Australia | Metro | 2021 | 2,19M |
| **5** | Auckland (Metro) | New Zealand | Metro | 2023 | 1,62M |
| **6** | Auckland | New Zealand | City proper | 2020 | 1,47M |
| **7** | Adelaide (Metro) | Australia | Metro | 2021 | 1,4M |
| **8** | Port Moresby | Papua New Guinea | City proper | 2024 | 756,8k |
| **9** | Gold Coast - Tweed Heads (Metro) | Australia | Metro | 2021 | 701,9k |
| **10** | Christchurch (Metro) | New Zealand | Metro | 2023 | 510,8k |
| **11** | Newcastle - Maitland (Metro) | Australia | Metro | 2021 | 510,2k |
| **12** | Canberra - Queanbeyan (Metro) | Australia | Metro | 2021 | 489,2k |
| **13** | Wellington (Metro) | New Zealand | Metro | 2023 | 418,2k |
| **14** | Jayapura | Indonesia | City proper | 2023 | 414,9k |
| **15** | Sunshine Coast (Metro) | Australia | Metro | 2021 | 387,5k |

Leading reconciled metropolitan agglomerations and primate urban centres
across AUSTRAL (excluding subordinate suburban councils and duplicate
inner-city cores).

# Limitations

Four substantive methodological limitations govern interpretation of
AUSTRAL’s gridded surfaces and tabular trajectories and are documented
for downstream demographic and Earth-system users.

First, pre-colonial population envelopes before 1788 remain constrained
by taphonomic bias, uneven regional survey intensity and calibration
uncertainty between radiocarbon site counts and absolute human
headcounts. While institutional archaeological registries in Western
Australia, Victoria and Aotearoa New Zealand supply tens of thousands of
georeferenced coordinates, coverage across interior Indonesian Papua,
parts of the Papua New Guinea Highlands, northern Melanesia and remote
coral atolls remains orders of magnitude sparser. The non-stationary
Matérn kriging surface prevents sparse-survey zones from collapsing to
zero through its biophysical trend component, yet absolute pre-contact
totals in Australia (784,3k in 1780) and New Guinea (2,20M in 1780)
carry unavoidable $\pm 25\%$ to $\pm 35\%$ scholarly uncertainty bands,
particularly regarding the timing and spatial reach of early smallpox
introductions in late eighteenth-century south-eastern Australia and the
pace of post-1600AD sweet-potato demographic expansion in highland New
Guinea
[\[17\]](#ref-williams2013population)[\[21\]](#ref-denham2024resonating)[\[123\]](#ref-hunter2015estimating).

Second, a known structural discrepancy exists between 5-arcminute
gridded raster sums and reconciled archival census totals across
Micronesia and outer Polynesia (Table 6). Because standard 5-arcminute
equirectangular cells (roughly 85 km² at the equator) under-resolve
narrow coral atolls and micro-islands, Micronesia registers zero active
terrestrial raster cells on the continental land mask despite holding
458,1k inhabitants in 2025, and outer Polynesian atolls sit partially
outside raster coverage (yielding a 769,9k gap between the 52,09M
reconciled total and the 51,32M raster sum in 2025). Conversely, prior
to 700AD, the unmasked 5-arcminute kriging prior allocates minor
background leakage across Aotearoa New Zealand (4,6k to 14,5k) that is
explicitly zeroed in the reconciled macro-series to honour radiocarbon
arrival chronologies
[\[15\]](#ref-burley2012high)[\[16\]](#ref-matisoo_smith2026minding).
Analysts performing planetary carbon-cycle or raster-overlay modelling
should therefore use the gridded stack for continental and large-island
spatial distributions while adopting the reconciled series for exact
pan-Oceanic and archipelagic totals.

Third, colonial-era sub-administrative census coverage before 1950 is
asymmetrical between settler and tropical jurisdictions. Australia (from
1828-1861) and New Zealand (from 1851) supply dense, decennial colonial
and provincial censuses, whereas interior New Guinea, the Solomon
Islands and the New Hebrides (Vanuatu) lack territorial headcounts prior
to the 1966-1971 post-war census round
[\[69\]](#ref-groenewegen1972report)[\[70\]](#ref-mcarthur1968condominium).
Even in contemporary Papua New Guinea, the 2024 national census
reconciliation and post-2011 administrative splits (Hela, Jiwaka and
post-2022 Indonesian Papuan provinces) introduce modest discontinuities
between intercensal projections (visible in the 2020-2025 New Guinea
shift from 17,61M to 16,03M) and enumerated provincial counts
[\[46\]](#ref-guinea20252024).

Fourth, historical boundary transitions between pre-colonial watersheds
and colonial administrative colonies, most notably the 1780-1800 shift
in Australia where Indigenous contact collapse overlaps with the
transition from 11 pre-1788 watershed polygons to the two-colony 1800
New South Wales and New Holland geometry, require careful reading across
chapter seams. Readers investigating sub-regional dynamics during
transitional decades should consult the paired colonial and pre-colonial
chapter monographs directly (Chapters 1 through 11), which tabulate
every underlying archival estimate and regional boundary definition
individually.

# Conclusion

AUSTRAL delivers a unified, bottom-up historical spatial-demographic
synthesis across Australia, New Zealand, New Guinea, Island Melanesia,
Micronesia and Polynesia (excluding Hawai’i and American Samoa) spanning
10000BC to 2025. By integrating 16 chronological and regional
monographs, 310 open-access scholarly studies, 69.018 primary
institutional archaeological records with zero crowd-sourced fallback,
non-stationary Matérn ($\nu = 3/2$) kriging across eight Holocene
horizons, 14 non-anachronistic historical GIS boundary regimes across
all 118 Common Era epochs (mass-conservation error
$\le 4,44 \times 10^{-8}$), and 35.031 chapter settlement trajectories
(25.519 cross-chapter deduplicated entities) disciplined by three-phase
metropolitan reconciliation, AUSTRAL overcomes the chief limitations of
backward-projected sovereign baselines across Oceania.

From 236,4k hunter-gatherers and early highland foragers in 10000BC
through the independent Kuk Swamp agricultural revolution, the Lapita
and Polynesian oceanic expansions, the 3,81M pre-contact crest around
1780, the 3,29M colonial epidemic nadir of 1820 and the
twentieth-century rise to 52,09M inhabitants anchored by a tightly
fitted Zipf urban hierarchy ($\alpha = 0,823$, $R^2 = 0,9601$), the
reconstruction captures the ecological and historical diversity of the
Pacific world. Pixel-exact seam exclusions against Southeast Asia,
Hawai’i and the Pacific rim prepare all AUSTRAL rasters, settlement
gazetteers and macro-series for direct planetary compositing.

# Appendix

All 16 constituent chapters of AUSTRAL are organised into three
chronological series: Pre-Colonial Oceania (Chapters 1 to 5: Pre-1788
Aboriginal Australia and Tasmania; Pre-Colonial New Guinea and Bismarck
Archipelago; Pre-Colonial Island Melanesia and Micronesia; Pre-Colonial
Polynesia; and Pre-European New Zealand), Colonial Oceania (Chapters 6
to 11: Colonial Australia from First Fleet to Federation; Colonial New
Zealand; Colonial New Guinea; Colonial Island Melanesia; Colonial
Micronesia; and Colonial Polynesia), and Modern Oceania (Chapters 12 to
16: Commonwealth of Australia after 1901; New Zealand after 1907; Papua
New Guinea and Indonesian Papua; Modern Island Melanesia and Micronesia;
and Polynesia in the Modern Era). Each chapter module contains a
literature review monograph, an evidence-only settlement gazetteer
report, machine-readable settlement trajectories, a 4320x2160 areal
mask, a matched vector partition, a source saturation ledger, visual
inspection manifests and an archival library of 18 to 20 open-access
scholarly PDFs. Machine-readable root diagnostics, pan-Oceanic Zipf
tables, eight-horizon Matérn variogram parameters and reconciled
macro-series are archived alongside this synthesis in the shared summary
registry.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“Anthropogenic Land Use Estimates for the Holocene – HYDE 3.2.” *Earth
System Science Data*, vol. 9, no. 2, 2017, pp. 927-53,
<https://doi.org/10.5194/essd-9-927-2017>.</span>

</div>

<div id="ref-Kaplan2011" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">Kaplan, Jed O., et al. “Holocene
Carbon Emissions as a Result of Anthropogenic Land Cover Change.” *The
Holocene*, vol. 21, no. 5, 2011, pp. 775-91,
<https://doi.org/10.1177/0959683610386983>.</span>

</div>

<div id="ref-McEvedyJones1978" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">McEvedy, Colin, and Richard Jones.
*Atlas of World Population History*. Penguin Books, 1978,
<https://archive.org/details/atlasofworldpopu0000mcev>.</span>

</div>

<div id="ref-kirch2017road" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">Kirch, Patrick Vinton. *On the
Road of the Winds: An Archaeological History of the Pacific Islands
Before European Contact*. University of California Press, 2017,
<https://doi.org/10.1525/9780520968899>.</span>

</div>

<div id="ref-mcarthur1967island" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">McArthur, Norma. *Island
Populations of the Pacific*. Australian National University Press, 1967,
<https://doi.org/10.2307/2799330>.</span>

</div>

<div id="ref-rallu1990populations" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Rallu, Jean-Louis. *Les
Populations Oceaniennes Aux XIXe Et XXe Siecles*. Institut National
d’Etudes Demographiques (INED) / Presses Universitaires de France, 1990,
<https://www.ined.fr/>.</span>

</div>

<div id="ref-PaciorekSchervish2006" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Paciorek, Christopher J., and Mark
J. Schervish. “Spatial Modelling Using a New Class of Nonstationary
Covariance Functions.” *Environmetrics*, vol. 17, no. 5, 2006, pp.
483-506, <https://doi.org/10.1002/env.785>.</span>

</div>

<div id="ref-denham2003origins" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">Denham, T. P., et al. “Origins of
Agriculture at Kuk Swamp in the Highlands of New Guinea.” *Science*,
vol. 301, no. 5630, American Association for the Advancement of Science
(AAAS), 2003, pp. 189-93,
<https://doi.org/10.1126/science.1085255>.</span>

</div>

<div id="ref-sheppard2011lapita" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Sheppard, Peter J. “Lapita
Colonization Across the Near/Remote Oceania Boundary.” *Current
Anthropology*, vol. 52, no. 6, University of Chicago Press, 2011, pp.
799-840, <https://doi.org/10.1086/662201>.</span>

</div>

<div id="ref-shaw2020emergence" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">Shaw, Ben, et al. “Emergence of a
Neolithic in Highland New Guinea by 5000 to 4000 Years Ago.” *Science
Advances*, vol. 6, no. 13, American Association for the Advancement of
Science (AAAS), 2020, p. eaay4573,
<https://doi.org/10.1126/sciadv.aay4573>.</span>

</div>

<div id="ref-wilmshurst2011high" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">Wilmshurst, Janet M., et al.
“High-Precision Radiocarbon Dating Shows Recent and Rapid Initial Human
Colonization of East Polynesia.” *Proceedings of the National Academy of
Sciences*, vol. 108, no. 5, National Academy of Sciences, 2011, pp.
1815-20, <https://doi.org/10.1073/pnas.1015876108>.</span>

</div>

<div id="ref-walter2017mass" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Walter, Richard, et al. “Mass
Migration and the Polynesian Settlement of New Zealand.” *Journal of
World Prehistory*, vol. 30, no. 4, Springer Science; Business Media LLC,
2017, pp. 351-76, <https://doi.org/10.1007/s10963-017-9110-y>.</span>

</div>

<div id="ref-clarkson2017human" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">Clarkson, Chris, et al. “Human
Occupation of Northern Australia by 65,000 Years Ago.” *Nature*, vol.
547, no. 7663, Springer Science; Business Media LLC, 2017, pp. 306-10,
<https://doi.org/10.1038/nature22968>.</span>

</div>

<div id="ref-bradshaw2021stochastic" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Bradshaw, Corey J. A., et al.
“Stochastic Models Support Rapid Peopling of Late Pleistocene Sahul.”
*Nature Communications*, vol. 12, no. 1, Springer Science; Business
Media LLC, 2021, <https://doi.org/10.1038/s41467-021-21551-3>.</span>

</div>

<div id="ref-burley2012high" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Burley, David, et al. “High
Precision u/Th Dating of First Polynesian Settlement.” *PLoS ONE*, vol.
7, no. 11, Public Library of Science (PLoS), 2012, p. e48769,
<https://doi.org/10.1371/journal.pone.0048769>.</span>

</div>

<div id="ref-matisoo_smith2026minding" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Matisoo-Smith, Lisa, et al.
“Minding the Gaps : 15 More Years of Rethinking Polynesian Origins.”
*Journal of Pacific Archaeology*, New Zealand Archaeological
Association, 2026, <https://doi.org/10.70460/jpa.v16i2.396>.</span>

</div>

<div id="ref-williams2013population" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline">Williams, Alan N. “A New
Population Curve for Prehistoric Australia.” *Proceedings of the Royal
Society B: Biological Sciences*, vol. 280, no. 1761, The Royal Society,
2013, p. 20130486, <https://doi.org/10.1098/rspb.2013.0486>.</span>

</div>

<div id="ref-williams2015holocene" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Williams, Alan N., et al.
“Holocene Demographic Changes and the Emergence of Complex Societies in
Prehistoric Australia.” *PLOS ONE*, vol. 10, no. 6, Public Library of
Science (PLoS), 2015, p. e0128661,
<https://doi.org/10.1371/journal.pone.0128661>.</span>

</div>

<div id="ref-mulvaney2020prehistory" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Mulvaney, John, and Johan
Kamminga. *Prehistory of Australia*. Routledge, 2020,
<https://doi.org/10.4324/9781003136941>.</span>

</div>

<div id="ref-bergstrom2017neolithic" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Bergström, Anders, et al. “A
Neolithic Expansion, but Strong Genetic Structure, in the Independent
History of New Guinea.” *Science*, vol. 357, no. 6356, American
Association for the Advancement of Science (AAAS), 2017, pp. 1160-63,
<https://doi.org/10.1126/science.aan3842>.</span>

</div>

<div id="ref-denham2024resonating" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Denham, Tim, and John Muke.
“Resonating Between Past and Present: Long-Term History for the Island
of New Guinea.” *Annual Review of Anthropology*,
openresearch-repository.anu.edu.au, 2024,
<https://openresearch-repository.anu.edu.au/handle/1885/733751076>.</span>

</div>

<div id="ref-carson2014first" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Carson, Mike T. *First Settlement
of Remote Oceania*. Springer International Publishing, 2014,
<https://doi.org/10.1007/978-3-319-01047-2>.</span>

</div>

<div id="ref-liu2022ancient" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Liu, Yue-Chen, et al. “Ancient DNA
Reveals Five Streams of Migration into Micronesia and Matrilocality in
Early Pacific Seafarers.” *Science*, vol. 377, no. 6601, American
Association for the Advancement of Science (AAAS), 2022, pp. 72-79,
<https://doi.org/10.1126/science.abm6536>.</span>

</div>

<div id="ref-borrie1994european" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Borrie, W. D. *The European
Peopling of Australasia: A Demographic History, 1788-1988*. Demography
Program, Research School of Social Sciences, Australian National
University, 1994, <https://openresearch-repository.anu.edu.au/>.</span>

</div>

<div id="ref-pool2026peopling" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">Pool, Ian, and Janet E. Sceats.
*The Peopling and Development of Aotearoa New Zealand: A Demographic
History, 1769-2020*. Portal Peopling, 2026,
<https://doi.org/10.15663/ienft.74995>.</span>

</div>

<div id="ref-haberkorn2008pacific" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Haberkorn, Gerald. “Pacific
Islands Population and Development: Facts, Fictions and Follies.” *New
Zealand Population Review*, vol. 33/34, 2008, pp. 95-127,
<https://population.org.nz/publications/nz-population-review/>.</span>

</div>

<div id="ref-tobler2017aboriginal" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Tobler, Ray, et al. “Aboriginal
Mitogenomes Reveal 50,000 Years of Regionalism in Australia.” *Nature*,
vol. 544, no. 7649, Springer Science; Business Media LLC, 2017, pp.
180-84, <https://doi.org/10.1038/nature21416>.</span>

</div>

<div id="ref-crabtree2021landscape" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Crabtree, Stefani A., et al.
“Landscape Rules Predict Optimal Superhighways for the First Peopling of
Sahul.” *Nature Human Behaviour*, vol. 5, no. 10, Springer Science;
Business Media LLC, 2021, pp. 1303-13,
<https://doi.org/10.1038/s41562-021-01106-8>.</span>

</div>

<div id="ref-salles2024physiography" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Salles, Tristan, et al.
“Physiography, Foraging Mobility, and the First Peopling of Sahul.”
*Nature Communications*, vol. 15, no. 1, 2024, p. 3430,
<https://doi.org/10.1038/s41467-024-47662-1>.</span>

</div>

<div id="ref-barker2023holocene" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Barker, Bryce, et al. “A Holocene
Sequence from Walufeni Cave, Southern Highlands Province, and Its
Implications for the Settlement of the Great Papuan Plateau, Papua New
Guinea.” Taylor & Francis, 2023,
<https://doi.org/10.1080/03122417.2023.2175960>.</span>

</div>

<div id="ref-roberts2017persistent" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Roberts, Patrick, et al.
“Persistent Tropical Foraging in the Highlands of Terminal
Pleistocene/Holocene New Guinea.” *Nature Ecology & Evolution*, vol. 1,
no. 3, Springer Science; Business Media LLC, 2017,
<https://doi.org/10.1038/s41559-016-0044>.</span>

</div>

<div id="ref-gonzalez_buenfil2024genetic" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">González-Buenfil, Ram, et al.
“Genetic Signatures of Positive Selection in Human Populations Adapted
to High Altitude in Papua New Guinea.” *Genome Biology and Evolution*,
vol. 16, no. 8, 2024, p. evae161,
<https://doi.org/10.1093/gbe/evae161>.</span>

</div>

<div id="ref-denham2026clarifying" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Denham, Tim. “Clarifying
Ambiguity: A Reassessment of the Multi-Disciplinary Evidence for a
10,000 Year-Old Palaeosurface at Kuk Swamp, Highlands of Papua New
Guinea.” *Frontiers in Environmental Archaeology*, vol. 5, Frontiers
Media SA, 2026, <https://doi.org/10.3389/fearc.2026.1818722>.</span>

</div>

<div id="ref-bourke2009food" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Bourke, R. Michael, and Tracy
Harwood. *Food and Agriculture in Papua New Guinea (Chapter 1:
Population and Land Use)*. ANU E Press, Canberra, 2009,
<https://press.anu.edu.au/publications/food-and-agriculture-papua-new-guinea>.</span>

</div>

<div id="ref-florin2020first" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Florin, SA, et al. “The First
Australian Plant Foods at Madjedbebe, 65,000–53,000 Years Ago.” Springer
Science; Business Media LLC, 2020,
<https://doi.org/10.1038/s41467-020-14723-0>.</span>

</div>

<div id="ref-norman2022human" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Norman, Kasih, et al. “Human
Occupation of the Kimberley Coast of Northwest Australia 50,000 Years
Ago.” Elsevier, 2022,
<https://doi.org/10.1016/j.quascirev.2022.107577>.</span>

</div>

<div id="ref-rainbird2004archaeology" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Rainbird, Paul. *The Archaeology
of Micronesia*. Cambridge University Press, 2004,
<https://doi.org/10.1017/cbo9780511616952>.</span>

</div>

<div id="ref-field2026prey" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Field, Julie. “Prey Ranking and
Targeting in the Early Colonization of Pacific Islands:: A Fijian Case
Study.” *Journal of Pacific Archaeology*, New Zealand Archaeological
Association, 2026, <https://doi.org/10.70460/jpa.v16i2.402>.</span>

</div>

<div id="ref-sear2026how" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">Sear, David, et al. “How Did
Changing Climate in the Tropical South Pacific Contribute to the
Eastward Migration and Settlement of Polynesia?” *Journal of Pacific
Archaeology*, New Zealand Archaeological Association, 2026,
<https://doi.org/10.70460/jpa.v16i2.399>.</span>

</div>

<div id="ref-andrew2019coastal" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Andrew, Neil L, et al. “Coastal
Proximity of Populations in 22 Pacific Island Countries and
Territories.” *PLoS ONE*, vol. 14, no. 9, Public Library of Science
(PLoS), 2019, p. e0223249,
<https://doi.org/10.1371/journal.pone.0223249>.</span>

</div>

<div id="ref-wilmshurst2008dating" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Wilmshurst, Janet M., et al.
“Dating the Late Prehistoric Dispersal of Polynesians to New Zealand
Using the Commensal Pacific Rat.” *Proceedings of the National Academy
of Sciences*, vol. 105, no. 22, National Academy of Sciences, 2008, pp.
7676-80, <https://doi.org/10.1073/pnas.0801507105>.</span>

</div>

<div id="ref-dinapoli2021approximate" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">DiNapoli, Robert J., et al.
“Approximate Bayesian Computation of Radiocarbon and Paleoenvironmental
Record Shows Population Resilience on Rapa Nui (Easter Island).” *Nature
Communications*, vol. 12, no. 1, Springer Science; Business Media LLC,
2021, <https://doi.org/10.1038/s41467-021-24252-z>.</span>

</div>

<div id="ref-statistics20222021" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline">Statistics, Australian Bureau of.
*2021 Census of Population and Housing: Australia General Community
Profile*. Australian Bureau of Statistics, Canberra, 2022,
<https://www.abs.gov.au/census>.</span>

</div>

<div id="ref-statistics2019australian" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Statistics, Australian Bureau of.
*Australian Historical Population Statistics, 2016 (Catalogue No.
3105.0.65.001)*. Australian Bureau of Statistics, Canberra, 2019,
<https://www.abs.gov.au/statistics/people/population/historical-population>.</span>

</div>

<div id="ref-aotearoa20242023" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Aotearoa), Statistics New Zealand
(Tatauranga. *2023 Census Population Counts (by Ethnic Group, Age, and
Maori Descent) and Regional Summaries*. Stats NZ, Wellington, 2024,
<https://www.stats.govt.nz/2023-census/>.</span>

</div>

<div id="ref-guinea20252024" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Papua New Guinea, National
Statistical Office of. *2024 National Population Census of Papua New
Guinea: Provincial Final Figures*. National Statistical Office, Port
Moresby, 2025, <https://www.nso.gov.pg/category/census2024/>.</span>

</div>

<div id="ref-indonesia2021hasil" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">Indonesia), Badan Pusat Statistik
(BPS-Statistics. *Hasil Sensus Penduduk 2020 Provinsi Papua Dan Provinsi
Papua Barat (2020 Population Census Results)*. Badan Pusat Statistik,
Jakarta, 2021, <https://www.bps.go.id/>.</span>

</div>

<div id="ref-hocknull2020extinction" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Hocknull, Scott A., et al.
“Extinction of Eastern Sahul Megafauna Coincides with Sustained
Environmental Deterioration.” *Nature Communications*, vol. 11, no. 1,
Springer Science; Business Media LLC, 2020,
<https://doi.org/10.1038/s41467-020-15785-w>.</span>

</div>

<div id="ref-bradshaw2023directionall" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Bradshaw, Corey J. A., et al.
“Directionally Supervised Cellular Automaton for the Initial Peopling of
Sahul.” *Quaternary Science Reviews*, vol. 303, Elsevier BV, 2023, p.
107971, <https://doi.org/10.1016/j.quascirev.2023.107971>.</span>

</div>

<div id="ref-higham1999dating" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Higham, Thomas, et al. “Dating the
First New Zealanders: The Chronology of Wairau Bar.” *Antiquity*, vol.
73, no. 280, Cambridge University Press (CUP), 1999, pp. 420-27,
<https://doi.org/10.1017/s0003598x00088360>.</span>

</div>

<div id="ref-ladefoged2019social" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline">Ladefoged, Thegn N., et al.
“Social Network Analysis of Obsidian Artefacts and Māori Interaction in
Northern Aotearoa New Zealand.” *PLOS ONE*, Public Library of Science
(PLoS), 2019, <https://doi.org/10.1371/journal.pone.0212941>.</span>

</div>

<div id="ref-groube1986huon" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">Groube, Les, et al. “A 40,000
Year-Old Human Occupation Site at Huon Peninsula, Papua New Guinea.”
*Nature*, vol. 324, no. 6096, Springer Science; Business Media LLC,
1986, pp. 453-55, <https://doi.org/10.1038/324453a0>.</span>

</div>

<div id="ref-summerhayes2010human" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Summerhayes, Glenn R., et al.
“Human Adaptation and Plant Use in Highland New Guinea 49,000 to 44,000
Years Ago.” *Science*, vol. 330, no. 6000, American Association for the
Advancement of Science (AAAS), 2010, pp. 78-81,
<https://doi.org/10.1126/science.1193130>.</span>

</div>

<div id="ref-sand1997chronology" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Sand, Christophe. “The Chronology
of Lapita Ware in New Caledonia.” *Antiquity*, vol. 71, no. 273,
Cambridge University Press (CUP), 1997, pp. 539-47,
<https://doi.org/10.1017/s0003598x00085318>.</span>

</div>

<div id="ref-clark2001pattern" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Clark, Geoffrey, and Atholl
Anderson. “The Pattern of Lapita Settlement in Fiji.” *Archaeology in
Oceania*, vol. 36, no. 2, Wiley, 2001, pp. 77-88,
<https://doi.org/10.1002/j.1834-4453.2001.tb00480.x>.</span>

</div>

<div id="ref-bedford2006teouma" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Bedford, Stuart, et al. “The
Teouma Lapita Site and the Early Human Settlement of the Pacific
Islands.” *Antiquity*, vol. 80, no. 310, Cambridge University Press
(CUP), 2006, pp. 812-28,
<https://doi.org/10.1017/s0003598x00094448>.</span>

</div>

<div id="ref-burley2001origin" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Burley, David V., and William R.
Dickinson. “Origin and Significance of a Founding Settlement in
Polynesia.” *Proceedings of the National Academy of Sciences*, vol. 98,
no. 20, National Academy of Sciences, 2001, pp. 11829-31,
<https://doi.org/10.1073/pnas.181335398>.</span>

</div>

<div id="ref-liston2009cultural" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">Liston, Jolie. “Cultural
Chronology of Earthworks in Palau, Western Micronesia.” *Archaeology in
Oceania*, vol. 44, no. 2, Wiley, 2009, pp. 56-73,
<https://doi.org/10.1002/j.1834-4453.2009.tb00047.x>.</span>

</div>

<div id="ref-mccoy2016nanmadol" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">McCoy, Mark D., et al. “Earliest
Direct Evidence of Monument Building at the Archaeological Site of Nan
Madol (Pohnpei, Micronesia) Identified Using 230Th/u Coral Dating and
Geochemical Sourcing of Megalithic Architectural Stone.” *Quaternary
Research*, vol. 86, no. 3, Cambridge University Press (CUP), 2016, pp.
295-303, <https://doi.org/10.1016/j.yqres.2016.08.002>.</span>

</div>

<div id="ref-lipson2018population" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Lipson, Mark, et al. “Population
Turnover in Remote Oceania Shortly After Initial Settlement.” *Current
Biology*, vol. 28, no. 7, Elsevier BV, 2018, pp. 1157-1165.e7,
<https://doi.org/10.1016/j.cub.2018.02.051>.</span>

</div>

<div id="ref-lipo2025megalithic" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Lipo, Carl Philipp, et al.
“Megalithic Statue (Moai) Production on Rapa Nui (Easter Island,
Chile).” *PLOS One*, Public Library of Science (PLoS), 2025,
<https://doi.org/10.1371/journal.pone.0336251>.</span>

</div>

<div id="ref-leach2005gardens" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Leach, Helen. “Gardens Without
Weeds? Pre-European Maori Gardens and Inadvertent Introductions.” *New
Zealand Journal of Botany*, vol. 43, no. 1, Taylor & Francis, 2005, pp.
271-84, <https://doi.org/10.1080/0028825x.2005.9512954>.</span>

</div>

<div id="ref-kahn2026morphologica" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Kahn, Jennifer G. “Morphological
Variability and Temporal Patterning in Rurutuan Domestic Architecture:
Rectangular and Oval-Ended Stone Structures of the Austral Islands.”
*Journal of Pacific Archaeology*, New Zealand Archaeological
Association, 2026, <https://doi.org/10.70460/jpa.v16i2.397>.</span>

</div>

<div id="ref-kippen2004sources" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Kippen, Rebecca, and David Lucas.
“Sources for Australian Historical Demography.”
openresearch-repository.anu.edu.au, 2004,
<https://openresearch-repository.anu.edu.au/handle/1885/42026>.</span>

</div>

<div id="ref-nsw1902nsw" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline">(NSW), Government Statistician,
and Australian Bureau of Statistics. *NSW Census 1901, Bulletin a -
Comparative Statement of the Habitations in the Six States of Australia
and New Zealand*. Government Printer, 1902,
<https://archive.org/details/nsw-census-1901-bulletin-no.-a>.</span>

</div>

<div id="ref-census1934cbcs" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Census, Commonwealth Bureau of, et
al. *CBCS Census 1933, Press Notice - Summary for the Territory of
Papua*. Government Printer, 1934,
<https://archive.org/details/cbcs-census-1933-press-notice-summary-for-the-territory-of-papua>.</span>

</div>

<div id="ref-nanyocho1937annual" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">(Nan’yo-cho), South Seas Bureau.
*Annual Report to the League of Nations on the Administration of the
South Sea Islands Under Japanese Mandate (1935 Census Summary)*.
Japanese Government, Tokyo, 1937, <https://archive.org/>.</span>

</div>

<div id="ref-zwart1968report" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Zwart, F. H. A. G. *Report on the
Census of the Population of Fiji, 1966*. Legislative Council of Fiji,
Council Paper No. 9 of 1968, 1968,
<https://www.statsfiji.gov.fj/>.</span>

</div>

<div id="ref-groenewegen1972report" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Groenewegen, Ko. *Report on the
Census of the Population of the British Solomon Islands Protectorate
1970*. Western Pacific High Commission / South Pacific Commission, 1972,
<https://www.statistics.gov.sb/>.</span>

</div>

<div id="ref-mcarthur1968condominium" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">McArthur, Norma, and J. F. Yaxley.
*Condominium of the New Hebrides: A Report on the First Census of the
Population, 1967*. New South Wales Government Printer, 1968,
<https://vnso.gov.vu/>.</span>

</div>

<div id="ref-mcarthur1964report" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">McArthur, Norma, and J. B. McCaig.
*A Report on the Results of the Census of the Population of the Gilbert
and Ellice Islands Colony, 1963*. Government Press, Suva, 1964,
<https://nso.gov.ki/>.</span>

</div>

<div id="ref-jupp1958territory" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Jupp, Kathleen M. *Territory of
Western Samoa: Report on the Population Census, 1956*. Government
Printer, Wellington, 1958, <https://www.sbs.gov.ws/>.</span>

</div>

<div id="ref-census1917census" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Census, Commonwealth Bureau of,
and Statistics. *Census of the Commonwealth of Australia, 3rd April
1911: Statistician’s Report*. Government Printer, Melbourne, 1917,
<https://www.abs.gov.au/ausstats/abs@.nsf/mf/2112.0>.</span>

</div>

<div id="ref-statistics1962population" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Statistics, New Zealand Department
of. *Population Census 1961, Volume 1: Increase and Location of
Population*. Government Printer, Wellington, 1962,
<https://www.stats.govt.nz/>.</span>

</div>

<div id="ref-census19631960" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Census, United States Bureau of
the. *1960 Census of Population, Volume 1, Parts 54-57: Outlying Areas
(Guam, Trust Territory of the Pacific Islands)*. U.S. Government
Printing Office, 1963,
<https://www2.census.gov/library/publications/decennial/1960/population-volume-1/32111904v1p54-57ch1.pdf>.</span>

</div>

<div id="ref-census19731970" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Census, United States Bureau of
the. *1970 Census of Population, Volume 1, Parts 54-58: Guam and Trust
Territory of the Pacific Islands (General Population Characteristics)*.
U.S. Government Printing Office, 1973,
<https://www2.census.gov/library/publications/decennial/1970/population-volume-1/00496492v1p54-58ch1.pdf>.</span>

</div>

<div id="ref-guinea20132011" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Papua New Guinea, National
Statistical Office of. *2011 National Population and Housing Census of
Papua New Guinea: Final Figures*. National Statistical Office, Port
Moresby, 2013, <https://www.nso.gov.pg/>.</span>

</div>

<div id="ref-statistics20182017" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Statistics, Fiji Bureau of. *2017
Fiji Population and Housing Census: Administration Report and General
Tables*. Fiji Bureau of Statistics, Suva, 2018,
<https://www.statsfiji.gov.fj/>.</span>

</div>

<div id="ref-sinso2023report" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">(SINSO), Solomon Islands National
Statistics Office. *Report on 2019 Population and Housing Census:
National Report (Volume 1)*. Solomon Islands National Statistics Office,
Honiara, 2023, <https://www.statistics.gov.sb/>.</span>

</div>

<div id="ref-vnso2021vanuatu" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">(VNSO), Vanuatu National
Statistics Office. *Vanuatu 2020 National Population and Housing Census:
Basic Tables Report*. Vanuatu National Statistics Office, Port Vila,
2021, <https://vnso.gov.vu/>.</span>

</div>

<div id="ref-isee2020recensement" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Statistique et des Etudes
Economiques (ISEE), Institut de la. *Recensement de La Population En
Nouvelle-Caledonie En 2019: Synthese Et Donnees Communales*. ISEE /
INSEE, Noumea, 2020,
<https://www.isee.nc/population/recensement>.</span>

</div>

<div id="ref-bird2019early" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Bird, Michael I, et al. “Early
Human Settlement of Sahul Was Not an Accident.” *Scientific Reports*,
vol. 9, no. 1, 2019, p. 8220,
<https://doi.org/10.1038/s41598-019-42946-9>.</span>

</div>

<div id="ref-shipton2024abrupt" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Shipton, Ceri, et al. “Abrupt
Onset of Intensive Human Occupation 44,000 Years Ago on the Threshold of
Sahul.” *Nature Communications*, vol. 15, no. 1, 2024, p. 4193,
<https://doi.org/10.1038/s41467-024-48395-x>.</span>

</div>

<div id="ref-gandini2025genomic" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Gandini, Francesca, et al.
“Genomic Evidence Supports the "Long Chronology" for the Peopling of
Sahul.” *Science Advances*, vol. 11, no. 48, 2025, p. eady9493,
<https://doi.org/10.1126/sciadv.ady9493>.</span>

</div>

<div id="ref-allen1989human" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Allen, Jim, et al. “Human
Pleistocene Adaptations in the Tropical Island Pacific: Recent Evidence
from New Ireland, a Greater Australian Outlier.” *Antiquity*, vol. 63,
no. 240, Cambridge University Press (CUP), 1989, pp. 548-61,
<https://doi.org/10.1017/s0003598x00076547>.</span>

</div>

<div id="ref-leavesley2002buang" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Leavesley, M. G., et al. “Buang
Merabak: Early Evidence for Human Occupation in the Bismarck
Archipelago, Papua New Guinea.” *Australian Archaeology*, vol. 54, no.
1, Informa UK Limited, 2002, pp. 55-57,
<https://doi.org/10.1080/03122417.2002.11682070>.</span>

</div>

<div id="ref-wickler1988pleistocene" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">Wickler, Stephen, and Matthew
Spriggs. “Pleistocene Human Occupation of the Solomon Islands,
Melanesia.” *Antiquity*, vol. 62, no. 237, Cambridge University Press
(CUP), 1988, pp. 703-06,
<https://doi.org/10.1017/s0003598x00075104>.</span>

</div>

<div id="ref-malaspinas2016genomic" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Malaspinas, Anna-Sapfo, et al. “A
Genomic History of Aboriginal Australia.” *Nature*, vol. 538, no. 7624,
Springer Science; Business Media LLC, 2016, pp. 207-14,
<https://doi.org/10.1038/nature18299>.</span>

</div>

<div id="ref-florin2021pandanus" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Florin, S Anna, et al. “Pandanus
Nutshell Generates a Palaeoprecipitation Record for Human Occupation at
Madjedbebe, Northern Australia.” Springer Science; Business Media LLC,
2021, <https://doi.org/10.1038/s41559-020-01379-8>.</span>

</div>

<div id="ref-david2024archaeologic" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">David, B, et al. “Archaeological
Evidence of an Ethnographically Documented Australian Aboriginal Ritual
Dated to the Last Ice Age.” Springer Science; Business Media LLC, 2024,
<https://doi.org/10.1038/s41562-024-01912-w>.</span>

</div>

<div id="ref-fairbairn2006pleistocene" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Fairbairn, Andrew S., et al.
“Pleistocene Occupation of New Guinea’s Highland and Subalpine
Environments.” *World Archaeology*, vol. 38, no. 3, Informa UK Limited,
2006, pp. 371-86, <https://doi.org/10.1080/00438240600813293>.</span>

</div>

<div id="ref-denham2011early" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Denham, Tim. “Early Agriculture
and Plant Domestication in New Guinea and Island Southeast Asia.”
*Current Anthropology*, vol. 52, no. S4, University of Chicago Press,
2011, pp. S379-95, <https://doi.org/10.1086/658682>.</span>

</div>

<div id="ref-haberle2007prehistoric" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">Haberle, Simon G. “Prehistoric
Human Impact on Rainforest Biodiversity in Highland New Guinea.”
*Philosophical Transactions of the Royal Society B: Biological
Sciences*, vol. 362, no. 1478, The Royal Society, 2007, pp. 219-28,
<https://doi.org/10.1098/rstb.2006.1981>.</span>

</div>

<div id="ref-anonymous2017ten" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Anonymous. *Ten Thousand Years of
Cultivation at Kuk Swamp in the Highlands of Papua New Guinea*. ANU
Press, 2017, <https://doi.org/10.22459/ta46.07.2017>.</span>

</div>

<div id="ref-horrocks2025palaeoecolog" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Horrocks, Mark, et al.
“Palaeoecological Studies at Four Archaeological Sites in the New Guinea
Highlands Document Local Vegetation Histories and Plant Use from c.
18,000 Cal BP to the Recent Past.” *Journal of Pacific Archaeology*, New
Zealand Archaeological Association, 2025,
<https://doi.org/10.70460/jpa.v15i1.370>.</span>

</div>

<div id="ref-quinn2024population" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Quinn, Liam, et al. “Population
Structure and Migration in the Eastern Highlands of Papua New Guinea, a
Region Impacted by the Kuru Epidemic.” *American Journal of Human
Genetics*, vol. 111, no. 4, 2024, pp. 668-79,
<https://doi.org/10.1016/j.ajhg.2024.02.011>.</span>

</div>

<div id="ref-shipton2026fluctuating" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Shipton, Ceri, et al. “Fluctuating
Local Mobility from the End of the Pleistocene to the End of the
Holocene on the North Coast of New Guinea.” *Journal of Pacific
Archaeology*, New Zealand Archaeological Association, 2026,
<https://doi.org/10.70460/jpa.v16i1.392>.</span>

</div>

<div id="ref-gray2009language" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Gray, R. D., et al. “Language
Phylogenies Reveal Expansion Pulses and Pauses in Pacific Settlement.”
*Science*, vol. 323, no. 5913, American Association for the Advancement
of Science (AAAS), 2009, pp. 479-83,
<https://doi.org/10.1126/science.1166858>.</span>

</div>

<div id="ref-spriggs2011archaeology" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Spriggs, Matthew. “Archaeology and
the Austronesian Expansion: Where Are We Now?” *Antiquity*, vol. 85, no.
328, Cambridge University Press (CUP), 2011, pp. 510-28,
<https://doi.org/10.1017/s0003598x00067910>.</span>

</div>

<div id="ref-clark2009radiocarbon" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Clark, Geoffrey, et al. “New
Radiocarbon Dates from the Bapot-1 Site in Saipan and Neolithic
Dispersal by Stratified Diffusion.” *Journal of Pacific Archaeology*,
New Zealand Archaeological Association, 2009,
<https://doi.org/10.70460/jpa.v1i1.7>.</span>

</div>

<div id="ref-hung2011first" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">Hung, Hsiao-chun, et al. “The
First Settlement of Remote Oceania: The Philippines to the Marianas.”
*Antiquity*, vol. 85, no. 329, Cambridge University Press (CUP), 2011,
pp. 909-26, <https://doi.org/10.1017/s0003598x00068393>.</span>

</div>

<div id="ref-fitzpatrick2003early" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Fitzpatrick, Scott M. “Early Human
Burials in the Western Pacific: Evidence for c.3000 Year Old Occupation
on Palau.” *Antiquity*, vol. 77, no. 298, Cambridge University Press
(CUP), 2003, pp. 719-31,
<https://doi.org/10.1017/s0003598x00061664>.</span>

</div>

<div id="ref-pugach2020ancient" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline">Pugach, Irina, et al. “Ancient DNA
from Guam and the Peopling of the Pacific.” openRxiv, 2020,
<https://doi.org/10.1101/2020.10.14.339135>.</span>

</div>

<div id="ref-torrence2004pleistocene" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">Torrence, Robin, et al.
“Pleistocene Colonisation of the Bismarck Archipelago: New Evidence from
West New Britain.” *Archaeology in Oceania*, vol. 39, no. 3, Wiley,
2004, pp. 101-30,
<https://doi.org/10.1002/j.1834-4453.2004.tb00568.x>.</span>

</div>

<div id="ref-summerhayes2009tamuarawai" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Summerhayes, Glenn, et al.
“Tamuarawai (EQS): An Early Lapita Site on Emirau, New Ireland, PNG.”
*Journal of Pacific Archaeology*, New Zealand Archaeological
Association, 2009, <https://doi.org/10.70460/jpa.v1i1.10>.</span>

</div>

<div id="ref-david2011lapita" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">David, Bruno, et al. “Lapita Sites
in the Central Province of Mainland Papua New Guinea.” *World
Archaeology*, vol. 43, no. 4, Informa UK Limited, 2011, pp. 576-93,
<https://doi.org/10.1080/00438243.2011.624720>.</span>

</div>

<div id="ref-specht2014deconstructing" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Specht, Jim, et al.
“Deconstructing the Lapita Cultural Complex in the Bismarck
Archipelago.” *Journal of Archaeological Research*, vol. 22, no. 2,
Springer Science; Business Media LLC, 2014, pp. 89-140,
<https://doi.org/10.1007/s10814-013-9070-4>.</span>

</div>

<div id="ref-gaffney2015earliest" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">Gaffney, Dylan, et al. “Earliest
Pottery on New Guinea Mainland Reveals Austronesian Influences in
Highland Environments 3000 Years Ago.” *PLOS ONE*, vol. 10, no. 9,
Public Library of Science (PLoS), 2015, p. e0134497,
<https://doi.org/10.1371/journal.pone.0134497>.</span>

</div>

<div id="ref-david2016ruisasi" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">David, Bruno, et al. “Ruisasi 1
and the Earliest Evidence of Mass-Produced Ceramics in Caution Bay (Port
Moresby Region), Papua New Guinea.” *Journal of Pacific Archaeology*,
New Zealand Archaeological Association, 2016,
<https://doi.org/10.70460/jpa.v7i1.181>.</span>

</div>

<div id="ref-cochrane2018evolution" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Cochrane, Ethan E. “The Evolution
of Migration: The Case of Lapita in the Southwest Pacific.” *Journal of
Archaeological Method and Theory*, Springer Nature, 2018,
<https://doi.org/10.1007/s10816-017-9345-z>.</span>

</div>

<div id="ref-anonymous2019debating" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Anonymous. *Debating Lapita:
Distribution, Chronology, Society and Subsistence*. ANU Press, 2019,
<https://doi.org/10.22459/ta52.2019>.</span>

</div>

<div id="ref-hogg2024lapita" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">Hogg, Nicholas W. S., and Glenn R.
Summerhayes. “The Lapita Pottery of Tamuarawai (EQS), Emirau Island,
Papua New Guinea: Studying the Form and Decoration of One of the
Earliest Pottery Assemblages in the Western Pacific.” *Forty Years in
the South Seas: Archaeological Perspectives on the Human History of
Papua New Guinea and the Western Pacific Region*, ANU Press, 2024, pp.
51-74, <https://doi.org/10.22459/ta57.2024.05>.</span>

</div>

<div id="ref-ono2025early" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Ono, Rintaro, et al. “Early Metal
Age Dentate-Stamped Pottery and Jars in Wallacea: A Case of the Goa
Topogaro Complex in Central Sulawesi.” SEAMEO Regional Centre for
Archaeology; Fine Arts (SPAFA), 2025,
<https://doi.org/10.26721/spafajournal.4pe2377vb4>.</span>

</div>

<div id="ref-steadman1995prehistoric" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">Steadman, David W. “Prehistoric
Extinctions of Pacific Island Birds: Biodiversity Meets Zooarchaeology.”
*Science*, vol. 267, no. 5201, American Association for the Advancement
of Science (AAAS), 1995, pp. 1123-31,
<https://doi.org/10.1126/science.267.5201.1123>.</span>

</div>

<div id="ref-petchey2001radiocarbon" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Petchey, Fiona J. “Radiocarbon
Determinations from the Mulifanua Lapita Site, Upolu, Western Samoa.”
*Radiocarbon*, vol. 43, no. 1, Cambridge University Press (CUP), 2001,
pp. 63-68, <https://doi.org/10.1017/s0033822200031635>.</span>

</div>

<div id="ref-burley2010nukuleka" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">Burley, David, et al. “Nukuleka as
a Founder Colony for West Polynesian Settlement: New Insights from
Recent Excavations.” *Journal of Pacific Archaeology*, New Zealand
Archaeological Association, 2010,
<https://doi.org/10.70460/jpa.v1i2.26>.</span>

</div>

<div id="ref-petchey2019importance" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">Petchey, Fiona, and Patrick V
Kirch. “The Importance of Shell: Redating of the to’aga Site (Ofu
Island, Manu’a) and a Revised Chronology for the Lapita to Polynesian
Plainware Transition in Tonga and Sāmoa.” *PloS One*, vol. 14, no. 9,
2019, p. e0211990,
<https://doi.org/10.1371/journal.pone.0211990>.</span>

</div>

<div id="ref-burley2018early" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">Burley, David V., et al. “Early
Cessation of Ceramic Production for Ancestral Polynesian Society in
Tonga.” *PLOS ONE*, Public Library of Science (PLoS), 2018,
<https://doi.org/10.1371/journal.pone.0193166>.</span>

</div>

<div id="ref-roullier2013historical" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">Roullier, Caroline, et al.
“Historical Collections Reveal Patterns of Diffusion of Sweet Potato in
Oceania Obscured by Modern Plant Movements and Recombination.”
*Proceedings of the National Academy of Sciences*, vol. 110, no. 6,
National Academy of Sciences, 2013, pp. 2205-10,
<https://doi.org/10.1073/pnas.1211049110>.</span>

</div>

<div id="ref-barker2025marine" class="csl-entry">

<span class="csl-left-margin">120.
</span><span class="csl-right-inline">Barker, Bryce, et al. “Marine
Shell from Walufeni Cave and the Origins of the Kasua: Implications for
Late Holocene Socio-Cultural Interaction on the Great Papuan Plateau,
Papua New Guinea.” Taylor; Francis Group, 2025,
<https://doi.org/10.1080/03122417.2025.2540136>.</span>

</div>

<div id="ref-anon1984aboriginal" class="csl-entry">

<span class="csl-left-margin">121.
</span><span class="csl-right-inline">R., J. L., and L. R. Smith. “The
Aboriginal Population of Australia.” *Population (French Edition)*, vol.
39, no. 2, JSTOR, 1984, p. 390,
<https://doi.org/10.2307/1532309>.</span>

</div>

<div id="ref-thornton1986our" class="csl-entry">

<span class="csl-left-margin">122.
</span><span class="csl-right-inline">Thornton, Russell. “Our Original
Aggression: Aboriginal Populations of Southeastern Australia,
1788-1850.noel Butlin.” *American Journal of Sociology*, vol. 92, no. 1,
University of Chicago Press, 1986, pp. 251-52,
<https://doi.org/10.1086/228499>.</span>

</div>

<div id="ref-hunter2015estimating" class="csl-entry">

<span class="csl-left-margin">123.
</span><span class="csl-right-inline">Hunter, Boyd H., and John Carmody.
“Estimating theAboriginal Population in Early ColonialAustralia: The
Role of Chickenpox Reconsidered.” *Australian Economic History Review*,
vol. 55, no. 2, Wiley, 2015, pp. 112-38,
<https://doi.org/10.1111/aehr.12068>.</span>

</div>

<div id="ref-bedford2008northern" class="csl-entry">

<span class="csl-left-margin">124.
</span><span class="csl-right-inline">Bedford, Stuart, and Matthew
Spriggs. “Northern Vanuatu as a Pacific Crossroads: The Archaeology of
Discovery, Interaction, and the Emergence of the "Ethnographic
Present".” *Asian Perspectives*, vol. 47, no. 1, University of Hawai’i
Press, 2008, pp. 95-120, <https://doi.org/10.1353/asi.2008.0003>.</span>

</div>

<div id="ref-anonymous2009early" class="csl-entry">

<span class="csl-left-margin">125.
</span><span class="csl-right-inline">Anonymous. *The Early Prehistory
of Fiji*. ANU Press, 2009,
<https://doi.org/10.22459/ta31.12.2009>.</span>

</div>

<div id="ref-anderson2009faunal" class="csl-entry">

<span class="csl-left-margin">126.
</span><span class="csl-right-inline">Anderson, Atholl, et al. “Faunal
Extinction and Human Habitation in New Caledonia: Initial Results and
Implications of New Research at the Pindai Caves.” *Journal of Pacific
Archaeology*, New Zealand Archaeological Association, 2009,
<https://doi.org/10.70460/jpa.v1i1.12>.</span>

</div>

<div id="ref-irwin2011further" class="csl-entry">

<span class="csl-left-margin">127.
</span><span class="csl-right-inline">Irwin, Geoffrey, et al. “Further
Investigations at the Naigani Lapita Site (VL 21/5), Fiji: Excavation,
Radiocarbon Dating and Palaeofaunal Extinction.” *Journal of Pacific
Archaeology*, New Zealand Archaeological Association, 2011,
<https://doi.org/10.70460/jpa.v2i2.55>.</span>

</div>

<div id="ref-bedford2011lapita" class="csl-entry">

<span class="csl-left-margin">128.
</span><span class="csl-right-inline">Bedford, Stuart, et al. “Lapita
Burials, a New Lapita Cemetery and Post-Lapita Burials from Malakula,
Northern Vanuatu, Southwest Pacific.” *Journal of Pacific Archaeology*,
vol. 2, no. 2, New Zealand Archaeological Association, 2011, pp. 26-48,
<https://doi.org/10.70460/jpa.v2i2.62>.</span>

</div>

<div id="ref-kinaston2014lapita" class="csl-entry">

<span class="csl-left-margin">129.
</span><span class="csl-right-inline">Kinaston, Rebecca, et al. “Lapita
Diet in Remote Oceania: New Stable Isotope Evidence from the
3000-Year-Old Teouma Site, Efate Island, Vanuatu.” *PloS One*, vol. 9,
no. 3, 2014, p. e90376,
<https://doi.org/10.1371/journal.pone.0090376>.</span>

</div>

<div id="ref-skoglund2016genomic" class="csl-entry">

<span class="csl-left-margin">130.
</span><span class="csl-right-inline">Skoglund, Pontus, et al. “Genomic
Insights into the Peopling of the Southwest Pacific.” *Nature*, vol.
538, no. 7626, Springer Science; Business Media LLC, 2016, pp. 510-13,
<https://doi.org/10.1038/nature19844>.</span>

</div>

<div id="ref-posth2018language" class="csl-entry">

<span class="csl-left-margin">131.
</span><span class="csl-right-inline">Posth, Cosimo, et al. “Language
Continuity Despite Population Replacement in Remote Oceania.” *Nature
Ecology & Evolution*, vol. 2, no. 4, 2018, pp. 731-40,
<https://doi.org/10.1038/s41559-018-0498-2>.</span>

</div>

<div id="ref-hawkins2026vanuatu" class="csl-entry">

<span class="csl-left-margin">132.
</span><span class="csl-right-inline">Hawkins, Stuart, and Stuart
Bedford. “Vanuatu in the Vanguard: New Frontiers in Lapita
Zooarchaeology.” *Frontiers in Environmental Archaeology*, vol. 5,
Frontiers Media SA, 2026,
<https://doi.org/10.3389/fearc.2026.1849249>.</span>

</div>

<div id="ref-liu2022assessing" class="csl-entry">

<span class="csl-left-margin">133.
</span><span class="csl-right-inline">Liu, Dang, et al. “Assessing Human
Genome-Wide Variation in the Massim Region of Papua New Guinea and
Implications for the Kula Trading Tradition.” *Molecular Biology and
Evolution*, vol. 39, no. 8, Oxford University Press (OUP), 2022,
<https://doi.org/10.1093/molbev/msac165>.</span>

</div>

<div id="ref-nagele2025impact" class="csl-entry">

<span class="csl-left-margin">134.
</span><span class="csl-right-inline">Nägele, Kathrin, et al. “The
Impact of Human Dispersals and Local Interactions on the Genetic
Diversity of Coastal Papua New Guinea over the Past 2,500 Years.”
*Nature Ecology & Evolution*, vol. 9, no. 6, 2025, pp. 908-23,
<https://doi.org/10.1038/s41559-025-02710-x>.</span>

</div>

<div id="ref-fitzpatrick2010critique" class="csl-entry">

<span class="csl-left-margin">135.
</span><span class="csl-right-inline">Fitzpatrick, Scott M. “A Critique
of the ‘AD 1300 Event,’ with Particular Reference to Palau.” *Journal of
Pacific Archaeology*, New Zealand Archaeological Association, 2010,
<https://doi.org/10.70460/jpa.v1i2.15>.</span>

</div>

<div id="ref-nunn2010defending" class="csl-entry">

<span class="csl-left-margin">136.
</span><span class="csl-right-inline">Nunn, Patrick D, and Rosalind
Hunter-Anderson. “Defending the Defensible: A Rebuttal of Scott
Fitzpatrick’s (2010) Critique of the AD 1300 Event Model with Particular
Reference to Palau.” *Journal of Pacific Archaeology*, New Zealand
Archaeological Association, 2010,
<https://doi.org/10.70460/jpa.v2i1.37>.</span>

</div>

<div id="ref-underwood1973population" class="csl-entry">

<span class="csl-left-margin">137.
</span><span class="csl-right-inline">Underwood, Jane H. “Population
History of Guam: Context of Microevolution.” *Micronesica*, vol. 9, no.
1, 1973, pp. 11-44, <https://micronesica.org/>.</span>

</div>

<div id="ref-kirch2001hawaiki" class="csl-entry">

<span class="csl-left-margin">138.
</span><span class="csl-right-inline">Kirch, Patrick Vinton, and Roger
C. Green. *Hawaiki, Ancestral Polynesia: An Essay in Historical
Anthropology*. Cambridge University Press, 2001,
<https://doi.org/10.1017/cbo9780511613678>.</span>

</div>

<div id="ref-rolett2002voyaging" class="csl-entry">

<span class="csl-left-margin">139.
</span><span class="csl-right-inline">Rolett, Barry Vladimir. “Voyaging
and Interaction in Ancient East Polynesia.” *Asian Perspectives*, vol.
41, no. 2, University of Hawai’i Press, 2002, pp. 182-94,
<https://doi.org/10.1353/asi.2003.0009>.</span>

</div>

<div id="ref-hunt2006late" class="csl-entry">

<span class="csl-left-margin">140.
</span><span class="csl-right-inline">Hunt, Terry L., and Carl P. Lipo.
“Late Colonization of Easter Island.” *Science*, vol. 311, no. 5767,
American Association for the Advancement of Science (AAAS), 2006, pp.
1603-06, <https://doi.org/10.1126/science.1121879>.</span>

</div>

<div id="ref-kennett2006prehistoric" class="csl-entry">

<span class="csl-left-margin">141.
</span><span class="csl-right-inline">Kennett, Douglas, et al.
“Prehistoric Human Impacts on Rapa, French Polynesia.” *Antiquity*, vol.
80, no. 308, Cambridge University Press (CUP), 2006, pp. 340-54,
<https://doi.org/10.1017/s0003598x00093662>.</span>

</div>

<div id="ref-mulrooney2013island" class="csl-entry">

<span class="csl-left-margin">142.
</span><span class="csl-right-inline">Mulrooney, Mara A. “An Island-Wide
Assessment of the Chronology of Settlement and Land Use on Rapa Nui
(Easter Island) Based on Radiocarbon Data.” *Journal of Archaeological
Science*, vol. 40, no. 12, Elsevier BV, 2013, pp. 4377-99,
<https://doi.org/10.1016/j.jas.2013.06.020>.</span>

</div>

<div id="ref-clark2014stone" class="csl-entry">

<span class="csl-left-margin">143.
</span><span class="csl-right-inline">Clark, Geoffrey R., et al. “Stone
Tools from the Ancient Tongan State Reveal Prehistoric Interaction
Centers in the Central Pacific.” *Proceedings of the National Academy of
Sciences*, vol. 111, no. 29, National Academy of Sciences, 2014, pp.
10491-96, <https://doi.org/10.1073/pnas.1406165111>.</span>

</div>

<div id="ref-sear2020human" class="csl-entry">

<span class="csl-left-margin">144.
</span><span class="csl-right-inline">Sear, David A., et al. “Human
Settlement of East Polynesia Earlier, Incremental, and Coincident with
Prolonged South Pacific Drought.” *Proceedings of the National Academy
of Sciences*, vol. 117, no. 16, National Academy of Sciences, 2020, pp.
8813-19, <https://doi.org/10.1073/pnas.1920975117>.</span>

</div>

<div id="ref-ioannidis2020native" class="csl-entry">

<span class="csl-left-margin">145.
</span><span class="csl-right-inline">Ioannidis, Alexander G., et al.
“Native American Gene Flow into Polynesia Predating Easter Island
Settlement.” *Nature*, vol. 583, no. 7817, Springer Science; Business
Media LLC, 2020, pp. 572-77,
<https://doi.org/10.1038/s41586-020-2487-2>.</span>

</div>

<div id="ref-ioannidis2021paths" class="csl-entry">

<span class="csl-left-margin">146.
</span><span class="csl-right-inline">Ioannidis, Alexander G., et al.
“Paths and Timings of the Peopling of Polynesia Inferred from Genomic
Networks.” *Nature*, vol. 597, no. 7877, Springer Science; Business
Media LLC, 2021, pp. 522-26,
<https://doi.org/10.1038/s41586-021-03902-8>.</span>

</div>

<div id="ref-gallagher2022investigatin" class="csl-entry">

<span class="csl-left-margin">147.
</span><span class="csl-right-inline">Gallagher, Leo Patrick.
*Investigating Pre-European Interaction Across Tonga and Sāmoa Through
Ceramic Geochemistry : Results and Implications for the Hawaiki Model*.
ResearchSpace@Auckland, 2022,
<https://researchspace.auckland.ac.nz/handle/2292/61235>.</span>

</div>

<div id="ref-anderson1991chronology" class="csl-entry">

<span class="csl-left-margin">148.
</span><span class="csl-right-inline">Anderson, Atholl. “The Chronology
of Colonization in New Zealand.” *Antiquity*, vol. 65, no. 249,
Cambridge University Press (CUP), 1991, pp. 767-95,
<https://doi.org/10.1017/s0003598x00080510>.</span>

</div>

<div id="ref-mcglone1983polynesian" class="csl-entry">

<span class="csl-left-margin">149.
</span><span class="csl-right-inline">McGlone, M. S. “Polynesian
Deforestation of New Zealand: A Preliminary Synthesis.” *Archaeology in
Oceania*, vol. 18, no. 1, Wiley, 1983, pp. 11-25,
<https://doi.org/10.1002/arco.1983.18.1.11>.</span>

</div>

<div id="ref-mcwethy2010rapid" class="csl-entry">

<span class="csl-left-margin">150.
</span><span class="csl-right-inline">McWethy, David B., et al. “Rapid
Landscape Transformation in South Island, New Zealand, Following Initial
Polynesian Settlement.” *Proceedings of the National Academy of
Sciences*, vol. 107, no. 50, National Academy of Sciences, 2010, pp.
21343-48, <https://doi.org/10.1073/pnas.1011801107>.</span>

</div>

<div id="ref-knapp2012complete" class="csl-entry">

<span class="csl-left-margin">151.
</span><span class="csl-right-inline">Knapp, Michael, et al. “Complete
Mitochondrial DNA Genome Sequences from the First New Zealanders.”
*Proceedings of the National Academy of Sciences*, vol. 109, no. 45,
National Academy of Sciences, 2012, pp. 18350-54,
<https://doi.org/10.1073/pnas.1209896109>.</span>

</div>

<div id="ref-kinaston2013first" class="csl-entry">

<span class="csl-left-margin">152.
</span><span class="csl-right-inline">Kinaston, Rebecca L., et al. “The
First New Zealanders: Patterns of Diet and Mobility Revealed Through
Isotope Analysis.” *PLOS ONE*, vol. 8, no. 5, Public Library of Science
(PLoS), 2013, p. e64580,
<https://doi.org/10.1371/journal.pone.0064580>.</span>

</div>

<div id="ref-holdaway2014extremely" class="csl-entry">

<span class="csl-left-margin">153.
</span><span class="csl-right-inline">Holdaway, Richard N., et al. “An
Extremely Low-Density Human Population Exterminated New Zealand Moa.”
*Nature Communications*, vol. 5, no. 1, Springer Science; Business Media
LLC, 2014, <https://doi.org/10.1038/ncomms6436>.</span>

</div>

<div id="ref-perry2014high" class="csl-entry">

<span class="csl-left-margin">154.
</span><span class="csl-right-inline">Perry, George L. W., et al. “A
High-Precision Chronology for the Rapid Extinction of New Zealand Moa
(Aves, Dinornithiformes).” *Quaternary Science Reviews*, vol. 105,
Elsevier BV, 2014, pp. 126-35,
<https://doi.org/10.1016/j.quascirev.2014.09.025>.</span>

</div>

<div id="ref-hingston2015phylogeograp" class="csl-entry">

<span class="csl-left-margin">155.
</span><span class="csl-right-inline">Hingston, Melanie. *Phylogeography
of the Commensal Rattus Exulans with Implications for Its Use as
Bioproxy for Human Migrations*. ResearchSpace@Auckland, 2015,
<https://researchspace.auckland.ac.nz/handle/2292/27114>.</span>

</div>

<div id="ref-barber2021archaeologic" class="csl-entry">

<span class="csl-left-margin">156.
</span><span class="csl-right-inline">Barber, Ian G., and Thomas F. G.
Higham. “Archaeological Science Meets Māori Knowledge to Model
Pre-Columbian Sweet Potato (Ipomoea Batatas) Dispersal to Polynesia’s
Southernmost Habitable Margins.” *PLOS ONE*, Public Library of Science
(PLoS), 2021, <https://doi.org/10.1371/journal.pone.0247643>.</span>

</div>

<div id="ref-j_l1980pool" class="csl-entry">

<span class="csl-left-margin">157.
</span><span class="csl-right-inline">R., J.-L. “Pool d. Ian — the Maori
Population of New Zealand 1769-1971.” *Population*, vol. Vol. 35, no. 4,
CAIRN, 1980, pp. 987-88,
<https://doi.org/10.3917/popu.p1980.35n4-5.0988>.</span>

</div>

<div id="ref-burke2013archaeology" class="csl-entry">

<span class="csl-left-margin">158.
</span><span class="csl-right-inline">Burke, Heather. “An Archaeology of
Australia Since 1788 - Lawrence, s. And Davies, p.” *Journal of Pacific
Archaeology*, New Zealand Archaeological Association, 2013,
<https://doi.org/10.70460/jpa.v4i2.125>.</span>

</div>

<div id="ref-copland2005calculating" class="csl-entry">

<span class="csl-left-margin">159.
</span><span class="csl-right-inline">Copland, Mark Stephen.
*Calculating Lives: The Numbers and Narratives of Forced Removals in
Queensland 1859 - 1972*. Griffith University, 2005,
<https://doi.org/10.25904/1912/95>.</span>

</div>

<div id="ref-de_looper2014death" class="csl-entry">

<span class="csl-left-margin">160.
</span><span class="csl-right-inline">Looper, Michael Willem de. *Death
Registration and Mortality Trends in Australia 1856–1906*.
openresearch-repository.anu.edu.au, 2014,
<https://openresearch-repository.anu.edu.au/handle/1885/16791>.</span>

</div>

<div id="ref-mcnicoll1996european" class="csl-entry">

<span class="csl-left-margin">161.
</span><span class="csl-right-inline">McNicoll, Geoffrey, and W. D.
Borrie. “The European Peopling of Australasia: A Demographic History
1788-1988.” *Population and Development Review*, vol. 22, no. 4, JSTOR,
1996, p. 802, <https://doi.org/10.2307/2137821>.</span>

</div>

<div id="ref-kippen2016sources" class="csl-entry">

<span class="csl-left-margin">162.
</span><span class="csl-right-inline">Kippen, Rebecca, and David Lucas.
*Sources for an Australian Interdisciplinary Historical Demography*.
Peter Lang AG, International Academic Publishers, 2016,
<https://openresearch-repository.anu.edu.au/handle/1885/196462>.</span>

</div>

<div id="ref-finnane2019australia" class="csl-entry">

<span class="csl-left-margin">163.
</span><span class="csl-right-inline">Finnane, Mark, and Andy
Kaladelfos. *Australia’s Long History of Immigration, Policing and the
Criminal Law*. Springer Singapore, 2019,
<https://doi.org/10.1007/978-981-13-9093-7_2>.</span>

</div>

<div id="ref-pool1973estimates" class="csl-entry">

<span class="csl-left-margin">164.
</span><span class="csl-right-inline">Pool, Ian. “Estimates of New
Zealand Maori Vital Rates from the Mid-Nineteenth Century to World War
i.” *Population Studies*, vol. 27, no. 1, 1973, pp. 117-25,
<https://www.tandfonline.com/loi/rpst20>.</span>

</div>

<div id="ref-pool2002why" class="csl-entry">

<span class="csl-left-margin">165.
</span><span class="csl-right-inline">Pool, Ian, and Jit Cheung. “Why
Were New Zealand Levels of Life-Expectation so High at the Dawn of the
Twentieth Century?” *Population Studies Centre (PSC) Discussion Papers*,
University of Waikato, Population Studies Centre, 2002,
<https://researchcommons.waikato.ac.nz/handle/10289/830>.</span>

</div>

<div id="ref-telfar_barnard2024rise" class="csl-entry">

<span class="csl-left-margin">166.
</span><span class="csl-right-inline">Telfar-Barnard, Lucy, et al. “The
Rise and Fall of Excess Winter Mortality in New Zealand from 1876 to
2020.” *International Journal of Biometeorology*, vol. 68, no. 1, 2024,
pp. 89-100, <https://doi.org/10.1007/s00484-023-02573-6>.</span>

</div>

<div id="ref-maude1981slavers" class="csl-entry">

<span class="csl-left-margin">167.
</span><span class="csl-right-inline">Maude, H. E. *Slavers in Paradise:
The Peruvian Labour Trade in Polynesia, 1862-1864*. Australian National
University Press, 1981,
<https://openresearch-repository.anu.edu.au/>.</span>

</div>

<div id="ref-tomkins1992influenza" class="csl-entry">

<span class="csl-left-margin">168.
</span><span class="csl-right-inline">Tomkins, Sandra M. “The Influenza
Epidemic of 1918-19 in Western Samoa.” *The Journal of Pacific History*,
vol. 27, no. 2, 1992, pp. 181-97,
<https://www.tandfonline.com/toc/cjph20/27/2>.</span>

</div>

<div id="ref-rallu1991population" class="csl-entry">

<span class="csl-left-margin">169.
</span><span class="csl-right-inline">Rallu, Jean-Louis. “Population of
the French Overseas Territories in the Pacific, Past, Present and
Projected.” *The Journal of Pacific History*, vol. 26, no. 2, 1991, pp.
169-86, <https://www.tandfonline.com/toc/cjph20/26/2>.</span>

</div>

<div id="ref-rallu2022patterns" class="csl-entry">

<span class="csl-left-margin">170.
</span><span class="csl-right-inline">Rallu, Jean-Louis. “Patterns of
Population Decline Following European Contact and Colonization: The
Cases of Tahiti and the Marquesas.” *Население и Экономика*, vol. 6, no.
2, Moscow State University, Faculty of Economics, 2022, pp. 88-107,
<https://doi.org/10.3897/popecon.6.e81900>.</span>

</div>

<div id="ref-hooper1973demographic" class="csl-entry">

<span class="csl-left-margin">171.
</span><span class="csl-right-inline">Hooper, Antony, and Judith
Huntsman. “A Demographic History of the Tokelau Islands.” *Journal of
the Polynesian Society*, vol. 82, no. 4, 1973, pp. 366-411,
<https://www.jps.auckland.ac.nz/>.</span>

</div>

<div id="ref-walsh1970population" class="csl-entry">

<span class="csl-left-margin">172.
</span><span class="csl-right-inline">Walsh, A. C. “Population Changes
in Tonga: An Historical Overview and Modern Commentary.” *Pacific
Viewpoint*, vol. 11, no. 1, 1970, pp. 27-46,
<https://onlinelibrary.wiley.com/journal/14678373>.</span>

</div>

<div id="ref-spriggs2017thomas" class="csl-entry">

<span class="csl-left-margin">173.
</span><span class="csl-right-inline">Spriggs, Matthew. “Thomas g. Thrum
and John f.g. Stokes: Australian Archaeologists in Paradise in the Early
Twentieth Century.” *Journal of Pacific Archaeology*, New Zealand
Archaeological Association, 2017,
<https://doi.org/10.70460/jpa.v8i1.213>.</span>

</div>

<div id="ref-peattie1988nan" class="csl-entry">

<span class="csl-left-margin">174.
</span><span class="csl-right-inline">Peattie, Mark R. *Nan’yo: The Rise
and Fall of the Japanese in Micronesia, 1885-1945*. University of
Hawai’i Press, 1988,
<https://uhpress.hawaii.edu/title/nanyo-the-rise-and-fall-of-the-japanese-in-micronesia-1885-1945/>.</span>

</div>

<div id="ref-hezel1995strangers" class="csl-entry">

<span class="csl-left-margin">175.
</span><span class="csl-right-inline">Hezel, Francis X. *Strangers in
Their Own Land: A Century of Colonial Rule in the Caroline and Marshall
Islands*. University of Hawai’i Press, 1995,
<https://uhpress.hawaii.edu/title/strangers-in-their-own-land-a-century-of-colonial-rule-in-the-caroline-and-marshall-islands/>.</span>

</div>

<div id="ref-gorenflo1994evolution" class="csl-entry">

<span class="csl-left-margin">176.
</span><span class="csl-right-inline">Gorenflo, L. J., and Michael J.
Levin. “The Evolution of Regional Demography in the Marshall Islands.”
*Pacific Studies*, vol. 17, no. 1, 1994, pp. 93-158,
<https://digitalcollections.byuh.edu/pacific-studies-journal>.</span>

</div>

<div id="ref-gorenflo1996demographic" class="csl-entry">

<span class="csl-left-margin">177.
</span><span class="csl-right-inline">Gorenflo, L. J. “Demographic
Change in the Republic of Palau.” *Pacific Studies*, vol. 19, no. 3,
1996, pp. 37-106,
<https://digitalcollections.byuh.edu/pacific-studies-journal>.</span>

</div>

<div id="ref-rivers1922essays" class="csl-entry">

<span class="csl-left-margin">178.
</span><span class="csl-right-inline">Rivers, 1864-1922, W. H. R.
(William Halse Rivers). *Essays on the Depopulation of Melanesia*.
Cambridge : University Press, 1922,
<https://archive.org/details/essaysondepopula00riveuoft>.</span>

</div>

<div id="ref-lal1983girmitiyas" class="csl-entry">

<span class="csl-left-margin">179.
</span><span class="csl-right-inline">Lal, Brij V. *Girmitiyas: The
Origins of the Fiji Indians*. Journal of Pacific History Monograph,
1983, <https://doi.org/10.2307/2758759>.</span>

</div>

<div id="ref-shlomowitz1987mortality" class="csl-entry">

<span class="csl-left-margin">180.
</span><span class="csl-right-inline">Shlomowitz, Ralph. “Mortality and
the Pacific Labour Trade.” *The Journal of Pacific History*, vol. 22,
no. 1, 1987, pp. 34-55,
<https://doi.org/10.4324/9781003555353-8>.</span>

</div>

<div id="ref-shineberg1999people" class="csl-entry">

<span class="csl-left-margin">181.
</span><span class="csl-right-inline">Shineberg, Dorothy. *The People
Trade: Pacific Island Laborers and New Caledonia, 1865-1930*. University
of Hawai’i Press, 1999,
<https://uhpress.hawaii.edu/title/the-people-trade-pacific-island-laborers-and-new-caledonia-1865-1930/>.</span>

</div>

<div id="ref-mcarthur1981new" class="csl-entry">

<span class="csl-left-margin">182.
</span><span class="csl-right-inline">McArthur, Norma. “New Hebrides
Population 1840-1967: A Re-Interpretation.” *South Pacific Commission
Occasional Paper*, no. 18, South Pacific Commission, 1981,
<https://sdd.spc.int/>.</span>

</div>

<div id="ref-bedford1973new" class="csl-entry">

<span class="csl-left-margin">183.
</span><span class="csl-right-inline">Bedford, Richard D. *New Hebridean
Mobility: A Study of Circular Migration*. Australian National
University, Research School of Pacific Studies, 1973,
<https://openresearch-repository.anu.edu.au/>.</span>

</div>

<div id="ref-firth1985german" class="csl-entry">

<span class="csl-left-margin">184.
</span><span class="csl-right-inline">Firth, Stewart. “German New
Guinea: The Archival Perspective.” *The Journal of Pacific History*,
vol. 20, no. 2, Informa UK Limited, 1985, pp. 94-103,
<https://doi.org/10.1080/00223348508572510>.</span>

</div>

<div id="ref-dwyer2020reading" class="csl-entry">

<span class="csl-left-margin">185.
</span><span class="csl-right-inline">Dwyer, PD, and M Minnegal. “On
Reading Patrol Reports – 1: South of the Blucher Range.” Taylor &
Francis, 2020, <https://doi.org/10.1080/00223344.2019.1679616>.</span>

</div>

<div id="ref-minnegal2020reading" class="csl-entry">

<span class="csl-left-margin">186.
</span><span class="csl-right-inline">Minnegal, M, and PD Dwyer. “On
Reading Patrol Reports – 2: Travels in East Awin.” Taylor & Francis,
2020, <https://doi.org/10.1080/00223344.2019.1679617>.</span>

</div>

<div id="ref-mathews2008changing" class="csl-entry">

<span class="csl-left-margin">187.
</span><span class="csl-right-inline">Mathews, John D. “The Changing
Face of Kuru: A Personal Perspective.” *Philosophical Transactions of
the Royal Society B: Biological Sciences*, vol. 363, no. 1510, The Royal
Society, 2008, pp. 3679-84,
<https://doi.org/10.1098/rstb.2008.0085>.</span>

</div>

<div id="ref-caldwell1982fertility" class="csl-entry">

<span class="csl-left-margin">188.
</span><span class="csl-right-inline">Caldwell, John C. “The Fertility
Transition in Australia.” *Population and Development Review*, vol. 8,
1982, pp. 1-30, <https://www.jstor.org/>.</span>

</div>

<div id="ref-taylor2011postcolonial" class="csl-entry">

<span class="csl-left-margin">189.
</span><span class="csl-right-inline">Taylor, John. “Postcolonial
Transformation of the Australian Indigenous Population.” *Geographical
Research*, vol. 49, no. 3, 2011, pp. 286-300,
<https://onlinelibrary.wiley.com/journal/17455871>.</span>

</div>

<div id="ref-hugo2014change" class="csl-entry">

<span class="csl-left-margin">190.
</span><span class="csl-right-inline">Hugo, Graeme. “Change and
Continuity in Australian International Migration Policy.” *International
Migration Review*, vol. 48, no. 3, 2014, pp. 868-97,
<https://journals.sagepub.com/home/mrx>.</span>

</div>

<div id="ref-bell2015internal" class="csl-entry">

<span class="csl-left-margin">191.
</span><span class="csl-right-inline">Bell, Martin, et al. “Internal
Migration and Development: Comparing Migration Intensities Around the
World.” *Population and Development Review*, vol. 41, no. 1, 2015, pp.
33-58, <https://onlinelibrary.wiley.com/journal/17284457>.</span>

</div>

<div id="ref-mcdonald2017internationa" class="csl-entry">

<span class="csl-left-margin">192.
</span><span class="csl-right-inline">McDonald, Peter. “International
Migration and Employment Growth in Australia, 2011–2016.” *Australian
Population Studies*, Australian Population Association, 2017,
<https://doi.org/10.37970/aps.v1i1.8>.</span>

</div>

<div id="ref-carmichael2019indigenous" class="csl-entry">

<span class="csl-left-margin">193.
</span><span class="csl-right-inline">Carmichael, Gordon A. “Indigenous
Fertility in Australia: Updating Alan Gray.” *Journal of Population
Research*, vol. 36, no. 4, Springer Science; Business Media LLC, 2019,
pp. 283-317, <https://doi.org/10.1007/s12546-019-09233-w>.</span>

</div>

<div id="ref-wilson2020past" class="csl-entry">

<span class="csl-left-margin">194.
</span><span class="csl-right-inline">Wilson, Tom, et al. “Past and
Projected Growth of Australia’s Older Migrant Populations.” *Genus*,
vol. 76, no. 1, SpringerOpen, 2020, pp. 1-21,
<https://doi.org/10.1186/s41118-020-00091-6>.</span>

</div>

<div id="ref-bernard2024pitfalls" class="csl-entry">

<span class="csl-left-margin">195.
</span><span class="csl-right-inline">Bernard, Aude, et al. “The
Pitfalls and Benefits of Using Administrative Data for Internal
Migration Research: An Evaluation of Australia’s Person Level Integrated
Data Asset (PLIDA).” *Demographic Research*, vol. 51, no. 22, Max Planck
Institute for Demographic Research, 2024, pp. 687-722,
<https://doi.org/10.4054/DemRes.2024.51.22>.</span>

</div>

<div id="ref-hull2007strange" class="csl-entry">

<span class="csl-left-margin">196.
</span><span class="csl-right-inline">Hull, Terence. “The Strange
History and Problematic Future of the Australian Census.” *Journal of
Population Research*, Springer, 2007,
<https://openresearch-repository.anu.edu.au/handle/1885/50539>.</span>

</div>

<div id="ref-pool1991iwi" class="csl-entry">

<span class="csl-left-margin">197.
</span><span class="csl-right-inline">Pool, Ian. *Te Iwi Maori: A New
Zealand Population Past, Present and Projected*. Auckland University
Press, 1991, <https://aucklanduniversitypress.co.nz/>.</span>

</div>

<div id="ref-pool2007new" class="csl-entry">

<span class="csl-left-margin">198.
</span><span class="csl-right-inline">Pool, Ian, et al. *The New Zealand
Family from 1840: A Demographic History*. Auckland University Press,
2007, <https://aucklanduniversitypress.co.nz/>.</span>

</div>

<div id="ref-kukutai2011contemporary" class="csl-entry">

<span class="csl-left-margin">199.
</span><span class="csl-right-inline">Kukutai, Tahu. “Contemporary
Issues in Maori Demography.” Huia Publishers, 2011, pp. 11-48,
<https://researchcommons.waikato.ac.nz/>.</span>

</div>

<div id="ref-kukutai2013tracking" class="csl-entry">

<span class="csl-left-margin">200.
</span><span class="csl-right-inline">Kukutai, Tahu, and Moana Rarere.
“Tracking Patterns of Tribal Identification in the New Zealand Census,
1991 to 2006.” Population Association of New Zealand (PANZ), 2013,
<https://researchcommons.waikato.ac.nz/handle/10289/17451>.</span>

</div>

<div id="ref-spoonley2012welcome" class="csl-entry">

<span class="csl-left-margin">201.
</span><span class="csl-right-inline">Spoonley, Paul, and Richard
Bedford. “Welcome to Our World? Immigration and the Reshaping of New
Zealand.” Dunmore Publishing, Auckland, 2012,
<https://mro.massey.ac.nz/>.</span>

</div>

<div id="ref-jackson2019subnational" class="csl-entry">

<span class="csl-left-margin">202.
</span><span class="csl-right-inline">Jackson, Natalie, et al.
“Subnational Population Ageing and Regional Demographic Change in New
Zealand.” *New Zealand Population Review*, vol. 45, Population
Association of New Zealand, 2019,
<https://population.org.nz/publications/nz-population-review/>.</span>

</div>

<div id="ref-bakker1986mortality" class="csl-entry">

<span class="csl-left-margin">203.
</span><span class="csl-right-inline">Bakker, Martin L. *The Mortality
Situation in Papua New Guinea: Levels, Differentials, Patterns and
Trends*. National Statistical Office, Port Moresby (1980 Census Research
Monograph No. 4), 1986, <https://www.nso.gov.pg/>.</span>

</div>

<div id="ref-tatem2022high" class="csl-entry">

<span class="csl-left-margin">204.
</span><span class="csl-right-inline">Tatem, Andrew J., and WorldPop.
“High-Resolution Gridded Population Estimates for Papua New Guinea.”
WorldPop, University of Southampton / UNFPA, 2022,
<https://www.worldpop.org/>.</span>

</div>

<div id="ref-elmslie2010west" class="csl-entry">

<span class="csl-left-margin">205.
</span><span class="csl-right-inline">Elmslie, Jim. “West Papuan
Demographic Transition and the 2010 Indonesian Census: Slow Motion
Genocide or Not?” *CPACS Working Paper*, no. 11/1, Centre for Peace;
Conflict Studies, University of Sydney, 2010,
<https://ses.library.usyd.edu.au/>.</span>

</div>

<div id="ref-pona2012transmigrasi" class="csl-entry">

<span class="csl-left-margin">206.
</span><span class="csl-right-inline">Pona, La. “Transmigrasi Era
Otonomi Khusus Di Provinsi Papua.” *Humaniora*, vol. 21, no. 3,
Universitas Gadjah Mada, 2012, pp. 350-63,
<https://doi.org/10.22146/jh.v21i3.1333>.</span>

</div>

<div id="ref-ananta2016statistics" class="csl-entry">

<span class="csl-left-margin">207.
</span><span class="csl-right-inline">Ananta, Aris, et al. *Statistics
on Ethnic Diversity in the Land of Papua, Indonesia*. *Asia & the
Pacific Policy Studies*, vol. 3, 2016, pp. 458-74,
<https://onlinelibrary.wiley.com/journal/20502680>.</span>

</div>

<div id="ref-bedford2010responding" class="csl-entry">

<span class="csl-left-margin">208.
</span><span class="csl-right-inline">Bedford, Richard. “Responding to
the Urbanisation of Melanesia’s Populations: A Critical 21st Century
Challenge.” University of Waikato Research Commons, 2010,
<https://hdl.handle.net/10289/5203>.</span>

</div>

<div id="ref-bertram1985mirab" class="csl-entry">

<span class="csl-left-margin">209.
</span><span class="csl-right-inline">Bertram, I. G., and R. F. Watters.
“The MIRAB Economy in South Pacific Microstates.” *Pacific Viewpoint*,
vol. 26, no. 3, 1985, pp. 497-519,
<https://onlinelibrary.wiley.com/journal/14678373>.</span>

</div>

<div id="ref-connell2013islands" class="csl-entry">

<span class="csl-left-margin">210.
</span><span class="csl-right-inline">Connell, John. *Islands at Risk?
Environments, Economies and Contemporary Change*. Edward Elgar
Publishing, 2013, <https://www.e-elgar.com/>.</span>

</div>

<div id="ref-friesen2019beyond" class="csl-entry">

<span class="csl-left-margin">211.
</span><span class="csl-right-inline">Friesen, Wardlow. “Beyond the RSE:
Systems of Pacific Labour Migration to New Zealand.” *New Zealand
Population Review*, vol. 44, Population Association of New Zealand,
2019,
<https://population.org.nz/wp-content/uploads/2019/02/NZPR-Vol-44_Friesen.pdf>.</span>

</div>

<div id="ref-fages1974migrations" class="csl-entry">

<span class="csl-left-margin">212.
</span><span class="csl-right-inline">Fages, Jean. *Migrations Et
Urbanisation En Polynesie Francaise*. ORSTOM (IRD), Paris, 1974,
<https://horizon.documentation.ird.fr/>.</span>

</div>

<div id="ref-pirie1964geography" class="csl-entry">

<span class="csl-left-margin">213.
</span><span class="csl-right-inline">Pirie, Peter. *The Geography of
Population in Western Samoa*. Australian National University (PhD
Thesis), 1964, <https://openresearch-repository.anu.edu.au/>.</span>

</div>

<div id="ref-office20212020" class="csl-entry">

<span class="csl-left-margin">214.
</span><span class="csl-right-inline">Office, Kiribati National
Statistics. *2020 Kiribati Population and Housing Census: General Report
and Results*. Ministry of Finance; Economic Development, Tarawa, 2021,
<https://nso.gov.ki/>.</span>

</div>

<div id="ref-bureau20222020" class="csl-entry">

<span class="csl-left-margin">215.
</span><span class="csl-right-inline">Bureau, United States Census.
*2020 Island Areas Censuses: Guam and Commonwealth of the Northern
Mariana Islands Demographic Profiles*. U.S. Department of Commerce,
Washington, DC, 2022,
<https://www.census.gov/programs-surveys/decennial-census/decade/2020/planning-management/release/2020-island-areas-data-products.html>.</span>

</div>

<div id="ref-economicpolicy2022republic" class="csl-entry">

<span class="csl-left-margin">216.
</span><span class="csl-right-inline">Economic Policy, Planning, and
Republic of the Marshall Islands Statistics Office (EPPSO). *Republic of
the Marshall Islands 2021 Census Report*. EPPSO / Pacific Community
(SPC), Majuro, 2022, <https://sdd.spc.int/>.</span>

</div>

<div id="ref-statistics2022nauru" class="csl-entry">

<span class="csl-left-margin">217.
</span><span class="csl-right-inline">Statistics, Nauru Bureau of.
*Nauru 2021 Population and Housing Census Analytical Report*. Nauru
Bureau of Statistics / Pacific Community (SPC), 2022,
<https://sdd.spc.int/>.</span>

</div>

<div id="ref-statistics2022samoa" class="csl-entry">

<span class="csl-left-margin">218.
</span><span class="csl-right-inline">Statistics, Samoa Bureau of.
*Samoa Population and Housing Census 2021: Basic Tables and Analytical
Report*. Samoa Bureau of Statistics, Apia, 2022,
<https://www.sbs.gov.ws/>.</span>

</div>

<div id="ref-department2022tonga" class="csl-entry">

<span class="csl-left-margin">219.
</span><span class="csl-right-inline">Department, Tonga Statistics.
*Tonga 2021 Census of Population and Housing: Volume 1 Basic Tables and
Administrative Report*. Tonga Statistics Department, Nuku’alofa, 2022,
<https://tongastats.gov.to/>.</span>

</div>

<div id="ref-ispf2023recensement" class="csl-entry">

<span class="csl-left-margin">220.
</span><span class="csl-right-inline">Statistique de la Polynesie
Francaise (ISPF), Institut de la. *Recensement General de La Population
2022 En Polynesie Francaise: Populations Legales Par Archipel Et
Commune*. ISPF / INSEE, Papeete, 2023, <https://www.ispf.pf/>.</span>

</div>

<div id="ref-mfem2022cook" class="csl-entry">

<span class="csl-left-margin">221.
</span><span class="csl-right-inline">(MFEM), Cook Islands Statistics
Office. *Cook Islands Census of Population and Dwellings 2021: Final
Report*. Ministry of Finance; Economic Management, Rarotonga, 2022,
<https://www.mfem.gov.ck/statistics/census-and-surveys>.</span>

</div>

<div id="ref-division2018tuvalu" class="csl-entry">

<span class="csl-left-margin">222.
</span><span class="csl-right-inline">Division, Tuvalu Central
Statistics. *Tuvalu 2017 National Population and Housing Census
Analytical Report*. Central Statistics Division / Pacific Community
(SPC), Funafuti, 2018, <https://sdd.spc.int/>.</span>

</div>

<div id="ref-niue2023niue" class="csl-entry">

<span class="csl-left-margin">223.
</span><span class="csl-right-inline">Niue, Statistics. *Niue 2022
Population and Housing Census Report*. Statistics Niue / Pacific
Community (SPC), Alofi, 2023, <https://sdd.spc.int/>.</span>

</div>

<div id="ref-office20202019" class="csl-entry">

<span class="csl-left-margin">224.
</span><span class="csl-right-inline">Office, Tokelau National
Statistics. *2019 Tokelau Population Count: Final Report*. Tokelau
National Statistics Office / Stats NZ, 2020,
<https://www.tokelau.org.nz/>.</span>

</div>

<div id="ref-stsee2024recensement" class="csl-entry">

<span class="csl-left-margin">225.
</span><span class="csl-right-inline">Statistique et des Etudes
Economiques (STSEE), Service Territorial de la. *Recensement de La
Population 2023 a Wallis-Et-Futuna*. STSEE / INSEE, Mata-Utu, 2024,
<https://www.statistique.wf/>.</span>

</div>

</div>

# Footnotes

Note 1. Throughout AUSTRAL, Hawai’i, Palmyra Atoll and American Samoa
are assigned to the neighbouring North American and Central Pacific
CENTAUR domain, while Maluku (including Seram, Halmahera, Kai and Aru)
is assigned to the Southeast Asian MANDALA domain; Raja Ampat and the
entire island of New Guinea remain unified inside AUSTRAL to preserve
biogeographic and ethnographic continuity across Sahul.

Note 2. Numerical conventions follow European decimal commas (58,88),
full-stop thousands grouping (69.018), semantic magnitude suffixes (k
and M) and non-Oxford British English spelling. Pre-Common Era dates
omit thousands punctuation (10000BC), while Common Era benchmarks
through 1500AD carry attached AD suffixes (1AD, 1000AD, 1500AD).

Note 3. Dual reporting of reconciled pan-Oceanic totals (52,09M in 2025)
alongside 5-arcminute continental-insular raster sums (51,32M in 2025)
preserves exact accounting for sub-pixel Micronesian and Polynesian
coral atolls without artificially inflating neighbouring pelagic cells
or distorting large-island population densities.

Note 4. Three-phase metropolitan reconciliation separates metropolitan
statistical areas (55 units), standalone cities and towns (23.909 units)
and subordinate suburban councils (2.449 units) so that Australian and
New Zealand outer-suburban local government areas remain available for
intra-urban research while avoiding rank-size distortion in pan-Oceanic
Zipf regressions.
