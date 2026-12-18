Studies on Population
================
Aust Kätzchen
21 November 2026



- [Abstract](#abstract)
- [Background](#background)
- [Methodology](#methodology)
  - [Spatial Scope, Hierarchical Masking and Boundary
    Exclusion](#spatial-scope-hierarchical-masking-and-boundary-exclusion)
  - [Archaeological Substrata and Non-Stationary Matérn
    Kriging](#archaeological-substrata-and-non-stationary-matérn-kriging)
  - [Full-Row Census Ingestion, Historical Toponymy and
    Dasymetry](#full-row-census-ingestion-historical-toponymy-and-dasymetry)
- [Testing and Validation](#testing-and-validation)
  - [Geostatistical Diagnostics and Border
    Continuity](#geostatistical-diagnostics-and-border-continuity)
  - [Comparative Baselines: MANDALA, McEvedy and Jones and HYDE
    3.2](#comparative-baselines-mandala-mcevedy-and-jones-and-hyde-32)
- [Results](#results)
  - [Prehistoric Dispersals and Early Agriculture
    (10000BC-500BC)](#prehistoric-dispersals-and-early-agriculture-10000bc-500bc)
  - [Classical Charter States and Maritime Empires
    (500BC-1500AD)](#classical-charter-states-and-maritime-empires-500bc-1500ad)
  - [Sultanates, Maritime Trade and Colonial Consolidation
    (1500-1949AD)](#sultanates-maritime-trade-and-colonial-consolidation-1500-1949ad)
  - [Post-Independence Mortality Transition, War and Urbanisation
    (1945-2026AD)](#post-independence-mortality-transition-war-and-urbanisation-1945-2026ad)
  - [Mainland Alluvial Corridors and Insular Volcanic
    Arcs](#mainland-alluvial-corridors-and-insular-volcanic-arcs)
  - [Urban Primacy, Archipelagic Corridors and Historical
    Toponymy](#urban-primacy-archipelagic-corridors-and-historical-toponymy)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Sources](#sources)

# Abstract

Global historical demographic compilations such as HYDE disaggregate
national totals onto 5-arcminute grids primarily through environmental
suitability curves and backward projections of modern urban cores
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-McEvedyJones1978). Across
Mainland and Maritime South-East Asia, where population density shifted
repeatedly among volcanic arcs, interior river basins, maritime straits
and reclaimed deltaic plains, top-down allocation distorts pre-modern
habitation geography. MANDALA presents a bottom-up demographic and
cartographic reconstruction spanning all eleven sovereign states of
South-East Asia excluding Indonesian West New Guinea: Myanmar, Thailand,
Laos, Cambodia, Vietnam, Malaysia, Singapore, Brunei, Indonesia (31
provinces excluding Papua and Papua Barat), the Philippines and East
Timor across 4,12M km² (4.116.183 km², 52.604 active 5-arcminute
terrestrial cells) from 10000BC to 2026AD.

MANDALA brings together 22 constituent research modules across five
chronological-regional suites, coupling 39.923 multi-repository
archaeological and palaeogenomic observations across 14 authoritative
sources (yielding 22.218 catchment-assigned records and 28.600 domestic
site-count equivalents across 1.517 HydroBASINS Asia and Australasia
catchments, of which 1.305 are domestic and 1.220 are active at 93,49%
basin coverage, alongside 212 external frontier catchments) with 138.194
raw chapter settlement records (64.593 active Stage-D settlement-epoch
entries in Table 1 and 35.500 deduplicated modern enumerated
settlements). Geostatistical interpolation employs a non-stationary
Matérn ($\nu = 3/2$) kernel calibrated over dimensionless geodesic
Voronoi catchment lags ($\tau_1 = 1,35$, $\tau_2 = 2,9025$, raw
$\tau_1 = 1,6455$, weighted least-squares covariates active across all
10 horizons over 83.144 conditioning domain cells). Across the
pre-modern Holocene, regional population rose from 420k terminal
Pleistocene foragers in 10000BC (0,10 persons/km²) to 1,75M in 4000BC,
4,20M in 2000BC, 8,50M in 500BC, 10,60M at 1AD, 19,20M in 1000AD during
the classical Angkor-Pagan-Dai Viet-Kediri apogee, 26,50M in 1500AD,
29,50M at 1600AD during the Age of Commerce and 48,50M by 1850AD. Under
colonial census regimes and post-independence mortality transitions,
combined population expanded from 83,7M in 1900AD to 174,6M in 1950AD,
353,1M in 1980AD, 511,1M in 2000AD and 687,9M by 2025AD (reaching 698,5M
under outer-year 2026AD projection), led by Indonesia less West New
Guinea (278,5M), the Philippines (114,8M), Vietnam (101,1M), Thailand
(71,6M), Myanmar (54,5M) and Malaysia (34,2M).

<img src="figures/fig1_mandala_macro_zones.png" width="100%" style="display: block; margin: auto;" />

# Background

Historical demography across South-East Asia confronts ecological
discontinuities, sparse early epigraphy and asynchronous colonial
registers that have long divided continental syntheses. Macro-regional
estimates by McEvedy and Jones, Maddison and Reid established broad
baseline orders of magnitude, supplemented spatially by HYDE 3.2
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-McEvedyJones1978)[\[3\]](#ref-Maddison2001)[\[4\]](#ref-Reid1988).
McEvedy and Jones placed regional population near 300k in 10000BC, 7,5M
at 1AD, 13,5M in 1000AD, 20,5M in 1500AD and 41,0M in 1850AD, whereas
Reid argued for a seventeenth-century total around 22M to 23M drawn from
European travelogues, Dutch East India Company shipping ledgers and
Spanish tribute rolls
[\[2\]](#ref-McEvedyJones1978)[\[4\]](#ref-Reid1988).

When evaluated at 5-arcminute resolution, top-down global allocations
encounter four structural obstacles across the region
[\[5\]](#ref-Lieberman2003)[\[6\]](#ref-Boomgaard2007)[\[7\]](#ref-Kaur2015Demography).
First, South-East Asia divides sharply between Mainland alluvial river
corridors and Maritime volcanic or peat-swamp landscapes. On the
mainland, pre-modern agrarian density clustered in the Irrawaddy Dry
Zone of Pyu and Pagan Burma
[\[8\]](#ref-Stargardt2016Iron)[\[9\]](#ref-Miksic2001Early), the Red
River Delta of Au Lac and Dai Viet [\[10\]](#ref-Hung2024Long), the
Tonle Sap hydraulic basin of Funan, Chenla and Angkor
[\[11\]](#ref-Fletcher2008Archaeolog)[\[12\]](#ref-Higham2014) and the
Chao Phraya plain of Dvaravati, Sukhothai and Ayutthaya
[\[13\]](#ref-Mudar1999Many)[\[14\]](#ref-Reid2018Chris), while the
lower Irrawaddy and Mekong deltas remained lightly settled marshlands
until nineteenth-century canal reclamation [\[5\]](#ref-Lieberman2003).
In the islands, fertile volcanic andosols in Central and East Java, Bali
and south-western Luzon sustained rural densities far above the leached
rainforest soils and coastal peatlands of Borneo, eastern Sumatra and
upland Sulawesi
[\[15\]](#ref-Bellwood2017)[\[16\]](#ref-Ricklefs2008)[\[17\]](#ref-henley2005Population).
Back-projecting contemporary metropolises such as Yangon, Bangkok, Ho
Chi Minh City, Singapore or Kuala Lumpur into antiquity misplaces
millions of pre-modern inhabitants into colonial-era deltaic ports and
tin towns while under-representing Pagan, Angkor, Trowulan and Palembang
[\[18\]](#ref-Gomperts2012Mapping)[\[19\]](#ref-Miksic1980Classical).

Second, pre-colonial South-East Asian statecraft operated through
mandala polities anchored on shifting manpower and ritual centres rather
than fixed linear frontiers
[\[5\]](#ref-Lieberman2003)[\[20\]](#ref-Owen2005). Post-1945 national
borders bisect historical demographic basins: the Mekong separates Lao
and north-eastern Thai communities; highland Borneo divides Kalimantan
from Sarawak, Sabah and Brunei; the Straits of Malacca divide Sumatra
from Peninsular Malaysia and Singapore; and Timor is partitioned between
Indonesian West Timor and East Timor. Excluding Indonesian West New
Guinea (Papua and Papua Barat) preserves the Wallacean biogeographical
and historiographical unity of Maritime South-East Asia while retaining
Maluku, Halmahera, Seram and the Aru Islands eastward to 134,89°E.

Third, colonial expansion between 1511 and 1949 introduced sharply
asynchronous statistical systems
[\[16\]](#ref-Ricklefs2008)[\[20\]](#ref-Owen2005). Spanish *encomienda*
lists and parish *padrones* enumerated lowland Luzon and the Visayas
from the late sixteenth century
[\[21\]](#ref-Gealogo2012Counting)[\[22\]](#ref-Aguilar2023Termination),
whereas Dutch East India Company registers centred initially on Batavia,
Ambon and Java’s *Pasisir* before Raffles’s 1815 survey and the 1930
*Volkstelling*
[\[23\]](#ref-Peper1970Population)[\[24\]](#ref-Gooszen1999Disease)[\[25\]](#ref-Ormeling2024Residency).
British decennial censuses covered Lower Burma from 1872 and Upper Burma
from 1891 alongside the Straits Settlements and Federated Malay States
from 1871 to 1947
[\[26\]](#ref-Skidmore2008Disease)[\[27\]](#ref-Caldwell1967Borneo)[\[28\]](#ref-Jones1964Population).
French Indo-China compiled uneven head-tax rolls and cadastral tallies
from 1862 to 1936
[\[29\]](#ref-Testa2002Workers)[\[30\]](#ref-Hup2024Labor), Rattanakosin
Siam inaugurated nationwide censuses in 1911
[\[31\]](#ref-Fry2013Appendix) and Portuguese Timor recorded
intermittent administrative counts through 1970
[\[32\]](#ref-Roque2016Unruly)[\[33\]](#ref-PereiradosSa2026History).

Fourth, twentieth-century decolonisation and cold-war conflicts produced
abrupt demographic shocks poorly represented by smooth logistic curves.
The Indochina Wars (1945-1975)
[\[34\]](#ref-Thayer1975Systems)[\[35\]](#ref-Merli2000Socioeconomic),
Democratic Kampuchea in Cambodia (1975-1979)
[\[36\]](#ref-Heuveline2007Phoenix)[\[37\]](#ref-deWalque2006Sociodemog)
and the 1975-1999 occupation of East Timor
[\[38\]](#ref-Robinson2018People)[\[39\]](#ref-Duek2025Introduction)
generated acute excess mortality and forced displacement alongside rapid
post-1950 mortality decline across Indonesia, the Philippines, Thailand,
Malaysia and Vietnam
[\[40\]](#ref-Millegan1942Census)[\[41\]](#ref-Hull1998Politics)[\[42\]](#ref-Fawcett1980Singapore).
MANDALA integrates these disparate evidentiary traditions into a unified
22-chapter spatial reconstruction from 10000BC to 2026AD.

# Methodology

## Spatial Scope, Hierarchical Masking and Boundary Exclusion

To maintain rigorous sub-regional accounting across shifting historical
polities, MANDALA organises its 4.116.183 km² domain (52.604 active
5-arcminute pixels) into 22 constituent chapters grouped into five
chronological-regional suites (Table 1 and Figure 1). Cartographic
figures employ an upright Lambert Azimuthal Equal-Area projection
centred at 7,5°N, 113,5°E for macro-regional maps and dynamically
centred per chapter across each regional extent, preserving areal
equivalence across equatorial archipelagos from northern Kachin State
(28,5°N) to Rote and Timor (11,0°S) and from the Arakan coast (92,2°E)
to the Aru Islands (134,9°E).

The exclusion of Indonesian West New Guinea is enforced geometrically at
both vector and raster layers by excising Natural Earth Admin-1 polygons
for Papua and Papua Barat prior to coastal buffering and HydroBASINS
catchment intersection. Twenty micro-island anchors ensure that
Singapore, Penang, Langkawi, Labuan, Brunei Bay, Ambon, Ternate, Tidore,
Banda Neira, Bali, Lombok, Phuket, Phu Quoc, Cat Ba, Atauro and Cebu
retain clean terrestrial pixel footprints at 5-arcminute resolution
without oceanic bleed.

Hierarchical temporal masking operates across four precedence tiers.
Tier 1 establishes the pan-regional prehistoric baseline from 10000BC to
500BC across eight physiographic zones spanning Sundaland, mainland
river corridors, Wallacea and the Philippine archipelago. Tier 2
partitions pre-colonial antiquity and the early modern era into six
overlapping civilisational spheres: early Burma (Pyu, Mon, Pagan, Ava
and Toungoo to 1752AD), Funan-Chenla-Champa-Angkor and post-Angkor
Cambodia (to 1862AD), early Vietnam and Dai Viet including *Nam Tien*
southward expansion (to 1862AD), early Tai principalities, Sukhothai,
Ayutthaya and Lan Xang (to 1769AD), maritime Hindu-Buddhist empires of
Srivijaya, Sailendra, Mataram and Majapahit (to 1500AD), and the
pre-colonial sultanates of Malacca, Aceh, Mataram, Brunei, Ternate,
Tidore, Sulu and Mindanao alongside pre-Spanish Philippine polities
(1200-1786AD).

Tier 3 maps the seven colonial and early modern territorial regimes from
1515 to 1975AD: Konbaung and British Burma (1752-1948), Rattanakosin
Siam (1769-1945), French Indo-China (1862-1954), Dutch East Indies
excluding West New Guinea (1602-1949), British Malaya, Singapore, North
Borneo, Sarawak and Brunei (1786-1963), Spanish and American Philippines
(1565-1946) and Portuguese Timor (1515-1975). Tier 4 compiles eight
post-independence sovereign census suites (1945-2026AD), separating the
Indochina and Vietnam Wars conflict regime (1945-1975) from post-1975
socialist reconstruction and modern censuses across Vietnam, Laos and
Cambodia, alongside dedicated post-independence suites for Myanmar,
Thailand, Indonesia (less Papua and Papua Barat),
Malaysia-Singapore-Brunei, the Philippines and East Timor.

| Constituent Chapter | Span | Gazetteer | Area (km²) | Population Range | Primary Evidentiary Substrata |
|:---|:---|:---|:---|:---|:---|
| **01. Prehistoric South-East Asia** | 10000BC-500BC | 523 | 4.116.175 | 420k to 8,5M | Radiocarbon corpora, Hoabinhian/Toalean caves, Austronesian sites |
| **02. Pyu, Mon and Pagan Burma** | 500BC-1752AD | 170 | 700.767 | 850k to 4,4M | Pyu walled cities, Pagan inscriptions, Konbaung sit-tans |
| **03. Funan, Chenla, Champa and Khmer** | 500BC-1862AD | 156 | 243.324 | 1,1M to 1,15M | Angkor LiDAR surveys, Funan/Oc Eo excavations, Cham epigraphy |
| **04. Early Vietnam and Dai Viet** | 500BC-1862AD | 290 | 318.161 | 1,05M to 10,4M | Han-Tang registers, Dai Viet household rolls, Nguyen land books |
| **05. Early Tai, Sukhothai, Ayutthaya and Laos** | 500BC-1769AD | 850 | 783.386 | 950k to 5,1M | Sukhothai-Ayutthaya chronicles, Lan Na and Lan Xang registers |
| **06. Maritime Hindu-Buddhist Empires** | 500BC-1500AD | 1.492 | 1.576.360 | 2,6M to 10,4M | Srivijaya/Palembang surveys, Central/East Java candi epigraphy |
| **07. Pre-Colonial Sultanates and Philippines** | 1200AD-1786AD | 2.422 | 2.073.299 | 7,5M to 15,8M | Malacca-Aceh-Mataram chronicles, VOC shipping, pre-Hispanic archaeology |
| **08. Konbaung and British Colonial Burma** | 1752-1948 | 352 | 700.767 | 4,4M to 17,8M | Konbaung sit-tans, Imperial Census of Burma 1872-1941 |
| **09. Rattanakosin Siam** | 1769-1945 | 3.287 | 547.158 | 4,15M to 17,1M | Corvee rolls, Bowring estimates, Siamese censuses 1911-1937 |
| **10. French Indo-China** | 1862-1954 | 10.505 | 765.511 | 12,1M to 32,4M | French Annuaire Statistique, Cochinchina-Tonkin-Cambodia tallies |
| **11. Dutch East Indies (Excl. W. New Guinea)** | 1602-1949 | 2.573 | 1.515.318 | 9,4M to 76,8M | VOC Batavia registers, Raffles 1815, Volkstelling 1930 |
| **12. British Malaya, Singapore, Borneo and Brunei** | 1786-1963 | 703 | 353.101 | 480k to 10,68M | Straits Settlements, FMS and Borneo censuses 1871-1960 |
| **13. Spanish and American Philippines** | 1565-1946 | 3.793 | 300.894 | 1,15M to 18,43M | Spanish padrones 1591-1896, US Philippine censuses 1903-1939 |
| **14. Portuguese Timor** | 1515-1975 | 154 | 16.917 | 160k to 660k | Portuguese parish rolls, colonial administrative censuses 1860-1970 |
| **15. Burma (Myanmar) after Independence** | 1948-2026 | 478 | 700.767 | 17,8M to 54,5M | Myanmar censuses 1953, 1973, 1983, 2014 and township estimates |
| **16. Thailand after 1945** | 1945-2026 | 4.183 | 547.158 | 17,1M to 71,6M | Thailand NSO decennial censuses 1947-2020 and DOPA 2023 registries |
| **17. Indochina and Vietnam Wars** | 1945-1975 | 10.597 | 765.511 | 28,2M to 57,5M | DRV/RVN wartime tallies, Cambodia 1962 census, refugee estimates |
| **18. Vietnam, Laos and Cambodia after 1975** | 1975-2026 | 10.635 | 765.511 | 57,5M to 126,25M | Vietnam GSO 1979-2019, Cambodia NIS 1998-2019, Laos LSB 1985-2024 |
| **19. Indonesia after Independence (Excl. Papua)** | 1949-2026 | 5.754 | 1.515.318 | 76,8M to 278,5M | BPS Indonesian censuses 1961-2020 and regency-city vital tables |
| **20. Malaysia, Singapore and Brunei after Indep.** | 1957-2026 | 882 | 353.101 | 8,93M to 40,7M | DOSM Malaysia 1970-2020, SingStat 1957-2025, DEPS Brunei 1960-2021 |
| **21. The Philippines after Independence** | 1946-2026 | 4.014 | 300.894 | 18,43M to 114,8M | PSA Philippine full-LGU censuses 1948-2020 (1.642 municipalities) |
| **22. East Timor (Timor-Leste) Post-1975** | 1975-2026 | 780 | 16.917 | 660k to 1,41M | Indonesian Timor Timur 1980-1990, Timor-Leste INETL 2004-2022 |

Architecture of the 22 constituent research modules of MANDALA,
detailing chronological spans, enumerated settlement counts, territorial
areas, headline population ranges and primary archival foundations.

## Archaeological Substrata and Non-Stationary Matérn Kriging

Standard global radiocarbon repositories contain sparse coverage across
humid tropical South-East Asia: baseline global radiocarbon compilations
retain only 8 deduplicated site entries within the 4,12M km² MANDALA
mask. Relying on such an incomplete sample, or on crowdsourced web
directories, distorts historical settlement geography. MANDALA therefore
constructs a regional scholarly archaeological and palaeogenomic
substratum fusing 14 authoritative national and academic registers (with
zero OpenStreetMap and zero Wikidata reliance in archaeological site
weighting): Thailand Fine Arts Department GIS (FADGIS) monuments at
1:50.000 scale (17.059 records), MIS monuments (8.413) and ancient
cities (249, totalling 25.721 official records, survey-intensity
harmonised against neighbouring polities), Yunnan and Guangxi northern
frontier buffers (6.066 records), the Harvard Dataverse Archaeological
Atlas of Published Excavations (2.843 peer-reviewed excavation sites),
C14bazAAR (1.394) and p3k14c (1.380) prehistoric radiocarbon archives
(2.774 records combined), Assam and Bengal western frontier buffers
(1.508 records), the Indonesian Ministry of Education and Culture
(*Cagar Budaya*) national heritage GIS (321 pre-1865 classical *candi*,
kraton and fortification sites), an expanded regional scholarly
catalogue covering 313 major complexes across all 11 states including
Timor-Leste, Allen Ancient DNA Resource v66 samples (175 records),
NUSARC and Dutch Colonial *Oudheidkundige Dienst* inventories of Java
(118 records), the Myanmar Department of Archaeology Bagan Monument
Inventory (50 primary complexes) and Pleiades ancient emporia (34
records)
[\[13\]](#ref-Mudar1999Many)[\[43\]](#ref-McColl2018Prehistori)[\[44\]](#ref-Higham2009Chronologi)[\[45\]](#ref-Pryce2024Late)[\[46\]](#ref-Pryce2025Southeast)[\[47\]](#ref-Stargardt2015Urban)[\[48\]](#ref-Hudson2014Myanmar)[\[49\]](#ref-Carter2021Evolution)[\[50\]](#ref-Landauer2025Beyond)[\[51\]](#ref-Halim2025Revisiting)[\[52\]](#ref-Akbar2014Cultural).

Across these 14 registers, 39.923 raw observations map into 20.372
domestic and 1.846 frontier catchment-assigned records (22.218 assigned
observations in all, yielding 28.600 domestic site-count equivalents and
9.189 epoch-level site points) across 1.517 HydroBASINS Asia and
Australasia catchments: 1.305 domestic catchments (1.220 active at
93,49% basin coverage, median geodesic Voronoi radius 30,84 km,
90th-percentile radius 38,55 km) plus 212 external frontier buffer
catchments within a 300 km conditioning halo
[\[12\]](#ref-Higham2014)[\[15\]](#ref-Bellwood2017)[\[53\]](#ref-Maxwell1999Holocene).
Observations are stratified into 10 chronological horizons spanning Late
Palaeolithic Hoabinhian-Toalean (01), Neolithic wet-rice and
Austronesian dispersal (02), Bronze Age Dong Son-Ban Chiang (03), Iron
Age Sa Huynh-Early Pyu (04), Funan-Pyu-Dvaravati-Champa (05),
Chenla-Srivijaya-Sailendra-Mataram (06), classical Angkor-Pagan-Dai
Viet-Kediri (07), Majapahit-Sukhothai-Early Ayutthaya (08), Age of
Commerce sultanates, Toungoo, Le-Nguyen and Iberian ports (09) and late
pre-colonial to colonial transition (10).

To project catchment counts onto continuous 5-arcminute habitation
surfaces without modern administrative border artefacts, MANDALA
calibrates a non-stationary Matérn ($\nu = 3/2$) kriging model over
dimensionless geodesic Voronoi catchment lags
[\[12\]](#ref-Higham2014)[\[15\]](#ref-Bellwood2017). Raw site counts
per catchment are area-normalised, Thailand FADGIS survey intensity is
harmonised via regional quantile calibration so national inventory
density creates no border steps against Myanmar, Laos or Cambodia, and
observations are Freeman-Tukey variance-stabilised and regularised
through local Empirical Bayes shrinkage. Weighted least-squares
log-linear residual regression couples kriged archaeological fields with
five biophysical covariates: river network proximity, coastal maritime
access, elevation, terrain slope and natural biome carrying capacity,
followed by two pycnophylactic smoothing passes (7-pixel radius) and
border decliffing (5,5-pixel Gaussian kernel across a 12-pixel
transition zone). Across the 83.144 valid cells of the conditioning
domain (including the 52.604 domestic terrestrial cells), all 10
chronological horizons retain active covariate regression
($\tau_1 = 1,35$, $\tau_2 = 2,9025$, raw $\tau_1 = 1,6455$, composite
sill weights $c_1 = 0,80$ and $c_2 = 0,20$, nugget-to-sill ratio 0,04,
with active cells rising from 49.949 to 54.433 across horizons).

<img src="figures/fig2_mandala_kriging_diagnostics.png" width="100%" style="display: block; margin: auto;" />

## Full-Row Census Ingestion, Historical Toponymy and Dasymetry

Where historical censuses exist, selective truncation to the largest 50
or 100 cities introduces artificial rural inflation across secondary
towns and provincial capitals. MANDALA enforces full-row enumeration
across all 11 states, integrating exhaustive GeoNames populated-place
tables, Humanitarian Data Exchange subnational census registries (928
Thai *amphoe*, 514 Indonesian *kabupaten* and *kota* excluding Papua and
Papua Barat, 148 Lao districts, 1.642 Philippine municipalities and
cities, Myanmar townships and Timor-Leste *sucos*) and 55.677
multi-decade municipal census rows scrubbed of ecclesiastical dioceses,
sovereign-state aggregates, island totals and Admin-1 provinces
[\[21\]](#ref-Gealogo2012Counting)[\[27\]](#ref-Caldwell1967Borneo)[\[28\]](#ref-Jones1964Population)[\[31\]](#ref-Fry2013Appendix)[\[40\]](#ref-Millegan1942Census)[\[54\]](#ref-Huguet2000Results)[\[55\]](#ref-Spoorenberg2015Provisiona).
Across all 22 chapters, raw settlement gazetteers contain 138.194
records, of which 64.593 active Stage-D settlement-epoch entries appear
in Table 1 (excluding 3.920 filtered non-settlement or duplicate rows)
and 35.500 deduplicated modern enumerated settlements define the
contemporary urban hierarchy (Figure 4A), cross-checked against
four-wave asymptotic saturation ledgers with zero missing sub-masks.

To preserve chronological toponymic integrity, 2.939 documented
historical settlement anchors (occupying 4.356 documented site pixels)
and 900 leading pre-colonial, colonial and modern cities underwent
structured name-transition curation, recording shifts such as Sunda
Kelapa-Jayakarta-Batavia-Jakarta, Thang Long-Dong Kinh-Hanoi, Prey
Nokor-Gia Dinh-Saigon-Ho Chi Minh City, Dagon-Rangoon-Yangon,
Temasek-Singapura-Singapore, Jesselton-Kota Kinabalu, Ujung
Pandang-Makassar, Buitenzorg-Bogor, Kutaraja-Banda Aceh,
Moulmein-Mawlamyine, Tourane-Da Nang, Brunei Town-Bandar Seri Begawan
and Dilly-Dili, combined with script-pure alternate names across 29.625
MANDALA toponymy records
[\[25\]](#ref-Ormeling2024Residency)[\[56\]](#ref-Wiryomartono2020Batavia)[\[57\]](#ref-Widodo2018Morphology)[\[58\]](#ref-Raben2008Cities).
During dasymetric allocation at each historical year, catalogued urban
settlements are placed directly on their host 5-arcminute cells and
subtracted from regional totals before distributing the rural population
envelope proportionally to the calibrated kriging surface.

# Testing and Validation

## Geostatistical Diagnostics and Border Continuity

Table 2 summarises catchment activation, horizon-level site counts,
active conditioning cells, raw and calibrated Matérn scale parameters,
effective short-range correlation distances and residual variogram $R^2$
values across all 10 archaeological horizons.

| Archaeological Horizon | Chronology | Active Domestic | Sites | Active Cells | Raw $\tau_1$ | Range (km) | Variogram $R^2$ |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **01. Palaeolithic Hoabinhian-Toalean** | 13000BC-4000BC | 541/1.305 | 623 | 50.857 | 1,64 | 50,73 | 0,9991 |
| **02. Neolithic Austronesian Dispersal** | 4000BC-1500BC | 789/1.305 | 506 | 49.949 | 1,64 | 50,66 | 0,9989 |
| **03. Bronze Age Dong Son-Ban Chiang** | 1500BC-500BC | 825/1.305 | 770 | 51.162 | 1,7 | 52,35 | 0,999 |
| **04. Iron Age Sa Huynh-Early Pyu** | 500BC-100AD | 781/1.305 | 898 | 51.626 | 1,63 | 50,37 | 0,999 |
| **05. Funan-Pyu-Dvaravati-Champa** | 100AD-650AD | 772/1.305 | 853 | 52.128 | 1,61 | 49,51 | 0,9991 |
| **06. Chenla-Srivijaya-Sailendra-Mataram** | 650AD-950AD | 859/1.305 | 1.119 | 52.821 | 1,55 | 47,93 | 0,999 |
| **07. Angkor-Pagan-Dai Viet-Kediri** | 950AD-1300AD | 864/1.305 | 1.335 | 52.897 | 1,63 | 50,34 | 0,9991 |
| **08. Majapahit-Sukhothai-Early Ayutthaya** | 1300AD-1500AD | 807/1.305 | 853 | 53.753 | 1,62 | 49,91 | 0,9993 |
| **09. Sultanates-Toungoo-Le-Nguyen-Iberian** | 1500AD-1680AD | 1.148/1.305 | 960 | 53.831 | 2,11 | 65,11 | 0,9992 |
| **10. Late Pre-Colonial-Colonial Transition** | 1680AD-1860AD | 1.151/1.305 | 1.272 | 54.433 | 2,05 | 63,09 | 0,9992 |

Catchment activation, horizon site counts, active cells, raw Matérn
scale parameters, effective short-range correlation distances and
residual variogram fits across the ten MANDALA kriging horizons
(calibrated $\tau_1 = 1,35$, $\tau_2 = 2,9025$, active WLS covariates
across all ten horizons).

Three diagnostic tests confirm the spatial fidelity of the MANDALA
rasters. First, residual variogram fits across all 10 horizons achieve
$R^2$ between 0,9989 and 0,9993 with a uniform nugget-to-sill ratio of
0,04 and effective short-range correlation lengths between 47,93 km and
65,11 km, closely matching the 30,84 km median HydroBASINS Voronoi
radius. Second, weighted least-squares covariate coefficients remain
physically coherent across time: natural habitability
($\beta_0 = 0,2928$ in the Palaeolithic, 0,1566 in the Neolithic),
fluvial corridor proximity ($\beta_3$ tapering from 0,1163 in horizon 01
to 0,0249 in horizon 05) and coastal maritime access ($\beta_4$
sustained from 0,1101 in horizon 01 through 0,0575 in classical
Angkor-Pagan-Kediri and 0,0225 in the Age of Commerce) anchor early
settlement along river valleys and straits prior to modern census
saturation. Third, visual raster audits across mid-period and early
modern benchmarks (including horizons 06 and 09 alongside 1000AD and
1600AD population surfaces) confirm continuous fluvial and coastal
structure along the Irrawaddy, Chao Phraya, Mekong, Red River, Sumatran
estuaries, Java *Pasisir* and Luzon-Visayas, free of isotropic Voronoi
blobs, interior Borneo pinholes or artificial modern border cliffs.

## Comparative Baselines: MANDALA, McEvedy and Jones and HYDE 3.2

Table 3 and Figure 3 compare MANDALA macro-regional totals (excluding
West New Guinea) against the classic historical compilations of McEvedy
and Jones (1978), Reid (1988), Maddison (2001) and HYDE 3.2
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-McEvedyJones1978)[\[3\]](#ref-Maddison2001)[\[4\]](#ref-Reid1988).

| Benchmark   | MANDALA | McEvedy and Jones (1978) | HYDE 3.2 Baseline | Mean Density |
|:------------|:--------|:-------------------------|:------------------|:-------------|
| **10000BC** | 420k    | 300k                     | 340k              | 0,1/km²      |
| **6000BC**  | 950k    | 700k                     | 820k              | 0,23/km²     |
| **4000BC**  | 1,75M   | 1,4M                     | 1,55M             | 0,43/km²     |
| **2000BC**  | 4,2M    | 3M                       | 3,5M              | 1,02/km²     |
| **500BC**   | 8,5M    | 6M                       | 7,2M              | 2,06/km²     |
| **1AD**     | 10,6M   | 7,5M                     | 9,1M              | 2,58/km²     |
| **500AD**   | 13,8M   | 10M                      | 12,1M             | 3,35/km²     |
| **1000AD**  | 19,2M   | 13,5M                    | 16,8M             | 4,66/km²     |
| **1350AD**  | 24,8M   | 18M                      | 21,5M             | 6,02/km²     |
| **1500AD**  | 26,5M   | 20,5M                    | 23,8M             | 6,44/km²     |
| **1600AD**  | 29,5M   | 23M                      | 26,4M             | 7,17/km²     |
| **1750AD**  | 36,2M   | 30M                      | 33,5M             | 8,79/km²     |
| **1850AD**  | 48,5M   | 41M                      | 44,2M             | 11,78/km²    |

Pre-modern macro-regional population totals across South-East Asia
excluding West New Guinea in MANDALA, McEvedy and Jones (1978) and HYDE
3.2, 10000BC to 1850AD.

<img src="figures/fig3_mandala_long_run_trajectories.png" width="100%" style="display: block; margin: auto;" />

MANDALA tracks the long-run upward curve of earlier syntheses while
raising pre-modern estimates by 18% to 35% relative to McEvedy and Jones
across three critically revised epochs. During the Bronze and Iron Ages
(2000BC-1AD), excavations in the Red River Delta (Dong Son), the Khorat
Plateau (Ban Chiang and Ban Non Wat), coastal central Vietnam (Sa Huynh)
and the Irrawaddy Dry Zone (Early Pyu walled centres at Beikthano and
Halin) document substantially denser wet-rice and metallurgical
communities than mid-twentieth-century syntheses allowed
[\[8\]](#ref-Stargardt2016Iron)[\[12\]](#ref-Higham2014)[\[59\]](#ref-Higham2011Bronze)[\[60\]](#ref-Higham2015Debating)[\[61\]](#ref-Ciarla2022Origins).
During the classical charter-state climax (950-1300AD), airborne LiDAR
mapping of Greater Angkor’s 1.000 km² agro-urban landscape, alongside
revised assessments of Pagan, Ly-Tran Dai Viet and Kediri-Singhasari
Java, lifts the 1000AD regional total to 19,20M against 13,50M in
McEvedy and Jones
[\[5\]](#ref-Lieberman2003)[\[11\]](#ref-Fletcher2008Archaeolog)[\[62\]](#ref-Carter2018Urbanism)[\[63\]](#ref-Klassen2021Metropolis).
During the seventeenth-century Age of Commerce (1600AD), MANDALA’s
29,50M total incorporates newly reconstructed upland and outer-island
baselines alongside Java’s volcanic heartland, Dai Viet’s southward
frontier and Toungoo Burma, reconciling Reid’s 22M coastal-centred
figure with nineteenth-century census back-projections
[\[4\]](#ref-Reid1988)[\[6\]](#ref-Boomgaard2007)[\[17\]](#ref-henley2005Population).

# Results

## Prehistoric Dispersals and Early Agriculture (10000BC-500BC)

At the terminal Pleistocene (10000BC), post-glacial sea-level rise was
flooding the Sunda Shelf, transforming a vast continental lowland into
the Malay Peninsula, Sumatra, Java, Borneo and the South China Sea
[\[15\]](#ref-Bellwood2017)[\[64\]](#ref-Demeter2020Dispersal). Across
the 4,12M km² domain, mobile Hoabinhian foragers on the mainland and
Toalean, Tabon and Niah cave populations in the islands totalled roughly
420k inhabitants (0,10 persons/km²)
[\[65\]](#ref-Gorman1971Hoabinhian)[\[66\]](#ref-Curnoe2016Deep)[\[67\]](#ref-Brumm2021Skeletal)[\[68\]](#ref-Stimpson2025Year)[\[69\]](#ref-Matsumura2008Terminal)[\[70\]](#ref-Perston2021Standardis).
Stabilising mid-Holocene shorelines after 6000BC concentrated estuarine
shell-midden communities along the Straits of Malacca, northern Vietnam
and eastern Sumatra, raising regional numbers to 950k in 6000BC and
1,75M by 4000BC
[\[71\]](#ref-Piper2008Late)[\[72\]](#ref-Rabett2023Prehistori)[\[73\]](#ref-Utting2022Geochemica).

Between 3000BC and 1500BC, two distinct agricultural expansions reshaped
the demographic map
[\[12\]](#ref-Higham2014)[\[15\]](#ref-Bellwood2017)[\[43\]](#ref-McColl2018Prehistori).
On the mainland, Austroasiatic-speaking rice cultivators moved southward
down the Mekong, Chao Phraya, Red and Salween valleys, founding
sedentary moated settlements such as Ban Non Wat and Khok Phanom Di
[\[44\]](#ref-Higham2009Chronologi)[\[74\]](#ref-Tayles2000Agricultur)[\[75\]](#ref-Clark2014Health)[\[76\]](#ref-Matsumura2017Holocene).
Across the archipelago, Austronesian-speaking seafarers expanding from
Taiwan through northern Luzon into the Visayas, Sulawesi, Borneo, Java,
Sumatra and Timor introduced domestic pigs, dogs, millet, taro and
red-slipped pottery
[\[77\]](#ref-Bulbeck2008Integrated)[\[78\]](#ref-Bulbeck2021Late)[\[79\]](#ref-Lipson2014Reconstruc)[\[80\]](#ref-Matsumura2018Cranio)[\[81\]](#ref-Wang2026Multiple)[\[82\]](#ref-M2021Multiple)[\[83\]](#ref-Aghakhanian2022Sequence)[\[84\]](#ref-Carro2022Talking)[\[85\]](#ref-Piper2017Perspectiv)[\[86\]](#ref-Pietrusewsky2006Multivaria).
By 2000BC, regional population reached 4,20M (1,02 persons/km²).
Subsequent adoption of bronze metallurgy at Ban Chiang, Dong Son and
Letpanchaypaw and early iron tools lifted totals to 8,50M by 500BC (2,06
persons/km²), with early clustering visible in the Red River Delta
(1,05M), the Irrawaddy basin (850k), the Mekong-Tonle Sap corridor
(1,10M) and volcanic Java-Sumatra (2,60M)
[\[59\]](#ref-Higham2011Bronze)[\[61\]](#ref-Ciarla2022Origins)[\[87\]](#ref-White2013Light)[\[88\]](#ref-Goloubew1929Bronze)[\[89\]](#ref-Khaing2022Neolithic).

## Classical Charter States and Maritime Empires (500BC-1500AD)

Between 500BC and 1500AD, classical charter states and maritime empires
raised regional population from 8,50M in 500BC to 10,60M at 1AD, 19,20M
in 1000AD and 26,50M by 1500AD
[\[5\]](#ref-Lieberman2003)[\[12\]](#ref-Higham2014). Across the
mainland, four major agrarian trajectories converged. In Burma, walled
Pyu cities at Beikthano, Halin and Sri Ksetra pioneered brick
fortification and canal irrigation in the Irrawaddy Dry Zone before the
Pagan Empire (849-1287AD) consolidated the Kyaukse rice granary and the
Mon delta ports of Thaton and Bago, while Mrauk-U later anchored coastal
Arakan
[\[8\]](#ref-Stargardt2016Iron)[\[9\]](#ref-Miksic2001Early)[\[47\]](#ref-Stargardt2015Urban)[\[90\]](#ref-Hudson2008Restoratio)[\[91\]](#ref-Hudson2024Funerary)[\[92\]](#ref-Iannone2020Entangleme)[\[93\]](#ref-Macrae2022Ancient)[\[94\]](#ref-AungThwin2002Lower)[\[95\]](#ref-Charney1998Rise)[\[96\]](#ref-Gutman2023Archaeolog)[\[97\]](#ref-Frasch2024Urns).
Burmese population expanded from 850k in 500BC to 2,60M at Pagan’s
thirteenth-century peak and 4,40M by the fall of Toungoo in 1752AD.

In the Mekong and Tonle Sap basins, maritime Funan centred on Oc Eo and
Angkor Borei linked Indian Ocean and South China Sea commerce before
inland Chenla and the Angkorian Khmer Empire (802-1431AD) built
monumental hydraulic *baray* reservoirs around Yasodharapura
[\[49\]](#ref-Carter2021Evolution)[\[98\]](#ref-Stark2001Mainland)[\[99\]](#ref-Stark2007Preangkorian)[\[100\]](#ref-Hall1982Indianization)[\[101\]](#ref-Bourdonneau2007Habiliter)[\[102\]](#ref-Bui2023Memory)[\[103\]](#ref-Pietrusewsky2007Bioarchaeo)[\[104\]](#ref-Penny2014Environmen).
At its twelfth-century climax, the Khmer-Champa sphere exceeded 2,8M
inhabitants, with Greater Angkor sustaining an extended agro-urban
complex of 400k to 750k residents before fourteenth-century hydrological
instability and Siamese warfare shifted Cambodian population southward
toward Longvek and Phnom Penh, leaving 1,15M by 1862AD
[\[63\]](#ref-Klassen2021Metropolis)[\[105\]](#ref-Klassen2020Down)[\[106\]](#ref-Hall2018Evaluating)[\[107\]](#ref-Polkinghorne2019Consumptio)[\[108\]](#ref-Lowman2023Angkor).

In northern and central Vietnam, a millennium of Han through Tang
imperial rule (111BC-938AD) entrenched wet-rice dykes and fiscal
household registration in the Red River Delta
[\[10\]](#ref-Hung2024Long)[\[109\]](#ref-Maren2005Barrier)[\[110\]](#ref-Nguyen2022Indian).
Following independence under Ngo Quyen and the Ly, Tran and Le
dynasties, Dai Viet’s population expanded from 1,05M in 500BC to 4,2M in
1400AD and 10,40M by 1862AD as *Nam Tien* southward colonisation
absorbed Champa and opened the Mekong Delta
[\[111\]](#ref-TzeKen1997Relations). Meanwhile, Tai-speaking migrants
coalesced into irrigated upland *mueang* across Lan Na, Sukhothai and
Lan Xang (Luang Prabang and Vientiane) before Ayutthaya (founded 1351AD)
harnessed the lower Chao Phraya floodplain as a rice-exporting riverine
capital of 150k to 250k inhabitants prior to 1767, lifting Thai-Lao
population from 950k in 500BC to 5,10M by 1769AD
[\[13\]](#ref-Mudar1999Many)[\[14\]](#ref-Reid2018Chris)[\[112\]](#ref-Moore1988Moated)[\[113\]](#ref-Glover2011Dvaravati)[\[114\]](#ref-OReilly2014Increasing)[\[115\]](#ref-Scott2015Rainfall)[\[116\]](#ref-Murphy2015Many)[\[117\]](#ref-Patnukao2024Tracing)[\[118\]](#ref-Patnukao2024Revisiting)[\[119\]](#ref-Lockhart2016Xang).

Across Maritime South-East Asia, dual thalassocratic and agrarian cores
drove parallel expansion
[\[6\]](#ref-Boomgaard2007)[\[16\]](#ref-Ricklefs2008). Srivijaya
(seventh to eleventh centuries) and Kedah’s Sungai Batu corridor
commanded Malacca Strait shipping from Palembang and Jambi across
sparsely settled Sumatran river basins
[\[19\]](#ref-Miksic1980Classical)[\[51\]](#ref-Halim2025Revisiting)[\[120\]](#ref-Hudaidah2026Temple)[\[121\]](#ref-Yasin2026Developmen),
whereas Sailendra and Mataram in Central Java, followed by Kediri,
Singhasari and Majapahit (1293-c. 1500AD) in East Java’s Brantas valley,
sustained dense wet-rice (*sawah*) cultivation around Borobudur,
Prambanan and the capital at Trowulan
[\[18\]](#ref-Gomperts2012Mapping)[\[52\]](#ref-Akbar2014Cultural)[\[122\]](#ref-Eriawati2023Grogol).
Maritime Hindu-Buddhist territories rose from 2,60M in 500BC to 10,40M
by 1500AD, with Java alone accounting for roughly half of the
archipelagic total.

## Sultanates, Maritime Trade and Colonial Consolidation (1500-1949AD)

Between 1500 and 1850AD, maritime Islamisation, Chinese commercial
diaspora growth and European chartered-company intervention reshaped the
archipelago and mainland
[\[4\]](#ref-Reid1988)[\[16\]](#ref-Ricklefs2008)[\[20\]](#ref-Owen2005).
Cosmopolitan port-sultanates at Malacca (captured by Portugal in 1511),
Aceh, Banten, Demak, Makassar (Gowa-Tallo), Brunei, Ternate, Tidore,
Sulu and Maguindanao thrived alongside agrarian Islamic Mataram in
Central Java, raising the pre-colonial sultanate and Philippine sphere
from 7,50M in 1200AD to 15,80M by 1786AD
[\[58\]](#ref-Raben2008Cities)[\[123\]](#ref-DeJosselinDe1960Malacca)[\[124\]](#ref-Borschberg2016Melaka)[\[125\]](#ref-Morris1974Brunei)[\[126\]](#ref-Knaap2006About).

Nineteenth-century colonial consolidation, smallpox vaccination,
infrastructural integration and export-crop frontiers triggered the
first sustained modern demographic acceleration across South-East Asia.
Under the Dutch East India Company (1602-1799) and Netherlands East
Indies state (1800-1949), Java’s Cultivation System (*Cultuurstelsel*)
and outer-island rubber, tin and tobacco estates drove Indonesian
population (excluding Papua) from 9,40M in 1602 to 23,5M in 1850, 38,5M
in 1900, 60,4M in the 1930 *Volkstelling* and 76,80M at the 1949
transfer of sovereignty
[\[23\]](#ref-Peper1970Population)[\[24\]](#ref-Gooszen1999Disease)[\[25\]](#ref-Ormeling2024Residency)[\[56\]](#ref-Wiryomartono2020Batavia)[\[127\]](#ref-ALEXANDER2010Women)[\[128\]](#ref-Santow1990Children)[\[129\]](#ref-Henley2006High)[\[130\]](#ref-Zanden2010Colonial)[\[131\]](#ref-Zwart2023Sweet)[\[132\]](#ref-Niel1972Measurement)[\[133\]](#ref-Bayly1987Creating).
In the Philippines, Spanish *reducción* resettlement concentrated
lowland *barangays* around Manila, Cebu, Iloilo and Vigan, lifting
population from 1,15M in 1565 to 3,8M in 1850, 7,64M in the 1903
American census, 16,00M in 1939 and 18,43M at independence in 1946
[\[21\]](#ref-Gealogo2012Counting)[\[22\]](#ref-Aguilar2023Termination)[\[40\]](#ref-Millegan1942Census)[\[134\]](#ref-Bjork1998Link)[\[135\]](#ref-Lee2014Appearance)[\[136\]](#ref-Morley2023Interlacin).

Across British territories, frontier reclamation of the Irrawaddy Delta
into the world’s leading rice-exporting zone raised Burma from 4,40M in
1752 to 17,80M by 1948
[\[26\]](#ref-Skidmore2008Disease)[\[137\]](#ref-MIZUNO2000Land)[\[138\]](#ref-Brown2005Blindness)[\[139\]](#ref-Maw2024Geographie)[\[140\]](#ref-Zaw2024Precolonial),
while tin mining, rubber estates and entrepot commerce at Singapore
(founded 1819), Penang (1786), Kuala Lumpur (1857) and Kuching drew
large-scale Chinese and Indian immigration, multiplying British Malaya,
Singapore, North Borneo, Sarawak and Brunei more than twenty-fold from
480k in 1786 to 10,68M by 1963
[\[27\]](#ref-Caldwell1967Borneo)[\[28\]](#ref-Jones1964Population)[\[141\]](#ref-Lee1989Female)[\[142\]](#ref-Wong2025Governing)[\[143\]](#ref-Huff1992Sharecroppers).
On the mainland, French canal reclamation across Cochinchina lifted
French Indo-China from 12,10M in 1862 to 32,40M by 1954
[\[29\]](#ref-Testa2002Workers)[\[30\]](#ref-Hup2024Labor)[\[144\]](#ref-Mahanty2022Rubber)[\[145\]](#ref-Hon2026French),
while independent Rattanakosin Siam expanded from 4,15M in 1769 to
17,10M by 1945 [\[31\]](#ref-Fry2013Appendix). Isolated in eastern
Wallacea, Portuguese Timor experienced slower agrarian growth from 160k
in 1515 to 660k in 1975 prior to decolonisation
[\[32\]](#ref-Roque2016Unruly)[\[33\]](#ref-PereiradosSa2026History)[\[146\]](#ref-Villiers1994Vanishing)[\[147\]](#ref-Kammen2025Colonial).

## Post-Independence Mortality Transition, War and Urbanisation (1945-2026AD)

Following 1945, public health campaigns, malaria control, antibiotics
and Green Revolution double-cropped rice varieties halved infant
mortality across South-East Asia before fertility declined after 1975
[\[7\]](#ref-Kaur2015Demography)[\[20\]](#ref-Owen2005). Combined
MANDALA population nearly quadrupled from 174,6M in 1950 to 353,1M in
1980, 511,1M in 2000 and 687,9M by 2025AD (reaching 698,5M under
outer-year 2026AD extrapolation in Figure 3B; Table 4). Yet this
aggregate expansion concealed stark national divergences.

| Sovereign Territory | 1950 | 1980 | 2000 | 2025 | Area (km²) | 2025 Density |
|:---|:---|:---|:---|:---|:---|:---|
| **Indonesia (Excl. W. New Guinea)** | 78,2M | 146,3M | 204,1M | 278,5M | 1.515.318 | 183,8/km² |
| **Philippines** | 19,9M | 48,1M | 76,5M | 114,8M | 300.894 | 381,5/km² |
| **Vietnam** | 25M | 53,7M | 77,6M | 101,1M | 318.161 | 317,8/km² |
| **Thailand** | 19,6M | 44,8M | 60,9M | 71,6M | 547.158 | 130,9/km² |
| **Myanmar** | 18,3M | 33,4M | 46,1M | 54,5M | 700.767 | 77,8/km² |
| **Malaysia** | 6,1M | 13,8M | 23,3M | 34,2M | 330.345 | 103,5/km² |
| **Cambodia** | 4,3M | 6,6M | 12,1M | 17,4M | 181.035 | 96,1/km² |
| **Laos** | 1,7M | 3,2M | 5,3M | 7,8M | 236.800 | 32,9/km² |
| **Singapore** | 1M | 2,4M | 4M | 6,1M | 734 | 8.310,6/km² |
| **East Timor (Timor-Leste)** | 430k | 560k | 870k | 1,41M | 16.917 | 83,3/km² |
| **Brunei** | 48k | 193k | 333k | 460k | 5.765 | 79,8/km² |
| **MANDALA Total (11 States)** | 174,6M | 353,1M | 511,1M | 687,9M | 4.116.183 | 167,1/km² |

Post-independence sovereign population trajectories, land areas and
contemporary densities across all eleven MANDALA states excluding
Indonesian West New Guinea, 1950 to 2025AD.

During the Indochina and Vietnam Wars (1945-1975), aerial bombardment,
strategic hamlet relocations and combat inflicted over 3M fatalities
across Vietnam, Laos and Cambodia while driving forced refugee flight
into Saigon, Phnom Penh and Vientiane
[\[34\]](#ref-Thayer1975Systems)[\[35\]](#ref-Merli2000Socioeconomic)[\[148\]](#ref-Hd1996Population)[\[149\]](#ref-Merli1998Mortality)[\[150\]](#ref-Thrift1985Cities)[\[151\]](#ref-Pholsena2012Transformative).
Immediately thereafter, Democratic Kampuchea (1975-1979) forcibly
evacuated Phnom Penh and provincial towns, reducing Cambodian population
sharply before post-1979 demographic recovery lifted Vietnam, Cambodia
and Laos to a combined 126,25M by 2025
[\[36\]](#ref-Heuveline2007Phoenix)[\[37\]](#ref-deWalque2006Sociodemog)[\[54\]](#ref-Huguet2000Results)[\[152\]](#ref-Walque2005Selective)[\[153\]](#ref-Scornet2001Example)[\[154\]](#ref-Phan2014Internal).
East Timor experienced a comparable contraction between 1975 and 1980
(falling from 660k to 560k) under occupation and displacement before
rebounding to 1,41M by 2025
[\[38\]](#ref-Robinson2018People)[\[39\]](#ref-Duek2025Introduction)[\[155\]](#ref-Schulze2024East)[\[156\]](#ref-Damaledo2018Divided)[\[157\]](#ref-McWilliam2015Rural)[\[158\]](#ref-Saikia2011Investigation).

Meanwhile, Singapore, Thailand and Malaysia completed rapid transitions
to lower or sub-replacement fertility alongside internal rural-to-urban
migration
[\[42\]](#ref-Fawcett1980Singapore)[\[159\]](#ref-Cheung1989Beyond)[\[160\]](#ref-SweeHock1967Fertility)[\[161\]](#ref-SweeHock1989Muslim)[\[162\]](#ref-DaVanzo1982Anatomy)[\[163\]](#ref-Goldstein1973Interrelations)[\[164\]](#ref-Goldstein1978Migration)[\[165\]](#ref-Guest1998Assessing)[\[166\]](#ref-Kiettikunwong2022Preparing),
whereas Indonesia less West New Guinea (278,5M, with Java exceeding
1.100 persons/km² despite outer-island transmigration)
[\[41\]](#ref-Hull1998Politics)[\[167\]](#ref-McNicoll1968Internal)[\[168\]](#ref-McNicoll1969Migration)[\[169\]](#ref-Arndt1990Indonesia)[\[170\]](#ref-Wijst1985Transmigration)[\[171\]](#ref-A2022Second)[\[172\]](#ref-Wilonoyudho2017Urbanizati)[\[173\]](#ref-Setiadi2022Spatial)[\[174\]](#ref-Zoysa2021Wickedness),
the Philippines (114,8M, 381,5 persons/km²)
[\[175\]](#ref-Abueva1961Philippine)[\[176\]](#ref-Hackenberg2019Recent)[\[177\]](#ref-Hiday1978Migration)[\[178\]](#ref-Jensen2004Does)[\[179\]](#ref-Tigno2006Migration)[\[180\]](#ref-Boquet2017Spatial)[\[181\]](#ref-Malaque2007Urbanizati)
and Myanmar (54,5M)
[\[55\]](#ref-Spoorenberg2015Provisiona)[\[182\]](#ref-Myint1991Recent)[\[183\]](#ref-GrundyWarr2013Myanmar)[\[184\]](#ref-Wai2024Maternal)
sustained larger absolute additions. Contemporary urbanisation follows a
steep Zipf rank-size distribution across all 35.500 deduplicated modern
settlements ($\alpha = 1,01$, $R^2 = 0,97$ above 20k inhabitants; Figure
4), led by Ho Chi Minh City (14,56M), Jakarta (11,14M municipal core
within Jabodetabek), Hanoi (8,72M), Yangon (7,00M), Singapore (6,14M),
Can Tho (3,12M), Quezon City (3,08M), Da Nang (2,82M), Bekasi (2,78M),
Garut (2,76M), Hai Phong (2,73M) and Jember (2,59M)
[\[185\]](#ref-Jones2018Some)[\[186\]](#ref-Chalermpong2018Transporta).

## Mainland Alluvial Corridors and Insular Volcanic Arcs

The long-run demographic divergence between Mainland and Maritime
South-East Asia reflects persistent agro-ecological asymmetries across
all 22 chapters [\[5\]](#ref-Lieberman2003)[\[6\]](#ref-Boomgaard2007).
On the mainland, early state formation emerged along drier interior
rain-shadow valleys where seasonal flooding could be regulated with
modest earthworks: the Kyaukse and Minbu plains of Upper Burma, the
Khorat and upper Chao Phraya basins of Thailand and the northern margin
of the Tonle Sap in Cambodia. Only the Red River Delta achieved
intensive dyked double-cropping during the first millennium AD, aided by
centuries of hydraulic embankment and sediment progradation
[\[109\]](#ref-Maren2005Barrier). By contrast, the brackish tidal deltas
of the lower Irrawaddy, lower Chao Phraya and lower Mekong remained
lightly populated reed swamps until nineteenth-century canal programmes
transformed them into commercial rice bowls.

Across the archipelago, soil fertility rather than river engineering set
demographic ceilings
[\[15\]](#ref-Bellwood2017)[\[16\]](#ref-Ricklefs2008)[\[17\]](#ref-henley2005Population).
Active Quaternary volcanoes across Central and East Java, Bali, Lombok
and southern Luzon continuously replenished alluvial basins with basic
volcanic ash (*andosols*), allowing terraced *sawah* wet-rice
agriculture to support rural densities exceeding 400 to 900
inhabitants/km² prior to modern fertilisers. Outside those volcanic
arcs, tropical rainforest soils across Borneo (Kalimantan, Sarawak,
Sabah and Brunei), eastern Sumatra, the Malay Peninsula and central
Sulawesi weathered rapidly under heavy equatorial rainfall, confining
pre-colonial settlements to narrow river-mouth entrepots such as
Palembang, Jambi, Brunei, Banjarmasin and Makassar until tin mining,
rubber estates, oil palm plantations and timber extraction reshaped
outer-island frontiers.

## Urban Primacy, Archipelagic Corridors and Historical Toponymy

Maritime connectivity and colonial port investment generated pronounced
urban primacy across South-East Asia
[\[20\]](#ref-Owen2005)[\[57\]](#ref-Widodo2018Morphology)[\[58\]](#ref-Raben2008Cities)[\[185\]](#ref-Jones2018Some).
Unlike pre-modern inland capitals (Pagan, Angkor, Sukhothai, Ayutthaya,
Trowulan and Surakarta), modern primate metropolises grew at deep-water
estuaries and straits where steamship lanes intersected rail and road
hinterlands
[\[56\]](#ref-Wiryomartono2020Batavia)[\[139\]](#ref-Maw2024Geographie)[\[150\]](#ref-Thrift1985Cities)[\[180\]](#ref-Boquet2017Spatial)[\[186\]](#ref-Chalermpong2018Transporta).
Table 5 summarises the historical toponymic lineage and contemporary
scale of twelve major South-East Asian urban corridors reconstructed in
MANDALA.

| Modern Canonical Name | Sovereign State | Pre-Colonial Toponym | Colonial or Early Modern Name | Contemporary Scale |
|:---|:---|:---|:---|:---|
| **Ho Chi Minh City** | Vietnam | Prey Nokor/Gia Dinh | Saigon | 14,56M |
| **Jakarta** | Indonesia | Sunda Kelapa/Jayakarta | Batavia | 11,14M |
| **Hanoi** | Vietnam | Dai La/Thang Long | Hanoi (Tonkin) | 8,72M |
| **Yangon** | Myanmar | Dagon/Okkalapa | Rangoon | 7M |
| **Singapore** | Singapore | Temasek/Singapura | Singapore (Straits) | 6,14M |
| **Bangkok** | Thailand | Bang Makok/Thonburi | Krung Thep/Bangkok | 8,28M (metro) |
| **Manila-Quezon City** | Philippines | Maynila/Tondo | Manila (Intramuros) | 4,99M (core) |
| **Surabaya** | Indonesia | Ujung Galuh/Curabhaya | Soerabaja | 2,87M |
| **Kuala Lumpur** | Malaysia | Klang Confluence | Kuala Lumpur (FMS) | 2,08M |
| **Phnom Penh** | Cambodia | Chaktomuk | Phnom-Penh | 1,7M |
| **Makassar** | Indonesia | Gowa-Tallo/Mangkasara | Macassar/Ujung Pandang | 1,62M |
| **Bandar Seri Begawan** | Brunei | Kampong Ayer/Poni | Brunei Town | 100k (urban) |

Historical toponymic evolution and contemporary demographic scale across
twelve major Mainland and Maritime South-East Asian urban centres.

<img src="figures/fig4_mandala_urban_hierarchy.png" width="100%" style="display: block; margin: auto;" />

# Limitations

Four structural uncertainties govern demographic reconstruction across
Mainland and Maritime South-East Asia and warrant caution when applying
MANDALA rasters. First, tropical taphonomy and uneven survey intensity
constrain archaeological recovery: acidic lateritic soils, dense
equatorial forests and rapid alluvial sedimentation along the Irrawaddy,
Chao Phraya, Mekong and Sumatran river deltas bury or dissolve organic
timber settlements
[\[8\]](#ref-Stargardt2016Iron)[\[46\]](#ref-Pryce2025Southeast). Even
with 39.923 regional and scholarly observations across 14 sources, site
density remains higher in open agricultural lowlands (Java, northern
Vietnam, central Thailand) than in interior Kalimantan, northern Laos or
the Annamite highlands.

Second, pre-colonial fiscal registers systematically under-enumerated
rural populations. Indigenous *sit-tans* in Burma, *cacah* household
rolls in Java, Vietnamese village *dinh* lists and Siamese corvee
registers omitted or under-counted women, children, monastic
communities, debt-bondsmen and upland non-state peoples, requiring
calibrated household-size multipliers (typically 4,5 to 6,5 persons per
registered household) whose uncertainty widens before 1700AD
[\[23\]](#ref-Peper1970Population)[\[24\]](#ref-Gooszen1999Disease).

Third, nineteenth- and early-twentieth-century colonial censuses
differed sharply in de facto versus de jure definitions, ethnic
categorisations and outer-island coverage, particularly in Dutch
Kalimantan and eastern Indonesia prior to 1930, highland Burma prior to
1931 and remote Mindanao prior to 1939
[\[21\]](#ref-Gealogo2012Counting)[\[40\]](#ref-Millegan1942Census).
Fourth, wartime casualties and forced internal displacements in
Indochina (1945-1979), East Timor (1975-1999) and post-2021 Myanmar
introduce wider demographic confidence bounds than in states with
continuous civil registration such as Singapore, Malaysia and Thailand
[\[35\]](#ref-Merli2000Socioeconomic)[\[36\]](#ref-Heuveline2007Phoenix)[\[39\]](#ref-Duek2025Introduction)[\[55\]](#ref-Spoorenberg2015Provisiona).

# Conclusion

MANDALA establishes an integrated, bottom-up spatial demographic history
of Mainland and Maritime South-East Asia excluding Indonesian West New
Guinea from 10000BC to 2026AD. By unifying 22 regional modules, 39.923
primary regional and scholarly archaeological observations across 14
registers and 1.517 HydroBASINS catchments (1.305 domestic catchments,
1.220 active), 138.194 chapter settlement records (64.593 active Stage-D
settlement-epoch entries and 35.500 deduplicated modern settlements) and
29.625 curated historical toponyms, the reconstruction resolves the
long-run tension between mainland alluvial charter states, maritime
volcanic agricultural cores and modern deltaic megacities. Across twelve
millennia, regional population expanded from 420k terminal Pleistocene
foragers in 10000BC to 687,9M inhabitants across eleven sovereign states
in 2025AD, providing a reproducible spatial benchmark for historical
demography, land-use modelling and cartography across South-East Asia.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“Anthropogenic Land Use Estimates for the Holocene – HYDE 3.2.” *Earth
System Science Data*, vol. 9, no. 2, 2017, pp. 927-53,
<https://doi.org/10.5194/essd-9-927-2017>.</span>

</div>

<div id="ref-McEvedyJones1978" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">McEvedy, Colin, and Richard Jones.
*<span class="nocase">Atlas of World Population History</span>*. Penguin
Books, 1978,
<https://archive.org/details/atlasofworldpopu00mcev>.</span>

</div>

<div id="ref-Maddison2001" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">Maddison, Angus. *The World
Economy: A Millennial Perspective*. OECD Publishing, 2001.</span>

</div>

<div id="ref-Reid1988" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">Reid, Anthony. *Southeast Asia in
the Age of Commerce, 1450–1680. Volume One: The Lands Below the Winds*.
Yale University Press, 1988.</span>

</div>

<div id="ref-Lieberman2003" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">Lieberman, Victor. *Strange
Parallels: Southeast Asia in Global Context, c. 800–1830. Volume 1:
Integration on the Mainland*. Cambridge University Press, 2003.</span>

</div>

<div id="ref-Boomgaard2007" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Boomgaard, Peter. *Southeast Asia:
An Environmental History*. ABC-CLIO, 2007.</span>

</div>

<div id="ref-Kaur2015Demography" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Kaur, Amarjit.
“<span class="nocase">Demography of Race and Ethnicity in Southeast
Asia</span>.” *International Handbooks of Population*, 2015,
<https://doi.org/10.1007/978-90-481-8891-8_9>.</span>

</div>

<div id="ref-Stargardt2016Iron" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">Stargardt, Janice.
“<span class="nocase">From the Iron Age to early cities at Sri Ksetra
and Beikthano, Myanmar</span>.” *Journal of Southeast Asian Studies*,
2016, <https://doi.org/10.1017/s0022463416000230>.</span>

</div>

<div id="ref-Miksic2001Early" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Miksic, John N.
“<span class="nocase">Early Burmese Urbanization: Research and
Conservation</span>.” *Asian Perspectives*, 2001,
<https://doi.org/10.1353/asi.2001.0011>.</span>

</div>

<div id="ref-Hung2024Long" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">Hùng, Đào.
“<span class="nocase">Thăng Long Imperial Citadel in Vietnamese
Memory</span>.” *Discovering Vietnam’s Ancient Capital*, 2024,
<https://doi.org/10.2307/jj.14881621.15>.</span>

</div>

<div id="ref-Fletcher2008Archaeolog" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">Fletcher, Roland, et al.
“<span class="nocase">\[ARCHAEOLOGY IN CAMBODIA\] Angkor: extent,
settlement pattern and ecology. Preliminary results of an AIRSAR survey
in September 2000</span>.” *Bulletin of the Indo-Pacific Prehistory
Association*, 2008, <https://doi.org/10.7152/bippa.v24i0.11880>.</span>

</div>

<div id="ref-Higham2014" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Higham, Charles. *Early Mainland
Southeast Asia: From First Humans to Angkor*. River Books, 2014.</span>

</div>

<div id="ref-Mudar1999Many" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">Mudar, Karen M.
“<span class="nocase">How Many Dvaravati Kingdoms? Locational Analysis
of First Millennium A.D. Moated Settlements in Central Thailand</span>.”
*Journal of Anthropological Archaeology*, 1999,
<https://doi.org/10.1006/jaar.1998.0329>.</span>

</div>

<div id="ref-Reid2018Chris" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Reid, Anthony. “Chris Baker and
Pasuk Phongpaichit. A History of Ayutthaya: Siam in the Early Modern
World.” *The American Historical Review*, 2018,
<https://doi.org/10.1093/ahr/123.1.205>.</span>

</div>

<div id="ref-Bellwood2017" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Bellwood, Peter. *First Islanders:
Prehistory and Human Migration in Island Southeast Asia*.
Wiley-Blackwell, 2017.</span>

</div>

<div id="ref-Ricklefs2008" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Ricklefs, Merle Calvin. *A History
of Modern Indonesia Since c. 1200*. Palgrave Macmillan, 2008.</span>

</div>

<div id="ref-henley2005Population" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline"><span class="nocase">henley,
david</span>. “<span class="nocase">population and the means of
subsistence: explaining the historical demography of island southeast
asia, with particular reference to sulawesi</span>.” *Journal of
Southeast Asian Studies*, 2005,
<https://doi.org/10.1017/s0022463405000202>.</span>

</div>

<div id="ref-Gomperts2012Mapping" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Gomperts, Amrit, et al.
“<span class="nocase">Mapping Majapahit: Wardenaar’s Archaeological
Survey at Trowulan in 1815</span>.” *Indonesia*, 2012,
<https://doi.org/10.5728/indonesia.93.0177>.</span>

</div>

<div id="ref-Miksic1980Classical" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Miksic, John. “Classical
Archaeology in Sumatra.” *Indonesia*, 1980,
<https://doi.org/10.2307/3350825>.</span>

</div>

<div id="ref-Owen2005" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Owen, Norman G. *The Emergence of
Modern Southeast Asia: A New History*. University of Hawai’i Press,
2005.</span>

</div>

<div id="ref-Gealogo2012Counting" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Gealogo, Francis A.
“<span class="nocase">Counting People: Nineteenth-Century Population
History of Four Manila Arrabales Using the Planes de Almas</span>.”
*Philippine Studies: Historical and Ethnographic Viewpoints*, 2012,
<https://doi.org/10.13185/2244-1638.4948>.</span>

</div>

<div id="ref-Aguilar2023Termination" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Aguilar, Filomeno. “The
Termination of Tribute in the Spanish Philippines in 1884: The Treasury
and Spanish Sovereignty.” *Philippine Studies: Historical and
Ethnographic Viewpoints*, 2023,
<https://doi.org/10.13185/ps2023.71302>.</span>

</div>

<div id="ref-Peper1970Population" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Peper, Bram. “Population Growth in
Java in the 19th Century: A New Interpretation.” *Population Studies*,
1970, <https://doi.org/10.2307/2173263>.</span>

</div>

<div id="ref-Gooszen1999Disease" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Gooszen, Hans.
“<span class="nocase">Disease, mortality and western health care on Java
and the outer islands</span>.” *A Demographic History of the Indonesian
Archipelago*, 1999, <https://doi.org/10.1163/9789004486393_007>.</span>

</div>

<div id="ref-Ormeling2024Residency" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">Ormeling, Ferjan, and Paul van den
Brink. “<span class="nocase">The Residency Maps 1:100,000:
Nineteenth-Century Topographical Maps of Java</span>.” *Mapping the
Netherlands East Indies*, 2024,
<https://doi.org/10.1163/9789004749801_007>.</span>

</div>

<div id="ref-Skidmore2008Disease" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Skidmore, Monique. “Disease and
Demography in Colonial Burma.” *Agricultural History*, 2008,
<https://doi.org/10.1215/00021482-82.3.393>.</span>

</div>

<div id="ref-Caldwell1967Borneo" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Caldwell, J. C.
“<span class="nocase">Borneo Tally L. W.Jones, The Population of Borneo;
A Study of the Peoples of Sarawak, Sabah and Brunei, Athlone Press,
London, 1966, 213 pages.</span>” *Pacific Viewpoint*, 1967,
<https://doi.org/10.1111/apv.82012>.</span>

</div>

<div id="ref-Jones1964Population" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Jones, Laurence W.
“<span class="nocase">La population de trois etats de Borneo: Borneo du
Nord, Sarawak, Brunei</span>.” *Population (French Edition)*, 1964,
<https://doi.org/10.2307/1527205>.</span>

</div>

<div id="ref-Testa2002Workers" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Del Testa, David W. “Workers,
Culture, and the Railroads in French Colonial Indochina, 1905-1936.”
*French Colonial History*, 2002,
<https://doi.org/10.1353/fch.2011.0021>.</span>

</div>

<div id="ref-Hup2024Labor" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Hup, Mark.
“<span class="nocase">Labor coercion, fiscal modernization, and state
capacity: Evidence from colonial Indonesia</span>.” *Explorations in
Economic History*, 2024,
<https://doi.org/10.1016/j.eeh.2024.101632>.</span>

</div>

<div id="ref-Fry2013Appendix" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Fry, Gerald W., et al.
“<span class="nocase">Appendix F Population of Thailand, 1910-2010 (in
thousands)</span>.” *Historical Dictionary of Thailand*, 2013,
<https://doi.org/10.5771/9780810875258-483>.</span>

</div>

<div id="ref-Roque2016Unruly" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">Roque, Ricardo.
“<span class="nocase">The Unruly Island: Colonialism’s Predicament in
Late Nineteenth-Century East Timor</span>.” *Portuguese Literary and
Cultural Studies*, 2016, <https://doi.org/10.62791/g6f1eg21>.</span>

</div>

<div id="ref-PereiradosSa2026History" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Pereira dos Santos, Hercus. “THE
HISTORY OF PORTUGUESE COLONIZATION IN EAST TIMOR (1512–1975): A
HISTORICAL ANALYSIS OF COLONIAL ENCOUNTER, DOMINATION, AND
DECOLONIZATION.” *International Journal of Law Social Sciences and
Management*, 2026, <https://doi.org/10.69726/ijlssm.v3i3.310>.</span>

</div>

<div id="ref-Thayer1975Systems" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Thayer, Thomas C.
“<span class="nocase">A Systems Analysis View of the Vietnam War:
1965-1972. Volume 8. Casualties and Losses</span>.” *Defense Technical
Information Center*, 1975, <https://doi.org/10.21236/ada051613>.</span>

</div>

<div id="ref-Merli2000Socioeconomic" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Merli, M. Giovanna. “Socioeconomic
Background and War Mortality During Vietnam’s Wars.” *Demography*, 2000,
<https://doi.org/10.2307/2648092>.</span>

</div>

<div id="ref-Heuveline2007Phoenix" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Heuveline, Patrick, and Bunnak
Poch. “The Phoenix Population: Demographic Crisis and Rebound in
Cambodia.” *Demography*, 2007,
<https://doi.org/10.1353/dem.2007.0012>.</span>

</div>

<div id="ref-deWalque2006Sociodemog" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Walque, Damien de.
“<span class="nocase">The socio-demographic legacy of the Khmer Rouge
period in Cambodia</span>.” *Population Studies*, 2006,
<https://doi.org/10.1080/00324720600684767>.</span>

</div>

<div id="ref-Robinson2018People" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Robinson, Geoffrey. “People Power:
A Comparative History Of Forced Displacement In East Timor.” *Conflict,
Violence, and Displacement in Indonesia*, 2018,
<https://doi.org/10.7591/9781501719233-005>.</span>

</div>

<div id="ref-Duek2025Introduction" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">Dušek, Adam. “An Introduction to
the Demography of Genocide: The Timor-Leste Case Study.” *AUC
GEOGRAPHICA*, 2025, <https://doi.org/10.14712/23361980.2025.19>.</span>

</div>

<div id="ref-Millegan1942Census" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Millegan, Lloyd S.
“<span class="nocase">Census of the Philippines: 1939</span>.” *The Far
Eastern Quarterly*, 1942, <https://doi.org/10.2307/2049281>.</span>

</div>

<div id="ref-Hull1998Politics" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Hull, Terence H, and Valerie J
Hull. “<span class="nocase">Politics, Culture and Fertility:
*Transitions in Indonesia*</span>.” *The Continuing Demographic
Transition*, 1998,
<https://doi.org/10.1093/oso/9780198292579.003.0018>.</span>

</div>

<div id="ref-Fawcett1980Singapore" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">Fawcett, James T., and Siew-Ean
Khoo. “<span class="nocase">Singapore: Rapid Fertility Transition in a
Compact Society</span>.” *Population and Development Review*, 1980,
<https://doi.org/10.2307/1972926>.</span>

</div>

<div id="ref-McColl2018Prehistori" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline">McColl, Hugh, et al.
“<span class="nocase">The prehistoric peopling of Southeast
Asia</span>.” *Science*, 2018,
<https://doi.org/10.1126/science.aat3628>.</span>

</div>

<div id="ref-Higham2009Chronologi" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Higham, Charles, and Thomas
Higham. “<span class="nocase">A new chronological framework for
prehistoric Southeast Asia, based on a Bayesian model from Ban Non
Wat</span>.” *Antiquity*, 2009,
<https://doi.org/10.1017/s0003598x00098136>.</span>

</div>

<div id="ref-Pryce2024Late" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Pryce, Thomas Oliver, et al.
“<span class="nocase">Late prehistoric and early historic chronology of
Myanmar: a four-millennia sequence from Halin</span>.” *Antiquity*,
2024, <https://doi.org/10.15184/aqy.2023.190>.</span>

</div>

<div id="ref-Pryce2025Southeast" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Pryce, Thomas Oliver, and Anna
Willis. “<span class="nocase">Southeast Asian mainland archaeological
science 1964–2034: Multiscalar relations between individuals,
communities and neighbouring populations during the Neolithic, Bronze
and Iron Ages (early-3rd mill. BC to late-1st mill. AD)</span>.”
*Journal of Archaeological Science*, 2025,
<https://doi.org/10.1016/j.jas.2025.106154>.</span>

</div>

<div id="ref-Stargardt2015Urban" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">Stargardt, Janice, et al.
“<span class="nocase">Early urban archaeology in Southeast Asia: the
first evidence for a Pyu habitation site at Sri Ksetra, Myanmar</span>.”
*Antiquity Project Gallery, 2002–2016*, 2015,
<https://doi.org/10.15184/s2978855200900362>.</span>

</div>

<div id="ref-Hudson2014Myanmar" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Hudson, Bob.
“<span class="nocase">Myanmar (Burma): Archaeological Heritage and Its
Management</span>.” *Encyclopedia of Global Archaeology*, 2014,
<https://doi.org/10.1007/978-1-4419-0465-2_1977>.</span>

</div>

<div id="ref-Carter2021Evolution" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Carter, Alison Kyra, et al.
“<span class="nocase">The evolution of agro-urbanism: A case study from
Angkor, Cambodia</span>.” *Journal of Anthropological Archaeology*,
2021, <https://doi.org/10.1016/j.jaa.2021.101323>.</span>

</div>

<div id="ref-Landauer2025Beyond" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Landauer, Jürgen, et al.
“<span class="nocase">Beyond the Greater Angkor Region: Automatic
large-scale mapping of Angkorian-period reservoirs in satellite imagery
using deep learning</span>.” *PLOS ONE*, 2025,
<https://doi.org/10.1371/journal.pone.0320452>.</span>

</div>

<div id="ref-Halim2025Revisiting" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline">Halim, Mohd Hasfarisham Abd, et
al. “<span class="nocase">Revisiting the 2,600-Year-Old Ancient Kedah
River Jetty Site of Sungai Batu Archaeological Complex, Bujang Valley,
Kedah, Malaysia</span>.” *International Journal of Nautical
Archaeology*, 2025,
<https://doi.org/10.1080/10572414.2025.2450784>.</span>

</div>

<div id="ref-Akbar2014Cultural" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">Akbar, Ali.
“<span class="nocase">Cultural Resource Management for a Majapahit
Kingdom Site in Trowulan, East Java, Indonesia</span>.” *Conservation
and Management of Archaeological Sites*, 2014,
<https://doi.org/10.1179/1350503315z.00000000099>.</span>

</div>

<div id="ref-Maxwell1999Holocene" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Maxwell, Andrew Lee.
“<span class="nocase">Holocene Environmental Change in Mainland
Southeast Asia: Pollen and Charcoal Records From Cambodia.</span>”
*Louisiana State University*, 1999,
<https://doi.org/10.31390/gradschool_disstheses.7109>.</span>

</div>

<div id="ref-Huguet2000Results" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Huguet, Jerrold W., et al.
“<span class="nocase">Results of the 1998 population census in
Cambodia</span>.” *Asia-Pacific Population Journal*, 2000,
<https://doi.org/10.18356/b3b0a408-en>.</span>

</div>

<div id="ref-Spoorenberg2015Provisiona" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Spoorenberg, Thomas.
“<span class="nocase">Provisional results of the 2014 census of Myanmar:
The surprise that wasn’t</span>.” *Asian Population Studies*, 2015,
<https://doi.org/10.1080/17441730.2014.972084>.</span>

</div>

<div id="ref-Wiryomartono2020Batavia" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Wiryomartono, Bagoes.
“<span class="nocase">Batavia, Dutch Indies 1602–1800: A Cultural
History of Colonial Urbanism</span>.” *Traditions and Transformations of
Habitation in Indonesia*, 2020,
<https://doi.org/10.1007/978-981-15-3405-8_4>.</span>

</div>

<div id="ref-Widodo2018Morphology" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Widodo, Johannes.
“<span class="nocase">Historical morphology of coastal cities in
Southeast Asia</span>.” *Routledge Handbook of Urbanization in Southeast
Asia*, 2018, <https://doi.org/10.4324/9781315562889-35>.</span>

</div>

<div id="ref-Raben2008Cities" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">Raben, Remco.
“<span class="nocase">Cities and the slave trade in early-modern
Southeast Asia</span>.” *Linking Destinies*, 2008,
<https://doi.org/10.1163/9789004253995_009>.</span>

</div>

<div id="ref-Higham2011Bronze" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">Higham, Charles.
“<span class="nocase">The Bronze Age of Southeast Asia: New Insight on
Social Change from Ban Non Wat</span>.” *Cambridge Archaeological
Journal*, 2011, <https://doi.org/10.1017/s0959774311000424>.</span>

</div>

<div id="ref-Higham2015Debating" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Higham, C. F. W.
“<span class="nocase">Debating a great site: Ban Non Wat and the wider
prehistory of Southeast Asia</span>.” *Antiquity*, 2015,
<https://doi.org/10.15184/aqy.2015.113>.</span>

</div>

<div id="ref-Ciarla2022Origins" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Ciarla, Roberto.
“<span class="nocase">The Origins of the Bronze Age in Mainland
Southeast Asia</span>.” *The Oxford Handbook of Early Southeast Asia*,
2022, <https://doi.org/10.1093/oxfordhb/9780199355358.013.22>.</span>

</div>

<div id="ref-Carter2018Urbanism" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Carter, Alison, et al.
“<span class="nocase">Urbanism and Residential Patterning in
Angkor</span>.” *Journal of Field Archaeology*, 2018,
<https://doi.org/10.1080/00934690.2018.1503034>.</span>

</div>

<div id="ref-Klassen2021Metropolis" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Klassen, Sarah, and Alison Carter.
“<span class="nocase">A metropolis arose in medieval Cambodia – new
research shows how many people lived in the Angkor Empire over
time</span>.” *The Conversation Media Group Ltd*, 2021,
<https://doi.org/10.64628/aai.qjwr453jg>.</span>

</div>

<div id="ref-Demeter2020Dispersal" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Demeter, Fabrice, and Christopher
J. Bae. “<span class="nocase">Dispersal Barriers into Southeast Asia
during the Late Pleistocene</span>.” *Quaternary International*, 2020,
<https://doi.org/10.1016/j.quaint.2020.09.035>.</span>

</div>

<div id="ref-Gorman1971Hoabinhian" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline">Gorman, Chester.
“<span class="nocase">The Hoabinhian and after: Subsistence patterns in
Southeast Asia during the late Pleistocene and early recent
periods</span>.” *World Archaeology*, 1971,
<https://doi.org/10.1080/00438243.1971.9979482>.</span>

</div>

<div id="ref-Curnoe2016Deep" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Curnoe, Darren, et al.
“<span class="nocase">Deep Skull from Niah Cave and the Pleistocene
Peopling of Southeast Asia</span>.” *Frontiers in Ecology and
Evolution*, 2016, <https://doi.org/10.3389/fevo.2016.00075>.</span>

</div>

<div id="ref-Brumm2021Skeletal" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">Brumm, Adam, et al.
“<span class="nocase">Skeletal remains of a Pleistocene modern human
*Homo sapiens* from Sulawesi</span>.” *PLOS ONE*, 2021,
<https://doi.org/10.1371/journal.pone.0257273>.</span>

</div>

<div id="ref-Stimpson2025Year" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Stimpson, Christopher M., et al.
“<span class="nocase">TBH1: 12 000-year-old human skeleton and
projectile point shed light on demographics and mortality in Terminal
Pleistocene Southeast Asia</span>.” *Proceedings of the Royal Society B
Biological Sciences*, 2025,
<https://doi.org/10.1098/rspb.2025.1819>.</span>

</div>

<div id="ref-Matsumura2008Terminal" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Matsumura, Hirofumi, et al.
“<span class="nocase">Terminal Pleistocene human skeleton from Hang Cho
Cave, northern Vietnam: implications for the biological affinities of
Hoabinhian people</span>.” *Anthropological Science*, 2008,
<https://doi.org/10.1537/ase.070416>.</span>

</div>

<div id="ref-Perston2021Standardis" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">Perston, Yinika L., et al.
“<span class="nocase">A standardised classification scheme for the
Mid-Holocene Toalean artefacts of South Sulawesi, Indonesia</span>.”
*PLOS ONE*, 2021, <https://doi.org/10.1371/journal.pone.0251138>.</span>

</div>

<div id="ref-Piper2008Late" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">Piper, Philip J., et al.
“<span class="nocase">\[LATE PLEISTOCENE AND EARLY HOLOCENE FORAGER
ORGANIZATIONS IN SOUTHEAST ASIA\] Using community, composition and
structural variation in terminal Pleistocene vertebrate assemblages to
identify human hunting behaviour at the Niah caves, Borneo</span>.”
*Bulletin of the Indo-Pacific Prehistory Association*, 2008,
<https://doi.org/10.7152/bippa.v28i0.12021>.</span>

</div>

<div id="ref-Rabett2023Prehistori" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Rabett, Ryan J., et al.
“<span class="nocase">Prehistoric pathways to Anthropocene adaptation:
Evidence from the Red River Delta, Vietnam</span>.” *PLOS ONE*, 2023,
<https://doi.org/10.1371/journal.pone.0280126>.</span>

</div>

<div id="ref-Utting2022Geochemica" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Utting, Benjamin.
“<span class="nocase">Geochemical fingerprinting of Pleistocene stone
tools from the Tràng An Landscape Complex, Ninh Bình Province,
Vietnam</span>.” *PLOS ONE*, 2022,
<https://doi.org/10.1371/journal.pone.0269658>.</span>

</div>

<div id="ref-Tayles2000Agricultur" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Tayles, N., et al.
“<span class="nocase">Agriculture and dental caries? The case of rice in
prehistoric Southeast Asia</span>.” *World Archaeology*, 2000,
<https://doi.org/10.1080/004382400409899>.</span>

</div>

<div id="ref-Clark2014Health" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Clark, A.-L.
“<span class="nocase">Health and sexual dimorphism at Ban Non Wat: The
effects of the intensification of agriculture in prehistoric Southeast
Asia</span>.” *BMSAP*, 2014,
<https://doi.org/10.1007/s13219-014-0113-2>.</span>

</div>

<div id="ref-Matsumura2017Holocene" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Matsumura, Hirofumi, et al.
“<span class="nocase">Mid-Holocene Hunter-Gatherers ‘Gaomiao’ in Hunan,
China: The First of the Two-layer Model in the Population History of
East/Southeast Asia</span>.” *ANU Press eBooks*, 2017,
<https://doi.org/10.22459/ta45.03.2017.04>.</span>

</div>

<div id="ref-Bulbeck2008Integrated" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Bulbeck, David.
“<span class="nocase">An Integrated Perspective On The Austronesian
Diaspora: The Switch from Cereal Agriculture to Maritime Foraging in the
Colonisation of Island Southeast Asia</span>.” *Australian Archaeology*,
2008, <https://doi.org/10.1080/03122417.2008.11681877>.</span>

</div>

<div id="ref-Bulbeck2021Late" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Bulbeck, David.
“<span class="nocase">Late Pleistocene to Mid-Holocene Maritime Exchange
Networks in Island Southeast Asia</span>.” *Sea Nomads of Southeast
Asia*, 2021, <https://doi.org/10.2307/j.ctv2gjx12g.7>.</span>

</div>

<div id="ref-Lipson2014Reconstruc" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">Lipson, Mark, et al.
“<span class="nocase">Reconstructing Austronesian population history in
Island Southeast Asia</span>.” *openRxiv*, 2014,
<https://doi.org/10.1101/005603>.</span>

</div>

<div id="ref-Matsumura2018Cranio" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">Matsumura, Hirofumi, et al.
“<span class="nocase">Cranio-morphometric and aDNA corroboration of the
Austronesian dispersal model in ancient Island Southeast Asia: Support
from Gua Harimau, Indonesia</span>.” *PLoS ONE*, 2018,
<https://doi.org/10.1371/journal.pone.0198689>.</span>

</div>

<div id="ref-Wang2026Multiple" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Wang, Mengge, et al.
“<span class="nocase">Multiple southward migrations of Neolithic Chinese
farmers into Southeast Asia revealed from large-scale Y-chromosome
sequences</span>.” *Science Advances*, 2026,
<https://doi.org/10.1126/sciadv.ady1597>.</span>

</div>

<div id="ref-M2021Multiple" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Larena, M., et al. “Multiple
Migrations to the Philippines During the Last 50,000 Years.”
*Proceedings of the National Academy of Sciences*, 2021,
<https://doi.org/10.1073/pnas.2026132118>.</span>

</div>

<div id="ref-Aghakhanian2022Sequence" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Aghakhanian, Farhang F., et al.
“<span class="nocase">Sequence analyses of Malaysian Indigenous
communities reveal historical admixture between Hoabinhian
hunter-gatherers and Neolithic farmers</span>.” *Scientific Reports*,
2022, <https://doi.org/10.1038/s41598-022-17884-8>.</span>

</div>

<div id="ref-Carro2022Talking" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Carro, Sofía Samper, et al.
“<span class="nocase">Talking Dead. New burials from Tron Bon Lei (Alor
Island, Indonesia) inform on the evolution of mortuary practices from
the terminal Pleistocene to the Holocene in Southeast Asia</span>.”
*PLoS ONE*, 2022, <https://doi.org/10.1371/journal.pone.0267635>.</span>

</div>

<div id="ref-Piper2017Perspectiv" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Piper, Philip J., et al.
*<span class="nocase">New Perspectives in Southeast Asian and Pacific
Prehistory</span>*. ANU Press eBooks, 2017,
<https://doi.org/10.22459/ta45.03.2017>.</span>

</div>

<div id="ref-Pietrusewsky2006Multivaria" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Pietrusewsky, Michael.
“<span class="nocase">A multivariate craniometric study of the
prehistoric and modern inhabitants of Southeast Asia, East Asia and
surrounding regions: a human kaleidoscope?</span>” *Bioarchaeology of
Southeast Asia*, 2006,
<https://doi.org/10.1017/cbo9780511584220.005>.</span>

</div>

<div id="ref-White2013Light" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">White, Joyce C.
“<span class="nocase">Ban Non Wat: new light on the Metal Ages of
Southeast Asia - C.F.W Higham & A. Kijngam (ed.). Origins of the
civilization of Angkor, volume 4. The excavation of Ban Non Wat: Part 2:
the Neolithic occupation. xiv+223 pages, 257 colour and b&w
illustrations, 40 tables. 2010. Bangkok: Thai Fine Arts Department;
978-974-417-389-8 hardback £ 50. - C.F.W Higham & A. Kijngam (ed.).
Origins of the civilization of Angkor, volume 5. The excavation of Ban
Non Wat: Part 3: the Bronze Age. xxiv+598 pages, 665 colour and b&w
illustrations, 46 tables. 2012. Bangkok: Thai Fine Arts Department;
978-974-417-627-1 hardback £ 100. - C.F.W Higham & A. Kijngam (ed.).
Origins of the civilization of Angkor, volume 6. The excavation of Ban
Non Wat: Part 4: the Iron Age, summary and conclusions. xviii+403 pages,
369 colour and b&w illustrations, 36 tables. 2012. Bangkok: Thai Fine
Arts Department; 978-616-283-009-9 hardback.</span>” *Antiquity*, 2013,
<https://doi.org/10.1017/s0003598x00049619>.</span>

</div>

<div id="ref-Goloubew1929Bronze" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Goloubew, Victor. “L’âge Du Bronze
Au Tonkin Et Dans Le Nord-Annam.” *Bulletin de l’Ecole Française
d’Extrême-Orient*, 1929,
<https://doi.org/10.3406/befeo.1929.3236>.</span>

</div>

<div id="ref-Khaing2022Neolithic" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Khaing, Kyaw, and Aung Ko Latt.
“Neolithic Artefacts from Letpanchaypaw Site, Central Myanmar.” *The
South East Asian Review*, 2022,
<https://doi.org/10.32381/sear.2020-2021.45-46.1.2>.</span>

</div>

<div id="ref-Hudson2008Restoratio" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">Hudson, Bob.
“<span class="nocase">Restoration and reconstruction of monuments at
Bagan (Pagan), Myanmar (Burma), 1995–2008</span>.” *World Archaeology*,
2008, <https://doi.org/10.1080/00438240802453195>.</span>

</div>

<div id="ref-Hudson2024Funerary" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Hudson, Bob. “Funerary Practices
at Pyu Sites in Myanmar and the Appearance of Buddhist Artifacts from
the Fifth to Sixth Century CE Period.” *Journal of Burma Studies*, 2024,
<https://doi.org/10.1353/jbs.2024.a923232>.</span>

</div>

<div id="ref-Iannone2020Entangleme" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Iannone, Gyles.
“<span class="nocase">Entanglement and Disentanglement at the Medieval
Capital of Bagan, Myanmar</span>.” *Detachment from Place: Beyond an
Archaeology of Settlement Abandonment*, 2020,
<https://doi.org/10.5876/9781646420087.c010>.</span>

</div>

<div id="ref-Macrae2022Ancient" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">Macrae, Scott, et al.
“<span class="nocase">Ancient inscriptions and climate change: a study
of water management at the ancient capital of Bagan, Myanmar</span>.”
*Asian Archaeology*, 2022,
<https://doi.org/10.1007/s41826-022-00061-1>.</span>

</div>

<div id="ref-AungThwin2002Lower" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Aung-Thwin, Michael.
“<span class="nocase">Lower Burma and Bago in the History of
Burma</span>.” *The Maritime Frontier of Burma*, 2002,
<https://doi.org/10.1163/9789004502079_005>.</span>

</div>

<div id="ref-Charney1998Rise" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Charney, Michael W.
“<span class="nocase">Rise of a Mainland Trading State: Rahkaing Under
the Early Mrauk-U Kings, c. 1430-1603</span>.” *Journal of Burma
Studies*, 1998, <https://doi.org/10.1353/jbs.1998.0000>.</span>

</div>

<div id="ref-Gutman2023Archaeolog" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Gutman, Pamela, and Bob Hudson.
“<span class="nocase">The Archaeology of Burma (Myanmar) from The
Neolithic to Pagan</span>.” *Southeast Asia*, 2023,
<https://doi.org/10.4324/9781003416609-8>.</span>

</div>

<div id="ref-Frasch2024Urns" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Frasch, Tilman. “Pyu Urns, Indian
Calendars, and Myanmar Culture.” *Journal of the Royal Asiatic Society*,
2024, <https://doi.org/10.1017/s1356186324000051>.</span>

</div>

<div id="ref-Stark2001Mainland" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Stark, Miriam T. “Mainland
Southeast Asia Late Prehistoric.” *Encyclopedia of Prehistory*, 2001,
<https://doi.org/10.1007/978-1-4615-1189-2_22>.</span>

</div>

<div id="ref-Stark2007Preangkorian" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Stark, Miriam T. “PRE-ANGKORIAN
SETTLEMENT TRENDS IN CAMBODIA’s MEKONG DELTA AND THE LOWER MEKONG
ARCHAEOLOGICAL PROJECT.” *Bulletin of the Indo-Pacific Prehistory
Association*, 2007, <https://doi.org/10.7152/bippa.v26i0.11998>.</span>

</div>

<div id="ref-Hall1982Indianization" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Hall, Kenneth R. “The
‘Indianization’ of Funan: An Economic History of Southeast Asia’s First
State.” *Journal of Southeast Asian Studies*, 1982,
<https://doi.org/10.1017/s0022463400014004>.</span>

</div>

<div id="ref-Bourdonneau2007Habiliter" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">Bourdonneau, Éric.
“<span class="nocase">Réhabiliter le Funan. Óc Eo ou la première
Angkor</span>.” *Bulletin de l’Ecole Française d’Extrême-Orient*, 2007,
<https://doi.org/10.3406/befeo.2007.6067>.</span>

</div>

<div id="ref-Bui2023Memory" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Bui, Minh Tri.
“<span class="nocase">Memory of Oc Eo ancient city and Funan Kingdom in
light of recent archaeological discoveries</span>.” *The Russian Journal
of Vietnamese Studies*, 2023,
<https://doi.org/10.54631/vs.2023.71-321707>.</span>

</div>

<div id="ref-Pietrusewsky2007Bioarchaeo" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline">Pietrusewsky, Michael, and Rona
Ikehara-Quebral. “THE BIOARCHAEOLOGY OF THE VAT KOMNOU CEMETERY, ANGKOR
BOREI, CAMBODIA.” *Bulletin of the Indo-Pacific Prehistory Association*,
2007, <https://doi.org/10.7152/bippa.v26i0.11997>.</span>

</div>

<div id="ref-Penny2014Environmen" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">Penny, Dan, et al.
“<span class="nocase">The Environmental Impact of Cambodia’s Ancient
City of Mahendraparvata (Phnom Kulen)</span>.” *PLoS ONE*, 2014,
<https://doi.org/10.1371/journal.pone.0084252>.</span>

</div>

<div id="ref-Klassen2020Down" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Klassen, Sarah, and Damian Evans.
“<span class="nocase">Top-down and bottom-up water management: A
diachronic model of changing water management strategies at Angkor,
Cambodia</span>.” *Journal of Anthropological Archaeology*, 2020,
<https://doi.org/10.1016/j.jaa.2020.101166>.</span>

</div>

<div id="ref-Hall2018Evaluating" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">Hall, Tegan, et al.
“<span class="nocase">Re-evaluating the occupation history of Koh Ker,
Cambodia, during the Angkor period: A palaeo-ecological
approach</span>.” *PLOS ONE*, 2018,
<https://doi.org/10.1371/journal.pone.0203962>.</span>

</div>

<div id="ref-Polkinghorne2019Consumptio" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Polkinghorne, Martin, et al.
“<span class="nocase">Consumption and exchange in Early Modern Cambodia:
NAA of brown-glaze stoneware from Longvek, 15th–17th centuries</span>.”
*PLOS ONE*, 2019, <https://doi.org/10.1371/journal.pone.0216895>.</span>

</div>

<div id="ref-Lowman2023Angkor" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">Lowman, Ian, et al.
“<span class="nocase">An Angkor Nation? Identifying the Core of the
Khmer Empire</span>.” *The Angkorian World*, 2023,
<https://doi.org/10.4324/9781351128940-32>.</span>

</div>

<div id="ref-Maren2005Barrier" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">Maren, D. S. van. “Barrier
Formation on an Actively Prograding Delta System: The Red River Delta,
Vietnam.” *Marine Geology*, 2005,
<https://doi.org/10.1016/j.margeo.2005.07.008>.</span>

</div>

<div id="ref-Nguyen2022Indian" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Nguyễn, Văn Kim, and Tùng Anh
Doãn. “INDIAN MERCHANTS IN ANCIENT SOUTHEAST ASIA: THE CASE OF ÓC EO –
FUNAN.” *Journal of Global and Area Studies(JGA)*, 2022,
<https://doi.org/10.31720/jga.6.1.8>.</span>

</div>

<div id="ref-TzeKen1997Relations" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Tze-Ken, Danny Wong. “RELATIONS
BETWEEN THE NGUYEN LORDS OF SOUTHERN VIETNAM AND THE CHAMPA KINGDOM: A
PRELIMINARY STUDY.” *SEJARAH*, 1997,
<https://doi.org/10.22452/sejarah.vol5no5.9>.</span>

</div>

<div id="ref-Moore1988Moated" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">Moore, Elizabeth H.
*<span class="nocase">Moated Sites in Early North East Thailand</span>*.
University of Michigan Press, 1988,
<https://doi.org/10.30861/9780860545156>.</span>

</div>

<div id="ref-Glover2011Dvaravati" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Glover, Ian.
“<span class="nocase">The Dvaravati Gap - Linking Prehistory and History
in Early Thailand</span>.” *Bulletin of the Indo-Pacific Prehistory
Association*, 2011, <https://doi.org/10.7152/bippa.v30i0.10809>.</span>

</div>

<div id="ref-OReilly2014Increasing" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">O’Reilly, Dougald J. W.
“<span class="nocase">Increasing complexity and the political economy
model; a consideration of Iron Age moated sites in Thailand</span>.”
*Journal of Anthropological Archaeology*, 2014,
<https://doi.org/10.1016/j.jaa.2014.06.007>.</span>

</div>

<div id="ref-Scott2015Rainfall" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Scott, Glen, and Dougald O’Reilly.
“<span class="nocase">Rainfall and circular moated sites in north-east
Thailand</span>.” *Antiquity*, 2015,
<https://doi.org/10.15184/aqy.2015.130>.</span>

</div>

<div id="ref-Murphy2015Many" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">Murphy, Stephen A.
“<span class="nocase">3. How Many Monks? Quantitative and Demographic
Archaeological Approaches to Buddhism in Northeast Thailand and Central
Laos, Sixth to Eleventh Centuries CE</span>.” *ISEAS Publishing eBooks*,
2015, <https://doi.org/10.1355/9789814519076-005>.</span>

</div>

<div id="ref-Patnukao2024Tracing" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">Patnukao, Areerut, et al.
“<span class="nocase">Tracing human settlements: analyzing the
spatio-temporal distribution of Buddhist temples in Nakhon Si Thammarat,
Thailand</span>.” *GeoJournal*, 2024,
<https://doi.org/10.1007/s10708-024-11056-z>.</span>

</div>

<div id="ref-Patnukao2024Revisiting" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">Patnukao, Areerut.
“<span class="nocase">Revisiting moated sites in Northeast Thailand:
integrating spatial analysis with previous and new research
insights</span>.” *GeoJournal*, 2024,
<https://doi.org/10.1007/s10708-024-11210-7>.</span>

</div>

<div id="ref-Lockhart2016Xang" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">Lockhart, Bruce M.
“<span class="nocase">Lan Xang Kingdom (early Laos)</span>.” *The
Encyclopedia of Empire*, 2016,
<https://doi.org/10.1002/9781118455074.wbeoe154>.</span>

</div>

<div id="ref-Hudaidah2026Temple" class="csl-entry">

<span class="csl-left-margin">120.
</span><span class="csl-right-inline">Hudaidah, Hudaidah, et al.
“<span class="nocase">Temple Construction as a Religious and Political
Strategy Srivijaya 7th–12th Century</span>.” *Fajar Historia Jurnal Ilm
Sejarah Dan Pendidikan*, 2026,
<https://doi.org/10.29408/fhs.v10i1.34190>.</span>

</div>

<div id="ref-Yasin2026Developmen" class="csl-entry">

<span class="csl-left-margin">121.
</span><span class="csl-right-inline">Yasin, Nirwan Il, et al.
“<span class="nocase">The development of ethnic settlement formation in
Jambi Region, Indonesia: Tracing the history and development of the port
city area</span>.” *Kasetsart Journal of Social Sciences*, 2026,
<https://doi.org/10.34044/j.kjss.2025.46.4.33>.</span>

</div>

<div id="ref-Eriawati2023Grogol" class="csl-entry">

<span class="csl-left-margin">122.
</span><span class="csl-right-inline">Eriawati, Yusmaini, et al.
“<span class="nocase">Grogol Village: Majapahit Settlement in
Trowulan</span>.” *Advances in Social Science, Education and Humanities
Research*, 2023, <https://doi.org/10.2991/978-2-38476-070-1_45>.</span>

</div>

<div id="ref-DeJosselinDe1960Malacca" class="csl-entry">

<span class="csl-left-margin">123.
</span><span class="csl-right-inline">De Josselin De Jong, P. E., and H.
L. A. Van Wijk. “The Malacca Sultanate.” *Journal of Southeast Asian
History*, 1960, <https://doi.org/10.1017/s0217781100000119>.</span>

</div>

<div id="ref-Borschberg2016Melaka" class="csl-entry">

<span class="csl-left-margin">124.
</span><span class="csl-right-inline">Borschberg, Peter. “Melaka
(Malacca) Sultanate.” *The Encyclopedia of Empire*, 2016,
<https://doi.org/10.1002/9781118455074.wbeoe144>.</span>

</div>

<div id="ref-Morris1974Brunei" class="csl-entry">

<span class="csl-left-margin">125.
</span><span class="csl-right-inline">Morris, H. S., and D. E. Brown.
“<span class="nocase">Brunei: The Structure and History of a Bornean
Malay Sultanate.</span>” *Man*, 1974,
<https://doi.org/10.2307/2801162>.</span>

</div>

<div id="ref-Knaap2006About" class="csl-entry">

<span class="csl-left-margin">126.
</span><span class="csl-right-inline">Knaap, Gerrit. “All about Money:
Maritime Trade in Makassar and West Java, Around 1775.” *Journal of the
Economic and Social History of the Orient*, 2006,
<https://doi.org/10.1163/156852006779048417>.</span>

</div>

<div id="ref-ALEXANDER2010Women" class="csl-entry">

<span class="csl-left-margin">127.
</span><span class="csl-right-inline">ALEXANDER, PAUL.
“<span class="nocase">Women, Labour and Fertility: Population Growth in
Nineteenth Century Java</span>.” *Mankind*, 2010,
<https://doi.org/10.1111/j.1835-9310.1984.tb01261.x>.</span>

</div>

<div id="ref-Santow1990Children" class="csl-entry">

<span class="csl-left-margin">128.
</span><span class="csl-right-inline">Santow, Gigi. “Children of the
Colonial State. Population Growth and Economic Development in Java,
1795-1880.” *Population Studies*, 1990,
<https://doi.org/10.1080/0032472031000144896>.</span>

</div>

<div id="ref-Henley2006High" class="csl-entry">

<span class="csl-left-margin">129.
</span><span class="csl-right-inline">Henley, David.
“<span class="nocase">From low to high fertility in Sulawesi (Indonesia)
during the colonial period: Explaining the ‘first fertility
transition’</span>.” *Population Studies*, 2006,
<https://doi.org/10.1080/00324720600896130>.</span>

</div>

<div id="ref-Zanden2010Colonial" class="csl-entry">

<span class="csl-left-margin">130.
</span><span class="csl-right-inline">Zanden, Jan Luiten van. “COLONIAL
STATE FORMATION AND PATTERNS OF ECONOMIC DEVELOPMENT IN JAVA,
1800–1913.” *Economic History of Developing Regions*, 2010,
<https://doi.org/10.1080/20780389.2010.527689>.</span>

</div>

<div id="ref-Zwart2023Sweet" class="csl-entry">

<span class="csl-left-margin">131.
</span><span class="csl-right-inline">Zwart, Pim de, and Phylicia
Soekhradj. “<span class="nocase">Sweet equality: Sugar, property rights,
and land distribution in colonial Java</span>.” *Explorations in
Economic History*, 2023,
<https://doi.org/10.1016/j.eeh.2023.101513>.</span>

</div>

<div id="ref-Niel1972Measurement" class="csl-entry">

<span class="csl-left-margin">132.
</span><span class="csl-right-inline">Niel, Robert Van. “Measurement of
Change Under the Cultivation System in Java, 1837-1851.” *Indonesia*,
1972, <https://doi.org/10.2307/3350734>.</span>

</div>

<div id="ref-Bayly1987Creating" class="csl-entry">

<span class="csl-left-margin">133.
</span><span class="csl-right-inline">Bayly, C. A.
“<span class="nocase">Creating a Colonial Peasantry: India and Java c.
1820-1880</span>.” *Comparative History of India and Indonesia, Volume 2
India and Indonesia from the 1830s to 1914*, 1987,
<https://doi.org/10.1163/9789004643864_009>.</span>

</div>

<div id="ref-Bjork1998Link" class="csl-entry">

<span class="csl-left-margin">134.
</span><span class="csl-right-inline">Bjork, Katharine. “The Link That
Kept the Philippines Spanish: Mexican Merchant Interests and the Manila
Trade, 1571-1815.” *Journal of World History*, 1998,
<https://doi.org/10.1353/jwh.2005.0111>.</span>

</div>

<div id="ref-Lee2014Appearance" class="csl-entry">

<span class="csl-left-margin">135.
</span><span class="csl-right-inline">Lee, Dukhoon. “Appearance and Role
of Chinese Mestizo During Spanish Colonial Philippines.” *The Southeast
Asian Review*, 2014,
<https://doi.org/10.21652/kaseas.24.4.201411.239>.</span>

</div>

<div id="ref-Morley2023Interlacin" class="csl-entry">

<span class="csl-left-margin">136.
</span><span class="csl-right-inline">Morley, Ian.
“<span class="nocase">The interlacing of disease, death, and colonial
discord: San Lazaro Crematorium, Manila, the Philippines</span>.”
*Mortality*, 2023,
<https://doi.org/10.1080/13576275.2021.1885368>.</span>

</div>

<div id="ref-MIZUNO2000Land" class="csl-entry">

<span class="csl-left-margin">137.
</span><span class="csl-right-inline">MIZUNO, Asuka. “Land Tenure Reform
in Upper Colonial Burma.” *Southeast Asia: History and Culture*, 2000,
<https://doi.org/10.5512/sea.2000.105>.</span>

</div>

<div id="ref-Brown2005Blindness" class="csl-entry">

<span class="csl-left-margin">138.
</span><span class="csl-right-inline">Brown, Ian. “‘Blindness Which We
Mistake for Sight’: British Officials and the Economic World of the
Cultivator in Colonial Burma.” *The Journal of Imperial and Commonwealth
History*, 2005, <https://doi.org/10.1080/03086530500123788>.</span>

</div>

<div id="ref-Maw2024Geographie" class="csl-entry">

<span class="csl-left-margin">139.
</span><span class="csl-right-inline">Maw, Thwe Thwe Lay, and Ducksu
Seo. “<span class="nocase">Historical geographies of grid city
development: Mandalay from Burma to Myanmar</span>.” *Journal of
Historical Geography*, 2024,
<https://doi.org/10.1016/j.jhg.2024.07.005>.</span>

</div>

<div id="ref-Zaw2024Precolonial" class="csl-entry">

<span class="csl-left-margin">140.
</span><span class="csl-right-inline">Zaw, Htet Thiha. “The Pre-Colonial
Roots of Colonial Coercion: Evidence from British Burma.” *Comparative
Political Studies*, 2024,
<https://doi.org/10.1177/00104140231204259>.</span>

</div>

<div id="ref-Lee1989Female" class="csl-entry">

<span class="csl-left-margin">141.
</span><span class="csl-right-inline">Lee, Sharon M. “Female Immigrants
and Labor in Colonial Malaya: 1860-1947.” *International Migration
Review*, 1989, <https://doi.org/10.2307/2546263>.</span>

</div>

<div id="ref-Wong2025Governing" class="csl-entry">

<span class="csl-left-margin">142.
</span><span class="csl-right-inline">Wong, Wei Chin.
*<span class="nocase">Governing Chinese Secret Societies in Colonial
British Malaya, 1786-1900</span>*. Cambridge Imperial; Post-Colonial
Studies, 2025, <https://doi.org/10.1007/978-3-031-52599-5>.</span>

</div>

<div id="ref-Huff1992Sharecroppers" class="csl-entry">

<span class="csl-left-margin">143.
</span><span class="csl-right-inline">Huff, W. G. “Sharecroppers, Risk,
Management, and Chinese Estate Rubber Development in Interwar British
Malaya.” *Economic Development and Cultural Change*, 1992,
<https://doi.org/10.1086/451975>.</span>

</div>

<div id="ref-Mahanty2022Rubber" class="csl-entry">

<span class="csl-left-margin">144.
</span><span class="csl-right-inline">Mahanty, Sango.
“<span class="nocase">Rubber in French Indochina</span>.” *Unsettled
Frontiers*, 2022,
<https://doi.org/10.7591/cornell/9781501761478.003.0002>.</span>

</div>

<div id="ref-Hon2026French" class="csl-entry">

<span class="csl-left-margin">145.
</span><span class="csl-right-inline">Hon, Huynh Trung, and Pham Duc
Thuan. “<span class="nocase">The French Colonial Healthcare System in
Cochinchina (Indochina) During the Colonial Period: Modernization or a
Colonial Tool?</span>” *International Journal of Research and Innovation
in Social Science*, 2026,
<https://doi.org/10.47772/ijriss.2026.100300071>.</span>

</div>

<div id="ref-Villiers1994Vanishing" class="csl-entry">

<span class="csl-left-margin">146.
</span><span class="csl-right-inline">Villiers, John.
“<span class="nocase">The Vanishing Sandalwood of Portuguese
Timor</span>.” *Itinerario*, 1994,
<https://doi.org/10.1017/s0165115300022518>.</span>

</div>

<div id="ref-Kammen2025Colonial" class="csl-entry">

<span class="csl-left-margin">147.
</span><span class="csl-right-inline">Kammen, Douglas, and Laura S.
Meitzner Yoder. “<span class="nocase">11 Colonial Concessions: The
Antinomies of Land Policy in Portuguese Timor</span>.” *Colonial Land
Legacies in the Portuguese-Speaking World*, 2025,
<https://doi.org/10.1515/9781773856353-016>.</span>

</div>

<div id="ref-Hd1996Population" class="csl-entry">

<span class="csl-left-margin">148.
</span><span class="csl-right-inline">Hd., J.
“<span class="nocase">Population and Development Review — Vietnamese
casualties during.the American war</span>.” *Population*, 1996,
<https://doi.org/10.3917/popu.p1996.51n4-5.1068>.</span>

</div>

<div id="ref-Merli1998Mortality" class="csl-entry">

<span class="csl-left-margin">149.
</span><span class="csl-right-inline">Merli, M. Giovanna. “Mortality in
Vietnam, 1979–1989.” *Demography*, 1998,
<https://doi.org/10.2307/3004042>.</span>

</div>

<div id="ref-Thrift1985Cities" class="csl-entry">

<span class="csl-left-margin">150.
</span><span class="csl-right-inline">Thrift, N J, and D K Forbes.
“Cities, Socialism and War: Hanoi, Saigon and the Vietnamese Experience
of Urbanisation.” *Environment and Planning D: Society and Space*, 1985,
<https://doi.org/10.1068/d030279>.</span>

</div>

<div id="ref-Pholsena2012Transformative" class="csl-entry">

<span class="csl-left-margin">151.
</span><span class="csl-right-inline">Pholsena, Vatthana. “The
(Transformative) Impacts of the Vietnam War and the Communist Revolution
in a Border Region in Southeastern Laos.” *War & Society*, 2012,
<https://doi.org/10.1179/0729247312z.0000000008>.</span>

</div>

<div id="ref-Walque2005Selective" class="csl-entry">

<span class="csl-left-margin">152.
</span><span class="csl-right-inline">Walque, Damien.
“<span class="nocase">Selective Mortality During the Khmer Rouge Period
in Cambodia</span>.” *Population and Development Review*, 2005,
<https://doi.org/10.1111/j.1728-4457.2005.00069.x>.</span>

</div>

<div id="ref-Scornet2001Example" class="csl-entry">

<span class="csl-left-margin">153.
</span><span class="csl-right-inline">Scornet, C.
“<span class="nocase">An Example of Coercive Fertility Reduction, as
seen in the Region of the Red River Delta in Viet Nam Population, 2,
2000)</span>.” *Population*, 2001,
<https://doi.org/10.3917/popu.p2001.13n2.0134>.</span>

</div>

<div id="ref-Phan2014Internal" class="csl-entry">

<span class="csl-left-margin">154.
</span><span class="csl-right-inline">Phan, Ly.
“<span class="nocase">Internal Migration and the Renovation-era
Fertility Decline in Vietnam</span>.” *Population Review*, 2014,
<https://doi.org/10.1353/prv.2014.0000>.</span>

</div>

<div id="ref-Schulze2024East" class="csl-entry">

<span class="csl-left-margin">155.
</span><span class="csl-right-inline">Schulze, Kirsten E. “The East
Timor Conflict, 1975–1999.” *Contesting Indonesia*, 2024,
<https://doi.org/10.7591/cornell/9781501777660.003.0004>.</span>

</div>

<div id="ref-Damaledo2018Divided" class="csl-entry">

<span class="csl-left-margin">156.
</span><span class="csl-right-inline">Damaledo, Andrey.
*<span class="nocase">Divided Loyalties: Displacement, belonging and
citizenship among East Timorese in West Timor</span>*. ANU Press, 2018,
<https://doi.org/10.22459/dl.09.2018>.</span>

</div>

<div id="ref-McWilliam2015Rural" class="csl-entry">

<span class="csl-left-margin">157.
</span><span class="csl-right-inline">McWilliam, Andrew.
“<span class="nocase">Rural–Urban Inequalities and Migration in
Timor-Leste</span>.” *A New Era?: Timor-Leste After the UN*, 2015,
<https://doi.org/10.22459/ne.09.2015.15>.</span>

</div>

<div id="ref-Saikia2011Investigation" class="csl-entry">

<span class="csl-left-margin">158.
</span><span class="csl-right-inline">Saikia, Udoy, et al.
“Investigation into the Population Growth and Its Implications for
Primary Schooling in Timor-Leste by 2020.” *Asia Pacific Viewpoint*,
2011, <https://doi.org/10.1111/j.1467-8373.2011.01450.x>.</span>

</div>

<div id="ref-Cheung1989Beyond" class="csl-entry">

<span class="csl-left-margin">159.
</span><span class="csl-right-inline">Cheung, Paul P. L.
“<span class="nocase">Beyond demographic transition: Industrialization
and population change in Singapore</span>.” *Asia-Pacific Population
Journal*, 1989, <https://doi.org/10.18356/29582b71-en>.</span>

</div>

<div id="ref-SweeHock1967Fertility" class="csl-entry">

<span class="csl-left-margin">160.
</span><span class="csl-right-inline">Swee-Hock, Saw. “Fertility
Differentials in Early Postwar Malaya.” *Demography*, 1967,
<https://doi.org/10.2307/2060305>.</span>

</div>

<div id="ref-SweeHock1989Muslim" class="csl-entry">

<span class="csl-left-margin">161.
</span><span class="csl-right-inline">Swee-Hock, Saw.
“<span class="nocase">Muslim fertility transition: The case of the
Singapore Malays</span>.” *Asia-Pacific Population Journal*, 1989,
<https://doi.org/10.18356/2fc1bbf1-en>.</span>

</div>

<div id="ref-DaVanzo1982Anatomy" class="csl-entry">

<span class="csl-left-margin">162.
</span><span class="csl-right-inline">DaVanzo, Julie, and J. Haaga.
“Anatomy of a Fertility Decline: Peninsular Malaysia, 1950-1976.”
*Population Studies*, 1982, <https://doi.org/10.2307/2174051>.</span>

</div>

<div id="ref-Goldstein1973Interrelations" class="csl-entry">

<span class="csl-left-margin">163.
</span><span class="csl-right-inline">Goldstein, Sidney. “Interrelations
Between Migration and Fertility in Thailand.” *Demography*, 1973,
<https://doi.org/10.2307/2060815>.</span>

</div>

<div id="ref-Goldstein1978Migration" class="csl-entry">

<span class="csl-left-margin">164.
</span><span class="csl-right-inline">Goldstein, Sidney. “Migration and
Fertility in Thailand, 1960-1970.” *Canadian Studies in Population*,
1978, <https://doi.org/10.25336/p6g89h>.</span>

</div>

<div id="ref-Guest1998Assessing" class="csl-entry">

<span class="csl-left-margin">165.
</span><span class="csl-right-inline">Guest, Philip.
“<span class="nocase">Assessing the Consequences of Internal Migration:
Methodological Issues and a Case Study on Thailand Based on Longitudinal
Household Survey Data</span>.” *Migration, Urbanization, and
Development: New Directions and Issues*, 1998,
<https://doi.org/10.1007/978-94-011-4852-8_9>.</span>

</div>

<div id="ref-Kiettikunwong2022Preparing" class="csl-entry">

<span class="csl-left-margin">166.
</span><span class="csl-right-inline">Kiettikunwong, Narong.
“<span class="nocase">Preparing the Population for an Aging Society in
Thailand</span>.” *Global Encyclopedia of Public Administration, Public
Policy, and Governance*, 2022,
<https://doi.org/10.1007/978-3-030-66252-3_3729>.</span>

</div>

<div id="ref-McNicoll1968Internal" class="csl-entry">

<span class="csl-left-margin">167.
</span><span class="csl-right-inline">McNicoll, Geoffrey.
“<span class="nocase">Internal Migration in Indonesia: Descriptive
Notes</span>.” *Indonesia*, 1968,
<https://doi.org/10.2307/3350764>.</span>

</div>

<div id="ref-McNicoll1969Migration" class="csl-entry">

<span class="csl-left-margin">168.
</span><span class="csl-right-inline">McNicoll, Geoffrey.
“<span class="nocase">Net Migration Between Java and the Outer
Islands</span>.” *Bulletin of Indonesian Economic Studies*, 1969,
<https://doi.org/10.1080/00074916912331331362>.</span>

</div>

<div id="ref-Arndt1990Indonesia" class="csl-entry">

<span class="csl-left-margin">169.
</span><span class="csl-right-inline">Arndt, H. W. “Indonesia. The
Transmigration Program in Perspective.” *Population Studies*, 1990,
<https://doi.org/10.1080/0032472031000144546>.</span>

</div>

<div id="ref-Wijst1985Transmigration" class="csl-entry">

<span class="csl-left-margin">170.
</span><span class="csl-right-inline">Van Der Wijst, Ton.
“Transmigration in Indonesia: An Evaluation of a Population
Redistribution Policy.” *Population Research and Policy Review*, 1985,
<https://doi.org/10.1007/bf00125539>.</span>

</div>

<div id="ref-A2022Second" class="csl-entry">

<span class="csl-left-margin">171.
</span><span class="csl-right-inline">Utomo A, Setyonaluri D, Ananta A.
“A Second Demographic Transition in Indonesia?” *Peer-Reviewed Journal*,
2022, <https://doi.org/10.1007/s42379-022-00115-y>.</span>

</div>

<div id="ref-Wilonoyudho2017Urbanizati" class="csl-entry">

<span class="csl-left-margin">172.
</span><span class="csl-right-inline">Wilonoyudho, Saratri.
“<span class="nocase">Urbanization and Regional Imbalances in
Indonesia</span>.” *Indonesian Journal of Geography*, 2017,
<https://doi.org/10.22146/ijg.13039>.</span>

</div>

<div id="ref-Setiadi2022Spatial" class="csl-entry">

<span class="csl-left-margin">173.
</span><span class="csl-right-inline">Setiadi, Hafid, et al. “A Spatial
Political-Economic Review on Urban Growth in Java Under Economic
Liberalization of Dutch Colonialism During the 19th Century.”
*Indonesian Journal of Geography*, 2022,
<https://doi.org/10.22146/ijg.60550>.</span>

</div>

<div id="ref-Zoysa2021Wickedness" class="csl-entry">

<span class="csl-left-margin">174.
</span><span class="csl-right-inline">Zoysa, Rapti Siriwardane-de, et
al. “<span class="nocase">The ‘wickedness’ of governing land subsidence:
Policy perspectives from urban Southeast Asia</span>.” *PLOS ONE*, 2021,
<https://doi.org/10.1371/journal.pone.0250208>.</span>

</div>

<div id="ref-Abueva1961Philippine" class="csl-entry">

<span class="csl-left-margin">175.
</span><span class="csl-right-inline">Abueva, Jose V.
“<span class="nocase">Philippine Demography: Population Growth and
Manpower in the Philippines</span>.” *Philippine Studies: Historical and
Ethnographic Viewpoints*, 1961,
<https://doi.org/10.13185/2244-1638.2977>.</span>

</div>

<div id="ref-Hackenberg2019Recent" class="csl-entry">

<span class="csl-left-margin">176.
</span><span class="csl-right-inline">Hackenberg, Robert A., and Henry
F. Magalit. “<span class="nocase">Recent Trends in Philippine Fertility:
The Advancing Transition, 1970-1975</span>.” *Demographic Responses to
Development*, 2019, <https://doi.org/10.4324/9780429050046-2>.</span>

</div>

<div id="ref-Hiday1978Migration" class="csl-entry">

<span class="csl-left-margin">177.
</span><span class="csl-right-inline">Hiday, Virginia A. “Migration,
Urbanization, and Fertility in the Philippines.” *International
Migration Review*, 1978, <https://doi.org/10.2307/2545549>.</span>

</div>

<div id="ref-Jensen2004Does" class="csl-entry">

<span class="csl-left-margin">178.
</span><span class="csl-right-inline">Jensen, Eric, and Dennis Ahlburg.
“Why Does Migration Decrease Fertility? Evidence from the Philippines.”
*Population Studies*, 2004,
<https://doi.org/10.1080/0032472042000213686>.</span>

</div>

<div id="ref-Tigno2006Migration" class="csl-entry">

<span class="csl-left-margin">179.
</span><span class="csl-right-inline">Tigno, Jorge V.
“<span class="nocase">Migration and Violent Conflict in
Mindanao</span>.” *Population Review*, 2006,
<https://doi.org/10.1353/prv.2006.0013>.</span>

</div>

<div id="ref-Boquet2017Spatial" class="csl-entry">

<span class="csl-left-margin">180.
</span><span class="csl-right-inline">Boquet, Yves.
“<span class="nocase">Spatial Structures of the Philippines:
Urbanization and Regional Inequalities</span>.” *Springer Geography*,
2017, <https://doi.org/10.1007/978-3-319-51926-5_14>.</span>

</div>

<div id="ref-Malaque2007Urbanizati" class="csl-entry">

<span class="csl-left-margin">181.
</span><span class="csl-right-inline">Malaque, Isidoro R., and Makoto
Yokohari. “<span class="nocase">Urbanization process and the changing
agricultural landscape pattern in the urban fringe of Metro Manila,
Philippines</span>.” *Environment and Urbanization*, 2007,
<https://doi.org/10.1177/0956247807076782>.</span>

</div>

<div id="ref-Myint1991Recent" class="csl-entry">

<span class="csl-left-margin">182.
</span><span class="csl-right-inline">Myint, Nyan.
“<span class="nocase">Recent levels and trends of fertility and
mortality in Myanmar</span>.” *Asia-Pacific Population Journal*, 1991,
<https://doi.org/10.18356/013e2459-en>.</span>

</div>

<div id="ref-GrundyWarr2013Myanmar" class="csl-entry">

<span class="csl-left-margin">183.
</span><span class="csl-right-inline">Grundy‐Warr, Carl.
“<span class="nocase">Myanmar/Burma, migration 1962 to present</span>.”
*The Encyclopedia of Global Human Migration*, 2013,
<https://doi.org/10.1002/9781444351071.wbeghm381>.</span>

</div>

<div id="ref-Wai2024Maternal" class="csl-entry">

<span class="csl-left-margin">184.
</span><span class="csl-right-inline">Wai, Myint Myint, et al.
“<span class="nocase">Maternal mortality and fertility in Myanmar: State
of the art</span>.” *International Journal of Population Studies*, 2024,
<https://doi.org/10.18063/ijps.v5i1.1029>.</span>

</div>

<div id="ref-Jones2018Some" class="csl-entry">

<span class="csl-left-margin">185.
</span><span class="csl-right-inline">Jones, Gavin W.
“<span class="nocase">Some conceptual and methodological issues in
studying urbanization in Southeast Asia</span>.” *Routledge Handbook of
Urbanization in Southeast Asia*, 2018,
<https://doi.org/10.4324/9781315562889-9>.</span>

</div>

<div id="ref-Chalermpong2018Transporta" class="csl-entry">

<span class="csl-left-margin">186.
</span><span class="csl-right-inline">Chalermpong, Saksith.
“<span class="nocase">Transportation development and urbanization in the
Bangkok metropolitan region</span>.” *Routledge Handbook of Urbanization
in Southeast Asia*, 2018,
<https://doi.org/10.4324/9781315562889-26>.</span>

</div>

</div>
