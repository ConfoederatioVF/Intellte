Studies on Population
================
Aust Kätzchen
19 November 2026

- [Abstract](#abstract)
- [Background](#background)
- [Methodology](#methodology)
  - [Spatial Architecture of the Fourteen Regional
    Modules](#spatial-architecture-of-the-fourteen-regional-modules)
  - [Multi-Repository Archaeology and Terra Preta
    Kriging](#multi-repository-archaeology-and-terra-preta-kriging)
- [Testing and Validation](#testing-and-validation)
  - [Variogram Calibration and Environmental Drift
    Diagnostics](#variogram-calibration-and-environmental-drift-diagnostics)
  - [Catchment Coverage, Source Provenance and Census
    Reconciliation](#catchment-coverage-source-provenance-and-census-reconciliation)
- [Results](#results)
  - [Pre-Columbian Holocene Expansion (10000BC to
    1500AD)](#pre-columbian-holocene-expansion-10000bc-to-1500ad)
  - [Columbian Epidemiological Collapse and Colonial Divergence (1500AD
    to
    1825AD)](#columbian-epidemiological-collapse-and-colonial-divergence-1500ad-to-1825ad)
  - [Post-Independence National and Frontier Expansion (1811AD to
    2026AD)](#post-independence-national-and-frontier-expansion-1811ad-to-2026ad)
  - [Comparison with Global Historical
    Baselines](#comparison-with-global-historical-baselines)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Sources](#sources)

# Abstract

Reconstructing the long-run spatial demography of tropical and lowland
South America requires reconciling prehistoric settlement archaeology,
sixteenth-century riverine chronicles, colonial missionary and fiscal
registers and national censuses from the nineteenth to twenty-first
centuries. Global historical databases such as the History Database of
the Global Environment downscale national estimates onto 5-arcminute
raster grids through universal environmental suitability functions and
distance-to-water proxies
[\[1\]](#ref-KleinGoldewijk2010)[\[2\]](#ref-KleinGoldewijk2011)[\[3\]](#ref-KleinGoldewijk2017).
Across tropical South America, where pre-Columbian communities converted
nutrient-poor oxisols into fertile dark-earth anthrosols and built dense
interfluvial settlements, top-down allocation models systematically
understate interior carrying capacity. Earlier demographic syntheses by
McEvedy and Jones (1978) and Maddison (2001) likewise assigned
minimalist totals to Brazil and the tropical lowlands, reflecting
twentieth-century ecological determinism rather than archaeological
field data [\[4\]](#ref-McEvedyJones1978)[\[5\]](#ref-Maddison2001).
PRETA constructs a bottom-up spatial demography spanning Amazonia,
extra-Amazonian Brazil, Bolivia, Paraguay and the Guianas across 12,65M
km² from 10000BC to 2026AD.

PRETA integrates fourteen constituent regional modules containing 13.672
coordinate-anchored settlement gazetteer records alongside 64.713
spatially deduplicated archaeological observations compiled from over
110.000 raw entries across seventeen national and specialist
repositories
[\[6\]](#ref-IPHAN2024)[\[7\]](#ref-SIGDA2024)[\[8\]](#ref-ICANH2024)[\[9\]](#ref-Bird2022p3k14c)[\[10\]](#ref-Capriles2023)[\[11\]](#ref-XRONOS2024)[\[12\]](#ref-Walker2023)[\[13\]](#ref-Peripato2023)[\[14\]](#ref-deSouza2018)[\[15\]](#ref-Sales2021).
Within the valid terrestrial mask of 142.538 5-arcminute cells, the
kriging pipeline retains 64.388 archaeological records (98,52% from
primary national and regional registries and 1,48% from crowd-sourced
monument catalogues), yielding 213.613,88 weighted domestic
site-equivalents across 4.278 active catchments out of 4.744 domestic
catchments (90,18% coverage). Spatial interpolation solves a two-scale
non-stationary Matérn covariance model ($\nu = 3/2$) following Paciorek
and Schervish (2006) with dimensionless structural ranges
$\tau_1 = 1,35$ and $\tau_2 = 2,9025$ (short- and long-scale weights
0,80 and 0,20), calibrated against weighted least-squares environmental
covariates across nine chronological horizons (variogram $R^2$ from
0,9638 to 0,9994) [\[16\]](#ref-PaciorekSchervish2006). Under the
Operation Viscount 2.0 scope harmonisation, Andean Bolivia and Andean
and Coastal Peru are assigned to QUIPU while Amazonian Bolivia (El Beni,
Pando, Santa Cruz) and Amazonian Peru (Amazonas, Loreto, Madre de Dios,
San Martín, Ucayali) remain within PRETA; for pan-continental
comparability, Figures 1 and 3 and the baseline comparison retain the
full national and Andean-headwater conditioning series.

Across the five strictly lowland pre-Columbian modules, population rose
from 60,82k in 10000BC to 973,4k in 3000BC, 1,81M in 1000BC, 2,58M at
0AD, 5,24M at 1000AD and 6,38M at 1500AD (1,56M in Eastern Amazonia,
2,47M in the lowland Western Amazon, 1,20M in Southern Brazil, 940k in
North-Eastern Brazil and 204k in the Guianas). When the Central Andean
and Bolivian Highland conditioning zones are included, the pan-domain
total expands from 87,37k in 10000BC to 4,49M at 1AD, 9,57M at 1000AD
and 11,55M in 1500AD
[\[17\]](#ref-Denevan1992)[\[18\]](#ref-Heckenberger2003)[\[19\]](#ref-Prumers2022)[\[20\]](#ref-Rostain2024)[\[21\]](#ref-Schaan2008)[\[22\]](#ref-Clement2015).
Following European arrival between 1500AD and 1595AD, virgin-soil
epidemics, slaving raids and mining labour drafts reduced indigenous
numbers by 70% to 90% along accessible corridors, driving Brazil to a
nadir of 1,97M in 1600AD, Paraguay to 158k in 1620AD and the Colonial
Spanish Amazon to 399,2k in 1800AD
[\[23\]](#ref-Hemming1978)[\[24\]](#ref-Sweet1974)[\[25\]](#ref-Newson1995)[\[26\]](#ref-Maeder1980)[\[27\]](#ref-Block1994).
Eighteenth-century recovery, transatlantic forced migration,
nineteenth-century European and Asian immigration and twentieth-century
frontier urbanisation lifted the pan-domain total to 232,1M by 2026AD,
comprising Brazil (212,58M), whole Bolivia (11,53M, of which 3,83M
inhabit the three Amazonian departments), Paraguay (6,28M) and the Three
Guianas (1,73M), alongside 3,30M residents in Amazonian Peru in 2025AD
[\[28\]](#ref-IBGE2023)[\[29\]](#ref-INE_Bolivia_2024)[\[30\]](#ref-INE_Paraguay_2022)[\[31\]](#ref-BOS_Guyana_2016)[\[32\]](#ref-ABS_Suriname_2014)[\[33\]](#ref-INSEE_Guyane_2023).

<img src="figures/fig1_preta_macro_zones.png" width="100%" style="display: block; margin: auto;" />

# Background

Historical demography in tropical and lowland South America has long
contended with mid-twentieth-century environmental determinism. In
formulating Amazonia as a counterfeit paradise, Betty Meggers argued
that weathered tropical oxisols and ultisols imposed a rigid ecological
ceiling on human organisation, confining pre-Columbian societies to
small, mobile swidden hamlets incapable of sustaining permanent towns or
dense agrarian populations [\[34\]](#ref-Meggers1957). Early global
syntheses adopted those low ceilings directly. Colin McEvedy and Richard
Jones (1978) allotted 1,0M inhabitants to Brazil in 1500AD and 750k to
the rest of tropical lowland South America, implying a landscape barely
touched by human cultivation before European contact
[\[4\]](#ref-McEvedyJones1978). Angus Maddison retained similarly
minimal aggregates in his millennial accounts, treating the South
American interior outside the Andes as demographically negligible
[\[5\]](#ref-Maddison2001).

Cultural geographers and tropical archaeologists overturned that
consensus over the past half-century. Building on Donald Lathrap’s
riverine model of Upper Amazonian cultural radiation
[\[35\]](#ref-lathrap1970upper), William M. Denevan assembled
ethnohistorical and ecological evidence placing the 1492AD population of
greater Amazonia between 5,6M and 6,8M
[\[17\]](#ref-Denevan1992)[\[36\]](#ref-denevan2001cultivated).
Stratigraphic excavations by Anna Roosevelt at Caverna da Pedra Pintada
in Pará demonstrated that Paleoindian foragers occupied the lower Amazon
by 10000BC, while her geophysical surveys on Marajó Island documented
complex mound-building chiefdoms
[\[37\]](#ref-Roosevelt1996)[\[38\]](#ref-roosevelt1991moundbuilders).
Over the past three decades, regional fieldwork has established dense
pre-Columbian settlement across multiple sub-basins: walled plaza towns
and 50-metre arterial avenues in the Upper Xingu
[\[18\]](#ref-Heckenberger2003)[\[39\]](#ref-heckenberger2005)[\[40\]](#ref-heckenberger2008urbanism),
raised fields, fish weirs and Casarabe urban centres across the Llanos
de Moxos
[\[19\]](#ref-Prumers2022)[\[41\]](#ref-erickson2000applied)[\[42\]](#ref-erickson2006domesticated)[\[43\]](#ref-Lombardo2020),
and monumental garden cities interconnected by sunken roads in the Upano
Valley [\[20\]](#ref-Rostain2024).

Pedological and palaeoecological research has shown how indigenous
communities surmounted the nutrient poverty of upland soils. Rather than
relying solely on the narrow alluvial floodplains (*várzea*) that cover
less than two percent of the basin, cultivators transformed leached
upland *terra firme* soils into fertile Amazonian Dark Earths (*Terra
Preta de Índio* and *Terra Mulata*) through sustained deposition of
pyrogenic carbon, domestic organic refuse and ash
[\[44\]](#ref-Glaser2004)[\[45\]](#ref-Lehmann2003)[\[46\]](#ref-Woods2009)[\[47\]](#ref-arroyokalin2012dark)[\[48\]](#ref-macedo2017pedogenetic)[\[49\]](#ref-alho2018spatial).
Recent multi-site geochemical and micromorphological analyses confirm
the anthropogenic origin of these horizons and reveal spatial gradients
from intensive village middens to broad agricultural zones
[\[50\]](#ref-lombardo2022evidence)[\[51\]](#ref-silva2021hypothesis)[\[52\]](#ref-McMichael2014)[\[53\]](#ref-Stenborg2012).
Concurrently, indigenous agroforestry enriched the forest canopy with
domesticated and semi-domesticated tree species, including peach palm
(*Bactris gasipaes*), Brazil nut (*Bertholletia excelsa*), cacao
(*Theobroma cacao*) and açai (*Euterpe oleracea*), forming anthropogenic
parklands with far higher carrying capacities than unmanaged forest
[\[22\]](#ref-Clement2015)[\[54\]](#ref-balee1994footprints)[\[55\]](#ref-iriarte2020origins)[\[56\]](#ref-watling2018direct).
Airborne LiDAR and remote-sensing surveys across the southern Amazon rim
and Acre indicate that thousands of geometric earthworks and mounded
villages remain concealed beneath modern forest cover
[\[13\]](#ref-Peripato2023)[\[14\]](#ref-deSouza2018)[\[57\]](#ref-desouza2019climate)[\[58\]](#ref-parssinen2009geoglyphs)[\[59\]](#ref-carson2014environmental)[\[60\]](#ref-watling2017impact).

Sixteenth- and seventeenth-century European chronicles corroborate the
archaeological evidence for dense riverine settlement. Gaspar de
Carvajal’s account of Francisco de Orellana’s 1541-1542AD descent down
the Amazon describes contiguous riverside towns stretching for leagues
through Omagua and Machiparo territory, equipped with palisades,
war-canoe fleets and storehouses of manioc flour and dried fish
[\[23\]](#ref-Hemming1978)[\[24\]](#ref-Sweet1974). When Cristóbal de
Acuña ascended the river with Pedro Teixeira in 1639AD, bluffs and
islands remained populous despite early epidemic disruption, whereas
along the Atlantic coast of Brazil, Pero Vaz de Caminha (1500AD), Hans
Staden (1557AD) and Jean de Léry (1578AD) documented populous Tupinambá
villages capable of mobilising regional war confederacies
[\[23\]](#ref-Hemming1978)[\[61\]](#ref-fausto1992fragmentos).

Gridded global reconstructions such as HYDE 3.1 and HYDE 3.2 marked an
important step by downscaling national estimates onto 5-arcminute cells
using coastlines, rivers, slope and climate
[\[1\]](#ref-KleinGoldewijk2010)[\[2\]](#ref-KleinGoldewijk2011)[\[3\]](#ref-KleinGoldewijk2017).
Because global downscaling relies on national totals and universal
suitability curves, however, it concentrates pre-Columbian inhabitants
along modern urban corridors and narrow riverbanks while underallocating
settlement to interfluvial earthworks, *sambaqui* shell mounds,
Araucaria highland pit-house clusters and dark-earth plateaus. Global
series also smooth over the asynchronous timing of post-1500AD
epidemiological collapse across distinct river basins and colonial
frontiers [\[25\]](#ref-Newson1995)[\[62\]](#ref-newson1996epidemics).

To overcome these top-down distortions, PRETA unifies five evidentiary
strata across 12,65M km². The pre-contact substrate draws on 64.713
spatially deduplicated archaeological sites and 1.323 dark-earth
contexts compiled from seventeen national and specialist registers,
including Brazil’s IPHAN SICG, Peru’s SIGDA, Colombia’s ICANH, PEOPLE
3000 p3k14c, AndesC14, XRONOS and Amazonian earthwork inventories
[\[6\]](#ref-IPHAN2024)[\[7\]](#ref-SIGDA2024)[\[8\]](#ref-ICANH2024)[\[9\]](#ref-Bird2022p3k14c)[\[10\]](#ref-Capriles2023)[\[11\]](#ref-XRONOS2024)[\[63\]](#ref-Riris2018)[\[64\]](#ref-pydaniel2023lifetimes).
Contact-era chronicles and colonial parish, fiscal and missionary
records bridge the sixteenth to eighteenth centuries, incorporating
Jesuit *cartas anuas* and reduction censuses in Paraguay, Maynas, Moxos
and Chiquitos alongside Portuguese captaincy hearth counts and Pombaline
and Bourbon governor tallies
[\[26\]](#ref-Maeder1980)[\[27\]](#ref-Block1994)[\[65\]](#ref-Marcilio1984)[\[66\]](#ref-marcilio1986crescimento)[\[67\]](#ref-Alden1963)[\[68\]](#ref-maeder1992misiones)[\[69\]](#ref-Schwartz1985)[\[70\]](#ref-monteiro1994negros)[\[71\]](#ref-Radding2005).
Post-independence enumerations anchor the nineteenth and twentieth
centuries, from Brazil’s 1872 imperial census and José María Dalence’s
1851 Bolivian statistical survey to early Paraguayan counts and debates
over mortality in the War of the Triple Alliance (1864-1870AD)
[\[72\]](#ref-IBGE1874)[\[73\]](#ref-dalence1851bosquejo)[\[74\]](#ref-WhighamPotthast1999)[\[75\]](#ref-whigham2002refining)[\[76\]](#ref-reber1988demographics)[\[77\]](#ref-Maeder1984)[\[78\]](#ref-kleinpenning2003paraguay)[\[79\]](#ref-merrick1979population)[\[80\]](#ref-furtado1963formacao).
Contemporary trajectories rest on modern censuses administered by IBGE
in Brazil, INE in Bolivia and Paraguay, INSEE in French Guiana, ABS in
Suriname and the Bureau of Statistics in Guyana
[\[28\]](#ref-IBGE2023)[\[29\]](#ref-INE_Bolivia_2024)[\[30\]](#ref-INE_Paraguay_2022)[\[31\]](#ref-BOS_Guyana_2016)[\[32\]](#ref-ABS_Suriname_2014)[\[33\]](#ref-INSEE_Guyane_2023)[\[81\]](#ref-ine1900censo)[\[82\]](#ref-ine1950censo)[\[83\]](#ref-ine2012censo)[\[84\]](#ref-dgeec1952censo).

# Methodology

## Spatial Architecture of the Fourteen Regional Modules

To capture shifting political boundaries, hydrological basins and
divergent colonial administrative regimes across twelve millennia, PRETA
partitions its core archive into fourteen constituent regional modules
grouped under three chronological regimes (Table 1 and Figure 1). Regime
1 covers the pre-Columbian Holocene from 10000BC to European contact
across five lowland and littoral domains: Eastern Amazon Basin
(10000BC-1542AD), Western Amazon Basin (10000BC-1542AD), North-Eastern
Brazil (10000BC-1500AD), Southern Brazil (10000BC-1500AD) and
Pre-Columbian Guianas (10000BC-1595AD). Regime 2 tracks four colonial
administrative frontiers from 1500AD to independence: Colonial Brazil
(1500-1822AD), Colonial Guianas (1595-1815AD), Colonial Paraguay
(1537-1811AD) and Colonial Spanish Amazon (1542-1825AD). Regime 3
compiles five post-independence trajectories extending to 2025-2026AD:
Brazil after Independence (1822-2026AD), Amazonian Bolivia after
Independence (1825-2026AD), Paraguay after Independence (1811-2026AD),
Guianas post-1815 (1815-2026AD) and Amazonian Peru after Independence
(1821-2026AD). Across all fourteen chapter gazetteers, PRETA anchors
13.672 coordinate-indexed settlement records to contemporary municipal
and sub-basin polygons, splicing border transitions across 1872, 1879,
1900, 1903, 1938, 1940, 1950, 1960 and 1975 without territorial
overlaps.

Under Operation Viscount 2.0 territorial scope harmonisation, Andean and
Western Bolivia (La Paz, Oruro, Potosí, Cochabamba, Chuquisaca and
Tarija) and Andean and Coastal Peru belong to QUIPU, whereas Amazonian
Bolivia (El Beni, Pando and Santa Cruz across 650.856 km²) and Amazonian
Peru (Amazonas, Loreto, Madre de Dios, San Martín and Ucayali across
669.684 km²) remain anchored within PRETA. At the continental scale,
pre-Columbian spatial kriging still incorporates an Andean and
extra-regional conditioning belt (spanning Peruvian SIGDA monuments,
Colombian ICANH sites and Bolivian Altiplano radiocarbon corpora) so
that headwater river valleys along the eastern Andean flanks are
interpolated without edge distortion
[\[7\]](#ref-SIGDA2024)[\[8\]](#ref-ICANH2024)[\[10\]](#ref-Capriles2023)[\[85\]](#ref-Stanish2003)[\[86\]](#ref-Janusek2008)[\[87\]](#ref-Bauer2004).
Accordingly, Figures 1 and 3 and the global baseline comparison in Table
4 retain both the strictly lowland five-module pre-Columbian sum (6,38M
at 1500AD) and the pan-domain comparative totals (11,55M at 1500AD and
232,1M in 2026AD) needed for direct national reconciliation against HYDE
3.2 and McEvedy and Jones
[\[3\]](#ref-KleinGoldewijk2017)[\[4\]](#ref-McEvedyJones1978).

| Research Module | Chronological Span | Territorial Extent | Benchmarks | Initial Count | Peak Population |
|:---|:---|:---|:---|:---|:---|
| **1. Eastern Amazon Basin** | 10000BC-1542AD | 2,69M km² | 22 | 608,4k | 1,56M |
| **2. Western Amazon Basin** | 10000BC-1542AD | 4,19M km² | 22 | 18,5k | 2,47M |
| **3. North-Eastern Brazil** | 10000BC-1500AD | 1,88M km² | 21 | 13,2k | 940k |
| **4. Southern Brazil** | 10000BC-1500AD | 1,92M km² | 21 | 15k | 1,2M |
| **5. Pre-Columbian Guianas** | 10000BC-1595AD | 0,45M km² | 22 | 1,6k | 204k |
| **6. Colonial Brazil** | 1500AD-1822AD | 8,54M km² | 10 | 4M | 4,54M |
| **7. Colonial Guianas** | 1595AD-1815AD | 0,45M km² | 7 | 193k | 224k |
| **8. Colonial Paraguay** | 1537AD-1811AD | 0,42M km² | 9 | 257k | 257k |
| **9. Colonial Spanish Amazon** | 1542AD-1825AD | 1,87M km² | 8 | 919k | 919k |
| **10. Brazil post-1822** | 1822AD-2026AD | 8,55M km² | 16 | 4,25M | 212,58M |
| **11. Amazonian Bolivia post-1825** | 1825AD-2026AD | 1,12M km² | 11 | 184k | 3,83M |
| **12. Paraguay post-1811** | 1811AD-2026AD | 0,42M km² | 16 | 214,5k | 6,29M |
| **13. Guianas post-1815** | 1815AD-2026AD | 0,45M km² | 25 | 230,9k | 1,73M |
| **14. Amazonian Peru post-1821** | 1821AD-2026AD | 0,67M km² | 11 | 136,3k | 3,3M |

Architecture of the fourteen constituent research modules in PRETA.

## Multi-Repository Archaeology and Terra Preta Kriging

To distribute pre-Columbian populations without relying on modern city
footprints, PRETA compiles 64.713 spatially deduplicated archaeological
records from over 110.000 raw entries across seventeen national and
specialist registers (Table 2). In Brazil and the lowlands, the corpus
rests on IPHAN’s Sistema Integrado de Conhecimento e Gestão (21.484
deduplicated sites from 32.933 raw entries after collapsing CRM survey
clusters within 1,2 km) [\[6\]](#ref-IPHAN2024), Walker et al. (2.080
Amazonian ADE and earthwork sites) [\[12\]](#ref-Walker2023), Peripato
et al. (157 unique remote-sensing earthworks after removing 804 overlaps
within 1,5 km of Walker et al.) [\[13\]](#ref-Peripato2023), de Souza et
al. (2.778 southern-rim contexts) [\[14\]](#ref-deSouza2018), Sales et
al. (56 Andean-Amazonian transition points) [\[15\]](#ref-Sales2021),
unpublished Peruvian Amazonian site coordinates
[\[88\]](#ref-coomes2021geolocatio), French Guiana ring-ditch and ADE
excavations
[\[89\]](#ref-mestre2013ringditches)[\[90\]](#ref-renard2012ecological),
a continental radiocarbon compilation (7.164 dates) and 84 canonical
Terra Preta survey hubs
[\[44\]](#ref-Glaser2004)[\[45\]](#ref-Lehmann2003)[\[46\]](#ref-Woods2009)[\[91\]](#ref-neves2008ecology)[\[92\]](#ref-schaan2012sacred).
Along the Andean conditioning flank, PRETA ingests Peru’s SIGDA monument
cadastre (14.311 sites and 2.711 Qhapaq Ñan road and *tambo* nodes)
[\[7\]](#ref-SIGDA2024), Colombia’s ICANH register (5.542 deduplicated
sites from 22.146 raw entries) [\[8\]](#ref-ICANH2024), PEOPLE 3000
p3k14c and AndesC14 (4.693 dates)
[\[9\]](#ref-Bird2022p3k14c)[\[63\]](#ref-Riris2018), XRONOS radiocarbon
dates for Bolivia and Peru incorporating the Bolivian Radiocarbon
Database (2.197 dates)
[\[10\]](#ref-Capriles2023)[\[11\]](#ref-XRONOS2024), OpenStreetMap and
Wikidata Andean localities (952 points) and 424 published regional
survey hubs across Tiwanaku, Cusco, Huari, Chavín and Huánuco Pampa
[\[85\]](#ref-Stanish2003)[\[86\]](#ref-Janusek2008)[\[87\]](#ref-Bauer2004)[\[93\]](#ref-burger1992chavin)[\[94\]](#ref-isbell1991huari)[\[95\]](#ref-morris1985huanuco)[\[96\]](#ref-church2020kuelap).
Across the corpus, 1.323 sites carry explicit Amazonian Dark Earth
determinations.

| Source Repository | Geographical Scope | Record Type | Ingested Records | ADE Sites |
|:---|:---|:---|:---|:---|
| **IPHAN SICG Brazil (1,2 km dedup)** | Brazil (26 States + DF) | National Site Register | 21.484 | 144 |
| **Peru Ministry of Culture SIGDA** | Peru (Sierra & Amazonia) | Official Monument Cadastre | 14.311 | 0 |
| **Peru SIGDA Qhapaq Ñan** | Peruvian Inca Road Network | Road & Tambo Nodes | 2.711 | 0 |
| **Colombia ICANH Registry** | Colombia (Andes & Amazonia) | National Site Register | 5.542 | 0 |
| **SVEA Radiocarbon South America** | Continental South America | Harmonised Radiocarbon | 7.164 | 0 |
| **PEOPLE 3000 p3k14c / AndesC14** | Peru, Bolivia, Ecuador & SA | Radiocarbon Compilation | 4.693 | 0 |
| **XRONOS Bolivia & Peru (BRD)** | Bolivia & Peru (Capriles BRD) | Radiocarbon Compilation | 2.197 | 0 |
| **de Souza et al. (2018) C14** | Southern Amazon Rim | Radiocarbon Series | 2.778 | 560 |
| **Walker et al. (2023)** | Amazonia (Cross-border) | Morphological ADE Survey | 2.080 | 455 |
| **Wikidata Andean & OSM Bolivia** | Peru, Bolivia, Col., Ecu. | Georeferenced Monuments | 952 | 0 |
| **Bolivian Highlands & Andean Atlases** | Tiwanaku, Titicaca, Cusco, Wari | Regional Survey Gazetteers | 424 | 0 |
| **Peripato (unique), ADE & French Guiana** | Amazonia & French Guiana | LiDAR Earthworks & ADE Pits | 377 | 164 |

Seventeen multi-repository archaeological and anthrosol registries
compiled in PRETA (64.713 deduplicated entries from over 110.000 raw
records; 1.323 ADE contexts).

Within the 5-arcminute terrestrial mask of 142.538 valid cells, the
spatial interpolation retains 64.388 archaeological observations
(excluding 325 coastal and peripheral points falling outside the
terrestrial grid) and aggregates them across 4.744 domestic hydrological
catchments (with 4.278 active domestic catchments, representing 90,18%
catchment coverage and 213.613,88 weighted domestic site-equivalents).
Small river-confluence sliver polygons below 2.200 km² are merged into
adjoining same-biome catchments to avoid artificial density spikes,
while three-tier macro-biome taphonomic outlier conditioning (Andes,
Amazonia-Terra Preta and Extra-Amazonian Brazil) preserves observed
contrasts in site intensity alongside an explicit C1 Terra Preta
anthropogenic coupling strictly bounded below 1.250 m elevation. Spatial
interpolation solves a two-scale non-stationary Matérn residual kriging
model ($\nu = 3/2$) following Paciorek and Schervish (2006)
[\[16\]](#ref-PaciorekSchervish2006):

$$C(x_i, x_j) = \sigma^2 \frac{2^{1-\nu}}{\Gamma(\nu)} |\Sigma_i|^{1/4} |\Sigma_j|^{1/4} \left| \frac{\Sigma_i + \Sigma_j}{2} \right|^{-1/2} (2\sqrt{\nu} Q_{ij})^\nu K_\nu(2\sqrt{\nu} Q_{ij})$$

where:

$$Q_{ij} = \sqrt{(x_i - x_j)^T \left( \frac{\Sigma_i + \Sigma_j}{2} \right)^{-1} (x_i - x_j)}$$

with smoothness $\nu = 3/2$, short-scale local clustering weight
$c_1 = 0,80$ at dimensionless range $\tau_1 = 1,35$, and regional
dispersal weight $c_2 = 0,20$ at dimensionless range $\tau_2 = 2,9025$
(Figure 2). Weighted least-squares environmental drift combines baseline
habitability ($\beta_0$), natural productivity ($\beta_1$), ecological
suitability ($\beta_2$), fluvial proximity ($\beta_3$) and coastal
access ($\beta_4$), paired with a two-cell urban mask buffer and
dasymetric habitability tapering to suppress uninhabited interior forest
and wetland leakage.

<img src="figures/fig2_preta_terra_preta_kriging.png" width="100%" style="display: block; margin: auto;" />

# Testing and Validation

## Variogram Calibration and Environmental Drift Diagnostics

Semivariogram and weighted least-squares diagnostics extracted from the
PRETA kriging configuration confirm tight multi-scale fit across all
nine pre-contact and dark-earth modelling horizons (Table 3). After
environmental drift detrending, dimensionless short-range correlation
tightens from raw range $\tau_1 = 2,0895$ to $\tau_1 = 1,35$ alongside
long-range scale $\tau_2 = 2,9025$. Across the 4.278 active domestic
catchments, median Voronoi catchment radius is 28,05 km (90th percentile
32,23 km), yielding effective short correlation ranges between 44,51 km
in the Middle Holocene Archaic horizon and 98,85 km in the Late
Pre-Columbian Chiefdom horizon. Residual variogram $R^2$ exceeds 0,963
across every epoch, peaking at 0,9991 in the Palaeoindian horizon,
0,9990 in the Middle Holocene and 0,9994 for the dedicated Terra Preta
anthrosol surface. Nugget-to-sill ratios remain low in early and
soil-specific horizons (0,04) and stabilise at 0,22 across Formative
through Contact horizons as regional ceramic polities expanded across
interfluvial uplands.

Weighted least-squares drift coefficients shift monotonically across the
Holocene in line with archaeological settlement theory. In the
Palaeoindian baseline, general habitability ($\beta_0 = 0,2594$),
fluvial access ($\beta_3 = 0,1005$) and coastal suitability
($\beta_4 = 0,1097$) jointly govern sparse forager dispersion. As
settled horticulture and mounded chiefdoms emerge, the baseline
habitability weight declines steadily to 0,0606 at the Late
Pre-Columbian peak and 0,0357 on the Terra Preta surface, while coastal
and fluvial coefficients retain persistent explanatory weight (0,0959
and 0,0453 at Late Pre-Columbian chiefdoms; 0,0956 and 0,0466 on the
Terra Preta surface). Active kriged cells expand from 130.721 cells
(mean index 0,0263, median 0,0248, maximum 0,0926) in the Palaeoindian
layer to 130.335 cells (mean 0,3438, 99th percentile 1,7074, maximum
21,8846) in the Late Pre-Columbian Chiefdom layer, whereas the Terra
Preta anthrosol mask isolates 78.324 Amazonian cells (mean 0,2140, 99th
percentile 1,1709, maximum 16,3223).

| Modelling Horizon | Short Range (km) | Nugget/Sill | Residual R² | Beta 0 (Hab.) | Beta 3 (Fluvial) | Beta 4 (Coastal) | Max Index |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **01. Palaeoindian Early Holocene** | 46,39 | 0,04 | 0,9991 | 0,2594 | 0,1005 | 0,1097 | 0,09 |
| **02. Middle Holocene Archaic Sambaqui** | 44,51 | 0,04 | 0,999 | 0,2047 | 0,0861 | 0,1065 | 0,25 |
| **03. Late Archaic Early Formative** | 54,39 | 0,191 | 0,9737 | 0,1322 | 0,0675 | 0,1019 | 2,25 |
| **04. Formative Early ADE** | 82,87 | 0,22 | 0,9638 | 0,1179 | 0,0639 | 0,1007 | 5,23 |
| **05. Classic Amazonian ADE Expansion** | 96,21 | 0,22 | 0,9646 | 0,0922 | 0,0565 | 0,0988 | 9,72 |
| **06. Polychrome Mound Chiefdoms** | 97,89 | 0,22 | 0,9646 | 0,0765 | 0,0507 | 0,0974 | 22,52 |
| **07. Late Pre-Columbian Chiefdoms** | 98,85 | 0,22 | 0,9646 | 0,0606 | 0,0453 | 0,0959 | 21,88 |
| **08. Contact Horizon** | 98,65 | 0,22 | 0,9646 | 0,0447 | 0,0402 | 0,0937 | 22,34 |
| **09. Terra Preta ADE Anthrosol** | 45,64 | 0,04 | 0,9994 | 0,0357 | 0,0466 | 0,0956 | 16,32 |

Nine-horizon Matérn residual kriging and WLS drift diagnostics (tau1 =
1,35, tau2 = 2,9025, c1 = 0,80, c2 = 0,20, 142.538 valid cells).

## Catchment Coverage, Source Provenance and Census Reconciliation

Source-provenance auditing across the 64.388 gridded archaeological
entries confirms minimal crowd-sourced dependence: 63.435 observations
(98,52%) derive from national heritage cadastres, peer-reviewed
earthwork inventories and calibrated radiocarbon syntheses, while only
953 entries (1,48%) originate from crowd-mapped OpenStreetMap or
Wikidata localities. Within the four core domestic jurisdictions tracked
in the diagnostics file, crowd share is zero: Brazil contributes 29.985
regional sites across 3.676 catchments, Bolivia contributes 1.859 sites
across 236 catchments, the Guianas contribute 867 sites across 185
catchments and Paraguay contributes 208 sites across 166 catchments.

Across the resulting pre-contact population surfaces, explicit Terra
Preta coupling lifts Amazonian dark-earth river corridors 3,73× to 6,15×
above extra-Amazonian Eastern and Southern Brazil prior to 1500AD,
inverting naturally after 1650AD to 0,87× by 1750AD as coastal sugar,
slave and Minas Gerais gold settlements outpaced depopulated Amazonia.
Meanwhile, strict dasymetric habitability tapering holds uninhabited
leakage to 0,0001 and maintains a logarithmic correlation of 0,8693
against HYDE across valid terrestrial cells. For the modern period
(1872-2026AD), reconstructed provincial and municipal series are
reconciled directly against published census totals from IBGE, INE
Bolivia, INE Paraguay, INSEE, ABS Suriname and the Guyana Bureau of
Statistics, reducing divergence against global macro-aggregates below 3%
after 1872AD
[\[28\]](#ref-IBGE2023)[\[29\]](#ref-INE_Bolivia_2024)[\[30\]](#ref-INE_Paraguay_2022)[\[31\]](#ref-BOS_Guyana_2016)[\[32\]](#ref-ABS_Suriname_2014)[\[33\]](#ref-INSEE_Guyane_2023)[\[72\]](#ref-IBGE1874).

# Results

Across twelve millennia, the spatial demography of PRETA traces four
structural transformations: pre-Columbian Holocene intensification
across dark-earth bluffs, raised wetlands and Atlantic shell-mound
littorals, asynchronous post-contact epidemiological collapse, colonial
divergence shaped by plantation slavery, mining and missionary
reductions, and modern national and frontier expansion (Figure 3 and
Table 4).

## Pre-Columbian Holocene Expansion (10000BC to 1500AD)

Human settlement across the lowland domain began during the terminal
Pleistocene, establishing an initial forager baseline of 60,82k
inhabitants across the five pre-Columbian lowland modules in 10000BC (or
87,37k when the Central Andean and Bolivian Highland conditioning zones
are included). Early occupation centred on riverine caves and Atlantic
estuaries, notably Caverna da Pedra Pintada near Monte Alegre
[\[37\]](#ref-Roosevelt1996) and early rockshelters across Piauí in
North-Eastern Brazil
[\[97\]](#ref-guidon1986carbon)[\[98\]](#ref-boeda2014new)[\[99\]](#ref-parenti2001pedra)[\[100\]](#ref-martin2008pre).
Along the southern and south-eastern Brazilian littoral,
fisher-hunter-gatherers raised monumental shell mounds (*sambaquis*)
from 6000BC onward, reaching their demographic height between 3000BC and
1000BC with mounds rising up to thirty metres and containing hundreds of
intentional burials
[\[101\]](#ref-deblasis2007some)[\[102\]](#ref-gaspar2008dating)[\[103\]](#ref-fish2013monumental).

During the Middle Holocene, early plant cultivation and ceramic
innovation lifted the five lowland modules to 973,4k inhabitants in
3000BC and 1,81M in 1000BC (pan-domain totals 1,45M and 2,92M). In the
Llanos de Moxos, inhabitants cultivated manioc and squash on artificial
forest islands from 8000BC
[\[43\]](#ref-Lombardo2020)[\[56\]](#ref-watling2018direct), while early
pottery complexes such as Mina and Taperinha in Pará and Pocó along the
Trombetas supported sedentary floodplain villages
[\[104\]](#ref-magalhaes2005physis)[\[105\]](#ref-gomes2012cronologia).
Between 1000BC and 1000AD, the proliferation of *Terra Preta* anthrosols
and regional polychrome ceramic traditions expanded the five-module
lowland total to 2,58M at 0AD and 5,24M at 1000AD (pan-domain totals
4,49M and 9,57M)
[\[57\]](#ref-desouza2019climate)[\[64\]](#ref-pydaniel2023lifetimes)[\[91\]](#ref-neves2008ecology)[\[106\]](#ref-Neves2022).

By 1500AD, the five strictly lowland modules supported 6,38M inhabitants
(and 11,55M across the pan-domain grid inclusive of the Andean
conditioning zones). In the Eastern Amazon Basin (1,56M across 2,69M
km²), the Marajoara culture engineered earthen platform mounds up to
twelve metres high across seasonally inundated savannas on Marajó Island
[\[21\]](#ref-Schaan2008)[\[38\]](#ref-roosevelt1991moundbuilders)[\[92\]](#ref-schaan2012sacred),
the Tapajó chiefdom nucleated across more than one hundred hectares of
dark earth at Santarém
[\[53\]](#ref-Stenborg2012)[\[105\]](#ref-gomes2012cronologia)[\[107\]](#ref-Nimuendaju1952),
and Upper Xingu polities linked walled plaza towns with broad straight
roads supporting 30k to 50k residents
[\[18\]](#ref-Heckenberger2003)[\[39\]](#ref-heckenberger2005)[\[40\]](#ref-heckenberger2008urbanism).
In the lowland Western Amazon Basin (2,47M across 4,19M km² at 1500AD,
contracting to 2,37M by 1542AD), Casarabe communities constructed
stepped pyramids, canals, fish weirs and elevated causeways across the
Llanos de Moxos
[\[19\]](#ref-Prumers2022)[\[41\]](#ref-erickson2000applied)[\[42\]](#ref-erickson2006domesticated)[\[108\]](#ref-walker2004agricultural),
more than 900 geometric ditched enclosures dotted Acre and northern
Rondônia
[\[13\]](#ref-Peripato2023)[\[14\]](#ref-deSouza2018)[\[58\]](#ref-parssinen2009geoglyphs)[\[59\]](#ref-carson2014environmental)[\[60\]](#ref-watling2017impact)[\[109\]](#ref-saunaluoma2018geometric)[\[110\]](#ref-walker2015ring),
and Upano Valley garden settlements flourished along the Ecuadorian
piedmont [\[20\]](#ref-Rostain2024)[\[35\]](#ref-lathrap1970upper).

Outside Amazonia, late pre-Columbian populations likewise achieved
substantial regional densities. In North-Eastern Brazil (940k across
1,88M km²), Aratu-Sapucaí farmers cultivated maize, beans and manioc
along the São Francisco corridor and *brejos de altitude* refuges while
Tupinambá horticulturalists held continuous estuarine villages along the
Atlantic coast
[\[61\]](#ref-fausto1992fragmentos)[\[100\]](#ref-martin2008pre). In
Southern Brazil (1,20M across 1,92M km²), Southern Jê groups constructed
semi-subterranean pit-house villages and ceremonial enclosures across
the Araucaria plateau
[\[111\]](#ref-corteletti2015landscape)[\[112\]](#ref-souza2016understanding)[\[113\]](#ref-schmitz2010casas),
Guarani agriculturalists expanded along the Paraná and Uruguay valleys
[\[114\]](#ref-bonomo2015expansion)[\[115\]](#ref-noelli1998tupi), and
Pampa wetland communities raised *cerritos* mounds
[\[116\]](#ref-milheira2017monumental). Along the Guianas littoral (204k
across 453.868 km²), Arauquinoid farmers engineered grids of raised
agricultural beds across coastal wetlands while inland hilltops carried
fortified ring-ditch enclosures
[\[89\]](#ref-mestre2013ringditches)[\[90\]](#ref-renard2012ecological)[\[117\]](#ref-Rostain2008)[\[118\]](#ref-rostain2012islands)[\[119\]](#ref-mckey2010precolumbian)[\[120\]](#ref-iriarte2012firefree)[\[121\]](#ref-versteeg2003prehistory)[\[122\]](#ref-williams2003prehistoric).
Along the western Andean conditioning flank mapped in Figures 1 and 3,
Lake Titicaca raised fields, Tiwanaku’s urban legacy and Inca
*Qullasuyu* estates anchored 1,41M inhabitants in the Bolivian Highlands
and 3,65M across the Peruvian-Ecuadorian Sierra
[\[85\]](#ref-Stanish2003)[\[86\]](#ref-Janusek2008)[\[87\]](#ref-Bauer2004)[\[123\]](#ref-Cook1981)[\[124\]](#ref-DAltroy2015).

## Columbian Epidemiological Collapse and Colonial Divergence (1500AD to 1825AD)

European contact between 1500AD and 1595AD triggered an acute
demographic contraction as Old World pathogens, including smallpox,
measles, influenza and typhus, diffused along native riverine exchange
corridors ahead of sustained European occupation
[\[23\]](#ref-Hemming1978)[\[25\]](#ref-Newson1995)[\[62\]](#ref-newson1996epidemics).
Riverfront chiefdoms along the Amazon, Tapajós and Solimões mainstems
documented by Carvajal in 1542AD suffered rapid mortality, while
survivors retreated into interfluvial *terra firme* refuges
[\[24\]](#ref-Sweet1974)[\[125\]](#ref-taylor1999western). In Colonial
Brazil (8,54M km²), coastal epidemics and *bandeirante* slaving
expeditions devastated Tupinambá and Guaraní communities, driving
Brazil’s population down from 4,00M in 1500AD to 1,97M in 1600AD and
1,64M in 1700AD
[\[23\]](#ref-Hemming1978)[\[65\]](#ref-Marcilio1984)[\[70\]](#ref-monteiro1994negros)[\[126\]](#ref-hemming1987amazon).
Subsequent recovery to 4,54M by 1822AD rested on the forced
transatlantic arrival of over 4,8M enslaved Africans to Bahia,
Pernambuco and Rio de Janeiro sugar plantations
[\[69\]](#ref-Schwartz1985)[\[127\]](#ref-Curtin1969)[\[128\]](#ref-Klein2010)[\[129\]](#ref-luna2003slavery)
and the eighteenth-century Minas Gerais gold and diamond rush, which
drew over 600k Portuguese migrants into the south-central highlands
[\[66\]](#ref-marcilio1986crescimento)[\[67\]](#ref-Alden1963)[\[130\]](#ref-boxer1962golden).

Across the Spanish and northern colonial frontiers, demographic
trajectories diverged according to missionary structure and plantation
labour demand. In the Colonial Spanish Amazon (1,87M km² spanning
Maynas, Quijos-Canelos, Caquetá-Putumayo, Moxos and Chiquitos), Jesuit
and Franciscan *reducciones* faced recurrent epidemic waves and
uprisings, declining from 919,0k in 1542AD to 401,4k in 1780AD and
399,2k in 1800AD before recovering slightly to 417,4k in 1825AD
[\[27\]](#ref-Block1994)[\[71\]](#ref-Radding2005)[\[131\]](#ref-grohs1974reducciones)[\[132\]](#ref-fritz1922journal)[\[133\]](#ref-vega1992estructura)[\[134\]](#ref-chaumeil1981historia).
In Colonial Paraguay (415.304 km²), thirty Jesuit Guaraní missions
founded from 1609AD shielded inhabitants from Paulista raids and
maintained detailed parish vital registers of over 100k mission
residents until the 1767AD Jesuit expulsion, with aggregate Paraguayan
population falling from 257,0k in 1537AD to 158,0k in 1620AD and 155,0k
in 1680AD before recovering to 193,0k by 1811AD
[\[26\]](#ref-Maeder1980)[\[68\]](#ref-maeder1992misiones)[\[78\]](#ref-kleinpenning2003paraguay)[\[135\]](#ref-Alden1996)[\[136\]](#ref-ganson2003guarani)[\[137\]](#ref-sarreal2014guarani)[\[138\]](#ref-jackson2015demographic)[\[139\]](#ref-susnik1965indio).
In the Colonial Guianas (453.932 km²), Dutch, British and French coastal
poldering imported over 300k enslaved Africans to sustain sugar and
coffee estates while escaped Maroons forged autonomous interior polities
such as the Ndyuka and Saramaka, lifting colonial Guiana population from
193,0k in 1595AD (after a seventeenth-century trough of 122,0k in
1700AD) to 224,0k in 1815AD
[\[140\]](#ref-Oostindie2005)[\[141\]](#ref-vanstipriaan1993surinaams)[\[142\]](#ref-postma1990dutch)[\[143\]](#ref-higman1984slave)[\[144\]](#ref-price1983firsttime)[\[145\]](#ref-price1976maroon)[\[146\]](#ref-whitehead1988lords).

## Post-Independence National and Frontier Expansion (1811AD to 2026AD)

Following independence between 1811AD and 1825AD, demographic expansion
accelerated through abolition, international migration, extractive
commodity booms and twentieth-century urbanisation. Brazil after
Independence (8,55M km²) expanded from 4,25M in 1822AD to 10,00M in the
1872 imperial census (which recorded 9,93M free and 1,51M enslaved
inhabitants), attracting over 4,5M European and Japanese immigrants into
the São Paulo coffee frontier between 1880AD and 1930AD alongside
drought-driven Ceará migration into the Amazon rubber boom (1879-1912AD)
[\[72\]](#ref-IBGE1874)[\[79\]](#ref-merrick1979population)[\[80\]](#ref-furtado1963formacao)[\[147\]](#ref-fausto1999fazer)[\[148\]](#ref-weinstein1983amazon)[\[149\]](#ref-dean1995broadax).
Industrialisation, fertility transition and highway integration of the
Cerrado and Amazon lifted Brazil to 41,27M in 1940AD, 119,00M in 1980AD,
203,08M in 2022AD and 212,58M in 2026AD
[\[28\]](#ref-IBGE2023)[\[150\]](#ref-martine1996brazilian)[\[151\]](#ref-carvalho2004transicao).
Across the western and southern republics, frontier shifts reshaped
national settlement hierarchies. In Amazonian Bolivia (650.856 km²
across El Beni, Pando and Santa Cruz), population grew modestly from
184,0k in 1825AD through the Beni rubber boom to 425,7k in 1950AD before
post-1952 highway and agrarian reforms propelled rapid expansion around
Santa Cruz de la Sierra, reaching 3,83M by 2026AD within a national
Bolivian total of 11,53M
[\[29\]](#ref-INE_Bolivia_2024)[\[73\]](#ref-dalence1851bosquejo)[\[81\]](#ref-ine1900censo)[\[82\]](#ref-ine1950censo)[\[83\]](#ref-ine2012censo)[\[152\]](#ref-fifer1972bolivia)[\[153\]](#ref-langer1989economic)[\[154\]](#ref-kirshner2010migration).
Amazonian Peru after Independence (669.684 km² across Amazonas, Loreto,
Madre de Dios, San Martín and Ucayali) expanded from 136,3k in 1876AD to
270,1k in 1907AD during the Loreto rubber boom, 669,8k in 1940AD, 1,96M
in 1993AD and 3,30M in 2025AD. Paraguay after Independence (415.304 km²)
grew from 214,5k in 1811AD to 489,0k in 1864AD before the War of the
Triple Alliance (1864-1870AD) halved the population to 213,5k in 1870AD
through combat, cholera and famine
[\[74\]](#ref-WhighamPotthast1999)[\[75\]](#ref-whigham2002refining)[\[76\]](#ref-reber1988demographics)[\[77\]](#ref-Maeder1984)[\[155\]](#ref-Whigham2002).
Twentieth-century recovery, Chaco Mennonite settlement and eastern
border colonisation around the Itaipu hydroelectric dam lifted Paraguay
to 1,34M in 1950AD and 6,28M in 2026AD
[\[30\]](#ref-INE_Paraguay_2022)[\[84\]](#ref-dgeec1952censo)[\[156\]](#ref-kleinpenning1992rural)[\[157\]](#ref-redekop1980strangers)[\[158\]](#ref-nickson1981brazilian)[\[159\]](#ref-folch2019hydropolitics).
In the Guianas post-1815 (453.932 km²), post-emancipation recruitment of
over 400k indentured workers from India, Java and China restructured
coastal polder societies in British Guiana and Suriname while French
Guiana served as a penal colony until 1953AD, lifting the Three Guianas
from 230,9k in 1815AD to 1,73M by 2026AD
[\[31\]](#ref-BOS_Guyana_2016)[\[32\]](#ref-ABS_Suriname_2014)[\[33\]](#ref-INSEE_Guyane_2023)[\[160\]](#ref-mandle1973plantation)[\[161\]](#ref-rodney1981history)[\[162\]](#ref-hoefte1998in_place)[\[163\]](#ref-lamur1973demographic)[\[164\]](#ref-roopnarine2011indian)[\[165\]](#ref-piantoni2009migrants).

<img src="figures/fig3_preta_long_run_trajectories.png" width="100%" style="display: block; margin: auto;" />

## Comparison with Global Historical Baselines

Comparing the pan-domain trajectory of PRETA against established global
historical series highlights systematic pre-modern differences followed
by twentieth-century convergence (Table 4).

| Benchmark Horizon | Year | PRETA Domain | HYDE 3.2 | McEvedy & Jones | Denevan (1992) | Primary Settlement Adaptation |
|:---|:---|:---|:---|:---|:---|:---|
| **Early Holocene Baseline** | 10000BC | 87,37k | 18,4k | 10k | NA | Forager littoral & rockshelters |
| **Middle Holocene Expansion** | 3000BC | 1,45M | 84,2k | 50k | NA | Sambaquis, Chiripa & early mounds |
| **Late Archaic Transition** | 1000BC | 2,92M | 248k | 150k | NA | Formative villages & Titicaca |
| **Early Formative Ceramics** | 1AD | 4,49M | 740k | 400k | NA | Initial ADE & Andean centres |
| **Classic Polychrome Horizon** | 1000AD | 9,57M | 1,85M | 800k | NA | Tiwanaku, Wari, Moxos & ADE |
| **Late Pre-Columbian Peak** | 1500AD | 11,55M | 3,52M | 1,75M | 5,6M-6,8M | Inca Andes, Tapajó, Xingu & Moxos |
| **Contact & Early Epidemics** | 1550AD | 6,88M | 2,15M | 1,2M | NA | Frontier collapse & Potosí boom |
| **Colonial Demographic Nadir** | 1650AD | 3,7M | 1,48M | 950k | NA | Slavery, mita & mission enclaves |
| **Eighteenth-Century Recovery** | 1780AD | 5,25M | 3,12M | 1,85M | NA | Minas Gerais gold & Charcas recovery |
| **Independence & Early Censuses** | 1825AD | 6,44M | 5,2M | 4,5M | NA | Imperial & post-colonial states |
| **Late Twentieth Century** | 1990AD | 165,8M | 160,4M | 162M | NA | Metropolitan industrialisation |
| **Contemporary Horizon** | 2026AD | 232,1M | 228,5M | 226M | NA | IBGE & national census registry |

Long-run demographic trajectory of PRETA compared against global gridded
baselines.

Three methodological contrasts explain these divergences. First,
twentieth-century syntheses underestimated pre-Columbian totals because
they assumed shifting swidden cultivation capped tropical lowland
densities at 0,2 to 0,5 persons per km² [\[34\]](#ref-Meggers1957).
McEvedy and Jones (1978) allotted 1,75M to the lowland domain in 1500AD
[\[4\]](#ref-McEvedyJones1978), and HYDE 3.2 reached only 3,52M
[\[3\]](#ref-KleinGoldewijk2017). By integrating raised-field wetlands,
agroforestry parklands and dark-earth urban corridors where local
densities reached 10 to 30 persons per km²
[\[18\]](#ref-Heckenberger2003)[\[19\]](#ref-Prumers2022)[\[44\]](#ref-Glaser2004)[\[166\]](#ref-LiviBacci2007),
PRETA reconstructs 6,38M across its five active pre-Columbian lowland
modules (or 6,49M on the border-inclusive pan-domain grid, matching
Denevan’s 5,6M to 6,8M range [\[17\]](#ref-Denevan1992)) alongside 5,06M
across the Peruvian-Ecuadorian Sierra and Bolivian Highlands
conditioning belt, totalling 11,55M.

Second, top-down earth-system models rely on distance-to-river and
universal slope penalties
[\[1\]](#ref-KleinGoldewijk2010)[\[3\]](#ref-KleinGoldewijk2017),
whereas PRETA interpolates 64.388 masked archaeological records across
4.744 domestic catchments (4.278 active) using non-stationary Matérn
kriging ($\tau_1 = 1,35$, $\tau_2 = 2,9025$). That architecture captures
both terraced Andean valleys and interfluvial Amazonian earthwork
complexes without cross-watershed smoothing leakage. Third, global
baselines impose uniform sixteenth- or seventeenth-century troughs,
whereas PRETA resolves basin-specific collapse timing: Brazil bottomed
in 1600AD (1,97M), Paraguay in 1620AD (158k) and the Colonial Spanish
Amazon missions only in 1780AD-1800AD (401,4k to 399,2k)
[\[26\]](#ref-Maeder1980)[\[27\]](#ref-Block1994)[\[65\]](#ref-Marcilio1984).
Once national statistical offices instituted systematic censuses after
1872AD, PRETA converges within 3% of global baselines
[\[28\]](#ref-IBGE2023)[\[72\]](#ref-IBGE1874).

# Limitations

Several evidentiary constraints temper these reconstructions. National
archaeological registers, particularly IPHAN SICG, exhibit geographic
survey bias toward highway corridors, hydroelectric reservoirs, mining
concessions and agricultural frontiers in Pará, Mato Grosso and
Rondônia, leaving central and northern interfluves such as the Rio Negro
and Japurá basins under-sampled until systematic LiDAR coverage expands
[\[13\]](#ref-Peripato2023). Humid tropical soil acidity and microbial
turnover also degrade early Holocene organic remains, over-representing
coastal *sambaquis* and rockshelters relative to open-air forest forager
camps [\[37\]](#ref-Roosevelt1996)[\[43\]](#ref-Lombardo2020).
Similarly, summed radiocarbon distributions remain vulnerable to
taphonomic decay and require calibration against sediment accumulation
and pollen records.

Colonial and nineteenth-century documentary series pose parallel
challenges. Ecclesiastical and fiscal tallies systematically omitted
unreduced indigenous peoples and autonomous *quilombo* or Maroon
settlements
[\[23\]](#ref-Hemming1978)[\[24\]](#ref-Sweet1974)[\[144\]](#ref-price1983firsttime).
Early republican enumerations varied in completeness: Paraguay’s 1864AD
pre-war baseline remains debated between 350k and 525k (with 489k
anchored to Whigham and Potthast’s parish re-analysis
[\[74\]](#ref-WhighamPotthast1999)[\[75\]](#ref-whigham2002refining)[\[76\]](#ref-reber1988demographics)),
and nineteenth-century Bolivian returns under-counted lowland groups in
the Oriente [\[27\]](#ref-Block1994)[\[29\]](#ref-INE_Bolivia_2024).
Longitudinal boundary harmonisation across expanding administrative
units (such as Brazil’s growth from fewer than 1.500 *municípios* in
1872AD to 5.570 in 2026AD) and toponymic drift among mobile colonial
settlements likewise introduce local uncertainty that ongoing LiDAR,
lake-sediment environmental DNA and Bayesian radiocarbon modelling will
help narrow.

# Conclusion

By combining 64.388 gridded archaeological observations, 1.323 Amazonian
Dark Earth contexts and 13.672 coordinate-anchored settlement gazetteer
entries within a two-scale non-stationary Matérn residual kriging model,
PRETA traces twelve millennia of demographic transformation across
12,65M km² of tropical and lowland South America. The resulting
trajectories bridge pre-Columbian landscape engineering, asynchronous
post-contact epidemiological collapse, colonial slave and missionary
economies and modern national censuses on a single hydrologically
consistent grid.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-KleinGoldewijk2010" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“Long-Term Dynamic Modeling of Global Population and Built-up Area in a
Spatially Explicit Way: HYDE 3.1.” *The Holocene*, vol. 20, no. 4, 2010,
pp. 565-73, <https://doi.org/10.1177/0959683609356587>.</span>

</div>

<div id="ref-KleinGoldewijk2011" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al. “The
HYDE 3.1 Spatially Explicit Database of Human-Induced Global Land-Use
Change over the Past 12,000 Years.” *Global Ecology and Biogeography*,
vol. 20, no. 1, 2011, pp. 73-86,
<https://doi.org/10.1111/j.1466-8238.2010.00587.x>.</span>

</div>

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“Anthropogenic Land Use Estimates for the Holocene – HYDE 3.2.” *Earth
System Science Data*, vol. 9, no. 2, 2017, pp. 927-53,
<https://doi.org/10.5194/essd-9-927-2017>.</span>

</div>

<div id="ref-McEvedyJones1978" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">McEvedy, Colin, and Richard Jones.
*Atlas of World Population History*. Penguin Books, 1978,
<https://archive.org/details/atlasofworldpopu0000mcev>.</span>

</div>

<div id="ref-Maddison2001" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">Maddison, Angus. *The World
Economy: A Millennial Perspective*. OECD Development Centre, 2001,
<https://doi.org/10.1787/9789264189980-en>.</span>

</div>

<div id="ref-IPHAN2024" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Instituto do Patrimônio Histórico
e Artístico Nacional. “Sistema Integrado de Conhecimento e Gestão
(SICG): Cadastro Nacional de Sítios Arqueológicos.” Geoportal IPHAN,
Brasília, 2024, <http://portal.iphan.gov.br>.</span>

</div>

<div id="ref-SIGDA2024" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Ministerio de Cultura del Perú.
“Sistema de Información Geográfica de Arqueologı́a (SIGDA): Catastro
Nacional de Monumentos Arqueológicos Prehispánicos y Qhapaq Ñan.”
Dirección de Catastro y Saneamiento Fı́sico Legal, Lima, 2024,
<https://sigda.cultura.gob.pe/>.</span>

</div>

<div id="ref-ICANH2024" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">Instituto Colombiano de
Antropologı́a e Historia. “Registro Nacional de Sitios Arqueológicos de
Colombia (ICANH).” Datos Abiertos Colombia, Bogotá, 2024,
<https://www.datos.gov.co/resource/3kq2-tnay.json>.</span>

</div>

<div id="ref-Bird2022p3k14c" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Bird, Darcy, et al. “P3k14c, a
Synthetic Global Database of Archaeological Radiocarbon Dates.”
*Scientific Data*, vol. 9, 2022, p. 27,
<https://doi.org/10.1038/s41597-022-01118-7>.</span>

</div>

<div id="ref-Capriles2023" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">Capriles, José M., et al. “The
Bolivian Radiocarbon Database: A Countrywide Compilation of Radiocarbon
Dates.” *Journal of Open Archaeology Data*, vol. 11, 2023, pp. 1-9,
<https://doi.org/10.5334/joad.110>.</span>

</div>

<div id="ref-XRONOS2024" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">Roe, Joe, and Martin Hinz.
“XRONOS: Global Archaeological Radiocarbon Database.” University of
Bern, 2024, <https://xronos.ch/>.</span>

</div>

<div id="ref-Walker2023" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Walker, Robert S., et al. “Spatial
Analysis of Amazonian Archaeological Sites.” *PeerJ*, vol. 11, 2023, p.
e14798, <https://doi.org/10.7717/peerj.14798>.</span>

</div>

<div id="ref-Peripato2023" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">Peripato, Vinicius, et al. “More
Than 10,000 Pre-Columbian Earthworks Are Still Hidden Throughout
Amazonia.” *Science*, vol. 382, no. 6666, 2023, pp. 103-09,
<https://doi.org/10.1126/science.ade2541>.</span>

</div>

<div id="ref-deSouza2018" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Souza, Jonas Gregorio de, et al.
“Pre-Columbian Earth-Builders Settled Along the Entire Southern Rim of
the Amazon.” *Nature Communications*, vol. 9, 2018, p. 1125,
<https://doi.org/10.1038/s41467-018-03513-z>.</span>

</div>

<div id="ref-Sales2021" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Sales, Rachel, et al.
“Archeological Sites and Radiocarbon Dates Across the Andean-Amazonian
Transition.” Zenodo, 2021,
<https://doi.org/10.5281/zenodo.5119799>.</span>

</div>

<div id="ref-PaciorekSchervish2006" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Paciorek, Christopher J., and Mark
J. Schervish. “Spatial Modelling Using a New Class of Nonstationary
Covariance Functions.” *Environmetrics*, vol. 17, no. 5, 2006, pp.
483-506, <https://doi.org/10.1002/env.785>.</span>

</div>

<div id="ref-Denevan1992" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline">Denevan, William M., ed. *The
Native Population of the Americas in 1492*. University of Wisconsin
Press, 1992, <https://uwpress.wisc.edu/books/0289.htm>.</span>

</div>

<div id="ref-Heckenberger2003" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Heckenberger, Michael J., et al.
“Amazonia 1492: Pristine Forest or Cultural Parkland?” *Science*, vol.
301, no. 5640, 2003, pp. 1710-14,
<https://doi.org/10.1126/science.1086112>.</span>

</div>

<div id="ref-Prumers2022" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Prümers, Heiko, et al. “Lidar
Reveals Pre-Hispanic Low-Density Urbanism in the Bolivian Amazon.”
*Nature*, vol. 605, no. 7909, 2022, pp. 325-28,
<https://doi.org/10.1038/s41586-022-04780-4>.</span>

</div>

<div id="ref-Rostain2024" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Rostain, Stéphen, et al. “Two
Thousand Years of Garden Urbanism in the Upper Amazon.” *Science*, vol.
383, no. 6679, 2024, pp. 183-89,
<https://doi.org/10.1126/science.adi6317>.</span>

</div>

<div id="ref-Schaan2008" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Schaan, Denise P. “The
Nonagricultural Chiefdoms of Marajó Island.” *Handbook of South American
Archaeology*, edited by Helaine Silverman and William H. Isbell,
Springer, 2008, pp. 339-57,
<https://doi.org/10.1007/978-0-387-74907-5_17>.</span>

</div>

<div id="ref-Clement2015" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Clement, Charles R., et al. “The
Domestication of Amazonia Before European Conquest.” *Proceedings of the
Royal Society B: Biological Sciences*, vol. 282, no. 1812, 2015, p.
20150929, <https://doi.org/10.1098/rspb.2015.0929>.</span>

</div>

<div id="ref-Hemming1978" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Hemming, John. *Red Gold: The
Conquest of the Brazilian Indians, 1500–1760*. Harvard University Press,
1978, <https://doi.org/10.4159/harvard.9780674281721>.</span>

</div>

<div id="ref-Sweet1974" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Sweet, David G. *A Rich Realm of
Nature Destroyed: The Central Amazon Valley, 1640–1750*. University of
Wisconsin-Madison, 1974,
<https://www.proquest.com/openview/a0ef093a15291da93fbef02c3b2f5bf7/1>.</span>

</div>

<div id="ref-Newson1995" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">Newson, Linda A. *Life and Death
in Early Colonial Ecuador*. University of Oklahoma Press, 1995,
<https://www.oupress.com/9780806126975/life-and-death-in-early-colonial-ecuador/>.</span>

</div>

<div id="ref-Maeder1980" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Maeder, Ernesto J. A. “La
Población Del Paraguay En 1799: El Censo Del Gobernador lázaro de
Ribera.” *Revista Paraguaya de Sociologı́a*, vol. 17, no. 49, 1980, pp.
63-86,
<https://dialnet.unirioja.es/servlet/articulo?codigo=2849514>.</span>

</div>

<div id="ref-Block1994" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Block, David. *Mission Culture on
the Upper Amazon: Native Tradition, Jesuit Enterprise, and Secular
Policy in Moxos, 1660–1880*. University of Nebraska Press, 1994,
<https://doi.org/10.2307/j.ctt1djmfsm>.</span>

</div>

<div id="ref-IBGE2023" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Instituto Brasileiro de Geografia
e Estatı́stica. *Censo Demográfico 2022: População e Domicı́lios*. IBGE,
2023, <https://censo2022.ibge.gov.br/>.</span>

</div>

<div id="ref-INE_Bolivia_2024" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Instituto Nacional de Estadística.
*Censo de Población y Vivienda 2024: Conteos Preliminares y Estructura
Poblacional Departamental y Municipal*. Instituto Nacional de
Estadística, 2024, <https://censo.ine.gob.bo/resultados-2024/>.</span>

</div>

<div id="ref-INE_Paraguay_2022" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Instituto Nacional de Estadística.
*Censo Nacional de Población y Viviendas 2022: Resultados Preliminares*.
INE Paraguay, 2023, pp. 1-112,
<https://www.ine.gov.py/censo2022>.</span>

</div>

<div id="ref-BOS_Guyana_2016" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Bureau of Statistics Guyana. *2012
Population and Housing Census: Final Results Report*. Bureau of
Statistics, 2016,
<https://statisticsguyana.gov.gy/wp-content/uploads/2019/10/2012_Census_Final_Report.pdf>.</span>

</div>

<div id="ref-ABS_Suriname_2014" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">Algemeen Bureau voor de
Statistiek. *Achtste Algemene Volks- En Woningtelling in Suriname
(Census 2012): Definitieve Resultaten*. Algemeen Bureau voor de
Statistiek, 2014,
<https://unstats.un.org/unsd/demographic/sources/census/wphc/Suriname/SUR-Census2012-DefinitieveResultaten.pdf>.</span>

</div>

<div id="ref-INSEE_Guyane_2023" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Institut National de la
Statistique et des Études Économiques. *Recensement de La Population En
Guyane: 294 071 Habitants Au 1er Janvier 2021*. INSEE, 2023,
<https://www.insee.fr/fr/statistiques/7736465>.</span>

</div>

<div id="ref-Meggers1957" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Meggers, Betty J., and Clifford
Evans. *Archeological Investigations at the Mouth of the Amazon*.
Smithsonian Institution Bureau of American Ethnology, 1957,
<https://repository.si.edu/handle/10088/22108>.</span>

</div>

<div id="ref-lathrap1970upper" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Lathrap, Donald W. *The Upper
Amazon*. Praeger Publishers, 1970,
<https://archive.org/details/upperamazon0000lath>.</span>

</div>

<div id="ref-denevan2001cultivated" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Denevan, William M. *Cultivated
Landscapes of Native Amazonia and the Andes*. Oxford University Press,
2001, <https://doi.org/10.1093/oso/9780198234074.001.0001>.</span>

</div>

<div id="ref-Roosevelt1996" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Roosevelt, Anna C., et al.
“Paleoindian Cave Dwellers in the Amazon: The Peopling of the Americas.”
*Science*, vol. 272, no. 5260, 1996, pp. 373-84,
<https://doi.org/10.1126/science.272.5260.373>.</span>

</div>

<div id="ref-roosevelt1991moundbuilders" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Roosevelt, Anna Curtenius.
*Moundbuilders of the Amazon: Geophysical Archaeology on Marajo Island,
Brazil*. Academic Press, 1991,
<https://www.sciencedirect.com/book/9780125953481/moundbuilders-of-the-amazon>.</span>

</div>

<div id="ref-heckenberger2005" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">Heckenberger, Michael J. *The
Ecology of Power: Culture, Ethnicity, and the History of the Southern
Amazon*. Routledge, 2005,
<https://doi.org/10.4324/9780203997574>.</span>

</div>

<div id="ref-heckenberger2008urbanism" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Heckenberger, Michael J., et al.
“Pre-Columbian Urbanism, Anthropogenic Landscapes, and the Future of the
Amazon.” *Science*, vol. 321, no. 5893, 2008, pp. 1214-17,
<https://doi.org/10.1126/science.1159769>.</span>

</div>

<div id="ref-erickson2000applied" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Erickson, Clark L. “An Artificial
Landscape-Scale Fishery in the Bolivian Amazon.” *Nature*, vol. 408, no.
6809, 2000, pp. 190-93, <https://doi.org/10.1038/35041555>.</span>

</div>

<div id="ref-erickson2006domesticated" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">Erickson, Clark L. “The
Domesticated Landscapes of the Bolivian Amazon.” *Time and Complexity in
Historical Ecology: Studies in the Neotropical Lowlands*, edited by
William Balée and Clark L. Erickson, Columbia University Press, 2006,
pp. 235-78, <https://doi.org/10.7312/bale13562-012>.</span>

</div>

<div id="ref-Lombardo2020" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline">Lombardo, Umberto, et al. “Early
Holocene Crop Cultivation and Landscape Modification in Amazonia.”
*Nature*, vol. 581, 2020, pp. 190-93,
<https://doi.org/10.1038/s41586-020-2162-2>.</span>

</div>

<div id="ref-Glaser2004" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Glaser, Bruno, and William I.
Woods, eds. *Amazonian Dark Earths: Explorations in Space and Time*.
Springer, 2004, <https://doi.org/10.1007/978-3-662-05683-7>.</span>

</div>

<div id="ref-Lehmann2003" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Lehmann, Johannes, et al., eds.
*Amazonian Dark Earths: Origin, Properties, Management*. Kluwer Academic
Publishers, 2003, <https://doi.org/10.1007/978-1-4020-2597-6>.</span>

</div>

<div id="ref-Woods2009" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Woods, William I., et al., eds.
*Amazonian Dark Earths: Wim Sombroek’s Vision*. Springer, 2009,
<https://doi.org/10.1007/978-1-4020-9031-8>.</span>

</div>

<div id="ref-arroyokalin2012dark" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">Arroyo-Kalin, Manuel. “Amazonian
Dark Earths, Geoarchaeology, and the Past of Amazonia: An Introduction.”
*Geoarchaeology*, vol. 27, no. 6, 2012, pp. 475-78,
<https://doi.org/10.1002/gea.21422>.</span>

</div>

<div id="ref-macedo2017pedogenetic" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Macedo, Rodrigo Santana, et al.
“Pedogenetic Processes in Anthrosols with Pretic Horizon (Amazonian Dark
Earth) in Central Amazon, Brazil.” *PLoS ONE*, vol. 12, no. 5, 2017, p.
e0178038, <https://doi.org/10.1371/journal.pone.0178038>.</span>

</div>

<div id="ref-alho2018spatial" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Alho, Carlos Francisco Brazão
Vieira, et al. “Spatial Variation of Carbon and Nutrients Stocks in
Amazonian Dark Earth.” *Geoderma*, vol. 337, 2018, pp. 614-24,
<https://doi.org/10.1016/j.geoderma.2018.09.040>.</span>

</div>

<div id="ref-lombardo2022evidence" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Lombardo, Umberto, et al.
“Evidence Confirms an Anthropic Origin of Amazonian Dark Earths.”
*Nature Communications*, vol. 13, 2022, p. 3444,
<https://doi.org/10.1038/s41467-022-31064-2>.</span>

</div>

<div id="ref-silva2021hypothesis" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline">Silva, Lucas C. R., et al. “A New
Hypothesis for the Origin of Amazonian Dark Earths.” *Nature
Communications*, vol. 12, 2021, p. 127,
<https://doi.org/10.1038/s41467-020-20184-2>.</span>

</div>

<div id="ref-McMichael2014" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">McMichael, Crystal H., et al.
“Predicting Pre-Columbian Anthropogenic Soils in Amazonia.” *Proceedings
of the Royal Society B: Biological Sciences*, vol. 281, no. 1777, 2014,
p. 20132475, <https://doi.org/10.1098/rspb.2013.2475>.</span>

</div>

<div id="ref-Stenborg2012" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Stenborg, Per, et al.
“Pre-Columbian Land Use and Settlement Patterns in the Upper Xingu and
Lower Amazon.” *Journal of Archaeological Science: Reports*, vol. 19,
2018, pp. 983-92, <https://doi.org/10.1016/j.jasrep.2018.02.046>.</span>

</div>

<div id="ref-balee1994footprints" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Balée, William. *Footprints of the
Forest: Ka’apor Ethnobotany - the Historical Ecology of Plant
Utilization by an Amazonian People*. Columbia University Press, 1994,
<https://doi.org/10.7312/bale91208>.</span>

</div>

<div id="ref-iriarte2020origins" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Iriarte, José, et al. “The Origins
of Amazonian Landscapes: Plant Cultivation, Domestication and the Spread
of Food Production in Tropical South America.” *Quaternary Science
Reviews*, vol. 248, 2020, p. 106582,
<https://doi.org/10.1016/j.quascirev.2020.106582>.</span>

</div>

<div id="ref-watling2018direct" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Watling, Jennifer G., et al.
“Direct Archaeological Evidence for Southwestern Amazonia as an Early
Plant Domestication and Food Production Centre.” *PLoS ONE*, vol. 13,
no. 7, 2018, p. e0199868,
<https://doi.org/10.1371/journal.pone.0199868>.</span>

</div>

<div id="ref-desouza2019climate" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Souza, Jonas Gregorio de, et al.
“Climate Change and Cultural Resilience in Late Pre-Columbian Amazonia.”
*Nature Ecology and Evolution*, vol. 3, no. 7, 2019, pp. 1007-17,
<https://doi.org/10.1038/s41559-019-0924-0>.</span>

</div>

<div id="ref-parssinen2009geoglyphs" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">Pärssinen, Martti, et al.
“Pre-Columbian Geometric Earthworks in the Upper Purús: A Complex
Society in Western Amazonia.” *Antiquity*, vol. 83, no. 322, 2009, pp.
1084-95, <https://doi.org/10.1017/S0003598X00099373>.</span>

</div>

<div id="ref-carson2014environmental" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">Carson, John Francis, et al.
“Environmental Impact of Geometric Earthwork Construction in
Pre-Columbian Amazonia.” *Proceedings of the National Academy of
Sciences*, vol. 111, no. 29, 2014, pp. 10497-502,
<https://doi.org/10.1073/pnas.1321770111>.</span>

</div>

<div id="ref-watling2017impact" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Watling, Jennifer G., et al.
“Impact of Pre-Columbian ‘Geoglyph’ Builders on Amazonian Forests.”
*Proceedings of the National Academy of Sciences*, vol. 114, no. 8,
2017, pp. 1868-73, <https://doi.org/10.1073/pnas.1614359114>.</span>

</div>

<div id="ref-fausto1992fragmentos" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Fausto, Carlos. “Fragmentos de
História e Cultura Tupinambá: Da Etnologia Como Instrumento de
Reconstrução Etno-Histórica.” *História Dos Índios No Brasil*, edited by
Manuela Carneiro da Cunha, Companhia das Letras, 1992, pp. 381-96,
<https://www.companhiadasletras.com.br/>.</span>

</div>

<div id="ref-newson1996epidemics" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Newson, Linda A. “The Demographic
Collapse of Native Peoples of the Americas, 1492–1650.” *Proceedings of
the British Academy*, vol. 81, 1996, pp. 247-88,
<https://www.thebritishacademy.ac.uk/documents/1997/81p247.pdf>.</span>

</div>

<div id="ref-Riris2018" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Riris, Philip. “Dates as Data
Revisited: A Statistical Examination of the Peruvian Preceramic
Radiocarbon Record.” *Journal of Archaeological Science*, vol. 97, 2018,
pp. 67-76, <https://doi.org/10.1016/j.jas.2018.06.008>.</span>

</div>

<div id="ref-pydaniel2023lifetimes" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Py-Daniel, Anne Rapp, et al.
“Lifetimes of Human Occupations in Amazonia: Rethinking the Human
Presence and Landscape Transformations.” *Formação (Online)*, vol. 30,
no. 56, 2023, p. 9858,
<https://doi.org/10.33081/formacao.v30i56.9858>.</span>

</div>

<div id="ref-Marcilio1984" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline">Marcı́lio, Maria Luiza. “The
Population of Colonial Brazil.” *The Cambridge History of Latin America,
Volume 2: Colonial Latin America*, edited by Leslie Bethell, Cambridge
University Press, 1984, pp. 37-63,
<https://doi.org/10.1017/CHOL9780521245166.003>.</span>

</div>

<div id="ref-marcilio1986crescimento" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Marcílio, Maria Luiza.
*Crescimento Demográfico e Evolução Agrária Paulista: 1700-1836*.
HUCITEC / EDUSP, 1986,
<https://books.google.com/books?id=marcilio1986>.</span>

</div>

<div id="ref-Alden1963" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">Alden, Dauril. “The Population of
Brazil in the Late Eighteenth Century: A Preliminary Survey.” *The
Hispanic American Historical Review*, vol. 43, no. 2, 1963, pp. 173-205,
<https://doi.org/10.1215/00182168-43.2.173>.</span>

</div>

<div id="ref-maeder1992misiones" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Maeder, Ernesto J. A. *Misiones
Del Paraguay: Conflicto y Disolución de La Sociedad Guaraní
(1768–1850)*. Editorial MAPFRE, 1992,
<https://www.cervantesvirtual.com/obra/misiones-del-paraguay-conflicto-y-disolucion-de-la-sociedad-guarani-1768-1850/>.</span>

</div>

<div id="ref-Schwartz1985" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Schwartz, Stuart B. *Sugar
Plantations in the Formation of Brazilian Society: Bahia, 1550–1835*.
Cambridge University Press, 1985,
<https://doi.org/10.1017/CBO9780511665264>.</span>

</div>

<div id="ref-monteiro1994negros" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">Monteiro, John Manuel. *Negros Da
Terra: Índios e Bandeirantes Nas Origens de São Paulo*. Companhia das
Letras, 1994,
<https://www.companhiadasletras.com.br/livro/9788571643949/negros-da-terra>.</span>

</div>

<div id="ref-Radding2005" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">Radding, Cynthia. *Landscapes of
Power and Identity: Comparative Histories in the Sonoran Desert and the
Forests of Amazonia*. Duke University Press, 2005,
<https://doi.org/10.1215/9780822387220>.</span>

</div>

<div id="ref-IBGE1874" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Directoria Geral de Estatistica.
*Recenseamento Geral Do Imperio Do Brazil de 1872*. Typographia
Perseverança, 1874,
<https://biblioteca.ibge.gov.br/visualizacao/livros/liv25477_v1.pdf>.</span>

</div>

<div id="ref-dalence1851bosquejo" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Dalence, José María. *Bosquejo
Estadístico de Bolivia*. Imprenta de Sucre, 1851,
<https://archive.org/details/bosquejoestadst00dalegoog>.</span>

</div>

<div id="ref-WhighamPotthast1999" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Whigham, Thomas, and Barbara
Potthast. “The Paraguayan Rosetta Stone: New Evidence on the
Demographics of the Paraguayan War, 1864–1870.” *Latin American Research
Review*, vol. 34, no. 1, 1999, pp. 174-86,
<https://www.jstor.org/stable/2503930>.</span>

</div>

<div id="ref-whigham2002refining" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Whigham, Thomas, and Barbara
Potthast. “Refining the Numbers: A Response to Reber and Kleinpenning.”
*Latin American Research Review*, vol. 37, no. 3, 2002, pp. 193-96,
<https://doi.org/10.1017/s0023879100019480>.</span>

</div>

<div id="ref-reber1988demographics" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Reber, Vera Blinn. “The
Demographics of Paraguay: A Reinterpretation of the Great War, 1864–70.”
*The Hispanic American Historical Review*, vol. 68, no. 2, 1988, pp.
289-319, <https://doi.org/10.1215/00182168-68.2.289>.</span>

</div>

<div id="ref-Maeder1984" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Maeder, Ernesto J. A. *Historia de
Los Censos y Estadı́sticas Demográficas Del Paraguay En El Siglo XIX*.
Cuadernos de Geohistoria Regional, IIGHI, 1984,
<https://conicet.gov.ar/handle/11336/141014>.</span>

</div>

<div id="ref-kleinpenning2003paraguay" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Kleinpenning, Jan M. G. *Paraguay
1515–1870: A Thematic Geography of Its Development*. Vervuert;
Iberoamericana, 2003, <https://doi.org/10.31819/9783964560759>.</span>

</div>

<div id="ref-merrick1979population" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">Merrick, Thomas W., and Douglas H.
Graham. *Population and Economic Development in Brazil: 1800 to the
Present*. Johns Hopkins University Press, 1979,
<https://archive.org/details/populationeconom0000merr>.</span>

</div>

<div id="ref-furtado1963formacao" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">Furtado, Celso. *The Economic
Growth of Brazil: A Survey from Colonial to Modern Times*. University of
California Press, 1963, <https://doi.org/10.1525/9780520311749>.</span>

</div>

<div id="ref-ine1900censo" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Oficina Nacional de Inmigración,
Estadística y Propaganda Geográfica. *Censo General de La Población de
La República de Bolivia Según El Empadronamiento de 1 de Septiembre de
1900*. Taller Tipo-Litográfico de J. M. Gamarra, 1902,
<https://archive.org/details/censo-bolivia-1900>.</span>

</div>

<div id="ref-ine1950censo" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Dirección General de Estadística y
Censos. *Censo Demográfico 1950: Población Por Departamentos,
Provincias, Secciones y Cantones*. Editorial Fénix, 1955,
<https://www.ine.gob.bo/index.php/publicaciones/censo-demografico-1950/>.</span>

</div>

<div id="ref-ine2012censo" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Instituto Nacional de Estadística.
*Censo de Población y Vivienda 2012: Características de La Población y
Vivienda*. Instituto Nacional de Estadística, 2015,
<https://www.ine.gob.bo/index.php/publicaciones/censo-2012/>.</span>

</div>

<div id="ref-dgeec1952censo" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Dirección General de Estadística y
Censos. *Primer Censo de Población de La República Del Paraguay 1950*.
DGEC, 1952, pp. 1-352,
<https://www.ine.gov.py/publicaciones/censo1950>.</span>

</div>

<div id="ref-Stanish2003" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Stanish, Charles. *Ancient
Titicaca: The Evolution of Complex Society in Southern Peru and Northern
Bolivia*. University of California Press, 2003,
<https://doi.org/10.1525/california/9780520232457.001.0001>.</span>

</div>

<div id="ref-Janusek2008" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Janusek, John Wayne. *Ancient
Tiwanaku*. Cambridge University Press, 2008,
<https://www.cambridge.org/9780521816359>.</span>

</div>

<div id="ref-Bauer2004" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">Bauer, Brian S. *Ancient Cuzco:
Heartland of the Inca*. University of Texas Press, 2004,
<https://utpress.utexas.edu/9780292702790/>.</span>

</div>

<div id="ref-coomes2021geolocatio" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Coomes, Oliver T., et al.
“Geolocation of Unpublished Archaeological Sites in the Peruvian
Amazon.” *Scientific Data*, vol. 8, no. 1, 2021, pp. 1-11,
<https://doi.org/10.1038/s41597-021-01067-7>.</span>

</div>

<div id="ref-mestre2013ringditches" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Mestre, Mickaël, et al.
“Pre-Columbian Ring Ditches Along the Oyapock and Approuague Rivers,
French Guiana.” *Palethnologie*, vol. 5, 2013, pp. 345-62,
<https://doi.org/10.4000/palethnologie.504>.</span>

</div>

<div id="ref-renard2012ecological" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">Renard, Delphine, et al.
“Ecological Engineering by Pre-Columbian Farmers in Coastal French
Guiana.” *Journal of Archaeological Science*, vol. 39, no. 8, 2012, pp.
2777-85, <https://doi.org/10.1016/j.jas.2012.03.018>.</span>

</div>

<div id="ref-neves2008ecology" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Neves, Eduardo Góes. “Ecology,
Ceramic Chronology, and Settlement Patterns in the Central Amazon:
Implications for Prehistory.” *Handbook of South American Archaeology*,
edited by Helaine Silverman and William H. Isbell, Springer, 2008, pp.
359-70, <https://doi.org/10.1007/978-0-387-74907-5_19>.</span>

</div>

<div id="ref-schaan2012sacred" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Schaan, Denise Pahl. *Sacred
Geographies of Ancient Amazonia: Historical Ecology of Social
Complexity*. Routledge, 2012,
<https://doi.org/10.4324/9781315418193>.</span>

</div>

<div id="ref-burger1992chavin" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">Burger, Richard L. *Chavı́n and the
Origins of Andean Civilization*. Thames; Hudson, 1992,
<https://archive.org/details/chavinoriginsofa0000burg>.</span>

</div>

<div id="ref-isbell1991huari" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Isbell, William H., and Gordon F.
McEwan, eds. *Huari Administrative Structure: Prehistoric Monumental
Architecture and State Government*. Dumbarton Oaks Research Library;
Collection, 1991,
<https://www.doaks.org/resources/publications/books/huari-administrative-structure>.</span>

</div>

<div id="ref-morris1985huanuco" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Morris, Craig, and Donald E.
Thompson. *Huánuco Pampa: An Inca City and Its Hinterland*. Thames;
Hudson, 1985,
<https://archive.org/details/huanucopampainca0000morr>.</span>

</div>

<div id="ref-church2020kuelap" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Church, Warren B., and Adriana von
Hagen. “Chachapoyas: Through the Looking Glass of the Incas.” *Handbook
of South American Archaeology*, edited by Helaine Silverman and William
H. Isbell, Springer, 2008, pp. 903-26,
<https://doi.org/10.1007/978-0-387-74907-5_46>.</span>

</div>

<div id="ref-guidon1986carbon" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Guidon, Niède, and Georgette
Delibrias. “Carbon-14 Dates Point to Man in the Americas 32,000 Years
Ago.” *Nature*, vol. 321, no. 6072, 1986, pp. 769-71,
<https://doi.org/10.1038/321769a0>.</span>

</div>

<div id="ref-boeda2014new" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Boëda, Eric, et al. “A New Late
Pleistocene Archaeological Sequence in South America: The Vale Da Pedra
Furada (Piauí, Brazil).” *Antiquity*, vol. 88, no. 341, 2014, pp.
927-41, <https://doi.org/10.1017/S0003598X0005084X>.</span>

</div>

<div id="ref-parenti2001pedra" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Parenti, Fabio. *Le Gisement
Quaternaire de Pedra Furada (Piauí, Brésil): Stratigraphie, Chronologie,
<span class="nocase">é</span>volution Culturelle*. Éditions Recherche
sur les Civilisations, 2001, <https://www.sudoc.fr/059302196>.</span>

</div>

<div id="ref-martin2008pre" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Martin, Gabriela. *Pré-História Do
Nordeste Do Brasil*. Editora Universitária UFPE, 2008,
<https://editora.ufpe.br/>.</span>

</div>

<div id="ref-deblasis2007some" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">DeBlasis, Paulo, et al. “Some
Notes on Sambaqui Archaeology: Monumental Architecture and Ritual in the
Santa Catarina Coast.” *Antiquity*, vol. 81, no. 314, 2007, pp. 969-83,
<https://doi.org/10.1017/S0003598X00095982>.</span>

</div>

<div id="ref-gaspar2008dating" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Gaspar, Maria Dulce, et al.
“Dating the Sambaquis: A New Chronology for the Shell Mounds of Southern
Brazil.” *Latin American Antiquity*, vol. 19, no. 4, 2008, pp. 431-50,
<https://doi.org/10.1017/S1045663500004040>.</span>

</div>

<div id="ref-fish2013monumental" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline">Fish, Paul R., et al. “Monumental
Shell Mounds as Persistent Places in Southern Brazil.” *The Archaeology
and Historical Ecology of Small Scale Economies*, edited by Victor D.
Thompson and James C. Waggoner, University Press of Florida, 2013, pp.
122-41, <https://doi.org/10.2307/j.ctv1nhkzx.14>.</span>

</div>

<div id="ref-magalhaes2005physis" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">Magalhães, Marcos Pereira. *A
Physis Da Origem: O Sentido Da História Na Amazônia*. Museu Paraense
Emílio Goeldi, 2005, <https://museu-goeldi.br/>.</span>

</div>

<div id="ref-gomes2012cronologia" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Gomes, Denise Maria Cavalcante.
“Cronologia e Conexões Culturais Na Amazônia: As Sociedades Formativas
Da Região de Santarém, Pará.” *Revista de Antropologia*, vol. 54, no. 2,
2012, pp. 783-814,
<https://doi.org/10.11606/2179-0892.ra.2011.38595>.</span>

</div>

<div id="ref-Neves2022" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">Neves, Eduardo Góes. *Sob Os
Tempos Do Equinócio: Oito Mil Anos de História Na Amazônia Central*. Ubu
Editora, 2022,
<https://www.ubueditora.com.br/tempos-equinocio.html>.</span>

</div>

<div id="ref-Nimuendaju1952" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Nimuendajú, Curt. “The Tapajó.”
*Kroeber Anthropological Society Papers*, vol. 7, 1952, pp. 1-12,
<https://escholarship.org/uc/item/52m3c2vf>.</span>

</div>

<div id="ref-walker2004agricultural" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">Walker, John H. *Agricultural
Change in the Bolivian Amazon*. University of Pittsburgh, 2004,
<https://www.archaeology.pitt.edu/publications/agricultural-change-bolivian-amazon>.</span>

</div>

<div id="ref-saunaluoma2018geometric" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">Saunaluoma, Sanna, et al. “Spatial
Characteristics of the Upper Acre Geometric Earthwork Sites, Brazilian
Western Amazon.” *Revista de Arqueología Americana*, vol. 36, 2018, pp.
11-40, <https://doi.org/10.35424/raa.v0i36.279>.</span>

</div>

<div id="ref-walker2015ring" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Walker, Robert S., et al.
“Pre-Columbian Ring Ditch Networks of the Bolivian and Brazilian
Amazon.” *Anthropological Science*, vol. 123, no. 2, 2015, pp. 115-21,
<https://doi.org/10.1537/ase.150428>.</span>

</div>

<div id="ref-corteletti2015landscape" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Corteletti, Rafael, et al.
“Landscape Modification, Ecology and the Emergence of Complex Societies:
Ceramic and Mound Architecture of Southern Proto-jê in the Urubici
Highlands.” *Environmental Archaeology*, vol. 20, no. 3, 2015, pp.
247-63, <https://doi.org/10.1179/1749631414Y.0000000049>.</span>

</div>

<div id="ref-souza2016understanding" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">Souza, Jonas Gregorio de, et al.
“Understanding the Function of Pre-Columbian Earthworks in the Araucaria
Highland Forests of Southern Brazil.” *Journal of Archaeological
Science: Reports*, vol. 8, 2016, pp. 206-19,
<https://doi.org/10.1016/j.jasrep.2016.06.009>.</span>

</div>

<div id="ref-schmitz2010casas" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Schmitz, Pedro Ignácio, et al.
“Casas Subterrâneas No Planalto de Santa Catarina: São José Do Cerrito.”
*Pesquisas, Antropologia*, vol. 68, 2010, pp. 7-168,
<https://www.anchietano.unisinos.br/publicacoes/pesquisas/antropologia/antropologia68.pdf>.</span>

</div>

<div id="ref-bonomo2015expansion" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">Bonomo, Mariano, et al. “The
Expansion of the Guarani in the Upper and Middle Paraná River Basin:
Ceramic Chronologies and Spatial Trajectories.” *Latin American
Antiquity*, vol. 26, no. 4, 2015, pp. 447-68,
<https://doi.org/10.7183/1045-6635.26.4.447>.</span>

</div>

<div id="ref-noelli1998tupi" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Noelli, Francisco Silva. “The
Tupi: Explaining an Expansion in Amazonia and Southern Brazil.”
*Antiquity*, vol. 72, no. 277, 1998, pp. 648-63,
<https://doi.org/10.1017/S0003598X00087091>.</span>

</div>

<div id="ref-milheira2017monumental" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">Milheira, Rafael G., et al.
“Monumental Mounds and Earthen Enclosures of the Southern Brazilian
Pampa: The Cerritos of Lagoa Dos Patos.” *Latin American Antiquity*,
vol. 28, no. 3, 2017, pp. 386-405,
<https://doi.org/10.1017/laq.2017.24>.</span>

</div>

<div id="ref-Rostain2008" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">Rostain, Stéphen. “The Archaeology
of the Guianas: An Overview.” *Handbook of South American Archaeology*,
edited by Helaine Silverman and William H. Isbell, Springer, 2008, pp.
279-302, <https://doi.org/10.1007/978-0-387-74907-5_15>.</span>

</div>

<div id="ref-rostain2012islands" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">Rostain, Stéphen. *Islands in the
Rainforest: Landscape Management in Pre-Columbian Amazonia*. Left Coast
Press, 2012, <https://doi.org/10.4324/9781315425160>.</span>

</div>

<div id="ref-mckey2010precolumbian" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">McKey, Doyle, et al.
“Pre-Columbian Agricultural Landscapes, Ecosystem Engineers, and
Self-Organized Patchiness in Amazonia.” *Proceedings of the National
Academy of Sciences*, vol. 107, no. 17, 2010, pp. 7823-28,
<https://doi.org/10.1073/pnas.0908925107>.</span>

</div>

<div id="ref-iriarte2012firefree" class="csl-entry">

<span class="csl-left-margin">120.
</span><span class="csl-right-inline">Iriarte, José, et al. “Fire-Free
Land Use in Pre-1492 Amazonian Savannas.” *Proceedings of the National
Academy of Sciences*, vol. 109, no. 17, 2012, pp. 6473-78,
<https://doi.org/10.1073/pnas.1201461109>.</span>

</div>

<div id="ref-versteeg2003prehistory" class="csl-entry">

<span class="csl-left-margin">121.
</span><span class="csl-right-inline">Versteeg, Aad H. “The Prehistory
of the Guianas.” *General History of the Caribbean: Volume i:
Autochthonous Societies*, edited by Jalil Sued-Badillo, UNESCO
Publishing; Macmillan, 2003, pp. 161-86,
<https://doi.org/10.1017/CHOL9780333724538.005>.</span>

</div>

<div id="ref-williams2003prehistoric" class="csl-entry">

<span class="csl-left-margin">122.
</span><span class="csl-right-inline">Williams, Denis. *Prehistoric
Guiana*. Ian Randle Publishers, 2003,
<https://www.worldcat.org/title/prehistoric-guiana/oclc/52312683>.</span>

</div>

<div id="ref-Cook1981" class="csl-entry">

<span class="csl-left-margin">123.
</span><span class="csl-right-inline">Cook, Noble David. *Demographic
Collapse: Indian Peru, 1520–1620*. Cambridge University Press, 1981,
<https://doi.org/10.1017/CBO9780511572715>.</span>

</div>

<div id="ref-DAltroy2015" class="csl-entry">

<span class="csl-left-margin">124.
</span><span class="csl-right-inline">D’Altroy, Terence N. *The Incas*.
Wiley-Blackwell, 2015,
<https://www.wiley.com/en-us/The+Incas%2C+2nd+Edition-p-9781444331158>.</span>

</div>

<div id="ref-taylor1999western" class="csl-entry">

<span class="csl-left-margin">125.
</span><span class="csl-right-inline">Taylor, Anne-Christine. “The
Western Margins of Amazonia from the Early Sixteenth to the Early
Nineteenth Century.” *The Cambridge History of the Native Peoples of the
Americas, Volume III: South America, Part 2*, edited by Frank Salomon
and Stuart B. Schwartz, Cambridge University Press, 1999, pp. 188-256,
<https://doi.org/10.1017/CHOL9780521630764.005>.</span>

</div>

<div id="ref-hemming1987amazon" class="csl-entry">

<span class="csl-left-margin">126.
</span><span class="csl-right-inline">Hemming, John. *Amazon Frontier:
The Defeat of the Brazilian Indians*. Harvard University Press, 1987,
<https://www.hup.harvard.edu/books/9780674017252>.</span>

</div>

<div id="ref-Curtin1969" class="csl-entry">

<span class="csl-left-margin">127.
</span><span class="csl-right-inline">Curtin, Philip D. *The Atlantic
Slave Trade: A Census*. University of Wisconsin Press, 1969,
<https://uwpress.wisc.edu/books/0285.htm>.</span>

</div>

<div id="ref-Klein2010" class="csl-entry">

<span class="csl-left-margin">128.
</span><span class="csl-right-inline">Klein, Herbert S., and Francisco
Vidal Luna. *Slavery in Brazil*. Cambridge University Press, 2010,
<https://doi.org/10.1017/CBO9780511674488>.</span>

</div>

<div id="ref-luna2003slavery" class="csl-entry">

<span class="csl-left-margin">129.
</span><span class="csl-right-inline">Luna, Francisco Vidal, and Herbert
S. Klein. *Slavery and the Economy of São Paulo, 1750-1850*. Stanford
University Press, 2003, <https://doi.org/10.1515/9781503619555>.</span>

</div>

<div id="ref-boxer1962golden" class="csl-entry">

<span class="csl-left-margin">130.
</span><span class="csl-right-inline">Boxer, C. R. *The Golden Age of
Brazil, 1695-1750: Growing Pains of a Colonial Society*. University of
California Press, 1962, <https://doi.org/10.1525/9780520313491>.</span>

</div>

<div id="ref-grohs1974reducciones" class="csl-entry">

<span class="csl-left-margin">131.
</span><span class="csl-right-inline">Grohs, Waltraud. *Los Indios Del
Alto Amazonas Del Siglo XVI Al XVIII: Poblaciones y Migraciones En La
Antigua Provincia de Maynas*. Bonner Amerikanistische Studien, 1974,
<https://catalog.hathitrust.org/Record/000216744>.</span>

</div>

<div id="ref-fritz1922journal" class="csl-entry">

<span class="csl-left-margin">132.
</span><span class="csl-right-inline">Fritz, Samuel. *Journal of the
Travels and Labours of Father Samuel Fritz in the River of the Amazons
Between 1686 and 1723*. Hakluyt Society, 1922,
<https://archive.org/details/journaltravelsa00fritgoog>.</span>

</div>

<div id="ref-vega1992estructura" class="csl-entry">

<span class="csl-left-margin">133.
</span><span class="csl-right-inline">Ardito Vega, Wilfredo. “Estructura
de Las Reducciones de Maynas.” *Amazonı́a Peruana*, vol. 11, no. 22,
1992, pp. 99-138,
<https://doi.org/10.52980/revistaamazonaperuana.vi22.131>.</span>

</div>

<div id="ref-chaumeil1981historia" class="csl-entry">

<span class="csl-left-margin">134.
</span><span class="csl-right-inline">Chaumeil, Jean-Pierre. “Historia y
Migraciones de Los Yagua de Finales Del Siglo XVII Hasta Nuestros dı́as.”
*Amazonı́a Peruana*, vol. 3, no. 6, 1981, pp. 9-46,
<https://doi.org/10.52980/revistaamazonaperuana.vi6.230>.</span>

</div>

<div id="ref-Alden1996" class="csl-entry">

<span class="csl-left-margin">135.
</span><span class="csl-right-inline">Alden, Dauril. *The Making of an
Enterprise: The Society of Jesus in Portugal, Its Empire, and Beyond,
1540–1750*. Stanford University Press, 1996,
<https://www.sup.org/books/title/?id=1418>.</span>

</div>

<div id="ref-ganson2003guarani" class="csl-entry">

<span class="csl-left-margin">136.
</span><span class="csl-right-inline">Ganson, Barbara A. *The Guaraní
Under Spanish Rule in the río de La Plata*. Stanford University Press,
2003, <https://doi.org/10.1515/9780804764834>.</span>

</div>

<div id="ref-sarreal2014guarani" class="csl-entry">

<span class="csl-left-margin">137.
</span><span class="csl-right-inline">Sarreal, Julia. *The Guaraní and
Their Missions: A Socioeconomic History*. Stanford University Press,
2014, <https://doi.org/10.1515/9780804791359>.</span>

</div>

<div id="ref-jackson2015demographic" class="csl-entry">

<span class="csl-left-margin">138.
</span><span class="csl-right-inline">Jackson, Robert Howard.
*Demographic Change and Cultural Exchange on the Jesuit Frontiers of
Spanish South America*. Brill, 2015,
<https://doi.org/10.1163/9789004299863>.</span>

</div>

<div id="ref-susnik1965indio" class="csl-entry">

<span class="csl-left-margin">139.
</span><span class="csl-right-inline">Susnik, Branislava. *El Indio
Colonial Del Paraguay, i: El Guaraní Colonial*. Museo Etnográfico Andrés
Barbero, 1965,
<https://www.barbero.org.py/publicaciones/indio-colonial-1>.</span>

</div>

<div id="ref-Oostindie2005" class="csl-entry">

<span class="csl-left-margin">140.
</span><span class="csl-right-inline">Oostindie, Gert. *Paradise
Overseas: The Dutch Caribbean: Colonialism and Its Aftermath*. Macmillan
Caribbean, 2005, <https://www.jstor.org/stable/j.ctt2250xwh>.</span>

</div>

<div id="ref-vanstipriaan1993surinaams" class="csl-entry">

<span class="csl-left-margin">141.
</span><span class="csl-right-inline">Stipriaan, Alex van. *Surinaams
Contrast: Roofbouw En Overleven in Een Caraïbische Plantagekolonie
1750–1863*. KITLV Press, 1993,
<https://doi.org/10.1163/9789004253681>.</span>

</div>

<div id="ref-postma1990dutch" class="csl-entry">

<span class="csl-left-margin">142.
</span><span class="csl-right-inline">Postma, Johannes Menne. *The Dutch
in the Atlantic Slave Trade, 1600–1815*. Cambridge University Press,
1990, <https://doi.org/10.1017/CBO9780511523410>.</span>

</div>

<div id="ref-higman1984slave" class="csl-entry">

<span class="csl-left-margin">143.
</span><span class="csl-right-inline">Higman, B. W. *Slave Populations
of the British Caribbean, 1807–1834*. Johns Hopkins University Press,
1984, <https://doi.org/10.56021/9780801828881>.</span>

</div>

<div id="ref-price1983firsttime" class="csl-entry">

<span class="csl-left-margin">144.
</span><span class="csl-right-inline">Price, Richard. *First-Time: The
Historical Vision of an Afro-American People*. Johns Hopkins University
Press, 1983, <https://doi.org/10.56021/9780801829840>.</span>

</div>

<div id="ref-price1976maroon" class="csl-entry">

<span class="csl-left-margin">145.
</span><span class="csl-right-inline">Price, Richard. *The Guiana
Maroons: A Historical and Bibliographical Introduction*. Johns Hopkins
University Press, 1976, <https://doi.org/10.56021/9780801818400>.</span>

</div>

<div id="ref-whitehead1988lords" class="csl-entry">

<span class="csl-left-margin">146.
</span><span class="csl-right-inline">Whitehead, Neil L. *Lords of the
Tiger Spirit: A History of the Caribs in Colonial Venezuela and Guyana
1498-1820*. vol. 10, KITLV Press, 1988,
<https://doi.org/10.1163/9789004287235>.</span>

</div>

<div id="ref-fausto1999fazer" class="csl-entry">

<span class="csl-left-margin">147.
</span><span class="csl-right-inline">Fausto, Boris. *Fazer a América: A
Imigração Em Massa Para a América Latina*. Editora da Universidade de
São Paulo, 1999,
<https://books.google.com/books?id=516Z9_zB7wEC>.</span>

</div>

<div id="ref-weinstein1983amazon" class="csl-entry">

<span class="csl-left-margin">148.
</span><span class="csl-right-inline">Weinstein, Barbara. *The Amazon
Rubber Boom, 1850–1920*. Stanford University Press, 1983,
<https://archive.org/details/amazonrubberboom0000wein>.</span>

</div>

<div id="ref-dean1995broadax" class="csl-entry">

<span class="csl-left-margin">149.
</span><span class="csl-right-inline">Dean, Warren. *With Broadax and
Firebrand: The Destruction of the Brazilian Atlantic Forest*. University
of California Press, 1995,
<https://doi.org/10.1525/9780520920408>.</span>

</div>

<div id="ref-martine1996brazilian" class="csl-entry">

<span class="csl-left-margin">150.
</span><span class="csl-right-inline">Martine, George. “Brazil’s
Fertility Decline, 1965–95: A Fresh Look at Key Factors.” *Population
and Development Review*, vol. 22, no. 1, 1996, pp. 47-75,
<https://doi.org/10.2307/2137688>.</span>

</div>

<div id="ref-carvalho2004transicao" class="csl-entry">

<span class="csl-left-margin">151.
</span><span class="csl-right-inline">Carvalho, José Alberto Magno de,
and Laura Lídia Rodríguez Wong. “A Transição Da Estrutura Etária Da
População Brasileira Na Primeira Metade Do século XXI.” *Cadernos de
Saúde Pública*, vol. 20, no. 3, 2004, pp. 661-77,
<https://doi.org/10.1590/S0102-311X2004000300002>.</span>

</div>

<div id="ref-fifer1972bolivia" class="csl-entry">

<span class="csl-left-margin">152.
</span><span class="csl-right-inline">Fifer, J. Valerie. *Bolivia: Land,
Location, and Politics Since 1825*. Cambridge University Press, 1972,
<https://doi.org/10.1017/cbo9780511759796>.</span>

</div>

<div id="ref-langer1989economic" class="csl-entry">

<span class="csl-left-margin">153.
</span><span class="csl-right-inline">Langer, Erick D. *Economic
Bargaining and Ethnic Identity: The Chiriguano and the Guarayos in
Eastern Bolivia, 1825–1930*. Duke University Press, 1989,
<https://doi.org/10.1215/9780822382188>.</span>

</div>

<div id="ref-kirshner2010migration" class="csl-entry">

<span class="csl-left-margin">154.
</span><span class="csl-right-inline">Kirshner, Joshua. “Migration,
Informalization and Public Space in Santa Cruz, Bolivia.” *City*, vol.
14, no. 6, 2010, pp. 693-707,
<https://doi.org/10.1080/13604813.2010.525314>.</span>

</div>

<div id="ref-Whigham2002" class="csl-entry">

<span class="csl-left-margin">155.
</span><span class="csl-right-inline">Whigham, Thomas. *The Paraguayan
War, Volume 1: Causes and Early Conduct*. University of Nebraska Press,
2002, <https://doi.org/10.2307/j.ctt1djmgsd>.</span>

</div>

<div id="ref-kleinpenning1992rural" class="csl-entry">

<span class="csl-left-margin">156.
</span><span class="csl-right-inline">Kleinpenning, Jan M. G. *Rural
Paraguay, 1870–1932*. CEDLA, 1992, pp. 1-525,
<https://www.cedla.uva.nl/50_publications/pdf/clas/CLAS66.pdf>.</span>

</div>

<div id="ref-redekop1980strangers" class="csl-entry">

<span class="csl-left-margin">157.
</span><span class="csl-right-inline">Redekop, Calvin. *Strangers Become
Neighbors: Mennonite and Indigenous Relations in the Paraguayan Chaco*.
Herald Press, 1980, pp. 1-305,
<https://openlibrary.org/books/OL4418652M>.</span>

</div>

<div id="ref-nickson1981brazilian" class="csl-entry">

<span class="csl-left-margin">158.
</span><span class="csl-right-inline">Nickson, R. Andrew. “Brazilian
Colonization of the Eastern Border Region of Paraguay.” *Journal of
Latin American Studies*, vol. 13, no. 1, 1981, pp. 111-31,
<https://doi.org/10.1017/s0022216x0000615x>.</span>

</div>

<div id="ref-folch2019hydropolitics" class="csl-entry">

<span class="csl-left-margin">159.
</span><span class="csl-right-inline">Folch, Christine. *Hydropolitics:
The Itaipu Dam, Sovereignty, and the Engineering of Modern South
America*. Princeton University Press, 2019, pp. 1-272,
<https://doi.org/10.2307/j.ctvfb6zbc>.</span>

</div>

<div id="ref-mandle1973plantation" class="csl-entry">

<span class="csl-left-margin">160.
</span><span class="csl-right-inline">Mandle, Jay R. *The Plantation
Economy: Population and Economic Change in Guyana, 1838–1960*. Temple
University Press, 1973,
<https://catalog.hathitrust.org/Record/000216766>.</span>

</div>

<div id="ref-rodney1981history" class="csl-entry">

<span class="csl-left-margin">161.
</span><span class="csl-right-inline">Rodney, Walter. *A History of the
Guyanese Working People, 1881–1905*. The Johns Hopkins University Press,
1981, <https://doi.org/10.56021/9780801824470>.</span>

</div>

<div id="ref-hoefte1998in_place" class="csl-entry">

<span class="csl-left-margin">162.
</span><span class="csl-right-inline">Hoefte, Rosemarijn. *In Place of
Slavery: A Social History of British Indian and Javanese Laborers in
Suriname*. University Press of Florida, 1998,
<https://upf.com/book.asp?id=9780813016252>.</span>

</div>

<div id="ref-lamur1973demographic" class="csl-entry">

<span class="csl-left-margin">163.
</span><span class="csl-right-inline">Lamur, Humphrey E. *The
Demographic Evolution of Surinam 1920–1970: A Socio-Demographic
Analysis*. Martinus Nijhoff, 1973,
<https://doi.org/10.1007/978-94-017-6191-8>.</span>

</div>

<div id="ref-roopnarine2011indian" class="csl-entry">

<span class="csl-left-margin">164.
</span><span class="csl-right-inline">Roopnarine, Lomarsh. “Indian
Indentured Labour in Suriname and the Guianas.” *Journal of Caribbean
History*, vol. 45, no. 1, 2011, pp. 24-49,
<https://www.proquest.com/openview/a02ba0eb13e00593ddf604ec22db345a/1>.</span>

</div>

<div id="ref-piantoni2009migrants" class="csl-entry">

<span class="csl-left-margin">165.
</span><span class="csl-right-inline">Piantoni, Frédéric. “Migrants En
Guyane: Les Nouvelles Formes de l’immigration.” *Hommes Et Migrations*,
vol. 1285, 2010, pp. 130-33,
<https://doi.org/10.4000/hommesmigrations.1352>.</span>

</div>

<div id="ref-LiviBacci2007" class="csl-entry">

<span class="csl-left-margin">166.
</span><span class="csl-right-inline">Livi-Bacci, Massimo. *A Concise
History of World Population*. Blackwell, 2007,
<https://www.wiley.com/en-us/A+Concise+History+of+World+Population%2C+6th+Edition-p-9781119028116>.</span>

</div>

</div>
