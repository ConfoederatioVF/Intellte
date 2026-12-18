Studies on Population
================
Aust Kätzchen
23 November 2026















- [Abstract](#abstract)
- [Background](#background)
- [Methodology](#methodology)
  - [Nineteen-Chapter Architecture and Territorial
    Masking](#nineteen-chapter-architecture-and-territorial-masking)
  - [Dual-Prior Substratum and Matérn Residual
    Kriging](#dual-prior-substratum-and-matérn-residual-kriging)
  - [Seventeen-Regime Historical GIS
    Architecture](#seventeen-regime-historical-gis-architecture)
  - [Settlement Gazetteers and Metropolitan
    Reconciliation](#settlement-gazetteers-and-metropolitan-reconciliation)
- [Testing and Validation](#testing-and-validation)
- [Results](#results)
  - [Holocene Growth and Mid-Holocene Contraction
    (10000BC-1532AD)](#holocene-growth-and-mid-holocene-contraction-10000bc-1532ad)
  - [Conquest Collapse and Viceregal Geography
    (1525-1830)](#conquest-collapse-and-viceregal-geography-1525-1830)
  - [Republican Expansion and Divergence
    (1820-2025)](#republican-expansion-and-divergence-1820-2025)
  - [Benchmarking against Global
    Compendia](#benchmarking-against-global-compendia)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Appendix](#appendix)
  - [Territorial Scope Harmonisation](#territorial-scope-harmonisation)
- [Sources](#sources)

# Abstract

Reconstructing long-run human settlement across Andean South America,
Colombia, Venezuela, the Southern Cone and the South Atlantic islands
requires combining prehistoric radiocarbon series, national
archaeological heritage registers, Inca provincial tribute inventories,
Spanish colonial *visitas* and *padrones*, early republican departmental
counts and contemporary national censuses. Global gridded databases such
as HYDE and KK10 distribute historical country totals across 5-arcminute
surfaces through environmental suitability rules and fractional
allocation [\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-Kaplan2011),
whereas canonical global demographic compendia aggregate continental
trajectories onto modern sovereign state outlines
[\[3\]](#ref-McEvedyJones1978)[\[4\]](#ref-Maddison2001). Across the
Andean cordillera and the Southern Cone, where pre-Columbian polities
spanned vertical ecological tiers, Bourbon viceregal boundaries shifted
repeatedly and nineteenth-century wars redrew coastal and interior
frontiers, projecting modern borders and flat elevation penalties
backward across millennia produces persistent spatial distortions. QUIPU
addresses these distortions across 8,05M km² covering Colombia,
Venezuela excluding Essequibo, Ecuador, Peru, Andean Bolivia (La Paz,
Oruro, Potosí, Cochabamba, Chuquisaca and Tarija), Chile excluding
Easter Island, Argentina, Uruguay, the Falkland Islands, South Georgia
and the South Sandwich Islands from 10000BC to 2025.

QUIPU integrates 19 chronological and regional chapters (17 primary
areal-masked modules plus two thematic highland Bolivian and Charcas
modules) paired with coordinate-anchored settlement gazetteers,
supported by 349 archived open-access scholarly PDFs (313 across the 17
primary modules), 45.414 chapter-level settlement records and 3.714
sub-administrative historical GIS enumerations spanning 17
non-anachronistic territorial regimes across all 118 Common Era HYDE
time steps from 0AD to 2025. For pre-statistical epochs, QUIPU combines
101.856 deduplicated archaeological sites drawn from 26 primary
institutional registers and regional monographs (98,66% institutional
provenance, 0% crowd-sourced records, representing a 74,29-fold
expansion over the 1.371-site radiocarbon baseline) with a
non-stationary Matérn ($\nu = 3/2$) residual kriging surface across
2.238 domestic geodesic Voronoi catchments, 102 eastern frontier buffer
catchments and 105.806 valid 5-arcminute cells
[\[5\]](#ref-PaciorekSchervish2006). A tropical Andean elevation profile
preserves dense settlement in high-altitude inter-Andean basins such as
the Sabana de Bogotá, Quito, Cusco and the Titicaca Altiplano while
suppressing uninhabitable glaciers above 4.650 m and hyper-arid Atacama
deserts. From 1600 to 2025, pycnophylactic dasymetric scaling across
HGIS de las Indias viceregal districts, pre-War of the Pacific borders,
CONICET Argentine departmental maps (1869-2022), pre-1974 IPUMS Chilean
provinces and contemporary national statistical divisions conserves
administrative mass to a worst unit relative error of
$5,33 \times 10^{-8}$ across 102 scaled years
[\[6\]](#ref-Tobler1979)[\[7\]](#ref-Stangl2020)[\[8\]](#ref-CONICET2023).

Across the 8,05M km² gridded domain, reconstructed population rose from
435,5k in 10000BC and 1,07M in 6000BC to a mid-Holocene contraction of
655,1k in 5000BC, recovering to 1,13M by 3000BC, 1,71M by 1000BC and
2,40M in 1AD. Formative and horizon-era urbanism carried gridded totals
to 3,36M in 1000AD and 5,14M in 1500AD, while primary regional
ethnohistorical reconstructions place late pre-contact Andean population
near 12,05M in 1525 before Old World epidemics reduced the region to
2,60M by 1650 [\[9\]](#ref-Cook1981)[\[10\]](#ref-Denevan1992). Within
the continuous gridded series, colonial contraction and fiscal
reorganisation held totals between 4,65M in 1600, 4,96M in 1700 and a
late colonial trough of 3,88M in 1780, rising to 4,22M at independence
in 1820 and 7,51M in 1870. Full sub-administrative census integration
and Atlantic mass immigration then propelled domain totals to 17,79M in
1890, 21,33M in 1900, 31,34M in 1920, 59,38M in 1950, 135,53M in 1990
and 214,19M in 2025, tracing a five-century spatial rotation from the
high Andean interior toward Pacific coastal capitals, Caribbean
corridors and the Rioplatense littoral.

<img src="figures/quipu_areal_coverage_hero.png" width="100%" style="display: block; margin: auto;" />

# Background

Long-term spatial demography along the western cordillera and southern
cone of South America confronts three structural challenges that
distinguish it sharply from temperate Eurasia and lowland Amazonia. The
first challenge is vertical ecology. Unlike the broad rain-fed plains of
northern Europe or the fluvial floodplains of East Asia, human
settlement across the tropical Andes inverted lowland altitude rules for
more than four millennia through archipelagos of vertical ecological
control [\[11\]](#ref-Murra1972). Dense agricultural and pastoral
polities concentrated in inter-Andean valleys and high basins between
2.000 m and 4.000 m - including the Muisca Altiplano Cundiboyacense, the
Quito and Cuenca basins, the Mantaro and Vilcanota valleys and the Lake
Titicaca Altiplano - alongside artificially irrigated desert oases along
the Peruvian Pacific coast
[\[12\]](#ref-Moseley2001)[\[13\]](#ref-DAltroy2015)[\[14\]](#ref-Stanish2003).
Standard global suitability models that apply uniform monotonic
elevation penalties suppress these core Andean population centres while
over-allocating people into steep eastern montane forests or sparsely
inhabited Llanos and Gran Chaco savannas
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-Kaplan2011).

The second challenge is the sheer magnitude and regional asymmetry of
the sixteenth-century demographic collapse following European contact.
Across the former territories of Tawantinsuyu, New Granada, Quito and
central Chile, waves of smallpox, measles, typhus and influenza arrived
ahead of or alongside Spanish military expeditions, compounded by forced
resettlement (*reducciones*), civil wars and colonial mining drafts such
as the Potosí *mita*
[\[9\]](#ref-Cook1981)[\[15\]](#ref-Cook1998)[\[16\]](#ref-Newson1995)[\[17\]](#ref-LiviBacci2006)[\[18\]](#ref-contrerascarranza2020crisis)[\[19\]](#ref-mumford2012vertical).
Coastal valleys of Peru and northern Colombia lost more than 80% to 90%
of their pre-contact inhabitants within a century, whereas highland
agrarian basins declined by 50% to 75% and began recovering earlier in
the seventeenth and eighteenth centuries
[\[10\]](#ref-Denevan1992)[\[20\]](#ref-SanchezAlbornoz1974)[\[21\]](#ref-SanchezAlbornoz2014).
Meanwhile, unsubdued southern Mapuche lands south of the Biobío River
and equestrian hunter-gatherer frontiers across the Pampas and Patagonia
remained outside effective colonial enumeration until the late
nineteenth century
[\[22\]](#ref-boccara1999poder)[\[23\]](#ref-dillehay2016reflections).

The third challenge is profound political and cartographic discontinuity
across five centuries. Pre-Columbian South America knew no modern
sovereign borders; the Inca imperial road network (*Qhapaq Ñan*) linked
Chinchaysuyu in modern southern Colombia and Ecuador to Qullasuyu in
highland Bolivia, northern Chile and northwest Argentina
[\[13\]](#ref-DAltroy2015)[\[24\]](#ref-Rostworowski1999)[\[25\]](#ref-bernalvelez2020limites).
Under Habsburg and Bourbon administration, spatial organisation pivoted
successively between the Viceroyalty of Peru (1542), the Viceroyalty of
New Granada (re-established in 1739), the Viceroyalty of the Río de la
Plata (1776), the Captaincy General of Venezuela (1777) and the Bourbon
Intendancies of the 1780s
[\[7\]](#ref-Stangl2020)[\[26\]](#ref-TovarPinzon1994)[\[27\]](#ref-Lombardi1976).
After independence, the War of the Pacific (1879-1884) transferred
Bolivia’s coastal Atacama province (Litoral) and Peru’s southern
provinces of Tarapacá and Arica to Chile; Argentine military campaigns
and National Territory laws progressively provincialised Patagonia and
the Chaco between 1884 and 1990; the 1941 Peru-Ecuador Rio Protocol
adjusted Amazonian frontiers; and Chile reorganised its 25 historic
provinces into 13 regions in 1974, 15 in 2007 and 16 in 2018
[\[8\]](#ref-CONICET2023)[\[28\]](#ref-Schvitz2022)[\[29\]](#ref-IPUMS2024)[\[30\]](#ref-INEChile2024).
Projecting twenty-first-century national or provincial boundaries
backward onto 1780 or 1870 introduces glaring border cliffs across
territories that belonged to entirely different fiscal and demographic
regimes.

QUIPU resolves these problems by constructing a bottom-up
spatial-demographic synthesis across 8,05M km² spanning 19 chronological
and regional chapters. Strict external boundary conventions prevent
double counting with neighbouring continental projects: Panama is
excluded and assigned to JAGUAR; the Essequibo territory east of
Venezuela’s de facto border, lowland Bolivian departments (Santa Cruz,
El Beni and Pando) and Amazonian Peruvian regions (Loreto, Ucayali,
Madre de Dios, San Martín and Amazonas) belong to PRETA, leaving
western/Andean Bolivia and the 21 coastal and Andean regions of Peru
consolidated in QUIPU; and Easter Island (Rapa Nui) and Salas y Gómez
west of 95°W belong to AUSTRAL. Along the shared eastern
Andean-Amazonian seam, 102 frontier buffer catchments from PRETA
condition the kriging covariance matrix so that spatial density
transitions smoothly across the eastern cordillera without artificial
edge effects.

# Methodology

## Nineteen-Chapter Architecture and Territorial Masking

To maintain territorial and archival coherence from late Pleistocene
foraging to contemporary censuses, QUIPU partitions its 8,05M km²
spatial footprint into 17 primary areal-masked modules across three
thematic eras - Pre-Columbian South America (Chapters 1-4), Colonial
Viceroyalties and Conquest (Chapters 5-8) and Post-Independence
Republics and South Atlantic Islands (Chapters 9-17) - complemented by
two thematic Bolivian Highland and Colonial Charcas modules (Chapters
18-19), as summarised in Table 1 and Figure 1. Every chapter owns a
dedicated vector or equal-area territorial partition, a primary
literature review, a coordinate-anchored settlement gazetteer and an
archived library of 18 to 19 open-access scholarly PDFs (349 archival
PDFs across all 19 chapters, including 313 across the 17 primary
4320x2160 pixel equal-area chapters).

The four primary Pre-Columbian chapters reconstruct human geography
before European contact without imposing modern sovereign polygons,
supplemented by Chapter 18 on the Bolivian Highlands (312 settlement
records). Chapter 1 covers the Northern Andes and Caribbean littoral
across Colombia, Venezuela and coastal-highland Ecuador (10000BC-1500AD,
2,04M km², 5 watershed sub-regions). Chapter 2 tracks the Central Andes
from the Peruvian north coast to the Bolivian Altiplano and Titicaca
Basin up to Inca imperial expansion (10000BC-1438AD, 2,23M km², 6
sub-regions). Chapter 3 isolates the Inca Empire (Tawantinsuyu) across
its four *suyus* - Chinchaysuyu, Antisuyu, Cuntisuyu and Qullasuyu -
plus the Cusco imperial core during its rapid territorial zenith
(1438-1532, 2,02M km², 5 sub-regions). Chapter 4 spans the Pre-Columbian
Southern Cone across the Atacama, central Chile, Araucanía, northwest
Argentina, the Pampas, Uruguay and Patagonia (10000BC-1500AD, 3,77M km²,
7 sub-regions).

The four primary Colonial chapters trace institutional restructuring
from conquest through independence, paired with Chapter 19 on Colonial
Upper Peru in Charcas (258 settlement records). Chapter 5 focuses
specifically on the epidemiological shock, encomienda tribute
contraction and Toledan *reducciones* across the Andean core (1525-1650,
4,01M km², 6 sub-regions). Chapter 6 documents the Viceroyalty of Peru
and Upper Peru (Audiencia de Charcas), tracing Potosí mining migration,
Huancavelica mercury drafts and Bourbon intendancy enumerations
(1542-1825, 1,93M km², 11 sub-regions). Chapter 7 covers the Viceroyalty
of New Granada and the Captaincy General of Venezuela across Santa Fe,
Quito, Popayán, Cartagena and Caracas (1538-1830, 2,71M km², 8
sub-regions). Chapter 8 spans the Captaincy General of Chile, the
Viceroyalty of the Río de la Plata and the Banda Oriental across
colonial *cabildos*, Jesuit reductions and the southern
Araucanian-Pampean frontier (1536-1830, 3,57M km², 8 sub-regions).

Finally, Chapters 9 through 17 follow the nine post-independence
jurisdictions at full first-level administrative resolution from early
republican censuses to 2025: Colombia (33 divisions, 1,18M km²),
Venezuela (25 divisions, 954,6k km²), Ecuador (24 provinces, 272,9k
km²), Peru (21 coastal and Andean regions, 1,33M km²), Andean Bolivia (6
highland and valley departments, 459,9k km²), Chile (16 regions, 822,9k
km²), Argentina (24 jurisdictions, 2,82M km²), Uruguay (19 departments,
183,9k km²) and the Falklands and South Atlantic Islands (4 territorial
units, 27,7k km²).

| Ch. | Regional or Chronological Module | Span | Area (km²) | Zones | Setts | HGIS |
|:---|:---|:---|:---|:---|:---|:---|
| **01** | Pre-Columbian Northern Andes and Caribbean Coast | 10000BC-1500 | 2,04M | 5 | 2.139 | 0 |
| **02** | Pre-Columbian Central Andes | 10000BC-1438 | 2,23M | 6 | 3.139 | 0 |
| **03** | The Inca Empire (Tawantinsuyu) | 1438-1532 | 2,02M | 5 | 3.130 | 0 |
| **04** | Pre-Columbian Southern Cone | 10000BC-1500 | 3,77M | 7 | 1.759 | 0 |
| **05** | Spanish Conquest and Demographic Collapse in the Andes | 1525-1650 | 4,01M | 6 | 3.859 | 49 |
| **06** | Viceroyalty of Peru and Upper Peru | 1542-1825 | 1,93M | 11 | 2.496 | 264 |
| **07** | Viceroyalty of New Granada | 1538-1830 | 2,71M | 8 | 2.289 | 210 |
| **08** | Chile, the Río de la Plata and the Banda Oriental | 1536-1830 | 3,57M | 8 | 1.131 | 84 |
| **09** | Colombia after Independence | 1819-2026 | 1,18M | 33 | 5.018 | 520 |
| **10** | Venezuela after Independence | 1830-2026 | 954,6k | 25 | 2.435 | 388 |
| **11** | Ecuador after Independence | 1830-2026 | 272,9k | 24 | 1.449 | 340 |
| **12** | Andean & Coastal Peru after Independence | 1821-2026 | 1,33M | 21 | 6.465 | 407 |
| **13** | Andean Bolivia after Independence | 1825-2026 | 459,9k | 6 | 1.660 | 102 |
| **14** | Chile after Independence | 1818-2026 | 822,9k | 16 | 2.738 | 323 |
| **15** | Argentina after Independence | 1810-2026 | 2,82M | 24 | 3.892 | 371 |
| **16** | Uruguay after Independence | 1830-2026 | 183,9k | 19 | 574 | 298 |
| **17** | The Falklands and South Atlantic Islands | 1764-2026 | 27,7k | 4 | 62 | 72 |
| **18** | Pre-Columbian Bolivian Highlands | 10000BC-1535 | 0 | 6 | 312 | 0 |
| **19** | Colonial Upper Peru (Charcas) | 1535-1825 | 0 | 6 | 258 | 0 |

Itinerary of the 19 QUIPU chapters showing chronological spans,
equal-area footprints, sub-regional zones, settlement records and
historical GIS sub-administrative enumerations.

## Dual-Prior Substratum and Matérn Residual Kriging

Pre-statistical spatial population surfaces (10000BC through 1500AD, as
well as continuous rural disaggregation inside post-1600 administrative
polygons) are generated through non-stationary Matérn ($\nu = 3/2$)
residual kriging over geodesic Voronoi catchments, anchored
simultaneously on dual HYDE 3.2 and KK10 anthropogenic land-use priors
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-Kaplan2011)[\[5\]](#ref-PaciorekSchervish2006).
Dual-prior conditioning mitigates two complementary biases: HYDE
captures high-resolution contemporary environmental suitability and
historical national trajectories, whereas KK10 retains higher
pre-industrial land-clearance potential across fertile inter-Andean and
subtropical river corridors where early twentieth-century deforestation
had not yet occurred.

The spatial substratum partitions the QUIPU landmass into 2.238 domestic
geodesic Voronoi catchments (median catchment radius 27,84 km,
90th-percentile radius 50,24 km, spanning 105.806 valid 5-arcminute
cells), augmented by 102 frontier buffer catchments from PRETA within a
265 km conditioning halo. Into these catchments, QUIPU ingests 101.856
unique archaeological sites from 31 source series, of which 26 are
primary national heritage registers or peer-reviewed regional monographs
supplying 100.495 sites (98,66% institutional provenance), 1.361 sites
derive from curated radiocarbon databases (XRONOS, c14bazAAR and p3k14c)
and exactly 0 sites (0%) originate from crowd-sourced web compilations.
National heritage agencies provide 65.039 sites - led by Peru’s Ministry
of Culture SIGDA and Qhapaq Ñan inventories (25.248 sites), Colombia’s
ICANH National Archaeological Atlas and Bogotá IDECA cadastre (19.070
sites), Chile’s Consejo de Monumentos Nacionales accredited,
complementary and preliminary registers (17.937 sites) and Argentina’s
CONICET IDACOR and IGN heritage layers (2.784 sites)
[\[8\]](#ref-CONICET2023)[\[31\]](#ref-SIGDA2024)[\[32\]](#ref-ICANH2024)[\[33\]](#ref-CMN2024).
Peer-reviewed regional survey monographs contribute a further 35.456
sites, anchored by the University of Pittsburgh Comparative Archaeology
Database (CADB) surveys for Colombia, Muisca highlands, Ecuador and
Bolivian Wankarani (31.264 sites), Chile’s IMFD ARKG register (2.368
sites), Colombian Col14 and Tairona compilations (1.104 sites), Peruvian
Loreto Amazonian surveys (335 sites), Andean hillfort catalogues,
Bolivian radiocarbon compilations and Titicaca-Tiwanaku chronologies
[\[34\]](#ref-CADBPitt2024)[\[35\]](#ref-Coomes2021)[\[36\]](#ref-Arkush2011)[\[37\]](#ref-Marsh2019)[\[38\]](#ref-Capriles2023BRD)[\[39\]](#ref-McAndrews2005)[\[40\]](#ref-Marsh2023Tiwanaku).

Each site is mapped onto eight pre-Columbian chronological horizons
spanning 13000BC to 1532AD: Palaeoindian and Early Holocene
(13000-6000BC, 1.313 sites), Middle Holocene Archaic (6000-3000BC, 1.425
sites), Late Archaic and Initial Period (3000-1000BC, 2.505 sites),
Early Horizon and Formative (1000-1BC, 7.139 sites), Early Intermediate
Regional Cultures (1-600AD, 5.311 sites), Middle Horizon States
(600-1000AD, 4.948 sites), Late Intermediate Chiefdoms (1000-1438AD,
14.962 sites) and Late Horizon Tawantinsuyu (1438-1532AD, 9.152 sites).
Before kriging, three domain-specific spatial corrections are applied.

First, a tropical Andean elevation profile lifts the standard lowland
altitude barrier so that inter-Andean basins between 750 m and 4.000 m
retain full agricultural habitability while extreme glaciated peaks
above 4.650 m are masked strictly to zero. Second, arid taphonomic
correction moderates differential preservation bias between hyper-arid
Pacific desert valleys - where adobe walls and organic remains survive
almost indefinitely - and humid cloud forests or northern Andean montane
valleys where rapid vegetation growth obscures surface remains. Third,
urban salvage debiasing masks modern metropolitan footprints (using a
2-cell urban buffer around contemporary built-up cores) so that rescue
archaeology around Bogotá, Lima, Quito, Santiago and Buenos Aires does
not artificially inflate prehistoric densities around modern capitals.

For each chronological horizon, weighted least-squares (WLS) regression
first removes baseline trend covariates - habitability ($\beta_0$),
natural land cover ($\beta_1$), ecological productivity ($\beta_2$),
fluvial proximity ($\beta_3$) and coastal proximity ($\beta_4$) - after
which catchment residuals are interpolated via a nested non-stationary
Matérn ($\nu = 3/2$) covariance function with short-range weight
$c_1 = 0,80$ ($\tau_1 = 1,35$, effective short range 48,21 km to 76,76
km) and long-range weight $c_2 = 0,20$ ($\tau_2 = 2,9025$).

## Seventeen-Regime Historical GIS Architecture

Across all 118 Common Era HYDE time steps from 0AD to 2025, QUIPU
replaces backward-projected contemporary borders with a 17-regime
historical GIS polygon architecture containing 3.714 scraped
sub-administrative census rows (Table 2). Polygon assembly obeys a
strict z-index provenance hierarchy: contemporary geoBoundaries and
Natural Earth Admin-1 layers ($z = 9$) govern late twentieth-century and
twenty-first-century snapshots only; IPUMS International historical
census polygons ($z = 8$) preserve Chile’s 25 pre-1974 provinces and
pre-1883 northern frontier; CONICET Argentina ($z = 7$) supplies exact
Argentine departmental and provincial geometries for 1869, 1895, 1914,
1947, 1970 and 2022; CShapes 2.0 ($z = 6$) enforces sovereign
international boundary changes between 1886 and 2019; Werner Stangl’s
HGIS de las Indias ($z = 5$) supplies colonial Audiencias, Gobernaciones
and Bourbon Intendancies from 1600 to 1820; HydroBASINS Level 4
watersheds ($z = 4$) partition pre-Columbian ecological basins;
OpenHistoricalMap ($z = 3$) defines pre-contact polities, Tawantinsuyu,
pre-War of the Pacific Bolivian Litoral and Peruvian Tarapacá-Arica; and
coastal de jure and de facto layers ($z = 2$ and $z = 1$) serve strictly
as lowest-priority fallbacks
[\[7\]](#ref-Stangl2020)[\[8\]](#ref-CONICET2023)[\[28\]](#ref-Schvitz2022)[\[29\]](#ref-IPUMS2024)[\[41\]](#ref-LehnerGrill2013)[\[42\]](#ref-OHM2024)[\[43\]](#ref-Runfola2020).

Every polygon in every post-1500 raster undergoes iterative
pycnophylactic mass-conserving dasymetric allocation
[\[6\]](#ref-Tobler1979). Continuous kriged and environmental weights
govern cell-level spatial texture inside each historical province,
intendancy or department, while iterative multiplicative scaling
constrains the summed population of every administrative unit and every
sovereign state to match its recorded archival enumeration without
introducing scanline glitches or pixel leakage across boundaries.

| Regime (Span) | Steps | Units | Primary Historical Geometries and Sources |
|:---|:---|:---|:---|
| **0AD (0-400AD)** | 5 | 86 | HydroBASINS Level 4 watersheds and regional cultural basins |
| **600AD (500-900AD)** | 5 | 86 | HydroBASINS Level 4; OHM Wari, Tiwanaku and early Andean polities |
| **1100AD (1000-1300AD)** | 4 | 86 | HydroBASINS Level 4; OHM Chimú, Muisca and Aymara realms |
| **1400AD (1400AD)** | 1 | 91 | HydroBASINS Level 4; OHM Late Intermediate states and early Cusco |
| **1500AD (1500AD)** | 1 | 83 | OHM Tawantinsuyu (1438-1533), Muisca Confederation and watersheds |
| **1600 (1600)** | 1 | 54 | HGIS de las Indias 1600 Habsburg Viceroyalty of Peru and Audiencias |
| **1750 (1700-1770)** | 8 | 54 | HGIS de las Indias 1750 New Granada (1739) and Peru viceroyalties |
| **1780 (1780-1810)** | 4 | 63 | HGIS de las Indias 1780 Bourbon Intendancies, Río de la Plata, Venezuela |
| **1820 (1820-1830)** | 2 | 64 | HGIS de las Indias 1820 independence era and Gran Colombia transition |
| **1870 (1840-1880)** | 5 | 201 | CONICET Arg. 1869; IPUMS pre-1883 Chile; OHM Bolivian Litoral and Tarapacá |
| **1890 (1890-1910)** | 3 | 200 | CONICET Arg. 1895; CShapes 1890 post-War of the Pacific; IPUMS Chile |
| **1920 (1920-1930)** | 2 | 200 | CONICET Arg. 1914; CShapes 1920; IPUMS pre-1974 Chile; ADM1 censuses |
| **1950 (1940-1954)** | 6 | 200 | CONICET Arg. 1947; CShapes 1950 (post-Chaco and Rio Protocol); ADM1 |
| **1970 (1955-1973)** | 19 | 199 | CONICET Arg. 1970; CShapes 1970; IPUMS Chile 25 provinces (pre-1974) |
| **2000 (1974-2006)** | 33 | 186 | Chile 13-region system (1974); CONICET Arg. 24 units; geoBoundaries ADM1 |
| **2010 (2007-2017)** | 11 | 190 | Chile 15-region reform (2007); CONICET Arg. 2010; geoBoundaries ADM1 |
| **2025 (2018-2025)** | 8 | 191 | Chile 16-region reform (2018); CONICET Arg. 2022; geoBoundaries ADM1 |

Strictly non-anachronistic 17-regime historical GIS sub-administrative
architecture spanning all 118 Common Era HYDE steps from 0AD to 2025.

## Settlement Gazetteers and Metropolitan Reconciliation

Across all 19 chapters, coordinate-anchored settlement gazetteers follow
an evidence-only inclusion protocol yielding 45.414 chapter-level
settlement records. Pre-Columbian chapters anchor monumental centres and
nucleated habitation sites directly on radiocarbon-dated excavations and
regional survey catalogues - including Monte Verde, Caral-Supe, Chavín
de Huántar, Tiwanaku, Huari, Chan Chan, Cusco, Pachacamac, Tunja, Bacatá
and Ciudad Perdida
[\[12\]](#ref-Moseley2001)[\[13\]](#ref-DAltroy2015)[\[44\]](#ref-Dillehay2008)[\[45\]](#ref-Shady2001)[\[46\]](#ref-bauer2004ancient)[\[47\]](#ref-hyslop1990inka)[\[48\]](#ref-Kolata1993)[\[49\]](#ref-Janusek2008).
Colonial chapters ingest town-level counts from HGIS de las Indias
*demografía de lugares*, Toledo *visitas* and late Bourbon
ecclesiastical *padrones*
[\[7\]](#ref-Stangl2020)[\[9\]](#ref-Cook1981)[\[26\]](#ref-TovarPinzon1994)[\[27\]](#ref-Lombardi1976)[\[50\]](#ref-SanchezAlbornoz1978)[\[51\]](#ref-villamarin2019colonial).
Post-independence chapters link national municipal censuses from DANE,
INE Venezuela, INEC Ecuador, INEI Peru, INE Bolivia, INE Chile, INDEC
Argentina, INE Uruguay and the Falkland Islands Government
[\[30\]](#ref-INEChile2024)[\[52\]](#ref-DANE2024)[\[53\]](#ref-INEVenezuela2024)[\[54\]](#ref-INEC2023)[\[55\]](#ref-INEI2024)[\[56\]](#ref-INEBolivia2024)[\[57\]](#ref-INDEC2023)[\[58\]](#ref-INEUruguay2024)[\[59\]](#ref-FalklandGov2021)[\[60\]](#ref-Dalence1851)[\[61\]](#ref-Islands2020South).

Three-phase metropolitan reconciliation ensures consistent urban
accounting across rapidly expanding nineteenth- and twentieth-century
capitals. Phase 1 harmonises historical spelling variants and
colonial-to-republican renamings within a 25 km matching radius (such as
Santa Fe de Bogotá to Bogotá, Chuquisaca to Sucre and Santísima Trinidad
to Buenos Aires). Phase 2 separates municipal cores from metropolitan
agglomerations (Gran Buenos Aires, Gran Santiago, Lima-Callao, Región
Metropolitana de Bogotá and Gran Caracas) so that suburban conurbation
growth is neither double counted against inner municipalities nor lost
when suburban *partidos* or *comunas* split. Phase 3 cross-checks summed
settlement hierarchies against sub-administrative provincial census
totals in every benchmark year to confirm urban primacy ratios remain
consistent with national statistical yearbooks.

# Testing and Validation

Quantitative quality assurance across QUIPU rests on four independent
diagnostic pillars: multi-repository archaeological provenance coverage,
Matérn residual variogram calibration, pycnophylactic sub-administrative
mass conservation and optical cartographic inspection (Table 3 and
Figure 2).

First, archaeological substratum provenance achieves 100% tier
compliance across all three macro-jurisdictions (Table 4). Across the
2.238 domestic catchments, 1.599 catchments contain documented
archaeological sites (71,45% catchment occupancy, spanning 8.996
documented 5-arcminute site pixels across 105.806 valid cells), while
the remaining sparsely inhabited catchments - concentrated in high
Patagonian icefields, hyper-arid Atacama interior salt flats and flooded
Llanos interfluves - are conditioned smoothly by neighbouring catchment
residuals and dual HYDE-KK10 environmental priors. Total domestic site
counts reach 101.856 unique records, expanding the 1.371-site global
radiocarbon baseline by a factor of 74,29. Regional institutional share
stands at 99,77% in the Northern Andes (51.428 sites across Colombia,
Venezuela and Ecuador), 98,48% in the Central Andes (26.445 sites across
Peru and the Titicaca Basin) and 96,50% in the Southern Cone (23.983
sites across Chile, Argentina and Uruguay), with zero crowd-sourced
sites in every jurisdiction.

Second, nested Matérn ($\nu = 3/2$) residual variogram fitting attains
close statistical agreement across all eight pre-Columbian chronological
horizons (Figure 2, Panel A and Table 5). Dimensionless short-range and
long-range scale parameters converge at $\tau_1 = 1,35$ and
$\tau_2 = 2,9025$ across 9 logarithmic lag bins ($u$ from 0,67 to
12,70). Residual $R^2$ reaches 0,9993 to 0,9994 across six horizons
(Palaeoindian through Early Intermediate, plus Late Horizon
Tawantinsuyu) and 0,9802 to 0,9807 during the Middle Horizon and Late
Intermediate periods, where sharp nucleated urban clustering around
Wari, Tiwanaku, Chan Chan and Muisca chiefdoms elevates the local
nugget-to-sill ratio from 0,04 to 0,22. WLS covariate weights track the
historical shift from mobile foraging to complex urbanism: baseline
habitability weight $\beta_0$ declines from 0,1868 in the Palaeoindian
horizon to 0,0252 under Tawantinsuyu, whereas coastal proximity
($\beta_4$ from 0,0904 to 0,1020) and fluvial proximity ($\beta_3$ from
0,0393 to 0,0890) remain persistently positive across every epoch, with
natural cover ($\beta_1$) and ecological productivity ($\beta_2$) held
at 0,0100.

Third, automated pycnophylactic mass-conservation testing across all 102
scaled post-1500 Common Era rasters (1600 to 2025) passes without
exception (Table 6). Across every active sub-administrative polygon -
rising from 53 active colonial units in 1600-1750 to 58 units in 1800,
196 units in 1850-1870, 195 units in 1890-1950 and 181 to 186 units in
1990-2020 - the worst unit-level relative error between summed raster
cells and archival census targets is $5,33 \times 10^{-8}$, and the
worst sovereign country-level relative error is $3,18 \times 10^{-8}$.
Direct sub-administrative census constraints expand from 36 units in
1800 and 97 units in 1850 to 165 units by 1870 and 172 to 180 units
throughout the twentieth and twenty-first centuries. All 118 Common Era
boundary snapshots register 100% spatial coverage of the QUIPU landmass
with zero scanline polygon-fill glitches.

Fourth, optical cartographic inspection of multi-period kriged rasters
and local log-gradient maps (Figure 2, Panels C and D) confirms crisp
physical relief along Peruvian coastal irrigation valleys, the Lake
Titicaca Altiplano, the Magdalena-Cauca corridor and the Chilean Central
Valley, clean suppression of hyper-arid Atacama cores and Andean peaks
above 4.650 m, zero rectilinear grid artefacts and zero anachronistic
twentieth-century international border cliffs in pre-1900 surfaces.

<img src="figures/quipu_kriging_diagnostics.png" width="100%" height="0.39\textheight" style="display: block; margin: auto;" />

| Diagnostic Metric | Observed Value | Benchmark Criterion |
|:---|:---|:---|
| **Unique domestic archaeological sites** | 101.856 (26 primary sources) | Regional register saturation |
| **Expansion over radiocarbon baseline (1.371 sites)** | 74,29x | \>= 10x baseline |
| **Primary institutional provenance share** | 98,66% (100.495 sites) | \>= 85% regional |
| **Crowd-sourced fallback site share** | 0% (0 sites) | \<= 10% crowd |
| **Dual HYDE and KK10 Voronoi catchments** | 2.238 domestic + 102 PRETA | Smooth frontier conditioning |
| **Active site-bearing domestic catchments** | 1.599 (71,45% occupancy) | Full Andean-Cone coverage |
| **Documented 5-arcminute site pixels** | 8.996 (of 105.806 valid) | High-resolution point anchor |
| **Nested Matérn scale parameters (short and long range)** | 1,35 and 2,9 | 0,8-1,6 short-range ratio |
| **Residual variogram fit across 8 horizons (R²)** | 0,98 to 0,999 | \>= 0,9 across horizons |
| **Pycnophylactic worst unit rel. error (102 yrs)** | 0,0000000533 | \<= 0,001 mass conservation |
| **Pycnophylactic worst country rel. error** | 0,0000000318 | \<= 0,001 mass conservation |
| **Jurisdiction tier compliance (all 3 tiers)** | 100% (3 of 3 pass) | 100% pass, 0 scanline bugs |

Quantitative diagnostics for QUIPU archaeological saturation, dual HYDE
and KK10 Matérn kriging and pycnophylactic sub-administrative mass
conservation.

| Macro-Jurisdiction | Total | National Reg. | Monographs | C14 DB | Instit. % | Sources |
|:---|:---|:---|:---|:---|:---|:---|
| **Northern Andes (COL, VEN, ECU)** | 51.428 | 19.070 | 32.238 | 120 | 99,77% | 9 |
| **Central Andes (PER and Titicaca)** | 26.445 | 25.248 | 795 | 402 | 98,48% | 8 |
| **Southern Cone (CHL, ARG, URY)** | 23.983 | 20.721 | 2.423 | 839 | 96,5% | 9 |
| **QUIPU Domain Total** | 101.856 | 65.039 | 35.456 | 1.361 | 98,66% | 26 |

Multi-repository archaeological site provenance across the three QUIPU
macro-jurisdictions showing zero crowd-sourced entries.

| Chronological Horizon | Span | Sites | Catchments | Range (km) | Resid. R² |
|:---|:---|:---|:---|:---|:---|
| **Palaeoindian and Early Holocene** | 13000-6000BC | 1.313 | 1.414 | 49,63 | 0,9994 |
| **Middle Holocene Archaic** | 6000-3000BC | 1.425 | 1.403 | 49,37 | 0,9993 |
| **Late Archaic and Initial Period** | 3000-1000BC | 2.505 | 1.438 | 51,73 | 0,9994 |
| **Early Horizon and Formative** | 1000-1BC | 7.139 | 1.473 | 48,25 | 0,9994 |
| **Early Intermediate Regional** | 1-600AD | 5.311 | 1.426 | 49,36 | 0,9994 |
| **Middle Horizon States** | 600-1000AD | 4.948 | 1.412 | 76,76 | 0,9802 |
| **Late Intermediate Chiefdoms** | 1000-1438AD | 14.962 | 1.431 | 75,7 | 0,9807 |
| **Late Horizon Tawantinsuyu** | 1438-1532AD | 9.152 | 1.395 | 48,21 | 0,9994 |

Pre-Columbian chronological horizon calibration parameters showing dated
site counts, active domestic catchments, effective short ranges and
residual variogram fit.

| Snapshot | Active Units | Census Units | Scaled Pop. | Max Unit Rel. Error |
|:---------|:-------------|:-------------|:------------|:--------------------|
| **1600** | 53           | 0            | 4,68M       | 0,000000015         |
| **1700** | 53           | 0            | 5,01M       | 0,0000000074        |
| **1750** | 53           | 0            | 4,35M       | 0,0000000054        |
| **1800** | 58           | 36           | 4,19M       | 0,0000000223        |
| **1850** | 196          | 97           | 6,11M       | 0,000000029         |
| **1870** | 196          | 165          | 7,55M       | 0,0000000267        |
| **1890** | 195          | 175          | 18,26M      | 0,0000000393        |
| **1900** | 195          | 177          | 22,04M      | 0,0000000343        |
| **1930** | 194          | 179          | 38,44M      | 0,0000000205        |
| **1950** | 195          | 180          | 59,27M      | 0,0000000272        |
| **1990** | 181          | 167          | 134,84M     | 0,0000000237        |
| **2000** | 181          | 167          | 157,33M     | 0,0000000315        |
| **2010** | 185          | 171          | 180,32M     | 0,0000000206        |
| **2020** | 186          | 172          | 205,18M     | 0,0000000383        |

Pycnophylactic mass-conservation audit across representative historical
GIS snapshots from 1600 to 2020.

# Results

## Holocene Growth and Mid-Holocene Contraction (10000BC-1532AD)

Across the 12.000-year trajectory reconstructed in QUIPU (Figure 3 and
Table 7), prehistoric South American population did not expand along a
smooth exponential curve. Terminal Pleistocene and Early Holocene
foragers - anchored archaeologically at Monte Verde in southern Chile,
Paiján along the Peruvian north coast, Guitarrero and Lauricocha in the
central sierra, Tequendama and Aguazuque on the Bogotá plateau, Arroyo
Seco 2 in the Pampean grasslands and early Fishtail occupations in
Patagonia - increased steadily across the 8,05M km² domain from 435,5k
inhabitants in 10000BC (0,05 inhabitants/km²) to 539,4k in 8000BC and
1,07M by 6000BC
[\[44\]](#ref-Dillehay2008)[\[62\]](#ref-Goldberg2016)[\[63\]](#ref-trianavega2019analisis)[\[64\]](#ref-scabuzzo2024bioarqueologia)[\[65\]](#ref-borrero1998peopling).
Maritime upwelling along the Humboldt Current supported unusually dense
sedentary coastal communities such as Las Vegas in Ecuador and the
Chinchorro fisher-gatherers of northern Chile and southern Peru well
before ceramic agriculture [\[66\]](#ref-nunez2010sequential).

Between 6000BC and 4000BC, however, the gridded series captures a
pronounced mid-Holocene demographic contraction, falling from 1,07M in
6000BC to 655,1k in 5000BC before recovering modestly to 760,8k in
4000BC. This 38,5% trough aligns closely with continental radiocarbon
summed probability syntheses documenting aridification across the
central Andean Altiplano, Atacama desert margins and northern Andean
basins during the mid-Holocene climatic anomaly
[\[62\]](#ref-Goldberg2016)[\[67\]](#ref-RirisArroyoKalin2019)[\[68\]](#ref-gorbahn2013middle)[\[69\]](#ref-gayo2012hydroclimate).
Recovery accelerated sharply after 3500BC with the emergence of
cotton-and-anchovy monumental urbanism at Caral-Supe and Áspero on
Peru’s central coast, early ceramic Valdivia villages in coastal
Ecuador, highland camelid pastoralism and tuber domestication
[\[12\]](#ref-Moseley2001)[\[45\]](#ref-Shady2001)[\[70\]](#ref-haas2004dating)[\[71\]](#ref-gonzalezgarcia2021river).
Gridded totals rebounded to 1,13M by 3000BC, 1,16M in 2000BC and 1,71M
in 1000BC as Chavín de Huántar, Cupisnique, Paracas, Chiripa, Wankarani
and Chorrera integrated ceremonial and exchange networks across coast,
sierra and altiplano
[\[38\]](#ref-Capriles2023BRD)[\[39\]](#ref-McAndrews2005)[\[72\]](#ref-bilotti2025points).

During the first millennium AD, intensive canal irrigation on the
Peruvian north and central coasts (Moche, Lima and Nasca), raised-field
(*suka kollu*) reclamation around Lake Titicaca (Tiwanaku IV-V),
terraced highland agriculture (Wari), coastal and highland Ecuadorian
chiefdoms (Tumaco-La Tolita, Upano Valley) and Northern Andean
agricultural chiefdoms (San Agustín, Tierradentro, Herrera, early
Muisca, western Venezuelan Llanos and Orinoquía) lifted the gridded
domain total from 2,40M in 1AD to 2,47M in 600AD, 2,74M in 800AD and
3,36M by 1000AD
[\[12\]](#ref-Moseley2001)[\[14\]](#ref-Stanish2003)[\[37\]](#ref-Marsh2019)[\[40\]](#ref-Marsh2023Tiwanaku)[\[48\]](#ref-Kolata1993)[\[49\]](#ref-Janusek2008)[\[73\]](#ref-silverman2009cahuachi)[\[74\]](#ref-schreiber1992wari)[\[75\]](#ref-isbell2016wari)[\[76\]](#ref-Bandy2001)[\[77\]](#ref-patinoc2017tumaco)[\[78\]](#ref-mosquera2026combustion)[\[79\]](#ref-drennan2008chiefdoms)[\[80\]](#ref-rodriguezgallo2018camellones)[\[81\]](#ref-spencer1992prehispanic)[\[82\]](#ref-gasson2002orinoquia).
Following the collapse of Wari and Tiwanaku around 1000-1100AD, regional
successor polities - notably the Chimú kingdom centred at Chan Chan, the
Aymara *señoríos* of the Altiplano, the Muisca Confederation of
Cundinamarca and Boyacá, Caranqui chiefdoms in northern Ecuador,
*cerritos de indios* mound builders of eastern Uruguay and fortified
hilltop societies of northwest Argentina and central Chile - sustained
continuous growth to 3,88M in 1200AD, 4,33M in 1300AD and 4,62M in
1400AD
[\[36\]](#ref-Arkush2011)[\[83\]](#ref-topic2003chan)[\[84\]](#ref-redmond1999regional)[\[85\]](#ref-henderson2005muisca)[\[86\]](#ref-ugalde2017sociedades)[\[87\]](#ref-iriarte2007construccion)[\[88\]](#ref-cabreraperez2005patrimonio)[\[89\]](#ref-anderson2016reconsidering).

Under Inca imperial consolidation (1438-1532), Tawantinsuyu integrated
more than 2,02M km² from southern Colombia to central Chile via state
storehouses (*qullqa*), terraced maize engineering, provincial
administrative cities (*Huánuco Pampa*, *Tomebamba*, *Pumpu*, *Hatun
Xauxa*) and forced colonist resettlements (*mitmaqkuna*)
[\[13\]](#ref-DAltroy2015)[\[24\]](#ref-Rostworowski1999)[\[25\]](#ref-bernalvelez2020limites)[\[46\]](#ref-bauer2004ancient)[\[47\]](#ref-hyslop1990inka)[\[90\]](#ref-covey2006how)[\[91\]](#ref-humphreys1986huanuco)[\[92\]](#ref-r2021multidisciplinary)[\[93\]](#ref-garcia2021radiocarbon).
In the conservative HYDE-scaled gridded series, total QUIPU population
reached 5,14M in 1500AD (0,64 inhabitants/km²). By contrast,
chapter-level ethnohistorical syntheses in Chapters 1 through 4 place
late pre-contact population substantially higher: 4,15M across the
Northern Andes and Caribbean coast (1500AD), 7,20M in the pre-Inca
Central Andes (1438AD), 8,34M within Tawantinsuyu at Spanish arrival
(1532) and 1,81M across the Southern Cone (1500AD), converging on a
regional contact-era Andean benchmark of 12,05M in 1525 (Chapter 5)
[\[9\]](#ref-Cook1981)[\[10\]](#ref-Denevan1992).

<img src="figures/quipu_holocene_trajectory.png" width="100%" height="0.39\textheight" style="display: block; margin: auto;" />

## Conquest Collapse and Viceregal Geography (1525-1830)

The sixteenth and seventeenth centuries produced the deepest demographic
contraction in South American history, simultaneously inverting the
continent’s spatial hierarchy (Figure 4, Panels A and B). Chapter 5
documents a catastrophic drop across the Andean conquest domain (4,01M
km²) from 12,05M inhabitants in 1525 to 2,60M by 1650 - a cumulative
decline of 78,5% driven by virgin-soil smallpox (first striking
Tawantinsuyu around 1524-1527), measles, typhus, influenza and social
dislocation
[\[9\]](#ref-Cook1981)[\[15\]](#ref-Cook1998)[\[17\]](#ref-LiviBacci2006)[\[18\]](#ref-contrerascarranza2020crisis)[\[19\]](#ref-mumford2012vertical)[\[94\]](#ref-wernke2013land).
Losses were most severe along humid Caribbean and Pacific lowlands: the
Peruvian coastal valleys, coastal Ecuador and Colombia’s Magdalena and
Sinú lowlands suffered 85% to 95% indigenous depopulation, prompting the
Spanish Crown to import enslaved African labourers into Caribbean ports
(Cartagena, Caracas, cacao valleys of Venezuela), Peruvian coastal sugar
estates and Chocó and Antioquia gold placers
[\[16\]](#ref-Newson1995)[\[26\]](#ref-TovarPinzon1994)[\[27\]](#ref-Lombardi1976).

Highland agrarian cores proved more resilient, though still severely
reduced. Within the Viceroyalty of Peru and Upper Peru (Chapter 6, 1,93M
km², paired with Charcas documentary corpora in Chapter 19), population
fell from 4,18M in 1542 to a seventeenth-century nadir before late
Bourbon recovery brought totals back to 2,40M by 1825, anchored around
Lima, Cusco, Arequipa, Huamanga and the Potosí-Oruro-La Paz silver axis
[\[9\]](#ref-Cook1981)[\[50\]](#ref-SanchezAlbornoz1978)[\[95\]](#ref-Klein2011)[\[96\]](#ref-Gootenberg1991)[\[97\]](#ref-Bakewell1984)[\[98\]](#ref-Tandeter1993)[\[99\]](#ref-Wightman1990)[\[100\]](#ref-Larson1998)[\[101\]](#ref-Klein1993)[\[102\]](#ref-Dell2010Mita).
Across the Viceroyalty of New Granada and Venezuela (Chapter 7, 2,71M
km²), population fell from 4,48M in 1538 to a seventeenth-century trough
before rebounding through *mestizo* agrarian expansion in Antioquia,
Santander, the Quito Sierra and coastal Venezuela to 2,79M by 1830
[\[16\]](#ref-Newson1995)[\[26\]](#ref-TovarPinzon1994)[\[27\]](#ref-Lombardi1976)[\[51\]](#ref-villamarin2019colonial)[\[103\]](#ref-hamerly1990historia)[\[104\]](#ref-minchom2019people).
In the Southern Cone (Chapter 8, 3,57M km²), total population shifted
from 1,66M in 1536 to 1,77M in 1830, concealing two opposing movements:
steep early decline among sedentary central Chilean and northwest
Argentine indigenous groups alongside rapid eighteenth-century expansion
around Santiago, Córdoba, Tucumán, Buenos Aires and Montevideo after the
creation of the Viceroyalty of the Río de la Plata in 1776 and the
restructuring of Jesuit frontier reductions
[\[22\]](#ref-boccara1999poder)[\[105\]](#ref-Maeder1969)[\[106\]](#ref-Mamalakis1980)[\[107\]](#ref-Pellegrino2003)[\[108\]](#ref-jackson2015managing)[\[109\]](#ref-socolow1978merchants).

Within the continuous HYDE-anchored gridded series (Table 7), which
smooths over the high-count sixteenth-century pre-contact peak, QUIPU
totals declined from 5,14M in 1500AD to 4,65M in 1600, recovered
modestly to 4,96M in 1700, dipped to 4,31M in 1750 and 3,88M in 1780
following the devastating 1718-1721 Andean epidemic and the Túpac Amaru
II uprising, and stood at 4,17M in 1800 and 4,22M in 1820 at the close
of the Wars of Independence
[\[7\]](#ref-Stangl2020)[\[20\]](#ref-SanchezAlbornoz1974).

<img src="figures/quipu_hgis_regimes.png" width="100%" height="0.39\textheight" style="display: block; margin: auto;" />

## Republican Expansion and Divergence (1820-2025)

Between 1820 and 2025, total QUIPU population multiplied more than
fifty-fold in the gridded series, rising from 4,22M in 1820 and 6,08M in
1850 to 21,33M in 1900, 59,38M in 1950, 135,53M in 1990 and 214,19M in
2025 (26,59 inhabitants/km² across 8,05M km²; Table 7 and Table 8). Yet
this continental expansion followed two sharply distinct regional
trajectories across the Southern Cone and the tropical Andes (Figure 4,
Panels C and D).

In the temperate Southern Cone, late nineteenth-century demographic
growth was propelled by transatlantic European immigration and frontier
colonisation. Argentina grew from 1,88M in its first national census of
1869 to 45,89M in 2022 - an extraordinary twenty-four-fold expansion
driven initially by more than 3M net Italian, Spanish and Central
European immigrants settling Buenos Aires, Santa Fe, Córdoba and the
Pampean grain belt between 1870 and 1914, followed by twentieth-century
internal migration into Gran Buenos Aires
[\[57\]](#ref-INDEC2023)[\[105\]](#ref-Maeder1969)[\[110\]](#ref-Baily1999)[\[111\]](#ref-contente2017numeros)[\[112\]](#ref-Gonzalez2015Proyecciones).
Uruguay underwent an equally early European immigration wave and Latin
America’s earliest fertility transition, expanding from 159,3k in 1852
to 3,48M by 2025 while concentrating nearly half its population in
Montevideo and Canelones
[\[58\]](#ref-INEUruguay2024)[\[107\]](#ref-Pellegrino2003)[\[113\]](#ref-Nathan2016Diverging).
Chile grew steadily through natural increase, nitrate-era northern
migration into Tarapacá and Antofagasta after 1883 and southern agrarian
colonisation of Araucanía and Los Lagos, rising from 1,01M in 1835 to
18,48M in the 2024 census
[\[30\]](#ref-INEChile2024)[\[106\]](#ref-Mamalakis1980)[\[114\]](#ref-Mardones2025Demographic)[\[115\]](#ref-Ollino2006Redistribucion)[\[116\]](#ref-Dockemdorff2000Santiago).
On the remote South Atlantic rim, the Falkland Islands and South Georgia
(Chapter 17) grew from 49 early settlers in 1764 to 3.682 residents in
2021, concentrated heavily in Stanley following the end of
twentieth-century South Georgia whaling stations
[\[59\]](#ref-FalklandGov2021)[\[61\]](#ref-Islands2020South)[\[117\]](#ref-Rodriguez2026Poblacion)[\[118\]](#ref-Ludecke2022140).

In the Andean republics and Venezuela, growth accelerated later -
primarily after 1930 - as antibiotics, malaria eradication, clean water
infrastructure and rural-to-urban migration compressed mortality sharply
while fertility remained high through the 1960s
[\[21\]](#ref-SanchezAlbornoz2014). Colombia expanded from 1,69M in 1835
to 52,70M in 2024, retaining a uniquely polycentric urban system led by
Bogotá, Medellín, Cali and Barranquilla alongside rapid Caribbean and
Andean coffee-belt densification
[\[52\]](#ref-DANE2024)[\[119\]](#ref-Arias2007Una)[\[120\]](#ref-Steiner2008Exodos)[\[121\]](#ref-Barbosa2024Estimating).
Venezuela grew from 1,73M in 1873 to 34,14M in the official series by
2024 (with twentieth-century petroleum wealth triggering explosive
urbanisation across Caracas, Maracaibo and Valencia before post-2015
economic crisis generated large-scale regional emigration into Colombia,
Peru, Ecuador and Chile)
[\[53\]](#ref-INEVenezuela2024)[\[122\]](#ref-Arias2024Demography)[\[123\]](#ref-C2020Migracion).
Peru grew from 2,70M in 1876 to 34,16M in 2025, reversing millennia of
highland dominance as massive post-1940 coastal migration concentrated
nearly one third of the nation in Lima-Callao
[\[55\]](#ref-INEI2024)[\[96\]](#ref-Gootenberg1991)[\[124\]](#ref-Lujan1966Tasas)[\[125\]](#ref-Sacristanrodriguez2022Migracion).
Ecuador rose from 1,27M in 1889 to 16,94M in 2022, shifting demographic
weight toward the Guayas coastal basin around Guayaquil alongside
highland Quito and frontier Oriente provinces
[\[54\]](#ref-INEC2023)[\[126\]](#ref-Censos2023Conciliacion). Andean
Bolivia (La Paz, Oruro, Potosí, Cochabamba, Chuquisaca and Tarija)
expanded from 998k in 1825 to 7,70M by 2025, anchored by La Paz-El Alto
and Cochabamba even as national economic gravity shifted partly toward
lowland Santa Cruz in neighbouring PRETA
[\[56\]](#ref-INEBolivia2024)[\[60\]](#ref-Dalence1851)[\[95\]](#ref-Klein2011)[\[127\]](#ref-Garcia2022Efecto).

| Year | Population | Inhab./km² | Demographic Horizon |
|:---|:---|:---|:---|
| **10000BC** | 435,5k | 0,05 | Terminal Pleistocene foraging across cordillera and coast |
| **6000BC** | 1,07M | 0,13 | Early Holocene littoral and highland expansion |
| **5000BC** | 655,1k | 0,08 | Mid-Holocene arid contraction across Andean basins |
| **3000BC** | 1,13M | 0,14 | Caral-Supe and Valdivia Late Archaic urban emergence |
| **1000BC** | 1,71M | 0,21 | Early Horizon Formative integration (Chavín and Chorrera) |
| **1AD** | 2,4M | 0,3 | Early Intermediate regional cultures (Moche, Nasca, Lima) |
| **600AD** | 2,47M | 0,31 | Onset of Middle Horizon states (Wari and Tiwanaku) |
| **1000AD** | 3,36M | 0,42 | Late Intermediate kingdoms (Chimú, Muisca and Aymara) |
| **1400AD** | 4,62M | 0,57 | Pre-imperial regional consolidation across Andes |
| **1500AD** | 5,14M | 0,64 | Tawantinsuyu zenith on eve of Spanish arrival |
| **1600** | 4,65M | 0,58 | Habsburg Viceroyalty of Peru and post-conquest contraction |
| **1700** | 4,96M | 0,62 | Late Habsburg stabilisation and mining economies |
| **1780** | 3,88M | 0,48 | Bourbon Intendancies and late colonial trough |
| **1820** | 4,22M | 0,52 | Wars of Independence and Gran Colombia transition |
| **1870** | 7,51M | 0,93 | Early republican departmental census adoption |
| **1890** | 17,79M | 2,21 | Post-War of the Pacific borders and Atlantic immigration |
| **1900** | 21,33M | 2,65 | Turn-of-century Southern Cone and Andean census baseline |
| **1920** | 31,34M | 3,89 | Inter-war urbanisation and coastal export expansion |
| **1950** | 59,38M | 7,37 | Post-war mortality decline and Andean urban transition |
| **1970** | 86,5M | 10,74 | Peak fertility-transition growth across Andean capitals |
| **1990** | 135,53M | 16,83 | Late twentieth-century metropolitan concentration |
| **2000** | 158,13M | 19,63 | Contemporary sub-administrative census benchmark |
| **2020** | 205,63M | 25,53 | Pre-pandemic and early 2020s national census round |
| **2025** | 214,19M | 26,59 | Contemporary 2025 benchmark across nine jurisdictions |

Consolidated QUIPU macro-regional gridded population totals and mean
densities across 8,05M km² from 10000BC to 2025.

| Jurisdiction | Area (km²) | Units | Earliest Benchmark | Latest Benchmark | Setts |
|:---|:---|:---|:---|:---|:---|
| **Colombia** | 1,18M | 33 | 1835 (1,69M) | 2024 (52,7M) | 5.018 |
| **Venezuela** | 954,6k | 25 | 1873 (1,73M) | 2024 (34,14M) | 2.435 |
| **Ecuador** | 272,9k | 24 | 1889 (1,27M) | 2022 (16,94M) | 1.449 |
| **Peru** | 1,33M | 21 | 1876 (2,7M) | 2025 (34,16M) | 6.465 |
| **Andean Bolivia** | 459,9k | 6 | 1825 (998k) | 2026 (7,7M) | 1.660 |
| **Chile** | 822,9k | 16 | 1835 (1,01M) | 2024 (18,48M) | 2.738 |
| **Argentina** | 2,82M | 24 | 1869 (1,88M) | 2022 (45,89M) | 3.892 |
| **Uruguay** | 183,9k | 19 | 1852 (159,3k) | 2026 (3,48M) | 574 |
| **Falklands and S. Atlantic** | 27,7k | 4 | 1764 (49) | 2021 (3,7k) | 62 |

Post-independence demographic trajectories across the nine modern
jurisdictions of QUIPU from earliest republican benchmarks to
contemporary national censuses.

## Benchmarking against Global Compendia

Comparing QUIPU against global demographic compendia clarifies both
where continental magnitudes align and where bottom-up regional
reconstruction corrects spatial error
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-Kaplan2011)[\[3\]](#ref-McEvedyJones1978)[\[4\]](#ref-Maddison2001).
For 1950 through 2025, QUIPU national aggregates track official
statistical offices (DANE, INDEC, INEI, INE Chile, INEC, INE Bolivia,
INE Uruguay, INE Venezuela and the Falkland Islands Government) closely,
while outperforming global gridded products in sub-national allocation
because every province, department and region is mass-conserved directly
against archival census tables rather than scaled proportionally from a
single late twentieth-century base map.

Before 1850, the divergence between QUIPU’s two evidentiary layers is
analytically instructive. Global historical databases such as McEvedy
and Jones (1978) and HYDE 3.2 adopt conservative low-to-middle
pre-contact South American totals (roughly 5M to 6M across Andean and
Southern Cone territories in 1500AD), minimising the amplitude of the
sixteenth-century crash
[\[1\]](#ref-KleinGoldewijk2017)[\[3\]](#ref-McEvedyJones1978). Regional
Andean ethnohistorians working from sixteenth-century tribute *visitas*
and epidemic mortality rates (Cook 1981, Denevan 1992, Newson 1995,
Sánchez-Albornoz 2014) reconstruct 10M to 14M inhabitants across the
same Andean corridor prior to 1525
[\[9\]](#ref-Cook1981)[\[10\]](#ref-Denevan1992)[\[16\]](#ref-Newson1995)[\[21\]](#ref-SanchezAlbornoz2014).
By retaining HYDE-consistent continuous totals in the global composite
raster while tabulating the primary regional ethnohistorical
reconstructions explicitly in Chapters 1 through 8, QUIPU preserves full
continental additivity for global Earth-system applications without
suppressing the primary documentary consensus of Andean historical
demography.

At the sub-national scale, spatial divergence from global grids is
sharpest along three ecological and political seams. First, across the
Northern and Central Andes in 1500AD and 1780, QUIPU places 35% to 55%
more population mass inside high inter-Andean basins (Sabana de Bogotá,
Quito-Otavalo, Cusco-Vilcanota and Lake Titicaca) than global
suitability rasters constrained by lowland elevation decay curves.
Second, in 1870 and 1890, explicit retention of the pre-War of the
Pacific Bolivian Litoral and Peruvian Tarapacá-Arica borders removes the
anachronistic Atacama boundary discontinuity that appears when
contemporary Chilean administrative polygons are projected backward into
nineteenth-century nitrate booms. Third, across Argentina between 1869
and 1970, matching CONICET historical departmental polygons against
national census returns traces the sequential occupation of the southern
Pampean frontier, the Rio Negro valley and Patagonian sheep-ranching
ports rather than spreading nineteenth-century Pampean density uniformly
across modern provincial outlines
[\[8\]](#ref-CONICET2023)[\[105\]](#ref-Maeder1969).

# Limitations

Four methodological limitations require explicit acknowledgement. First,
pre-Columbian absolute population levels remain bounded by substantial
structural uncertainty. Although 101.856 institutional archaeological
sites and nested Matérn kriging sharply constrain *relative* spatial
distribution across valleys, basins and coastlines, converting site
density into absolute headcount before 1500AD still depends on regional
carrying-capacity and household-size assumptions carrying ±30% to ±50%
uncertainty ranges. Moreover, archaeological survey intensity remains
uneven across sovereign territories: Colombia, Peru and Chile possess
dense digitised national heritage portals (supplying over 92% of
domestic sites), whereas Venezuela, Bolivia and Uruguay rely more
heavily on regional survey monographs and radiocarbon syntheses.

Second, the continuous gridded time series exhibits a pronounced
calibration step between 1870 (7,51M) and 1890 (17,79M). This step does
not reflect an implausible doubling of actual inhabitants in twenty
years, but rather the structural handover from sparse
colonial-to-early-republican back-projections to near-universal
sub-administrative national censuses (165 direct census units in 1870
rising to 175 in 1890 alongside incorporation of full Argentine,
Peruvian, Venezuelan, Colombian and Chilean departmental returns).
Researchers analysing national growth rates specifically between 1820
and 1890 should consult the individual republican chapter series
(Chapters 9 through 17), which reconstruct smooth continuous national
totals across every early nineteenth-century census without macro-raster
calibration jumps.

Third, sub-administrative spatial resolution before 1850 reflects the
institutional asymmetries of Spanish colonial record-keeping. HGIS de
las Indias provides authentic Audiencia, Gobernación and Bourbon
Intendancy polygons for 1600, 1750, 1780 and 1820
[\[7\]](#ref-Stangl2020), but peripheral frontiers outside effective
Spanish taxation - Araucanía south of the Biobío, the southern Pampas,
Patagonia, the Gran Chaco and upper Amazonian tributaries - lack regular
colonial headcounts and rely on missionary estimates and ethnohistorical
back-projections. Where colonial administrative counts are absent, QUIPU
retains period-authentic territorial outlines rather than injecting
twentieth-century provincial divisions backward.

Fourth, twenty-first-century Venezuelan population totals diverge
substantially between official national demographic projections (34,14M
in 2024, reflected in the institutional series of Chapter 10) and
independent de facto estimates accounting for post-2015 emigration of 7M
to 8M Venezuelan nationals into Colombia, Peru, Ecuador, Chile and
Argentina
[\[52\]](#ref-DANE2024)[\[53\]](#ref-INEVenezuela2024)[\[55\]](#ref-INEI2024)[\[121\]](#ref-Barbosa2024Estimating)[\[122\]](#ref-Arias2024Demography).
Because national statistical agencies publish official resident
projections on different revision schedules, cross-border Venezuelan
emigration creates a temporary 5M to 7M discrepancy between summed
official projections and de facto census counts across the northern and
central Andes after 2018.

# Conclusion

QUIPU provides a unified, bottom-up spatial-demographic reconstruction
for Andean South America, Colombia, Venezuela, the Southern Cone and the
South Atlantic islands from 10000BC to 2025. By combining 19 chapters
(17 primary areal-masked modules plus two thematic highland Bolivian and
Charcas modules), 45.414 chapter-level settlement records, 349 archived
open-access scholarly studies, 101.856 primary institutional
archaeological sites (zero crowd-sourced entries, 74,29 times the
radiocarbon baseline), dual HYDE and KK10 non-stationary Matérn kriging
calibrated for tropical Andean vertical ecology across 105.806 valid
cells and 3.714 sub-administrative enumerations across 17
non-anachronistic historical GIS boundary regimes (mass-conserved to
$5,33 \times 10^{-8}$ worst unit relative error across 102 scaled
years), QUIPU corrects three long-standing defects in global gridded
historical demography: lowland elevation penalties that erase highland
Andean civilisations, backward-projected twentieth-century borders
across colonial viceroyalties and War of the Pacific frontiers, and
uncalibrated urban salvage bias. Harmonised smoothly along the PRETA,
JAGUAR and AUSTRAL boundaries, all 128 population rasters and 19 chapter
gazetteers establish an auditable quantitative foundation for long-run
South American land-use, ecological and economic history.

# Appendix

The 19 constituent regional and chronological chapters of QUIPU are
organised into three thematic directories: Pre-Columbian South America
(Chapters 1-4 and 18: Northern Andes and Caribbean Coast, Central Andes,
the Inca Empire, Southern Cone and Bolivian Highlands), Colonial
Viceroyalties and Conquest (Chapters 5-8 and 19: Spanish Conquest and
Demographic Collapse, Viceroyalty of Peru and Upper Peru, Viceroyalty of
New Granada, Chile, Río de la Plata and Banda Oriental, and Colonial
Upper Peru in Charcas) and Post-Independence Republics and South
Atlantic Islands (Chapters 9-17: Colombia, Venezuela, Ecuador, Peru,
Andean Bolivia, Chile, Argentina, Uruguay and the Falklands and South
Atlantic Islands). Each chapter archive pairs a full literature review
and settlement gazetteer with machine-readable settlement trajectories,
source provenance ledgers, equal-area masks, period choropleth figures
and a dedicated scholarly PDF repository. Shared pipeline infrastructure
holds the 101.856-site archaeological corpus, eight pre-Columbian kriged
density surfaces, 17-regime historical GIS polygon snapshots (0AD-2025)
and 128 mass-conserved 5-arcminute population rasters covering 10000BC
to 2025.

## Territorial Scope Harmonisation

Under the South American continental partition, Western and Andean
Bolivia (La Paz, Oruro, Potosí, Cochabamba, Chuquisaca and Tarija)
together with the 21 coastal and Andean regions of Peru are consolidated
in QUIPU, whereas Amazonian Bolivia (El Beni, Pando and Santa Cruz) and
Amazonian Peru (Loreto, Ucayali, Madre de Dios, San Martín and Amazonas)
are assigned to PRETA. Essequibo belongs to PRETA, Panama belongs to
JAGUAR and Easter Island (Rapa Nui) belongs to AUSTRAL.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“<span class="nocase">Anthropogenic land use estimates for the
Holocene - HYDE 3.2</span>.” *Earth System Science Data*, vol. 9, no. 2,
2017, pp. 927-53, <https://doi.org/10.5194/essd-9-927-2017>.</span>

</div>

<div id="ref-Kaplan2011" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">Kaplan, Jed O., et al.
“<span class="nocase">Holocene carbon emissions as a result of
anthropogenic land cover change</span>.” *The Holocene*, vol. 21, no. 5,
2011, pp. 775-91, <https://doi.org/10.1177/0959683610386983>.</span>

</div>

<div id="ref-McEvedyJones1978" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">McEvedy, Colin, and Richard Jones.
*<span class="nocase">Atlas of World Population History</span>*. Penguin
Books, 1978,
<https://archive.org/details/atlasofworldpopu0000mcev>.</span>

</div>

<div id="ref-Maddison2001" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">Maddison, Angus. *The World
Economy: A Millennial Perspective*. OECD Publishing, 2001,
<https://doi.org/10.1787/9789264189980-en>.</span>

</div>

<div id="ref-PaciorekSchervish2006" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">Paciorek, Christopher J., and Mark
J. Schervish. “<span class="nocase">Spatial modelling using a new class
of nonstationary covariance functions</span>.” *Environmetrics*, vol.
17, no. 5, 2006, pp. 483-506, <https://doi.org/10.1002/env.785>.</span>

</div>

<div id="ref-Tobler1979" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Tobler, Waldo R.
“<span class="nocase">Smooth Pycnophylactic Interpolation for
Geographical Regions</span>.” *Journal of the American Statistical
Association*, vol. 74, no. 367, 1979, pp. 519-30,
<https://doi.org/10.1080/01621459.1979.10481647>.</span>

</div>

<div id="ref-Stangl2020" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Stangl, Werner.
“<span class="nocase">HGIS de las Indias: Historical Geographic
Information System of Spanish America, 1701-1808</span>.” University of
Graz / Harvard Dataverse, 2020,
<https://doi.org/10.7910/DVN/29XTPY>.</span>

</div>

<div id="ref-CONICET2023" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">CONICET.
“<span class="nocase">Base cartográfica de departamentos de Argentina,
1869-2022</span>.” Consejo Nacional de Investigaciones Científicas y
Técnicas, 2023, <https://ri.conicet.gov.ar/handle/11336/149867>.</span>

</div>

<div id="ref-Cook1981" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Cook, Noble David. *Demographic
Collapse: Indian Peru, 1520-1620*. Cambridge University Press, 1981,
<https://doi.org/10.1017/CBO9780511572715>.</span>

</div>

<div id="ref-Denevan1992" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">Denevan, William M., ed.
*<span class="nocase">The Native Population of the Americas in
1492</span>*. University of Wisconsin Press, 1992,
<https://uwpress.wisc.edu/books/0289.htm>.</span>

</div>

<div id="ref-Murra1972" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">Murra, John V.
“<span class="nocase">El control vertical de un máximo de pisos
ecológicos en la economía de las sociedades andinas</span>.” *Visita de
La Provincia de León de Huánuco En 1562*, vol. 2, 1972, pp. 427-76,
<https://repositorio.iep.org.pe/>.</span>

</div>

<div id="ref-Moseley2001" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Moseley, Michael E.
*<span class="nocase">The Incas and Their Ancestors: The Archaeology of
Peru</span>*. Thames; Hudson, 2001,
<https://thamesandhudson.com/>.</span>

</div>

<div id="ref-DAltroy2015" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">D’Altroy, Terence N. *The Incas*.
Wiley-Blackwell, 2015,
<https://www.wiley.com/en-us/The+Incas%2C+2nd+Edition-p-9781444331158>.</span>

</div>

<div id="ref-Stanish2003" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Stanish, Charles.
*<span class="nocase">Ancient Titicaca: The Evolution of Complex Society
in Southern Peru and Northern Bolivia</span>*. University of California
Press, 2003,
<https://doi.org/10.1525/california/9780520232457.001.0001>.</span>

</div>

<div id="ref-Cook1998" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Cook, Noble David.
*<span class="nocase">Born to Die: Disease and New World Conquest,
1492-1650</span>*. Cambridge University Press, 1998,
<https://www.cambridge.org/9780521627306>.</span>

</div>

<div id="ref-Newson1995" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Newson, Linda A.
*<span class="nocase">Life and Death in Early Colonial Ecuador</span>*.
University of Oklahoma Press, 1995, <https://www.oupress.com/>.</span>

</div>

<div id="ref-LiviBacci2006" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline">Livi-Bacci, Massimo.
*<span class="nocase">Conquest: The Destruction of the American
Indios</span>*. Polity Press, 2006,
<https://www.politybooks.com/>.</span>

</div>

<div id="ref-contrerascarranza2020crisis" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Contreras Carranza, Carlos.
“<span class="nocase">La crisis demográfica del siglo XVI en los Andes:
una discusión acerca de sus dimensiones y consecuencias</span>.”
*Diálogo Andino*, no. 61, 2020, pp. 7-25,
<https://doi.org/10.4067/s0719-26812020000100007>.</span>

</div>

<div id="ref-mumford2012vertical" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Mumford, Jeremy Ravi. *Vertical
Empire*. Duke University Press, 2012,
<https://doi.org/10.1215/9780822395591>.</span>

</div>

<div id="ref-SanchezAlbornoz1974" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Sánchez-Albornoz, Nicolás.
*<span class="nocase">The Population of Latin America: A
History</span>*. University of California Press, 1974,
<https://www.ucpress.edu/>.</span>

</div>

<div id="ref-SanchezAlbornoz2014" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Sánchez-Albornoz, Nicolás.
*<span class="nocase">Historia mínima de la población de América Latina:
desde los tiempos precolombinos al año 2025</span>*. El Colegio de
México, 2014, <https://libros.colmex.mx/>.</span>

</div>

<div id="ref-boccara1999poder" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Boccara, Guillaume.
“<span class="nocase">El poder creador: tipos de poder y estrategias de
sujeción en la frontera sur de Chile en la época colonial</span>.”
*Anuario de Estudios Americanos*, vol. 56, no. 1, 1999, pp. 65-94,
<https://doi.org/10.3989/aeamer.1999.v56.i1.288>.</span>

</div>

<div id="ref-dillehay2016reflections" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Dillehay, Tom D.
“<span class="nocase">Reflections on Araucanian/Mapuche Resilience,
Independence, and Ethnomorphosis in Colonial (and Present-Day)
Chile</span>.” *Chungará (Arica)*, vol. 48, no. 4, 2016, pp. 691-702,
<https://doi.org/10.4067/s0717-73562016000400013>.</span>

</div>

<div id="ref-Rostworowski1999" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Rostworowski de Diez Canseco,
María. *<span class="nocase">History of the Inca Realm</span>*.
Cambridge University Press, 1999,
<https://doi.org/10.1017/CBO9780511808234>.</span>

</div>

<div id="ref-bernalvelez2020limites" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">Bernal Vélez, Alejandro.
“<span class="nocase">Los límites septentrionales del Imperio Inca y el
Qhapaq Ñan vistos desde la arqueología y la historiografía del sur
andino de Colombia</span>.” *Chungará (Arica)*, no. ahead, 2020, pp. 0-,
<https://doi.org/10.4067/s0717-73562020005001701>.</span>

</div>

<div id="ref-TovarPinzon1994" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Tovar Pinzón, Hermes.
*<span class="nocase">Convocatoria al poder del número: Censos y
estadísticas de la Nueva Granada, 1750-1830</span>*. Archivo General de
la Nación, 1994, <https://www.archivogeneral.gov.co/>.</span>

</div>

<div id="ref-Lombardi1976" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Lombardi, John V.
*<span class="nocase">People and Places in Colonial Venezuela</span>*.
Indiana University Press, 1976, <https://iupress.org/>.</span>

</div>

<div id="ref-Schvitz2022" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Schvitz, Guy, et al.
“<span class="nocase">Mapping the International System, 1886-2019: The
CShapes 2.0 Dataset</span>.” *Journal of Conflict Resolution*, vol. 66,
no. 1, 2022, pp. 144-61,
<https://doi.org/10.1177/00220027211013563>.</span>

</div>

<div id="ref-IPUMS2024" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Minnesota Population Center.
“Integrated Public Use Microdata Series, International: Historical
Subnational GIS Boundaries, Version 7.5.” IPUMS, 2024,
<https://doi.org/10.18128/D020.V7.5>.</span>

</div>

<div id="ref-INEChile2024" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Instituto Nacional de Estadísticas
(INE Chile). “<span class="nocase">Censo de Población y Vivienda 2024 y
Censos Históricos de la República de Chile, 1835-2024</span>.” INE
Chile, 2024, <https://www.ine.gob.cl/>.</span>

</div>

<div id="ref-SIGDA2024" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Ministerio de Cultura del Perú.
“<span class="nocase">Sistema de Información Geográfica de Arqueología
(SIGDA) y Red Vial Qhapaq Ñan</span>.” Ministerio de Cultura del Perú,
2024, <https://sigda.cultura.gob.pe/>.</span>

</div>

<div id="ref-ICANH2024" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">Instituto Colombiano de
Antropología e Historia (ICANH). “<span class="nocase">Atlas
Arqueológico de Colombia y Registro Nacional de Sitios
Arqueológicos</span>.” ICANH, 2024,
<https://atlas.icanh.gov.co/>.</span>

</div>

<div id="ref-CMN2024" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Consejo de Monumentos Nacionales
de Chile. “<span class="nocase">Catastro Nacional de Sitios
Arqueológicos y Monumentos Históricos de Chile</span>.” Ministerio de
las Culturas, las Artes y el Patrimonio, 2024,
<https://www.monumentos.gob.cl/>.</span>

</div>

<div id="ref-CADBPitt2024" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Center for Comparative
Archaeology, University of Pittsburgh. “<span class="nocase">Comparative
Archaeology Database: Andean, Colombian and Ecuadorian Regional
Settlement Surveys</span>.” University of Pittsburgh, 2024,
<https://www.cadb.pitt.edu/>.</span>

</div>

<div id="ref-Coomes2021" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Coomes, Oliver T., et al.
“<span class="nocase">Geolocation of unpublished archaeological fish
weirs and settlement sites in Peruvian Amazonia</span>.” *Journal of
Archaeological Science: Reports*, vol. 37, 2021,
<https://doi.org/10.1016/j.jasrep.2021.102914>.</span>

</div>

<div id="ref-Arkush2011" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Arkush, Elizabeth N.
*<span class="nocase">Hillforts of the Ancient Andes: Colla Warfare,
Society, and Landscape</span>*. University Press of Florida, 2011,
<https://doi.org/10.5744/florida/9780813035260.001.0001>.</span>

</div>

<div id="ref-Marsh2019" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Marsh, Erik J., et al.
“<span class="nocase">IntCal, SHCal, or a Mixed Curve? Choosing a 14C
Calibration Curve for Archaeological and Paleoenvironmental Records from
Tropical South America</span>.” *Radiocarbon*, vol. 60, no. 3, 2018, pp.
925-40, <https://doi.org/10.1017/RDC.2018.16>.</span>

</div>

<div id="ref-Capriles2023BRD" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Capriles, José M.
“<span class="nocase">The Bolivian Radiocarbon Database: A Countrywide
Compilation of Radiocarbon Dates</span>.” *Journal of Open Archaeology
Data*, vol. 11, 2023, p. 6, <https://doi.org/10.5334/joad.104>.</span>

</div>

<div id="ref-McAndrews2005" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">McAndrews, Timothy L.
*<span class="nocase">Wankarani Settlement Systems in Evolutionary
Perspective: A Study in Early Village-Based Society and Long-Term
Cultural Evolution in the South-Central Andean Altiplano</span>*.
University of Pittsburgh Memoirs in Latin American Archaeology, 2005,
<https://www.ccla.pitt.edu/publications>.</span>

</div>

<div id="ref-Marsh2023Tiwanaku" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Marsh, Erik J., et al.
“<span class="nocase">The Temple of the Sun at Tiwanaku: Bayesian
Radiocarbon Chronology and Urban Growth</span>.” *PLOS ONE*, vol. 18,
no. 3, 2023, p. e0282658,
<https://doi.org/10.1371/journal.pone.0282658>.</span>

</div>

<div id="ref-LehnerGrill2013" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Lehner, Bernhard, and Günther
Grill. “<span class="nocase">Global river hydrography and network
routing: baseline data and new approaches to study the world’s large
river systems</span>.” *Hydrological Processes*, vol. 27, no. 15, 2013,
pp. 2171-86, <https://doi.org/10.1002/hyp.9740>.</span>

</div>

<div id="ref-OHM2024" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">OpenHistoricalMap Contributors.
“<span class="nocase">OpenHistoricalMap Historical Territorial Polygons
for South America</span>.” OpenHistoricalMap, 2024,
<https://www.openhistoricalmap.org/>.</span>

</div>

<div id="ref-Runfola2020" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline"><span class="nocase">Runfola,
Daniel, et al.</span> “<span class="nocase">geoBoundaries: A global
database of political administrative boundaries</span>.” *PLoS ONE*,
vol. 15, no. 4, 2020, p. e0231866,
<https://doi.org/10.1371/journal.pone.0231866>.</span>

</div>

<div id="ref-Dillehay2008" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Dillehay, Tom D., et al.
“<span class="nocase">Monte Verde: Seaweed, Food, Medicine, and the
Peopling of South America</span>.” *Science*, vol. 320, no. 5877, 2008,
pp. 784-86, <https://doi.org/10.1126/science.1156533>.</span>

</div>

<div id="ref-Shady2001" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Shady Solís, Ruth, et al.
“<span class="nocase">Dating Caral, a Preceramic Site in the Supe Valley
on the Central Coast of Peru</span>.” *Science*, vol. 292, no. 5517,
2001, pp. 723-26, <https://doi.org/10.1126/science.1059519>.</span>

</div>

<div id="ref-bauer2004ancient" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Bauer, Brian S. *Ancient Cuzco*.
University of Texas Press, 2004,
<https://doi.org/10.7560/702431>.</span>

</div>

<div id="ref-hyslop1990inka" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">Hyslop, John. *Inka Settlement
Planning*. University of Texas Press, 1990,
<https://doi.org/10.7560/738522>.</span>

</div>

<div id="ref-Kolata1993" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Kolata, Alan L.
*<span class="nocase">The Tiwanaku: Portrait of an Andean
Civilization</span>*. Blackwell, 1993,
<https://www.wiley.com/en-us/The+Tiwanaku%3A+Portrait+of+an+Andean+Civilization-p-9781557861832>.</span>

</div>

<div id="ref-Janusek2008" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Janusek, John Wayne. *Ancient
Tiwanaku*. Cambridge University Press, 2008,
<https://www.cambridge.org/core/books/ancient-tiwanaku/B6A942A7383E26DFB7D816CEB3F67F54>.</span>

</div>

<div id="ref-SanchezAlbornoz1978" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Sánchez-Albornoz, Nicolás.
*<span class="nocase">Indios y tributos en el Alto Perú</span>*.
Instituto de Estudios Peruanos, 1978,
<https://repositorio.iep.org.pe/>.</span>

</div>

<div id="ref-villamarin2019colonial" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline">Villamarin, Juan, and Judith
Villamarin. “<span class="nocase">Colonial Censuses and Tributary Lists
of the Sabana de Bogotá Chibcha: Sources and Issues</span>.” *Studies in
Spanish American Population History*, Routledge, 2019, pp. 45-92,
<https://doi.org/10.4324/9780429307805-4>.</span>

</div>

<div id="ref-DANE2024" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">Departamento Administrativo
Nacional de Estadística (DANE). “<span class="nocase">Series Históricas
de Población y Censo Nacional de Población y Vivienda de Colombia,
1835-2024</span>.” DANE, 2024, <https://www.dane.gov.co/>.</span>

</div>

<div id="ref-INEVenezuela2024" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
(INE Venezuela). “<span class="nocase">Censos Nacionales de Población y
Vivienda y Estimaciones Estadales de Venezuela, 1873-2024</span>.” INE
Venezuela, 2024, <https://www.ine.gob.ve/>.</span>

</div>

<div id="ref-INEC2023" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Censos (INEC Ecuador). “<span class="nocase">Censo Ecuador 2022 y
Estadísticas Demográficas Provinciales Históricas</span>.” INEC, 2023,
<https://www.ecuadorencifras.gob.ec/>.</span>

</div>

<div id="ref-INEI2024" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
e Informática (INEI). “<span class="nocase">Censos Nacionales de
Población y Proyecciones Departamentales del Perú, 1876-2025</span>.”
INEI, 2024, <https://www.gob.pe/inei>.</span>

</div>

<div id="ref-INEBolivia2024" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
(INE Bolivia). “<span class="nocase">Censo de Población y Vivienda 2024
y Series Departamentales Históricas de Bolivia</span>.” INE Bolivia,
2024, <https://www.ine.gob.bo/>.</span>

</div>

<div id="ref-INDEC2023" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Censos (INDEC). “<span class="nocase">Censo Nacional de Población,
Hogares y Viviendas 2022 y Series Históricas Provinciales de
Argentina</span>.” INDEC, 2023, <https://www.indec.gob.ar/>.</span>

</div>

<div id="ref-INEUruguay2024" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
(INE Uruguay). “<span class="nocase">Censo 2023 y Series Demográficas
Departamentales Históricas del Uruguay, 1852-2025</span>.” INE Uruguay,
2024, <https://www.gub.uy/instituto-nacional-estadistica/>.</span>

</div>

<div id="ref-FalklandGov2021" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">Falkland Islands Government.
“Falkland Islands Census 2021 Report.” Policy; Economic Development
Unit, Stanley, 2022,
<https://www.falklands.gov.fk/policy/statistics/census>.</span>

</div>

<div id="ref-Dalence1851" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Dalence, José María.
*<span class="nocase">Bosquejo estadístico de Bolivia</span>*. Imprenta
de Sucre, 1851,
<https://archive.org/details/bosquejoestadist00dale>.</span>

</div>

<div id="ref-Islands2020South" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Government of South Georgia and
the South Sandwich Islands (GSGSSI). *<span class="nocase">South Georgia
and the South Sandwich Islands Heritage Baseline Assessment</span>*.
GSGSSI, 2020, <https://gov.gs/>.</span>

</div>

<div id="ref-Goldberg2016" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Goldberg, Amy, et al.
“<span class="nocase">Post-invasion demography of prehistoric humans in
South America</span>.” *Nature*, vol. 532, 2016, pp. 232-35,
<https://doi.org/10.1038/nature17176>.</span>

</div>

<div id="ref-trianavega2019analisis" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Triana Vega, Angélica Viviana, et
al. “<span class="nocase">Análisis de Isótopos estables en restos óseos
humanos y de fauna en los sitios arqueológicos del Holoceno temprano y
medio Tequendama y Aguazuque (sabana de Bogotá, Colombia)</span>.”
*Jangwa Pana*, vol. 19, no. 1, 2019, pp. 10-22,
<https://doi.org/10.21676/16574923.3432>.</span>

</div>

<div id="ref-scabuzzo2024bioarqueologia" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Scabuzzo, Clara, and Gustavo G.
Politis. “<span class="nocase">Bioarqueología de los
cazadores-recolectores tempranos de la región pampeana. Nuevos datos del
sitio Arroyo Seco 2 (Provincia de Buenos Aires, Argentina)</span>.”
*Chungará (Arica)*, no. ahead, 2024, pp. 0-,
<https://doi.org/10.4067/s0717-735620240050001001>.</span>

</div>

<div id="ref-borrero1998peopling" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline">Borrero, Luis Alberto, and Colin
McEwan. “<span class="nocase">The Peopling of Patagonia: The First Human
Occupation</span>.” *Patagonia*, Princeton University Press, 1998, pp.
32-45, <https://doi.org/10.1515/9781400864768.32>.</span>

</div>

<div id="ref-nunez2010sequential" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Núñez, Lautaro, et al.
“<span class="nocase">Sequential Analysis of Human Occupation Patterns
and Resource Use in the Atacama Desert</span>.” *Chungará (Arica)*, vol.
42, no. 2, 2010, pp. 363-91,
<https://doi.org/10.4067/s0717-73562010000200003>.</span>

</div>

<div id="ref-RirisArroyoKalin2019" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">Riris, Philip, and Manuel
Arroyo-Kalin. “<span class="nocase">Widespread population decline in
South America correlates with mid-Holocene climate change</span>.”
*Scientific Reports*, vol. 9, 2019, p. 6850,
<https://doi.org/10.1038/s41598-019-43086-w>.</span>

</div>

<div id="ref-gorbahn2013middle" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Gorbahn, Hermann.
“<span class="nocase">The Middle Archaic Site of Pernil Alto, Southern
Peru: The Beginnings of Horticulture and Sedentariness in Mid-Holocene
Conditions</span>.” *Diálogo Andino*, no. 41, 2013, pp. 61-82,
<https://doi.org/10.4067/s0719-26812013000100005>.</span>

</div>

<div id="ref-gayo2012hydroclimate" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Gayo, E. M., et al.
“<span class="nocase">Hydroclimate variability in the low-elevation
Atacama Desert over the last 2500 yr</span>.” *Climate of the Past*,
vol. 8, no. 1, 2012, pp. 287-306,
<https://doi.org/10.5194/cp-8-287-2012>.</span>

</div>

<div id="ref-haas2004dating" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">Haas, Jonathan, et al.
“<span class="nocase">Dating the Late Archaic occupation of the Norte
Chico region in Peru</span>.” *Nature*, vol. 432, no. 7020, 2004, pp.
1020-23, <https://doi.org/10.1038/nature03146>.</span>

</div>

<div id="ref-gonzalezgarcia2021river" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">González-García, A. César, et al.
“<span class="nocase">The River and the Sky: Astronomy and Topography in
Caral Society, America’s First Urban Centers</span>.” *Latin American
Antiquity*, vol. 32, no. 1, 2021, pp. 154-72,
<https://doi.org/10.1017/laq.2020.88>.</span>

</div>

<div id="ref-bilotti2025points" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Bilotti, Giacomo, et al.
“<span class="nocase">Points, patterns, and predictions in
archaeological settlement data: site-environment relationships of
Paracas and Nasca communities in the Peruvian Andes</span>.” *Journal of
Archaeological Science*, vol. 183, 2025, p. 106385,
<https://doi.org/10.1016/j.jas.2025.106385>.</span>

</div>

<div id="ref-silverman2009cahuachi" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Silverman, Helaine.
*<span class="nocase">Cahuachi in the Ancient Nasca World</span>*.
University of Iowa Press, 2009,
<https://doi.org/10.1353/book8850>.</span>

</div>

<div id="ref-schreiber1992wari" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Schreiber, Katharina J.
*<span class="nocase">Wari Imperialism in Middle Horizon Peru</span>*.
University of Michigan Museum of Anthropological Archaeology, 1992,
<https://doi.org/10.3998/mpub.11396257>.</span>

</div>

<div id="ref-isbell2016wari" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Isbell, William H.
“<span class="nocase">Wari (Huari) culture</span>.” *The Encyclopedia of
Empire*, 2016, pp. 1-2,
<https://doi.org/10.1002/9781118455074.wbeoe080>.</span>

</div>

<div id="ref-Bandy2001" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Bandy, Matthew S.
*<span class="nocase">Population and History in the Ancient Titicaca
Basin</span>*. University of California, Berkeley, 2001,
<https://escholarship.org/uc/item/0n87w2z4>.</span>

</div>

<div id="ref-patinoc2017tumaco" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Patiño C., Diógenes.
“<span class="nocase">Tumaco-Tolita: cultura, arte y poder en la costa
pacífica</span>.” *Antropología Cuadernos de Investigación*, no. 18,
2017, p. 40, <https://doi.org/10.26807/ant.v0i18.123>.</span>

</div>

<div id="ref-mosquera2026combustion" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Mosquera, Andrés, et al.
“<span class="nocase">Combustion and cooking areas at El Edén
archaeological site, Upano Valley, Ecuador-650 BP</span>.” *Npj Heritage
Science*, vol. 14, no. 1, 2026,
<https://doi.org/10.1038/s40494-026-02686-2>.</span>

</div>

<div id="ref-drennan2008chiefdoms" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">Drennan, Robert D.
“<span class="nocase">Chiefdoms of Southwestern Colombia</span>.” *The
Handbook of South American Archaeology*, Springer New York, 2008, pp.
381-403, <https://doi.org/10.1007/978-0-387-74907-5_21>.</span>

</div>

<div id="ref-rodriguezgallo2018camellones" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">Rodríguez-Gallo, Lorena.
“<span class="nocase">Camellones e agricultura pré-hispânica na Sabana
de Bogotá-Colômbia: um exemplo de gestão da água em áreas
inundáveis</span>.” *Estudos Do Quaternário / Quaternary Studies*, no.
18, 2018, pp. 77-91, <https://doi.org/10.30893/eq.v0i18.172>.</span>

</div>

<div id="ref-spencer1992prehispanic" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Spencer, Charles S., and Elsa M.
Redmond. “<span class="nocase">Prehispanic chiefdoms of the western
Venezuelan Llanos</span>.” *World Archaeology*, vol. 24, no. 1, 1992,
pp. 134-57, <https://doi.org/10.1080/00438243.1992.9980198>.</span>

</div>

<div id="ref-gasson2002orinoquia" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Gassón, Rafael A.
“<span class="nocase">Orinoquia: The Archaeology of the Orinoco River
Basin</span>.” *Journal of World Prehistory*, vol. 16, no. 3, 2002, pp.
237-311, <https://doi.org/10.1023/a:1020978518142>.</span>

</div>

<div id="ref-topic2003chan" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Topic, John R., and Trent Barnes.
“Chan Chan.” *Oxford Art Online*, Oxford University Press, 2003,
<https://doi.org/10.1093/gao/9781884446054.article.t015869>.</span>

</div>

<div id="ref-redmond1999regional" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Redmond, Elsa M., et al.
“<span class="nocase">Regional Archaeology in the Muisca Territory: A
Study of the Fuquene and Susa Valleys</span>.” *The Journal of the Royal
Anthropological Institute*, vol. 5, no. 2, 1999, p. 284,
<https://doi.org/10.2307/2660702>.</span>

</div>

<div id="ref-henderson2005muisca" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Henderson, Hope, and Nicholas
Ostler. “<span class="nocase">Muisca settlement organization and chiefly
authority at Suta, Valle de Leyva, Colombia: A critical appraisal of
native concepts of house for studies of complex societies</span>.”
*Journal of Anthropological Archaeology*, vol. 24, no. 2, 2005, pp.
148-78, <https://doi.org/10.1016/j.jaa.2005.01.002>.</span>

</div>

<div id="ref-ugalde2017sociedades" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Ugalde, María Fernanda, and
Cristóbal Landázuri Narváez. “<span class="nocase">Sociedades
heterárquicas en el Ecuador preincaico: estudio diacrónico de la
organización política caranqui</span>.” *Revista Española de
Antropología Americana*, vol. 46, 2017, pp. 197-218,
<https://doi.org/10.5209/reaa.58294>.</span>

</div>

<div id="ref-iriarte2007construccion" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">Iriarte, José.
“<span class="nocase">La construcción social y transformación de las
comunidades del Periodo Formativo Temprano del sureste de
Uruguay</span>.” *Boletín de Arqueología PUCP*, no. 11, 2007, pp.
143-66,
<https://doi.org/10.18800/boletindearqueologiapucp.200701.006>.</span>

</div>

<div id="ref-cabreraperez2005patrimonio" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Cabrera Pérez, Leonel.
“<span class="nocase">Patrimonio y arqueología en el sur de Brasil y
región Este de Uruguay: los cerritos de Indios</span>.” *Salduie*, no.
5, 2005, pp. 221-54,
<https://doi.org/10.26754/ojs_salduie/sald.200556513>.</span>

</div>

<div id="ref-anderson2016reconsidering" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Anderson, Atholl, et al.
“<span class="nocase">Reconsidering Precolumbian Human Colonization in
the Galápagos Islands, Republic of Ecuador</span>.” *Latin American
Antiquity*, vol. 27, no. 2, 2016, pp. 169-83,
<https://doi.org/10.7183/1045-6635.27.2.169>.</span>

</div>

<div id="ref-covey2006how" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">Covey, R.
*<span class="nocase">How the Incas Built Their Heartland</span>*.
University of Michigan Press, 2006,
<https://doi.org/10.3998/mpub.88668>.</span>

</div>

<div id="ref-humphreys1986huanuco" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Humphreys, A. J. B., et al.
“<span class="nocase">Huanuco Pampa: An Inca City and Its
Hinterland</span>.” *The South African Archaeological Bulletin*, vol.
41, no. 143, 1986, p. 38, <https://doi.org/10.2307/3887723>.</span>

</div>

<div id="ref-r2021multidisciplinary" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Davidson, R., et al.
“<span class="nocase">A Multidisciplinary Review of the Inka Imperial
Resettlement Policy and Implications for Future Investigations.</span>”
*Genes*, vol. 12, no. 2, 2021, p. 215,
<https://doi.org/10.3390/genes12020215>.</span>

</div>

<div id="ref-garcia2021radiocarbon" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">García, Alejandro, et al.
“<span class="nocase">Radiocarbon Chronology of the Inca Expansion in
Argentina</span>.” *Antípoda. Revista de Antropología y Arqueología*,
no. 42, 2021, pp. 51-83,
<https://doi.org/10.7440/antipoda42.2021.03>.</span>

</div>

<div id="ref-wernke2013land" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Wernke, Steven A.
“<span class="nocase">The Land And Peoples of the Colca Valley</span>.”
*Negotiated Settlements*, University Press of Florida, 2013, pp. 39-68,
<https://doi.org/10.5744/florida/9780813042497.003.0003>.</span>

</div>

<div id="ref-Klein2011" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Klein, Herbert S.
*<span class="nocase">A Concise History of Bolivia</span>*. Cambridge
University Press, 2011,
<https://doi.org/10.1017/CBO9780511976964>.</span>

</div>

<div id="ref-Gootenberg1991" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Gootenberg, Paul.
“<span class="nocase">Population and Ethnicity in Early Republican Peru:
Some Revisions</span>.” *Latin American Research Review*, vol. 26, no.
3, 1991, pp. 109-57, <https://doi.org/10.1017/S0023879100023955>.</span>

</div>

<div id="ref-Bakewell1984" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Bakewell, Peter J.
*<span class="nocase">Miners of the Red Mountain: Indian Labor in
Potosí, 1545-1650</span>*. University of New Mexico Press, 1984,
<https://unmpress.com/books/miners-red-mountain/9780826307699>.</span>

</div>

<div id="ref-Tandeter1993" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Tandeter, Enrique.
*<span class="nocase">Coercion and Market: Silver Mining in Colonial
Potosí, 1692-1826</span>*. University of New Mexico Press, 1993,
<https://unmpress.com/>.</span>

</div>

<div id="ref-Wightman1990" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Wightman, Ann M.
*<span class="nocase">Indigenous Migration and Social Change: The
Forasteros of Cuzco, 1570-1720</span>*. Duke University Press, 1990,
<https://doi.org/10.1215/9780822382843>.</span>

</div>

<div id="ref-Larson1998" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Larson, Brooke.
*<span class="nocase">Cochabamba, 1550-1900: Colonialism and Agrarian
Transformation in Bolivia</span>*. Duke University Press, 1998,
<https://doi.org/10.1215/9780822382829>.</span>

</div>

<div id="ref-Klein1993" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">Klein, Herbert S.
*<span class="nocase">Haciendas and Ayllus: Rural Society in the
Bolivian Andes in the Eighteenth and Nineteenth Centuries</span>*.
Stanford University Press, 1993,
<https://doi.org/10.1515/9781503622050>.</span>

</div>

<div id="ref-Dell2010Mita" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Dell, Melissa.
“<span class="nocase">The Persistent Effects of Peru’s Mining
Mita</span>.” *Econometrica*, vol. 78, no. 6, 2010, pp. 1863-903,
<https://doi.org/10.3982/ECTA8121>.</span>

</div>

<div id="ref-hamerly1990historia" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline">Hamerly, Michael T., and Robson
Brines Tyrer. “<span class="nocase">Historia demografica y economica de
la audiencia de Quito: Poblacion indigena e industria textil,
1600-1800.</span>” *The Hispanic American Historical Review*, vol. 70,
no. 1, 1990, p. 195, <https://doi.org/10.2307/2516393>.</span>

</div>

<div id="ref-minchom2019people" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">Minchom, Martin.
*<span class="nocase">The People of Quito, 1690-1810</span>*. Routledge,
2019, <https://doi.org/10.4324/9780429313462>.</span>

</div>

<div id="ref-Maeder1969" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Maeder, Ernesto J. A.
*<span class="nocase">Evolución demográfica argentina de 1810 a
1869</span>*. Editorial Universitaria de Buenos Aires (EUDEBA), 1969,
<https://www.eudeba.com.ar/>.</span>

</div>

<div id="ref-Mamalakis1980" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">Mamalakis, Markos J.
*<span class="nocase">Historical Statistics of Chile: Demography and
Labor Force</span>*. vol. 2, Greenwood Press, 1980,
<https://www.bloomsbury.com/>.</span>

</div>

<div id="ref-Pellegrino2003" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Pellegrino, Adela.
“<span class="nocase">Caracterización demográfica del Uruguay</span>.”
*Documentos de Trabajo Del Programa de Población, Universidad de La
República*, 2003, <https://www.colibri.udelar.edu.uy/>.</span>

</div>

<div id="ref-jackson2015managing" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">Jackson, Robert H.
“<span class="nocase">Managing the Missions and Social-Cultural
Change</span>.” *Demographic Change and Ethnic Survival Among the
Sedentary Populations on the Jesuit Mission Frontiers of Spanish South
America, 1609-1803*, BRILL, 2015, pp. 11-58,
<https://doi.org/10.1163/9789004285002_003>.</span>

</div>

<div id="ref-socolow1978merchants" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">Socolow, Susan Migden.
*<span class="nocase">Merchants of Buenos Aires 1778-1810</span>*.
Cambridge University Press, 1978,
<https://doi.org/10.1017/cbo9780511759826>.</span>

</div>

<div id="ref-Baily1999" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Baily, Samuel L.
*<span class="nocase">Immigrants in the Lands of Promise: Italians in
Buenos Aires and New York City, 1870-1914</span>*. Cornell University
Press, 1999, <https://doi.org/10.7591/9781501720758>.</span>

</div>

<div id="ref-contente2017numeros" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Contente, Claudia.
“<span class="nocase">De los números a las personas. Los habitantes de
San Vicente (Buenos Aires) según el Primer Censo Nacional Argentino
(1869)</span>.” *Revista de Indias*, vol. 77, no. 269, 2017, pp.
197-234, <https://doi.org/10.3989/revindias.2017.007>.</span>

</div>

<div id="ref-Gonzalez2015Proyecciones" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">González, Leandro M.
*<span class="nocase">Proyecciones de la población argentina a lo largo
del siglo XXI</span>*. UN ECLAC / CEPAL-CELADE, 2015,
<https://hdl.handle.net/11362/39372>.</span>

</div>

<div id="ref-Nathan2016Diverging" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Nathan, Mathías, et al.
“<span class="nocase">Diverging patterns of fertility decline in
Uruguay</span>.” *Demographic Research*, 2016,
<https://doi.org/10.4054/demres.2016.34.20>.</span>

</div>

<div id="ref-Mardones2025Demographic" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">Mardones, Francisco, et al.
“<span class="nocase">The demographic transition in Chile</span>.” *MOJ
Public Health*, 2025,
<https://doi.org/10.15406/mojph.2025.14.00489>.</span>

</div>

<div id="ref-Ollino2006Redistribucion" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Ollino, Daniela González, and
Jorge Rodríguez Vignoli. “<span class="nocase">Redistribución espacial y
migración interna de la población en Chile en los últimos 35 años
(1965-2002): una síntesis de las hipótesis y la evidencia</span>.”
*Estudios Demográficos y Urbanos*, 2006,
<http://www.redalyc.org/articulo.oa?id=31200204>.</span>

</div>

<div id="ref-Dockemdorff2000Santiago" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">Dockemdorff, Eduardo, et al.
“<span class="nocase">Santiago de Chile: metropolization, globalization
and inequity</span>.” *Environment and Urbanization*, 2000,
<https://doi.org/10.1177/095624780001200112>.</span>

</div>

<div id="ref-Rodriguez2026Poblacion" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">Rodríguez, Facundo Daniel, and
Julio Francisco Villarreal Garcia. “<span class="nocase">Población y
colonialismo: un estudio histórico de la transformación demográfica de
las Islas Malvinas tras la usurpación británica de 1833</span>.”
*Secuencia*, 2026,
<https://doi.org/10.18234/secuencia.v0i126.2610>.</span>

</div>

<div id="ref-Ludecke2022140" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">Lüdecke, C.
“<span class="nocase">140 years ago: the German station at South Georgia
(South Atlantic) of the First International Polar Year
(1882-1883)</span>.” *Polarforschung*, 2022,
<https://doi.org/10.5194/polf-90-39-2022>.</span>

</div>

<div id="ref-Arias2007Una" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">Arias, Adriana Carolina Silva, and
Patricia González Román. “<span class="nocase">Una revisión a la
composición y transición demográfica en Colombia</span>.” *Revista
Facultad de Ciencias Económicas*, 2007,
<http://www.redalyc.org/articulo.oa?id=90915205>.</span>

</div>

<div id="ref-Steiner2008Exodos" class="csl-entry">

<span class="csl-left-margin">120.
</span><span class="csl-right-inline">Steiner, Lina María Sánchez.
“<span class="nocase">Éxodos rurales y urbanización en Colombia.
Perspectiva histórica y aproximaciones teóricas</span>.” *Bitácora
Urbano Territorial*, 2008,
<https://revistas.unal.edu.co/index.php/bitacora/article/view/18522>.</span>

</div>

<div id="ref-Barbosa2024Estimating" class="csl-entry">

<span class="csl-left-margin">121.
</span><span class="csl-right-inline">Barbosa, Pablo Blas Tupac Silva,
et al. “<span class="nocase">Estimating the incidence of Venezuelan
migration and other socioeconomic factors on urban growth in
Colombia</span>.” *PLOS ONE*, 2024,
<https://doi.org/10.1371/journal.pone.0301552>.</span>

</div>

<div id="ref-Arias2024Demography" class="csl-entry">

<span class="csl-left-margin">122.
</span><span class="csl-right-inline">Arias, Jenny Garcia.
“<span class="nocase">The Demography of Crisis-Driven Outflows from
Venezuela</span>.” *Population and Development Review*, 2024,
<https://doi.org/10.1111/padr.12651>.</span>

</div>

<div id="ref-C2020Migracion" class="csl-entry">

<span class="csl-left-margin">123.
</span><span class="csl-right-inline">C., Mauricio Phélan, and Emilio
Osorio A. “<span class="nocase">Migración y refugio en Venezuela 1998 -
2020. Dos miradas de una tragedia</span>.” *Trayectorias Humanas
Trascontinentales*, 2020, <https://doi.org/10.25965/trahs.2226>.</span>

</div>

<div id="ref-Lujan1966Tasas" class="csl-entry">

<span class="csl-left-margin">124.
</span><span class="csl-right-inline">Luján, Héctor.
*<span class="nocase">Tasas de inmigracion de Lima Metropolitana:
estudio comparativo de la encuesta de migracion del CELADE (1965) y el
censo de poblacion del Peru (1961); trabajo final de
investigacion</span>*. UN ECLAC / CEPAL-CELADE, 1966,
<https://hdl.handle.net/11362/20986>.</span>

</div>

<div id="ref-Sacristanrodriguez2022Migracion" class="csl-entry">

<span class="csl-left-margin">125.
</span><span class="csl-right-inline">Sacristán-Rodríguez, Claudia
Patricia, and Helmer Fernando Llanez Anaya. “<span class="nocase">La
migración venezolana a Colombia y Perú</span>.” *Migraciones*, 2022,
<https://doi.org/10.14422/mig.i54y2022.003>.</span>

</div>

<div id="ref-Censos2023Conciliacion" class="csl-entry">

<span class="csl-left-margin">126.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Censos (INEC). *<span class="nocase">Conciliación Demográfica del
Ecuador 1950-2022</span>*. INEC Ecuador, 2023,
<https://www.ecuadorencifras.gob.ec/documentos/web-inec/Bibliotecas/Libros/cuadernos_trabajo/Conciliacion_Demogr%C3%A1fica.pdf>.</span>

</div>

<div id="ref-Garcia2022Efecto" class="csl-entry">

<span class="csl-left-margin">127.
</span><span class="csl-right-inline">Carmen Ledo García, María del.
“<span class="nocase">Efecto de las migraciones en las concentraciones
urbanas de Santa Cruz, Cochabamba, La Paz y El Alto, Bolivia.</span>”
*Hábitat y Sociedad*, 2022,
<https://doi.org/10.12795/habitatysociedad.2022.i15.02>.</span>

</div>

</div>
