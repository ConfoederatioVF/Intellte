Studies on Population
================
Aust Kätzchen
22 November 2026















- [Abstract](#abstract)
- [Background](#background)
  - [Regional Historiography and Evidentiary
    Foundations](#regional-historiography-and-evidentiary-foundations)
- [Methodology](#methodology)
  - [Three-Regime Partitioning and Dual Vector-Raster
    Masking](#three-regime-partitioning-and-dual-vector-raster-masking)
  - [Archaeological Ingestion, Radial Fields and
    Kriging](#archaeological-ingestion-radial-fields-and-kriging)
  - [Mass-Conserving Subadministrative GIS
    Disaggregation](#mass-conserving-subadministrative-gis-disaggregation)
  - [Settlement Gazetteer Saturation and Frontier
    Blending](#settlement-gazetteer-saturation-and-frontier-blending)
  - [Subadministrative Coverage Across
    Jurisdictions](#subadministrative-coverage-across-jurisdictions)
- [Testing and Validation](#testing-and-validation)
- [Results](#results)
  - [Holocene Expansion and Antique Zenith (10000BC to
    1000AD)](#holocene-expansion-and-antique-zenith-10000bc-to-1000ad)
  - [Mediaeval Contraction and Early Modern Recovery (1000AD to
    1950AD)](#mediaeval-contraction-and-early-modern-recovery-1000ad-to-1950ad)
  - [Post-1950 Demographic Transition and Urban Primacy (1950AD to
    2026AD)](#post-1950-demographic-transition-and-urban-primacy-1950ad-to-2026ad)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
  - [Regional Divergences and Historical
    Patterns](#regional-divergences-and-historical-patterns)
- [Appendix](#appendix)
  - [Archaeological Horizon Site Mass and Kriging
    Parameters](#archaeological-horizon-site-mass-and-kriging-parameters)
  - [Long-Run Pan-Regional Benchmark Series (10000BC to
    2025AD)](#long-run-pan-regional-benchmark-series-10000bc-to-2025ad)
  - [Cross-Frontier Blending and Biophysical Calibration
    Audit](#cross-frontier-blending-and-biophysical-calibration-audit)
  - [Geostatistical and Subadministrative Calibration
    Summary](#geostatistical-and-subadministrative-calibration-summary)
- [Sources](#sources)

# Abstract

Reconstructing long-run human settlement across North Africa, the Near
East, Anatolia, Cyprus, Transcaucasia, Iran and the Arabian Peninsula
requires reconciling twelve millennia of uneven archaeological survey
archives, classical epigraphic and papyrological censuses, Arabic
geographical itineraries, Ottoman and imperial fiscal registers and
modern national statistical schedules. Global gridded reconstructions
such as HYDE disaggregate national historical curves onto 5-arcminute
cells through continental suitability heuristics
[\[1\]](#ref-KleinGoldewijk2010)[\[2\]](#ref-KleinGoldewijk2011)[\[3\]](#ref-KleinGoldewijk2017).
Across the arid-to-Mediterranean belt stretching from the Atlantic coast
of Morocco to the Iranian Plateau and the Nubian Nile, where narrow
hydraulic floodplains, terraced mountain highlands, qanat piedmonts and
discrete desert oases abut vast hyper-arid interiors, continental
heuristics benefit from bottom-up regional calibration grounded in local
historical geography. HANDBOOK supplies this regional reconstruction
across a core 27-territory benchmark domain covering 12,60M km² (168.112
base 5-arcminute land cells, expanded to 204.015 active mask cells upon
incorporating Mauritania, Western Sahara and Sudan while transferring
Afghanistan to SARAY) from 10000BC to 2026AD.

HANDBOOK organises 31 indexed summary chapters (32 gazetteer modules
including early modern Transcaucasia) pairing demographic literature
reviews with coordinate-anchored settlement gazetteers. Pre-industrial
surfaces integrate 83.878 weighted domestic archaeological site-epoch
observations (83.857 in the base benchmark summary; 38.952 unique
jurisdiction-catalogued sites, 95,61% from regional registers and
monographs with zero crowd-sourced entries) across 3.416 scale-adaptive
hydrological catchments (1.948 active) and 834 cross-frontier
conditioning catchments, alongside 369.786 indexed chapter-settlement
records (370.939 raw records across all 32 modules; 124.399 unique
coordinate-anchored localities; 121.234 Stadestér-deduplicated) after
purging uniform placeholder tiers. To prevent isotropic blurring,
rectilinear Manhattan diamonds and exaggerated riverine halos outside
perennial alluvial basins, HANDBOOK pairs metric-isotropic radial
Euclidean distance fields with two-scale non-stationary Matérn
($\nu = 3/2$) residual kriging ($\tau_1 = 1,35$, raw $\tau_1 = 1,511$,
$\tau_2 = 2,9025$, R² = 0,9992 to 0,9994)
[\[4\]](#ref-PaciorekSchervish2006)[\[5\]](#ref-Palmisano2022NERD). From
1880AD to 2025AD, HANDBOOK disaggregates 29 historical pre-1950
divisions (Ottoman vilayets, 1897AD Russian Imperial Transcaucasia
guberniyas, Egyptian mudiriyas, Mandate districts and colonial North
African départements) and 2.629 rasterised modern ADM2 and ADM1 polygons
(2.699 matched polygons across 26 ISO3 jurisdictions) via pycnophylactic
dasymetric scaling across 65.864 unit-year checks with a worst-case
relative error of 5,85e-08
[\[6\]](#ref-Runfola2020GeoBoundaries)[\[7\]](#ref-Karpat1985Ottoman)[\[8\]](#ref-Troinitsky1905).

Across the Holocene, aggregate population within the core 27-territory
benchmark envelope grew from 1,15M in 10000BC to 10,60M by the close of
the Chalcolithic in 3200BC, rose through Bronze and Iron Age state
formation to 26,68M in 539BC and reached an antique and early Islamic
peak of 41,84M to 50,35M between 1AD and 1000AD. After
thirteenth-century Mongol campaigns, fourteenth-century Timurid
invasions and recurrent Black Death mortality lowered late mediaeval
regional numbers to 40,02M in 1500AD
[\[9\]](#ref-Borsch2005BlackDeath)[\[10\]](#ref-Pamuk2007BlackDeath),
gradual early modern recovery carried aggregate numbers past 64,20M by
1900AD. Post-1950 mortality decline and hydrocarbon urbanisation lifted
the core regional total above 593,70M by 2025AD, reshaping a landscape
historically anchored along the Nile, Mesopotamia, Anatolia and the
Yemen highlands into an archipelago of multi-million metropolitan
corridors.

<img src="figures/fig1_handbook_areal_coverage_hero.png" width="100%" style="display: block; margin: auto;" />

# Background

Any long-run demographic synthesis covering North Africa, Southwest Asia
and Transcaucasia confronts four structural problems that set this
macro-region apart from temperate Europe or East Asia. Over the past
half-century, world historical demographic tabulations led by McEvedy
and Jones, Maddison and Livi-Bacci established continental benchmarks by
assigning macro-regional trajectories to modern national envelopes
[\[11\]](#ref-McEvedyJones1978)[\[12\]](#ref-Maddison2001)[\[13\]](#ref-LiviBacci2007).
Klein Goldewijk and collaborators subsequently introduced spatially
explicit Holocene reconstructions in HYDE 3.1 and HYDE 3.2, allocating
national series onto 5-arcminute cells through coastlines, river
networks, soil suitability, elevation and urban-share kernels
[\[1\]](#ref-KleinGoldewijk2010)[\[2\]](#ref-KleinGoldewijk2011)[\[3\]](#ref-KleinGoldewijk2017).

Whilst global compilations provide consistent world totals, four
historical-geographical realities across HANDBOOK demand regional
calibration. First, carrying capacity across North Africa and Southwest
Asia exhibits sharper spatial contrast than almost any other continental
domain. Narrow perennial alluvial corridors in the Nile Valley, the Nile
Delta and the Tigris-Euphrates-Karun floodplain sustained rural
densities exceeding 40 to 100 inhabitants per km² in Antiquity and the
Middle Ages, sitting mere kilometres from hyper-arid limestone plateaus
and sand seas supporting fewer than 0,05 persons per km²
[\[14\]](#ref-Adams1981Heartland)[\[15\]](#ref-BagnallFrier1994)[\[16\]](#ref-Scheidel2001Death)[\[17\]](#ref-Giosan2025Morphodyna).
At the same time, major non-alluvial agricultural cores flourished
without large perennial rivers: rain-fed Mediterranean coastal plains
and terraced limestone hills in the Levant, Cyprus, Western Anatolia and
the Maghreb Tell; qanat-irrigated alluvial fans ringing the Alborz,
Zagros, Kopet Dag and Hindu Kush piedmonts
[\[18\]](#ref-Saatsaz2023Technology); and monsoon-watered mountain
terraces in the Yemen and Asir highlands between 1.200 and 2.600 metres
altitude. Applying uniform global fluvial weights or steep northern
elevation penalties distorts this geography, drawing artificial canyon
ribbons across Anatolia, Iran and Arabia while darkening populated
Armenian, Anatolian, Zagros and Yemeni uplands.

Second, urban networks and political cores relocated repeatedly across
twelve millennia. Epipalaeolithic and Neolithic sedentarisation
originated in the Levantine corridor, eastern Jordan, Upper Mesopotamia
and Central Anatolia between 18000BC and 6000BC
[\[19\]](#ref-Maher2012Twenty)[\[20\]](#ref-Finlayson2011Architectu)[\[21\]](#ref-Bogaard2017Agricultur)[\[22\]](#ref-Santana2021Multi),
before Chalcolithic and Bronze Age state formation concentrated urban
power in Lower Mesopotamia (Uruk, Ur, Nippur, Babylon), the Nile Valley
(Memphis, Thebes), Elam (Susa) and the Hittite and Levantine kingdoms
[\[23\]](#ref-Algaze2005Sumerian)[\[24\]](#ref-Ur2010Cycles)[\[25\]](#ref-Moeller2015Archaeolog)[\[26\]](#ref-Massa2020Landscape).
Classical Antiquity elevated Mediterranean ports and overland
metropolises (Alexandria, Antioch, Carthage, Ephesus, Palmyra and
Seleucia-Ctesiphon) into trans-regional hubs
[\[27\]](#ref-Mrozewicz2013Flavian)[\[28\]](#ref-Jimenez2022Food). The
Early Islamic Caliphate shifted demographic gravity toward Iraq
(Baghdad, Basra, Kufa, Samarra), Greater Khorasan (Nishapur, Rayy, Merv,
Herat), Kairouan and Fatimid Cairo
[\[29\]](#ref-Bosworth2007Historic)[\[30\]](#ref-Fenwick2020Ifriqiya),
before thirteenth-century Mongol campaigns, fourteenth-century Timurid
invasions and recurrent Black Death epidemics devastated Iraq, northern
Iran and Mamluk Egypt while reshaping Anatolian, Nubian and Maghrebi
frontiers
[\[9\]](#ref-Borsch2005BlackDeath)[\[10\]](#ref-Pamuk2007BlackDeath)[\[31\]](#ref-Katie2021Cities).
Early modern and twentieth-century shifts then propelled Istanbul,
Tehran, Cairo, Casablanca, Algiers, Khartoum, Riyadh, Dubai and Doha to
demographic prominence.

Third, historical documentation is fractured across incompatible
administrative boundaries and evidentiary traditions. Ancient counts
rely on archaeological tell surveys, settlement-area multipliers,
Egyptian nome censuses on papyrus and cuneiform rationing lists
[\[14\]](#ref-Adams1981Heartland)[\[15\]](#ref-BagnallFrier1994)[\[32\]](#ref-Palmisano2022Data)[\[33\]](#ref-BirchChapman2017Estimating).
Early modern numbers rest on sixteenth-century Ottoman cadastral
registers (*tahrir defters*) [\[34\]](#ref-Ozel2004Population),
nineteenth-century Ottoman imperial censuses (1831AD, 1881-1893AD and
1914AD)
[\[7\]](#ref-Karpat1985Ottoman)[\[35\]](#ref-Behar1995Ottoman)[\[36\]](#ref-Kabaday2024Nineteenth),
Muhammad Ali’s 1846-1848AD Egyptian census manuscripts
[\[37\]](#ref-Saleh2013Egypt)[\[38\]](#ref-Kumon2023Middle), the 1897AD
First General Census of the Russian Empire in Transcaucasia
[\[8\]](#ref-Troinitsky1905)[\[39\]](#ref-Amrahov2023Ethnic), and
French, British, Italian and Spanish colonial enumerations across North
Africa, Sudan and the Mandates
[\[40\]](#ref-Kateb2001Algeria)[\[41\]](#ref-Antonelli2024Accounting).
Modern totals rest on national statistical offices operating across
uneven census intervals, from quinquennial and register-based counts in
Turkey, Iran and Egypt to wartime projections in Syria, Iraq, Yemen,
Libya and Sudan
[\[42\]](#ref-AbbasiShavazi2009Iran)[\[43\]](#ref-Fargues2011GCC)[\[44\]](#ref-CourbageTodd2011)[\[45\]](#ref-Cetorelli2014Effect).

Fourth, cross-border comparability requires continuous integration with
neighbouring regional studies. HANDBOOK shares 3.900 kilometres of
mountainous, steppe and desert frontiers with POLARIS across the Greater
Caucasus, with SARAY along the Kopet Dag and Amu Darya, with INDUS along
the Makran coast and with Sahelian and Nile-corridor studies across
Mauritania and Sudan. Under Operation Viscount 2.0 territorial
harmonisation, Afghanistan was transferred to SARAY (whilst remaining
represented in the baseline historical synthesis where chapter series
overlap), and Mauritania, Western Sahara and Sudan (excluding South
Sudan) were integrated into HANDBOOK with mass-conserving cross-frontier
continuity. Reconciling both archaeological site conditioning and
5-arcminute population surfaces across these frontiers prevents
artificial demographic walls along modern international borders.

A fifth historiographical problem concerns the divergence between global
demographic syntheses and regional specialist literature. Global tables
assembled by McEvedy and Jones [\[11\]](#ref-McEvedyJones1978), Maddison
[\[12\]](#ref-Maddison2001) and Klein Goldewijk
[\[3\]](#ref-KleinGoldewijk2017) smooth away sub-regional contractions
and expansions, such as the differential severity of thirteenth-century
Mongol irrigation collapse in Lower Iraq relative to Anatolian
stability, or the gap between Tunisia’s early fertility decline and
Yemen’s prolonged demographic momentum
[\[10\]](#ref-Pamuk2007BlackDeath)[\[44\]](#ref-CourbageTodd2011).
Because global grids extrapolate modern sub-national administrative
shares back into the Holocene, they also misallocate antique and
mediaeval population toward twentieth-century hydrocarbon ports, canal
towns and planned capitals (Port Said, Ismailia, Tel Aviv, Abadan,
Dhahran, Riyadh, Dubai, Doha, Sumqayit, Nouakchott and New Cairo) that
either did not exist or remained tiny anchorages before 1850AD
[\[46\]](#ref-Eddisford2017Vernacular)[\[47\]](#ref-AlShehabi2026Labour).

Comparing HANDBOOK directly against HYDE 3.2 illustrates how regional
calibration alters both spatial geometry and mass balance. Whereas
uniform continental allocation distributes noticeable background
densities across modern Saharan road corridors and the Great Nafud
desert, HANDBOOK’s agro-ecological calibration and settlement filters
restrict pre-industrial Sahara and Rub’ al-Khali occupancy to discrete,
radially bounded oasis basins (Tafilalt, Touat, Wadi Draa, M’zab,
Fezzan, Siwa, Bahariya, Farafra, Dakhla, Kharga, Hail, Al-Qassim,
Al-Hasa and Wadi Hanifa)
[\[48\]](#ref-Hubschmann2010Inhabited)[\[49\]](#ref-Fenwick2022Medieval)[\[50\]](#ref-Bigon2022Tracing)[\[51\]](#ref-Passon2020Places),
restoring the 50- to 100-fold density gradient separating the Nile
floodplain and Yemen terraces from adjacent sand seas. Raising
mid-altitude terrain suitability across 600 to 2.550 metres similarly
restores historical carrying capacity to the Armenian Plateau, Eastern
Anatolia, the Zagros intermontane basins, Mount Lebanon and the
Rif-Atlas
[\[52\]](#ref-Lindsay2026Towards)[\[53\]](#ref-Renette2023Historical)[\[54\]](#ref-Mohammadifar2025Redefining).

## Regional Historiography and Evidentiary Foundations

Scholarship across North Africa, the Near East, Iran, Nubia and
Transcaucasia spans linguistic and archival traditions that seldom
intersect in quantitative syntheses. For prehistoric and Bronze Age
Southwest Asia, intensive pedestrian surveys in southern Mesopotamia
[\[14\]](#ref-Adams1981Heartland)[\[55\]](#ref-Marchetti2024Long)[\[56\]](#ref-Marchetti2019Rise),
Upper Mesopotamia
[\[24\]](#ref-Ur2010Cycles)[\[57\]](#ref-Ur2014Households)[\[58\]](#ref-McMahon2019Early)[\[59\]](#ref-Lawrence2021Urban),
the Levant
[\[5\]](#ref-Palmisano2022NERD)[\[60\]](#ref-Palmisano2019Holocene)[\[61\]](#ref-Manning2020Beyond)
and Anatolia
[\[62\]](#ref-Palmisano2017Confrontin)[\[63\]](#ref-Massa2017Change)[\[64\]](#ref-Osborne2020City)[\[65\]](#ref-Altinisik2022CTurkey)
have turned qualitative archaeological narratives into calibrated
radiocarbon and site-area series
[\[66\]](#ref-Roberts2017Human)[\[67\]](#ref-Borrell2015Synchronou). In
the Nile Valley and Delta, Egypt Exploration Society Delta inventories
and geomorphological surveys
[\[68\]](#ref-Love2003Questionin)[\[69\]](#ref-Toonen2021Hydro)[\[70\]](#ref-Ghoneim2024Egyptian)
complement Graeco-Roman papyrus household declarations (*kat’ oikian
apographai*) examined by Bagnall, Frier and Scheidel
[\[15\]](#ref-BagnallFrier1994)[\[16\]](#ref-Scheidel2001Death)[\[71\]](#ref-Bagnall2020Missing),
establishing tightly constrained mortality, fertility and urbanisation
parameters for the ancient Mediterranean, whilst bioarchaeological and
settlement studies extend the lower Nile record across Nubia and the
Middle Nile
[\[72\]](#ref-Moyne2023EcologicalFlexibility)[\[73\]](#ref-Guilbault2026EmbodimentAnd)[\[74\]](#ref-Nasreldein2026ContinuityChange).

For the mediaeval and early modern Islamic centuries, quantitative
historical demography combines Arabic geographical treatises and urban
itineraries (cross-checked strictly as secondary reference works against
[\[29\]](#ref-Bosworth2007Historic) and
[\[75\]](#ref-DumperStanley2007), alongside regional Islamic archaeology
in [\[76\]](#ref-Mokranova2025Material),
[\[77\]](#ref-Biezeveld2025Quantifyin) and
[\[78\]](#ref-Navruz2024Historical)) with Ottoman fiscal cadastres and
nineteenth-century imperial registers
[\[7\]](#ref-Karpat1985Ottoman)[\[34\]](#ref-Ozel2004Population)[\[35\]](#ref-Behar1995Ottoman)[\[79\]](#ref-McCarthy1983Muslims)[\[80\]](#ref-Bulut2022Portrait)[\[81\]](#ref-Morita2021).
In Egypt, Saleh’s digitisation of the 1846-1848AD individual-level
census manuscripts bridges Mamluk-Ottoman fiscal chronicles and the
British-era decennial series beginning in 1882AD
[\[37\]](#ref-Saleh2013Egypt)[\[38\]](#ref-Kumon2023Middle). Across
Transcaucasia, the 1897AD Russian Imperial Census
[\[8\]](#ref-Troinitsky1905) and provincial studies
[\[39\]](#ref-Amrahov2023Ethnic)[\[82\]](#ref-Ibishov2023Migrations)[\[83\]](#ref-Shafiyev2015Russian)[\[84\]](#ref-Taghiyeva2026Social)
link early nineteenth-century imperial annexation with Soviet All-Union
enumerations from 1926AD to 1989AD [\[85\]](#ref-Anderson1990Growth). In
the Maghreb, French Algerian quinquennial censuses starting in 1856AD
[\[40\]](#ref-Kateb2001Algeria), alongside Moroccan, Tunisian, Libyan,
Mauritanian and Sudanese colonial counts
[\[41\]](#ref-Antonelli2024Accounting)[\[86\]](#ref-Haas2022Migration)[\[87\]](#ref-Haas2025Intra),
anchor nineteenth- and twentieth-century reconstruction across both
coastal Tell plains and Saharan administrative territories.

Across the modern era, HANDBOOK integrates official micro- and
district-level statistical series from twenty-six national agencies with
Earth Observation settlement layers from the Global Human Settlement
Layer [\[88\]](#ref-Pesaresi2024GHSL). Combining census totals with
subadministrative vector geometries from geoBoundaries
[\[6\]](#ref-Runfola2020GeoBoundaries) permits mass-conserving spatial
allocation across every governorate, province, ilçe, shahrestan, markaz,
qadha and district, resolving contemporary metropolitan concentration in
Greater Cairo, Istanbul, Tehran, Baghdad, Riyadh, Casablanca, Algiers
and Dubai
[\[89\]](#ref-Baysal2022Urbanizati)[\[90\]](#ref-Annamoradnejad2024Influentia)[\[91\]](#ref-Taiema2023Urban)[\[92\]](#ref-Saidi2025Role)
while preserving historical continuity across the 1880AD to 1975AD
statistical transition.

# Methodology

## Three-Regime Partitioning and Dual Vector-Raster Masking

To preserve shifting historical polities without losing quantitative
comparability across epochs, HANDBOOK organises its 31 indexed summary
chapters (32 gazetteer modules including early modern Transcaucasia)
into a three-regime hierarchical partition covering 12,60M km² across
the core 27-territory benchmark domain (168.112 base 5-arcminute cells,
expanded to 204.015 active mask cells upon incorporating Mauritania,
Western Sahara and Sudan while transferring Afghanistan to SARAY) from
10000BC to 2026AD (Figure and Table ).

Regime I (Prehistoric Macro-Catchments, 10000BC to 3200BC) partitions
the domain in Chapter 1 into 17 biophysical basins reflecting
Epipalaeolithic, Neolithic and Chalcolithic ecological corridors across
the Levantine Corridor, Upper and Lower Mesopotamia, Nile Valley and
Delta, Anatolian plateaus, Zagros and Iranian interior basins,
Helmand-Sistan, Transcaucasia, Arabian fringes and the Green Sahara
oases
[\[66\]](#ref-Roberts2017Human)[\[93\]](#ref-Crassard2013Beyond)[\[94\]](#ref-Petrie2026Hills).

Regime II (Dynastic, Imperial, Mediaeval, Early Modern and Colonial
Polities, 3500BC to 1975AD) spans Chapters 2 through 16 alongside the
pre-modern Nubian, Sudanese and Mauritanian-Saharan modules (Chapters 26
through 29). Ancient Bronze and Iron Age chapters track
Sumer-Akkad-Babylonia-Assyria
[\[95\]](#ref-Allen2023Economic)[\[96\]](#ref-Chelazzi2026Emergence),
Pharaonic Egypt
[\[97\]](#ref-Kohler2017Developmen)[\[98\]](#ref-Willems2013Nomarchs)[\[99\]](#ref-Dabbs2025Mortality),
Hittite-Phoenician-Israelite-South Arabian territories
[\[100\]](#ref-Eshel2024Thousand)[\[101\]](#ref-Keswani1997Hierarchie)
and Elam-Urartu-Achaemenid-Bactrian lands before uniting the Classical
world in Chapter 6 (539BC to 632AD)
[\[102\]](#ref-Carlsen2022Roman)[\[103\]](#ref-Toumi2025Agricultur)[\[104\]](#ref-Zakrzewski2025Defining)
and the Early Islamic Caliphate in Chapter 7 (632AD to 1000AD).
Mediaeval and early modern chapters separate Near
Eastern-Iranian-Caucasian empires (Seljuk, Crusader, Georgian, Ilkhanid
and Timurid)
[\[105\]](#ref-Franklin2017Examining)[\[106\]](#ref-Yusif2025Reflection)
from Fatimid-Mamluk-Almohad-Marinid-Hafsid North Africa
[\[107\]](#ref-Sires2025Those)[\[108\]](#ref-John2022Urban)[\[109\]](#ref-Rapoport2007Women)
and Nubian-Sudanese kingdoms
[\[110\]](#ref-GonzalezRuibal2017SudansEastern), followed by dedicated
territorial partitions for the Ottoman Empire (1300AD to 1918AD)
[\[111\]](#ref-Hanedar2017Transporta), Safavid-Afsharid-Qajar Iran
(1501AD to 1925AD)
[\[112\]](#ref-Kondo2002Iranian)[\[113\]](#ref-Taji2026Most), Russian
Imperial Transcaucasia (1801AD to 1917AD), French-Spanish-Italian
Colonial North Africa (1830AD to 1975AD), Khedivate and British-Occupied
Egypt (1799AD to 1952AD), British and French Mandates in the Levant,
Iraq and Cyprus (1918AD to 1960AD)
[\[114\]](#ref-Greenshields2025Settlment)[\[115\]](#ref-Marom2021Jind)[\[116\]](#ref-Scott2001Mortality),
Anglo-Egyptian Sudan (1500AD to 1956AD), Colonial Mauritania and Spanish
Sahara (1500AD to 1960AD), and Arabian Peninsula state formation to
1971AD [\[117\]](#ref-AlKuwari2025Tribal).

Regime III (Modern National Censuses, 1917AD to 2026AD) comprises
Chapters 17 through 25 alongside Chapters 30 and 31 (modern Sudan and
Mauritania), partitioning contemporary countries and territories along
first-level administrative provinces (529 canonical provincial regions
across the core benchmark domain). Every chapter mask is emitted
simultaneously as a smooth WGS84 vector polygon dataset and a 4320 by
2160 5-arcminute pipeline raster, ensuring zero synthetic rectangular
cuts and zero starved micro-enclaves across all modules.

| Ch. | Chapter Title | Domain | Regions | Cities | Terminal Pop. |
|:---|:---|:---|:---|:---|:---|
| **1** | Prehistoric and Neolithic MENA, Iran and Afghanistan | 10000BC to 3200BC | 17 | 7966 | 10,6M |
| **2** | Ancient Mesopotamia to 539BC | 3500BC to 539BC | 5 | 2923 | 3,62M |
| **3** | Pharaonic Egypt to the Persian Conquest | 3200BC to 525BC | 6 | 1435 | 4,12M |
| **4** | Ancient Anatolia, the Levant and Arabia | 3200BC to 539BC | 10 | 6025 | 8,17M |
| **5** | Ancient Iran, Afghanistan and Transcaucasia | 3200BC to 330BC | 10 | 2270 | 9,38M |
| **6** | Hellenistic, Roman and Parthian-Sassanid Eras | 539BC to 632AD | 11 | 15862 | 41,84M |
| **7** | Early Islamic Caliphate (AD 632-1000) | 632AD to 1000AD | 10 | 56360 | 50,35M |
| **8** | Mediaeval Near East, Iran and Caucasia (1000-1500) | 1000AD to 1500AD | 8 | 66671 | 28,73M |
| **9** | Mediaeval North Africa (1000-1517) | 1000AD to 1517AD | 5 | 13787 | 11,28M |
| **10** | The Ottoman Empire in MENA and Anatolia (1300-1918) | 1300AD to 1918AD | 11 | 49463 | 26,5M |
| **11** | Safavid, Afsharid and Qajar Iran (1501-1925) | 1501AD to 1925AD | 5 | 21733 | 12,65M |
| **12** | Russian Conquest and Imperial Rule in Transcaucasia | 1801AD to 1917AD | 3 | 4875 | 6M |
| **13** | Colonial Rule in North Africa (1830-1975) | 1830AD to 1975AD | 6 | 11592 | 76k |
| **14** | Khedivate and British-Occupied Egypt (1799-1952) | 1799AD to 1952AD | 5 | 3000 | 21,5M |
| **15** | British and French Mandates in the Levant, Iraq and Cyprus | 1918AD to 1960AD | 6 | 10343 | 574k |
| **16** | Arabian Peninsula State Formation to 1971 | 1900AD to 1971AD | 6 | 5235 | 14,61M |
| **17** | Republic of Turkey after 1923 | 1923AD to 2026AD | 81 | 22177 | 85,66M |
| **18** | Iran after 1925 | 1925AD to 2026AD | 31 | 26392 | 89,8M |
| **19** | Transcaucasia in the Soviet and Post-Soviet Eras | 1917AD to 2026AD | 101 | 6067 | 16,92M |
| **20** | Syria, Lebanon, Jordan, Israel and Palestine after 1946 | 1946AD to 2026AD | 41 | 6386 | 54,8M |
| **21** | Iraq after 1932 | 1932AD to 2026AD | 18 | 4854 | 46,04M |
| **22** | Egypt after 1952 | 1952AD to 2026AD | 27 | 3072 | 116,5M |
| **23** | The Maghreb and Libya after Independence | 1951AD to 2026AD | 110 | 12559 | 103,8M |
| **24** | Cyprus after Independence (1960-present) | 1960AD to 2026AD | 5 | 433 | 1,36M |
| **25** | Arabian Peninsula after 1971 | 1971AD to 2026AD | 72 | 5250 | 94,8M |
| **26** | Ancient and Mediaeval Sudan and Nubia | 2500BC to 1821AD | 1 | 1072 | 0 |
| **27** | Mediaeval Mauritania and Western Sahara Corridor | 10000BC to 1500AD | 1 | 254 | 0 |
| **28** | Early Modern and Anglo-Egyptian Sudan | 1500AD to 1956AD | 1 | 987 | 0 |
| **29** | Colonial Mauritania and Spanish Western Sahara | 1500AD to 1960AD | 1 | 173 | 0 |
| **30** | Modern Sudan (1956 to 2026) | 1956AD to 2026AD | 1 | 474 | 0 |
| **31** | Modern Mauritania (1960 to 2026) | 1960AD to 2026AD | 1 | 96 | 0 |

Canonical 31-chapter HANDBOOK itinerary showing chronological spans,
territorial sub-regions, catalogued settlements and terminal benchmark
populations.

## Archaeological Ingestion, Radial Fields and Kriging

Pre-industrial spatial population surfaces in HANDBOOK rely on 83.878
weighted domestic archaeological site-epoch observations (83.857 in the
base summary; 38.952 unique jurisdiction-catalogued sites) compiled from
twelve scholarly and institutional repositories with zero reliance on
crowd-sourced databases: the Published Excavations Atlas (ArchAtlas,
26.766 domestic sites), the Pleiades Ancient World Gazetteer (30.185
regional and frontier sites), the Al-Thurayya Early Islamic Gazetteer
(2.501 settlements), the Egypt Exploration Society Delta Survey (785
sites), C-Turkey [\[65\]](#ref-Altinisik2022CTurkey), the Near East
Radiocarbon Dates database [\[32\]](#ref-Palmisano2022Data), the Digital
Atlas of the Roman Empire (809 sites), EAMENA regional field surveys,
UCL Central Asian Archaeological Landscapes records for northern
Afghanistan and Khorasan, curated monograph type-site catalogues and the
global radiocarbon baseline (2.250 domestic sites, giving a 37,27x
regional enrichment multiplier). Across all seven archaeological
jurisdictions (Turkey 4.729, Iran 4.054, Egypt 3.691, Levant-Iraq
11.383, Arabia 8.014, Maghreb 5.462 and Caucasus-Afghanistan 1.619),
regional registers and monograph catalogues supply 37.241 of 38.952
sites (95,61%), with global radiocarbon sites providing the remaining
4,39%.

Observations are aggregated onto 3.416 scale-adaptive domestic
HydroBASINS Level 6 catchments (1.948 active, tightened to $\le 4.800$
km² in settled basins and $\le 14.000$ km² in desert interiors; median
Voronoi radius 32,65 km, 90th percentile 38,86 km) plus 834
cross-frontier conditioning catchments imported across a 300 km belt
from POLARIS, SARAY, INDUS and JADE. Freeman-Tukey variance-stabilised
empirical Bayes intensities are solved across ten chronological horizons
via two-scale non-stationary Paciorek-Schervish Matérn ($\nu = 3/2$)
kriging [\[4\]](#ref-PaciorekSchervish2006):

$$\gamma(u) = c_0 + (1 - c_0)\left[1 - c_1\left(1 + \frac{\sqrt{3}\,u}{\tau_1}\right)\exp\left(-\frac{\sqrt{3}\,u}{\tau_1}\right) - c_2\left(1 + \frac{\sqrt{3}\,u}{\tau_2}\right)\exp\left(-\frac{\sqrt{3}\,u}{\tau_2}\right)\right]$$

where $u_{ij}$ denotes dimensionless geodesic Voronoi lag,
$\tau_1 = 1,35$ (global unclamped empirical $\tau_1 = 1,511$),
$\tau_2 = 2,9025$, $c_1 = 0,80$, $c_2 = 0,20$ and nugget ratio
$c_0 = 0,04$ (residual R² = 0,9992 to 0,9994 across all ten horizons).

Two geospatial refinements distinguish HANDBOOK’s physical substrata
from generic global models. First, all proximity fields (settlement
catchments, coastal corridors and fluvial distance bands) replace
4-neighbour Manhattan taxicab breadth-first search with exact
metric-isotropic radial Euclidean pixel distance
$\sqrt{\Delta r^2 + (\Delta c \cdot \cos\phi)^2}$, eliminating
rectilinear diamond halos around Saharan, Libyan, Arabian and Iranian
oases. Second, HANDBOOK applies a purely biophysical agro-ecological
calibration isolated strictly to its domain configuration. Rather than
enforcing uniform river concentration across all territories, perennial
fluvial alignment is concentrated within true hydraulic alluvial basins
(the Nile Valley and Delta, Tigris-Euphrates-Diyala-Karun, Kura-Aras and
Oxus-Helmand), whilst intermittent desert wadis and non-alluvial
Mediterranean, Anatolian, Levantine, Maghrebi, Iranian and Yemeni
rain-fed streams are damped. Mid-altitude terraced agricultural
highlands between 600 and 2.550 metres (Yemen and Asir, Armenia, Eastern
Anatolia, Zagros, Mount Lebanon and the Rif-Atlas) retain full
orographic suitability, whilst hyper-arid non-oasis highway tracks
lacking pre-industrial irrigation, grazing or documented settlements are
organically pruned without geometric bounding boxes.

## Mass-Conserving Subadministrative GIS Disaggregation

For the statistical era from 1880AD to 2025AD, HANDBOOK incorporates
historical and contemporary subadministrative GIS polygons paired with
official census enumerations across all countries and territories in
scope [\[6\]](#ref-Runfola2020GeoBoundaries). Historical pre-1950
divisions encompass 29 spatial units covering Ottoman Anatolian and
Levantine vilayets (1881-1893AD and 1914AD)
[\[7\]](#ref-Karpat1985Ottoman), 1897AD Russian Imperial Transcaucasia
guberniyas (Tiflis, Kutaisi, Baku, Elisabethpol, Erivan, Kars and
Batumi) [\[8\]](#ref-Troinitsky1905), 1882AD to 1947AD Egyptian
mudiriyas [\[37\]](#ref-Saleh2013Egypt), Mandate Palestine and Iraqi
liwas, British Cyprus districts, and colonial North African départements
and territories [\[40\]](#ref-Kateb2001Algeria). Modern
subadministrative polygons comprise 2.629 rasterised ADM2 and ADM1
divisions (out of 2.699 matched geoBoundaries units across 26 ISO3
jurisdictions in the enumeration summary) matched directly to official
schedules from TUIK (968 Turkish ilçes), SCI (379 Iranian shahrestans),
CAPMAS (296 Egyptian markaz/qism units), NSIA (355 Afghan districts),
COSIT (88 Iraqi qadhas), HCP (63 Moroccan provinces), ONS (44 Algerian
wilayas), INS (24 Tunisian governorates), GASTAT, CSO Yemen, NCSI Oman,
GeoStat, ArmStat, AzStat, CBS Israel, PCBS, CBS Syria, CAS Lebanon, DOS
Jordan, BSC Libya, CYSTAT and GCC statistical offices.

Every subadministrative polygon is rasterised using largest-to-smallest
painter sorting with centroid micro-enclave pinning (81 tiny urban
enclaves pinned, zero units starved) and applied to the 5-arcminute
population rasters via strictly pycnophylactic (mass-conserving)
dasymetric disaggregation:

$$\hat{p}_i(t) = P_k(t) \cdot \frac{w_i(t)}{\sum_{j \in \Omega_k} w_j(t)}, \qquad \sum_{i \in \Omega_k} \hat{p}_i(t) = P_k(t)$$

where $P_k(t)$ is the official enumerated (or log-linearly bracketed)
population of subadministrative unit $k$ in year $t$, $\Omega_k$ is the
set of valid 5-arcminute land cells inside polygon $k$, and $w_i(t)$ is
the underlying radial kriged rural suitability weight (transitioning to
cleaned Global Human Settlement Layer satellite weights from 1975AD
onward so sprawling Saharan and Arabian administrative provinces
concentrate crisply inside actual oases and metropolitan cores)
[\[88\]](#ref-Pesaresi2024GHSL).

## Settlement Gazetteer Saturation and Frontier Blending

Settlement trajectories across all modules were built via a four-wave
saturation protocol combining full-row official national census
schedules with measured-area archaeological and historical urban corpora
[\[5\]](#ref-Palmisano2022NERD)[\[32\]](#ref-Palmisano2022Data)[\[55\]](#ref-Marchetti2024Long)[\[65\]](#ref-Altinisik2022CTurkey)[\[118\]](#ref-Altaweel2015Evaluating)
(supplemented strictly as secondary reference checks by
[\[29\]](#ref-Bosworth2007Historic) and
[\[75\]](#ref-DumperStanley2007)). This yields 369.786 indexed
settlement entries across the 31 summary chapters (370.939 raw chapter
records across all 32 gazetteer modules including early modern
Transcaucasia; 124.399 unique coordinate-anchored settlements; 121.234
Stadestér-deduplicated) alongside longitudinal pre-census backfill
honouring explicit foundation years on nineteenth- and twentieth-century
canal, oil and planned towns (Khartoum 1821, Port Said 1859, Ismailia
1863, Tel Aviv 1909, Abadan 1909, Dhahran 1938, Ahmadi 1946, Sumqayit
1949, Nouakchott 1957, Jubail 1975 and New Cairo 2000), and sub-region
gap hunting. Fuzzy variant-spelling deduplication within 25 km
eliminated transliteration doublets across Arabic, Persian, Turkish,
Hebrew, Greek, Armenian and Georgian scripts.

To guarantee continuous composition into continental grids alongside
adjacent Operation Viscount studies, pre-1975 benchmark rasters undergo
non-blurring 2D screened-Laplace multiplicative frontier harmonisation
across narrow border ribbons (18 to 20 pixels) along the Greater
Caucasus (bordering POLARIS), Kopet Dag and Amu Darya (bordering SARAY),
and Makran and Sahelian corridors (bordering INDUS and sub-Saharan
studies), preserving interior subadministrative mass conservation and
high-frequency valley texture.

## Subadministrative Coverage Across Jurisdictions

A central contribution of HANDBOOK is the systematic integration of
subadministrative spatial divisions rather than relying on national
totals alone. In pre-1950 statistical benchmarks, historical polygons
capture 29 administrative jurisdictions: Ottoman Anatolian, Levantine
and Mesopotamian vilayets enumerated in the 1881-1893AD and 1914AD
imperial censuses [\[7\]](#ref-Karpat1985Ottoman); the seven
Transcaucasian guberniyas and oblasts of the 1897AD Russian Imperial
Census (Tiflis, Kutaisi, Baku, Elisabethpol, Erivan, Kars and Batumi)
[\[8\]](#ref-Troinitsky1905); Egyptian mudiriyas and governorates from
1882AD to 1947AD [\[37\]](#ref-Saleh2013Egypt); Mandate Palestine
sub-districts (1922AD, 1931AD and 1945AD) and Iraqi liwas (1920AD and
1947AD); British Cyprus districts (1881AD to 1960AD); and French
Algerian départements (Algiers, Oran, Constantine and the Territoires du
Sud) alongside protectorate regions of Tunisia, Morocco and Italian
Libya [\[40\]](#ref-Kateb2001Algeria).

For the modern census era, Table summarises the 2.699 matched second-
and first-level administrative polygons (2.629 actively rasterised in
the core benchmark run) paired with official national enumerations
across 26 ISO3 jurisdictions [\[6\]](#ref-Runfola2020GeoBoundaries).
Painter-sorted largest-to-smallest rasterisation on the 5-arcminute grid
ensures that small high-density urban municipalities (such as central
Cairo qisms, Istanbul ilçes, Beirut, Bahraini governorates and coastal
Gaza districts) retain dedicated raster cells (81 micro-enclaves
explicitly pinned) without being overwritten by surrounding rural
provinces.

| Territory                | GIS Tier | Matched Units | Censuses | Census Span      |
|:-------------------------|:---------|:--------------|:---------|:-----------------|
| **Turkey**               | ADM2     | 968           | 8        | 1990AD to 2023AD |
| **Iran**                 | ADM2     | 379           | 5        | 1996AD to 2023AD |
| **Afghanistan**          | ADM2     | 355           | 3        | 1979AD to 2020AD |
| **Egypt**                | ADM2     | 296           | 5        | 1986AD to 2023AD |
| **Saudi Arabia**         | ADM2     | 136           | 4        | 1992AD to 2022AD |
| **Iraq**                 | ADM2     | 88            | 5        | 1977AD to 2024AD |
| **Azerbaijan**           | ADM2     | 78            | 32       | 1959AD to 2026AD |
| **Morocco**              | ADM2     | 63            | 4        | 1994AD to 2024AD |
| **Georgia**              | ADM2     | 61            | 26       | 1959AD to 2026AD |
| **Oman**                 | ADM2     | 53            | 4        | 1993AD to 2020AD |
| **Algeria**              | ADM2     | 44            | 4        | 1977AD to 2008AD |
| **Tunisia**              | ADM1     | 24            | 5        | 1984AD to 2024AD |
| **Lebanon**              | ADM2     | 21            | 5        | 1970AD to 2017AD |
| **Yemen**                | ADM1     | 21            | 2        | 1994AD to 2004AD |
| **Libya**                | ADM1     | 17            | 2        | 2006AD to 2020AD |
| **Palestine**            | ADM2     | 16            | 4        | 1997AD to 2023AD |
| **Israel**               | ADM2     | 14            | 5        | 1983AD to 2021AD |
| **Syria**                | ADM1     | 13            | 4        | 1981AD to 2021AD |
| **Jordan**               | ADM1     | 12            | 5        | 1994AD to 2021AD |
| **Armenia**              | ADM1     | 11            | 17       | 1959AD to 2025AD |
| **United Arab Emirates** | ADM1     | 7             | 8        | 1980AD to 2023AD |
| **Qatar**                | ADM1     | 6             | 6        | 1986AD to 2020AD |
| **Kuwait**               | ADM1     | 6             | 4        | 1995AD to 2021AD |
| **Cyprus**               | ADM1     | 5             | 5        | 1982AD to 2021AD |
| **Bahrain**              | ADM1     | 4             | 4        | 2001AD to 2024AD |
| **Western Sahara**       | ADM1     | 1             | 4        | 1994AD to 2024AD |

Matched modern subadministrative GIS polygons and census benchmark spans
disaggregated pycnophylactically across 26 ISO3 jurisdictions (27
territories including Northern Cyprus).

Because every subadministrative unit $k$ obeys
$\sum_{i \in \Omega_k} \hat{p}_i(t) = P_k(t)$ within IEEE 754 float32
rounding tolerance, areal scaling preserves both sub-national
urban-rural balances and exact national census totals across all 83
benchmark years from 1880AD to 2025AD. When paired with cleaned GHSL
built-up weights from 1975AD onward [\[88\]](#ref-Pesaresi2024GHSL),
sprawling arid provinces such as Tamanrasset, Adrar, Illizi, Kufra,
Al-Wadi al-Jadid and Northern Borders concentrate population inside
oasis municipalities and mining towns rather than smearing artificial
background density across uninhabited ergs and hammadas.

# Testing and Validation

Every stage of HANDBOOK underwent automated quantitative auditing and
direct optical inspection prior to release. All territorial masks passed
areal mask checks with zero starved units, zero rectangular bounding-box
cuts and 100% spatial containment of catalogued settlements. Across all
31 indexed summary chapters and 32 gazetteer modules (369.786 indexed
entries, 370.939 raw chapter records, 124.399 unique coordinate-anchored
localities and 121.234 Stadestér-deduplicated sites after purging
uniform placeholder tiers), automated exhaustiveness checks recorded
zero empty sub-regions, zero duplicate aliases within 25 km, zero
pre-foundation anachronisms and zero non-settlement monument strings.

<img src="figures/fig3_handbook_kriging_diagnostics.png" width="100%" style="display: block; margin: auto;" />

Geostatistical sharpness audits across all ten kriged horizons confirm
calibrated two-scale covariance structure (global unclamped
$\tau_1 = 1,511$, horizon range 1,483 to 1,543, calibrated effective
$\tau_1 = 1,35$, $\tau_2 = 2,9025$, residual R² = 0,9992 to 0,9994, mean
high-pass sharpness 0,33), zero uninhabitable wasteland mass leakage
(0,00% mass outside habitable land), strong log-correlation with
historical baseline suitability ($r = 0,83$) and bounded modern urban
backprojection (urban-core median ratio 1,44 against the 1,60 threshold;
prehistoric 95th-percentile ratio 1,21 against 1,65; Figure ). Weighted
least-squares residual kriging covariates further track long-run
ecological diffusion: fluvial weight $\beta_3$ declines monotonically
from 0,1018 in the Epipalaeolithic and Early Neolithic to 0,0415 in the
Early and Middle Bronze Age and 0,0100 from the Early Islamic horizon
onward, whilst coastal weight $\beta_4$ tapers from 0,1011 to 0,0166 by
the Ottoman-Safavid-Qajar horizon. Inter-region border checks across 30
benchmark pairs spanning POLARIS, SARAY, INDUS and JADE confirm zero
seam cliffs (cross-frontier median log10 steps below 0,35 dex,
95th-percentile steps below 0,85 dex and aligned boundary cliffs under 8
pixels).

| Benchmark  | Hist. Units | Modern Units | Enumerated Mass | Max Unit Rel. Err. |
|:-----------|:------------|:-------------|:----------------|:-------------------|
| **1880AD** | 22          | 0            | 28,75M          | 7,8e-09            |
| **1900AD** | 29          | 0            | 45,89M          | 7,73e-09           |
| **1920AD** | 29          | 0            | 54,49M          | 4,21e-09           |
| **1940AD** | 19          | 0            | 45,87M          | 6,28e-09           |
| **1960AD** | 8           | 10           | 29,42M          | 2,14e-08           |
| **1980AD** | 0           | 195          | 43,82M          | 3,76e-08           |
| **1990AD** | 0           | 587          | 158,32M         | 5,39e-08           |
| **2000AD** | 0           | 708          | 206,29M         | 5,04e-08           |
| **2010AD** | 0           | 2129         | 438,42M         | 5,32e-08           |
| **2020AD** | 0           | 2561         | 534,92M         | 5,63e-08           |
| **2025AD** | 0           | 2561         | 576,31M         | 5,47e-08           |

Representative benchmark years of strictly mass-conserving
subadministrative dasymetric disaggregation across 65.864 unit-year
checks (100% pass below 0,01% relative error).

Pycnophylactic mass conservation held across all 83 disaggregated
benchmark years from 1880AD to 2025AD (Table ). Across 65.864 individual
unit-year evaluations covering up to 2.561 contemporary
subadministrative polygons simultaneously (accounting for 576,31M
subadministratively disaggregated residents out of the 593,70M core
regional total in 2025AD), 100% of units matched their official
statistical target within float32 precision, with a global worst-case
relative error of 5,85e-08.

# Results

## Holocene Expansion and Antique Zenith (10000BC to 1000AD)

Long-run population within the core HANDBOOK benchmark envelope traced a
three-phase arc across the Holocene (Figure ). Between 10000BC and
3200BC, the transition from Natufian and Capsian foraging to Neolithic
village farming and Chalcolithic irrigation lifted aggregate numbers
nearly tenfold from 1,15M to 10,60M
[\[19\]](#ref-Maher2012Twenty)[\[20\]](#ref-Finlayson2011Architectu)[\[33\]](#ref-BirchChapman2017Estimating)[\[67\]](#ref-Borrell2015Synchronou).
Early demographic concentration clustered along the Levantine corridor,
Upper Mesopotamia, Central Anatolia and the Zagros piedmont
[\[21\]](#ref-Bogaard2017Agricultur)[\[60\]](#ref-Palmisano2019Holocene)[\[93\]](#ref-Crassard2013Beyond)
before fourth-millennium hydraulic intensification shifted demographic
weight onto the lower Mesopotamian and Nile floodplains
[\[5\]](#ref-Palmisano2022NERD)[\[14\]](#ref-Adams1981Heartland)[\[17\]](#ref-Giosan2025Morphodyna)[\[55\]](#ref-Marchetti2024Long).

<img src="figures/fig2_handbook_long_run_trajectories.png" width="100%" style="display: block; margin: auto;" />

During the Bronze and Iron Ages (3500BC to 539BC), irrigated alluvium
and Mediterranean dry-farming sustained the first enduring state
systems. Mesopotamian totals expanded from 955k in 3500BC to 3,62M by
the fall of Neo-Babylonia in 539BC
[\[23\]](#ref-Algaze2005Sumerian)[\[24\]](#ref-Ur2010Cycles)[\[56\]](#ref-Marchetti2019Rise)[\[57\]](#ref-Ur2014Households)[\[58\]](#ref-McMahon2019Early)[\[95\]](#ref-Allen2023Economic)[\[96\]](#ref-Chelazzi2026Emergence),
whilst Pharaonic Egypt rose from 1,03M at dynastic unification (3200BC)
to 4,13M on the eve of the Persian conquest (525BC)
[\[25\]](#ref-Moeller2015Archaeolog)[\[68\]](#ref-Love2003Questionin)[\[69\]](#ref-Toonen2021Hydro)[\[70\]](#ref-Ghoneim2024Egyptian)[\[97\]](#ref-Kohler2017Developmen)[\[98\]](#ref-Willems2013Nomarchs)[\[99\]](#ref-Dabbs2025Mortality).
Parallel demographic growth across Anatolia, the Levant and South Arabia
(reaching 8,17M by 539BC)
[\[26\]](#ref-Massa2020Landscape)[\[61\]](#ref-Manning2020Beyond)[\[62\]](#ref-Palmisano2017Confrontin)[\[63\]](#ref-Massa2017Change)[\[64\]](#ref-Osborne2020City)[\[100\]](#ref-Eshel2024Thousand)[\[101\]](#ref-Keswani1997Hierarchie)
and across Elam, Media, Persia, Urartu, Caucasia and Bactria (9,38M by
330BC)
[\[52\]](#ref-Lindsay2026Towards)[\[53\]](#ref-Renette2023Historical)[\[54\]](#ref-Mohammadifar2025Redefining)[\[94\]](#ref-Petrie2026Hills)
established a polycentric imperial landscape totalling 26,68M by the
Achaemenid unification.

Classical Antiquity and Late Antiquity (539BC to 632AD) raised the
domain to its pre-modern ceiling. Under Ptolemaic, Roman, Parthian,
Sassanid and Kushan administration, irrigated canal expansion in
Mesopotamia and Khuzestan [\[18\]](#ref-Saatsaz2023Technology),
intensive grain and olive estates across Roman North Africa and the
Levant
[\[27\]](#ref-Mrozewicz2013Flavian)[\[28\]](#ref-Jimenez2022Food)[\[103\]](#ref-Toumi2025Agricultur),
and urban networks anchored by Alexandria, Antioch, Carthage, Ephesus
and Ctesiphon elevated aggregate numbers past 41,84M by 632AD, despite
severe second-century Antonine and sixth-century Justinianic plague
shocks
[\[15\]](#ref-BagnallFrier1994)[\[16\]](#ref-Scheidel2001Death)[\[71\]](#ref-Bagnall2020Missing)[\[102\]](#ref-Carlsen2022Roman)[\[104\]](#ref-Zakrzewski2025Defining)[\[119\]](#ref-Mitchell2021Church).
Under the Rashidun, Umayyad and Abbasid Caliphates (632AD to 1000AD),
metropolitan growth in Baghdad, Fustat-Cairo, Damascus, Nishapur, Rayy
and Kairouan carried regional totals to a mediaeval crest of 50,35M in
1000AD
[\[29\]](#ref-Bosworth2007Historic)[\[30\]](#ref-Fenwick2020Ifriqiya)[\[76\]](#ref-Mokranova2025Material)[\[77\]](#ref-Biezeveld2025Quantifyin)[\[78\]](#ref-Navruz2024Historical).

## Mediaeval Contraction and Early Modern Recovery (1000AD to 1950AD)

Between 1000AD and 1500AD, compounding ecological, political and
epidemiological crises broke the antique demographic plateau. In Iraq
and eastern Iran, canal neglect followed by thirteenth-century Mongol
conquests and late fourteenth-century Timurid campaigns sharply reduced
irrigated acreage and urban populations [\[31\]](#ref-Katie2021Cities);
in Egypt and the Levant, the 1348AD Black Death and recurring Mamluk-era
pneumonic and bubonic outbreaks cut population by roughly a third to
two-fifths
[\[9\]](#ref-Borsch2005BlackDeath)[\[10\]](#ref-Pamuk2007BlackDeath)[\[108\]](#ref-John2022Urban)[\[109\]](#ref-Rapoport2007Women),
depressing combined mediaeval totals across Southwest Asia and North
Africa to 40,02M by 1500AD, even as trans-Saharan oasis corridors in
Wadi Draa, Tafilalt and the Middle Nile sustained active regional trade
[\[49\]](#ref-Fenwick2022Medieval)[\[50\]](#ref-Bigon2022Tracing)[\[72\]](#ref-Moyne2023EcologicalFlexibility)[\[73\]](#ref-Guilbault2026EmbodimentAnd)[\[74\]](#ref-Nasreldein2026ContinuityChange)[\[107\]](#ref-Sires2025Those)[\[110\]](#ref-GonzalezRuibal2017SudansEastern).

Sixteenth-century Ottoman consolidation across Anatolia, Syria, Egypt
and the Maghreb, paired with Safavid urban reconstruction in Iran,
initiated gradual recovery, though seventeenth-century climatic
instability and Celali unrest slowed Anatolian growth
[\[34\]](#ref-Ozel2004Population)[\[35\]](#ref-Behar1995Ottoman)[\[81\]](#ref-Morita2021)[\[112\]](#ref-Kondo2002Iranian)[\[120\]](#ref-Issawi1982Economic).
Sustained expansion resumed during the nineteenth century as steam
transport, quarantine administration, Nile perennial basin conversion
and export agriculture took hold
[\[36\]](#ref-Kabaday2024Nineteenth)[\[38\]](#ref-Kumon2023Middle)[\[111\]](#ref-Hanedar2017Transporta)[\[121\]](#ref-Ustaoglu2021Reconstruc).
Ottoman Anatolian, Levantine and Mesopotamian territories reached 26,50M
by 1918AD despite catastrophic First World War and Balkan War mortality
[\[7\]](#ref-Karpat1985Ottoman)[\[79\]](#ref-McCarthy1983Muslims)[\[80\]](#ref-Bulut2022Portrait);
Khedival and British-occupied Egypt expanded fivefold from 4,25M in
1799AD to 21,50M by 1952AD [\[37\]](#ref-Saleh2013Egypt); Safavid-Qajar
Iran rose from 6,35M in 1501AD to 12,65M by 1925AD
[\[113\]](#ref-Taji2026Most); Russian Imperial Transcaucasia climbed
from 1,77M in 1801AD to 6,00M by 1917AD
[\[8\]](#ref-Troinitsky1905)[\[39\]](#ref-Amrahov2023Ethnic)[\[82\]](#ref-Ibishov2023Migrations)[\[83\]](#ref-Shafiyev2015Russian)[\[84\]](#ref-Taghiyeva2026Social);
and colonial North Africa grew from 8,09M in 1830AD to more than 24,60M
by mid-century decolonisation
[\[40\]](#ref-Kateb2001Algeria)[\[41\]](#ref-Antonelli2024Accounting)[\[51\]](#ref-Passon2020Places)[\[86\]](#ref-Haas2022Migration)[\[87\]](#ref-Haas2025Intra).

## Post-1950 Demographic Transition and Urban Primacy (1950AD to 2026AD)

Since 1950AD, rapid mortality decline combined with sustained
mid-century fertility and hydrocarbon-financed urban infrastructure
transformed HANDBOOK from an agrarian macro-region of roughly 110,64M
inhabitants into a heavily urbanised domain exceeding 593,70M by 2025AD
(Table and Figure ). Egypt expanded from 21,50M in 1952AD to 116,50M in
2026AD whilst remaining tightly compressed along the Nile Valley and
Delta
[\[91\]](#ref-Taiema2023Urban)[\[122\]](#ref-Doignon2021Spatial)[\[123\]](#ref-Paredes2025Rural).
The Maghreb and Libya climbed from 24,60M in 1951AD to 103,80M despite
sharp late-twentieth-century fertility declines in Tunisia, Morocco and
Algeria
[\[44\]](#ref-CourbageTodd2011)[\[92\]](#ref-Saidi2025Role)[\[124\]](#ref-OuadahBedidi2013Fertility)[\[125\]](#ref-Conte2024Marriage).
Iran surged from 12,65M in 1925AD to 89,80M by 2026AD before recording
one of the steepest fertility transitions in modern demographic history
[\[42\]](#ref-AbbasiShavazi2009Iran)[\[90\]](#ref-Annamoradnejad2024Influentia)[\[126\]](#ref-Erfani2011Fertility)[\[127\]](#ref-Erfani2015Family).
Turkey expanded from 13,10M at the republic’s founding in 1923AD to
85,66M in 2026AD, concentrating heavily around Istanbul and the Marmara
corridor
[\[89\]](#ref-Baysal2022Urbanizati)[\[128\]](#ref-Alptekin2024Three).

| Census Module | Opening Total | Terminal Total | Annual Rate | Cities |
|:---|:---|:---|:---|:---|
| **Republic of Turkey after 1923** | 13,1M (1923AD) | 85,66M (2026AD) | 1,84% | 22177 |
| **Iran after 1925** | 12,65M (1925AD) | 89,8M (2026AD) | 1,96% | 26392 |
| **Transcaucasia in the Soviet and Post-Soviet Eras** | 6M (1917AD) | 16,92M (2026AD) | 0,96% | 6067 |
| **Syria, Lebanon, Jordan, Israel and Palestine after 1946** | 6,55M (1946AD) | 54,8M (2026AD) | 2,69% | 6386 |
| **Iraq after 1932** | 3,45M (1932AD) | 46,04M (2026AD) | 2,79% | 4854 |
| **Egypt after 1952** | 21,5M (1952AD) | 116,5M (2026AD) | 2,31% | 3072 |
| **The Maghreb and Libya after Independence** | 24,6M (1951AD) | 103,8M (2026AD) | 1,94% | 12559 |
| **Cyprus after Independence (1960-present)** | 574k (1960AD) | 1,36M (2026AD) | 1,32% | 433 |
| **Arabian Peninsula after 1971** | 14,6M (1971AD) | 94,8M (2026AD) | 3,46% | 5250 |

Modern Regime III national and regional demographic expansion across the
nine populated core census chapters of HANDBOOK.

Meanwhile, the Arabian Peninsula underwent the fastest structural
transformation in the domain, rising from 14,60M in 1971AD to 94,80M by
2026AD through dual engines: large-scale expatriate labour migration
into the Gulf Cooperation Council city-states (Dubai, Abu Dhabi, Doha,
Kuwait City, Manama, Riyadh and Jeddah) alongside sustained highland
fertility and conflict displacement in Yemen
[\[43\]](#ref-Fargues2011GCC)[\[46\]](#ref-Eddisford2017Vernacular)[\[47\]](#ref-AlShehabi2026Labour)[\[117\]](#ref-AlKuwari2025Tribal)[\[129\]](#ref-Dito2013Arab)[\[130\]](#ref-Wagle2024Labor).
Iraq (3,45M in 1932AD to 46,04M in 2026AD) maintained rapid natural
increase despite repeated warfare and sanctions
[\[45\]](#ref-Cetorelli2014Effect)[\[131\]](#ref-Wojtaszek2025Isolated)[\[132\]](#ref-Znad2024Conflicts),
whereas post-Soviet Transcaucasia (16,92M in 2026AD) diverged between
population contraction in Georgia and Armenia and sustained growth in
Azerbaijan
[\[85\]](#ref-Anderson1990Growth)[\[133\]](#ref-Verdiyeva2019Population)[\[134\]](#ref-Kacka2021Migration).

<img src="figures/fig4_handbook_urban_hierarchy.png" width="100%" style="display: block; margin: auto;" />

# Limitations

Four principal uncertainties bound HANDBOOK’s reconstructions and
warrant explicit qualification. First, archaeological site density prior
to 500BC reflects regional survey intensity as well as past human
habitation: intensively surveyed corridors in the Nile Delta, Levant,
Upper Mesopotamia and western Anatolia yield far denser site registers
than interior Arabia, eastern Iran, Nubia or Saharan Mauritania,
requiring empirical Bayes shrinkage and carrying-capacity residual
kriging rather than raw site summation
[\[5\]](#ref-Palmisano2022NERD)[\[55\]](#ref-Marchetti2024Long). Second,
nomadic and transhumant pastoralists across the Sahara, Arabian
interior, Zagros and Sudanese steppe left ephemeral material traces and
were systematically under-enumerated in Ottoman *tahrir*, Qajar and
early colonial fiscal rolls; their numbers remain the widest source of
uncertainty in pre-1920 trajectories
[\[7\]](#ref-Karpat1985Ottoman)[\[34\]](#ref-Ozel2004Population)[\[120\]](#ref-Issawi1982Economic).
Third, modern census coverage remains uneven in conflict-affected
territories, most acutely Syria (last full census 2004AD), Yemen
(2004AD), Libya (2006AD), Sudan (2008AD) and Lebanon (1932AD),
necessitating careful reconciliation of subadministrative projections,
refugee tallies and satellite built-up imagery
[\[88\]](#ref-Pesaresi2024GHSL)[\[116\]](#ref-Scott2001Mortality)[\[135\]](#ref-Knudsen2024Urban)[\[136\]](#ref-Bartolo2024Demography).
Fourth, cross-border administrative boundary redefinitions between
Ottoman vilayets, Mandate districts and modern ADM2 units introduce
minor spatial reallocation uncertainty when comparing sub-national
series across 1918AD to 1956AD transitions
[\[114\]](#ref-Greenshields2025Settlment)[\[115\]](#ref-Marom2021Jind).

# Conclusion

HANDBOOK establishes a unified, spatially explicit twelve-millennium
demographic reconstruction spanning North Africa, the Near East,
Anatolia, Cyprus, Transcaucasia, Iran and the Arabian Peninsula. By
coupling 83.878 weighted domestic archaeological observations (38.952
unique jurisdiction-catalogued sites), 369.786 indexed settlement
entries across 31 summary chapters (370.939 raw records across 32
gazetteers; 124.399 unique coordinate-anchored localities; 121.234
Stadestér-deduplicated), metric-isotropic radial distance fields,
agro-ecologically calibrated non-stationary Matérn kriging and
pycnophylactic disaggregation across 29 historical and 2.629 rasterised
modern subadministrative polygons (2.699 matched units), the dataset
resolves both millennial shifts in regional carrying capacity and
fine-grained twentieth-century metropolitan concentration. Together with
its constituent regional studies and gazetteers, HANDBOOK integrates
continuously across the Caucasus, Transoxiana, Makran and Sahelian
frontiers into the wider Operation Viscount continental mosaic.

## Regional Divergences and Historical Patterns

Viewing North Africa, Southwest Asia and Transcaucasia as a single
comparative laboratory illuminates four enduring structural regularities
across twelve millennia. First, ecological carrying capacity set firm
pre-industrial ceilings that technology shifted only slowly prior to the
nineteenth century. Before perennial basin conversion, steam pumping and
chemical fertilisers, Egypt fluctuated inside a tight corridor between
1,50M and 5,50M inhabitants for four millennia, Mesopotamia between
1,00M and 5,00M, and the Maghreb between 2,00M and 6,00M
[\[14\]](#ref-Adams1981Heartland)[\[15\]](#ref-BagnallFrier1994)[\[37\]](#ref-Saleh2013Egypt).
Hydraulic fragility meant that institutional breakdown (whether Late
Bronze Age collapse, Abbasid canal neglect, Mongol conquest or Mamluk
plague mortality) could halve river-basin numbers within two
generations, whereas rain-fed upland zones in Anatolia, Mount Lebanon,
Kabylia and the Yemen terraces displayed greater demographic resilience
against state fragmentation
[\[9\]](#ref-Borsch2005BlackDeath)[\[10\]](#ref-Pamuk2007BlackDeath).

Second, twentieth-century demographic divergence across HANDBOOK
reflects asynchronous timing of the fertility transition rather than
uniform cultural determinism [\[44\]](#ref-CourbageTodd2011). Tunisia,
Lebanon, Cyprus, Turkey, Georgia, Armenia and Iran completed rapid
fertility declines toward or below replacement level between 1975AD and
2015AD, with Iran’s total fertility rate falling faster than any
previously recorded national cohort
[\[42\]](#ref-AbbasiShavazi2009Iran)[\[126\]](#ref-Erfani2011Fertility).
Conversely, Iraq, Yemen, Palestine, Sudan and Upper Egypt sustained
elevated natural increase well into the twenty-first century, shifting
regional demographic weight steadily southward and eastward within the
domain
[\[45\]](#ref-Cetorelli2014Effect)[\[122\]](#ref-Doignon2021Spatial).

Third, hydrocarbon rents and cross-border conflict generated demographic
patterns without parallel in pre-industrial history. Across the Gulf
Cooperation Council, foreign labour inflows pushed non-national shares
above 70% to 88% in Qatar, the United Arab Emirates and Kuwait, creating
multi-million coastal metropolises on desert littoral sites that
supported small pearling and trading ports in 1900AD
[\[43\]](#ref-Fargues2011GCC)[\[47\]](#ref-AlShehabi2026Labour)[\[130\]](#ref-Wagle2024Labor).
Simultaneously, protracted warfare in Palestine (1948AD and 1967AD),
Cyprus (1974AD), Lebanon (1975AD to 1990AD), the South Caucasus (1988AD
to 2023AD), Iraq (1980AD to 2017AD), Syria (2011AD onward), Yemen
(2014AD onward) and Sudan (2023AD onward) displaced tens of millions of
residents across provincial and international boundaries, transforming
host cities such as Amman, Beirut, Gaziantep, Istanbul and Cairo while
depopulating rural frontier districts
[\[134\]](#ref-Kacka2021Migration)[\[135\]](#ref-Knudsen2024Urban)[\[136\]](#ref-Bartolo2024Demography).

Fourth, spatial disaggregation from national trajectories down to 2.699
matched subadministrative polygons and 124.399 unique
coordinate-anchored settlements demonstrates that macro-regional
aggregates conceal acute local concentration. By 2025AD, over 95% of
Egypt’s 116,50M residents inhabited less than 5% of national land area
along the Nile floodplain; Istanbul and the Marmara rim concentrated
more than a quarter of Turkey’s population; and metropolitan Tehran,
Riyadh, Baghdad, Casablanca and Algiers anchored dense coastal and
piedmont urban corridors surrounded by sparsely inhabited steppes and
deserts
[\[89\]](#ref-Baysal2022Urbanizati)[\[90\]](#ref-Annamoradnejad2024Influentia)[\[92\]](#ref-Saidi2025Role).

# Appendix

## Archaeological Horizon Site Mass and Kriging Parameters

Table reports domestic archaeological site totals and active HydroBASINS
catchment counts across all ten chronological kriging horizons, tracing
the density of material evidence from Epipalaeolithic forager bands
(1.472 weighted site observations across 278 active catchments) through
the Classical Roman-Parthian-Kushan peak (12.032 weighted site
observations across 1.423 catchments) and Early Modern
Ottoman-Safavid-Qajar registers (1.941 observations across 1.309
catchments).

| Chronological Horizon | Weighted Sites | Active Basins | Basin Share |
|:---|:---|:---|:---|
| **Epipalaeolithic & Early Neolithic (13000BC-6500BC)** | 1472 | 278 | 8,1% |
| **Late Neolithic & Chalcolithic (6500BC-3200BC)** | 5657 | 1186 | 34,7% |
| **Early & Middle Bronze Age (3200BC-1600BC)** | 7191 | 1176 | 34,4% |
| **Late Bronze & Iron Age (1600BC-539BC)** | 9422 | 1289 | 37,7% |
| **Achaemenid & Hellenistic (539BC-30BC)** | 7040 | 1315 | 38,5% |
| **Roman, Parthian & Kushan (30BC-300AD)** | 12032 | 1423 | 41,7% |
| **Byzantine & Sassanid Late Antiquity (300AD-632AD)** | 8467 | 1677 | 49,1% |
| **Early Islamic Caliphate (632AD-1000AD)** | 4595 | 1702 | 49,8% |
| **Seljuk, Mamluk & Timurid Era (1000AD-1517AD)** | 2381 | 1311 | 38,4% |
| **Ottoman, Safavid & Qajar Era (1517AD-1900AD)** | 1941 | 1309 | 38,3% |

Weighted domestic archaeological site observations and active
HydroBASINS Level 6 catchments (out of 3.416 domestic basins) across ten
kriging horizons.

## Long-Run Pan-Regional Benchmark Series (10000BC to 2025AD)

To provide a transparent cross-check against global continental
compilations
[\[3\]](#ref-KleinGoldewijk2017)[\[11\]](#ref-McEvedyJones1978)[\[12\]](#ref-Maddison2001),
Table compiles canonical pan-HANDBOOK totals alongside implied annual
compound growth rates and mean domain densities across twelve millennia.
Pre-industrial compound growth remained modest, averaging 0,03% per
annum across the Neolithic and Chalcolithic expansion (10000BC to
3200BC), 0,03% across the Bronze and Iron Age urbanisation wave (3200BC
to 539BC), and 0,05% through Classical and Late Antique integration,
before swinging negative between 1000AD and 1500AD under compounding
Mongol, Timurid and Black Death mortality shocks
[\[9\]](#ref-Borsch2005BlackDeath)[\[10\]](#ref-Pamuk2007BlackDeath).
Only after 1800AD did annual growth cross 0,6%, accelerating above 2,2%
per annum between 1950AD and 2025AD as modern public health,
rural-to-urban migration and hydrocarbon wealth expanded carrying
capacity more than fivefold within three generations.

| Benchmark | Total Pop. | Mean Density | Demographic Regime |
|:---|:---|:---|:---|
| **10000BC (Epipalaeolithic)** | 1,15M | 0,09 | Forager-Proto-Neolithic |
| **6000BC (Pottery Neolithic)** | 4,1M | 0,33 | Levantine-Anatolian Farming |
| **3200BC (Late Chalcolithic)** | 10,6M | 0,84 | Hydraulic City-States |
| **2000BC (Middle Bronze Age)** | 16,4M | 1,3 | Bronze Age Kingdoms |
| **539BC (Achaemenid Unification)** | 26,68M | 2,12 | Near Eastern Empires |
| **1AD (Early Roman & Parthian)** | 41,84M | 3,32 | Classical Mediterranean-Iranian |
| **632AD (Late Antique Horizon)** | 43,2M | 3,43 | Byzantine-Sassanid Equilibrium |
| **1000AD (Abbasid & Fatimid Zenith)** | 50,35M | 4 | Caliphal Urban Peak |
| **1500AD (Post-Black Death & Timurid)** | 40,02M | 3,18 | Epidemic & Steppe Contraction |
| **1800AD (Late Pre-Industrial)** | 51,4M | 4,08 | Ottoman-Qajar Recovery |
| **1900AD (Imperial & Colonial Censuses)** | 64,2M | 5,1 | Early Statistical Consolidation |
| **1950AD (Post-War Baseline)** | 110,64M | 8,78 | Decolonisation & Mortality Drop |
| **2000AD (Late Demographic Transition)** | 384,2M | 30,5 | Metropolitan Transition |
| **2025AD (Contemporary Enumeration)** | 593,7M | 47,13 | Contemporary Polycentric Urban |

Canonical pan-HANDBOOK aggregate population benchmarks, mean domain
densities (inhabitants per km² across 12,60M km²) and prevailing
demographic regimes from 10000BC to 2025AD.

## Cross-Frontier Blending and Biophysical Calibration Audit

Table documents the principal geostatistical, spatial-geometry and
cross-frontier quality indicators governing HANDBOOK’s published
5-arcminute population rasters. Every parameter was calibrated
exclusively within HANDBOOK’s domain configuration so that regional
biophysical adjustments (radial Euclidean distance computation,
perennial alluvial basin gating, mid-altitude highland elevation support
across 600 to 2.550 metres and organic non-oasis desert highway pruning)
remain strictly isolated from neighbouring Operation Viscount regional
studies.

| Audit Dimension | Observed Value | Quality Criterion |
|:---|:---|:---|
| **Active Domain Land Footprint** | 168.112 base cells (12,6M km²); 204.015 expanded | 0 starved units; 0 box cuts |
| **Domestic Archaeological Observations** | 83.878 weighted (38.952 unique; 95,61% regional) | 0% crowd-sourced records |
| **Regional Enrichment vs Global Radiocarbon** | 37,27x baseline multiplier | Strict regional archive dominance |
| **Domestic / Frontier HydroBASINS Catchments** | 3.416 domestic (1.948 active) / 834 frontier | Median Voronoi radius 32,65 km |
| **Raw Unclamped Matérn Short-Range Scale** | 1,511 dimensionless Voronoi lag | Non-stationary scale-adaptive |
| **Calibrated Variogram Residual Fit** | R² = 0,9992 to 0,9994 across 10 horizons | Two-scale Matérn (nu = 3/2) |
| **Uninhabitable Wasteland Mass Leakage** | 0% (leak ratio 0,0004) | Zero desert-bleed leakage |
| **Log-Correlation vs Historical Prior** | 0,83 across active land cells | Preserves macro-biophysical gradient |
| **Urban Core Backprojection Median Ratio** | 1,44 (median core ratio) | Threshold \<= 1,6 |
| **Prehistoric Urban Backprojection 95th Pct.** | 1,21 (prehistoric 95th pct.) | Threshold \<= 1,65 |
| **Cross-Frontier Seam Pairs Audited** | 30/30 passed (POLARIS, SARAY, INDUS, JADE) | 0 cliff walls \>= 8 px |
| **Subadministrative Unit-Year Mass Checks** | 65.864/65.864 passed (100%) | 100% pycnophylactic conservation |
| **Worst-Case Subadministrative Relative Error** | 5,85e-08 (float32 tolerance) | Threshold \< 1e-04 |
| **Catalogued Chapter Settlement Records** | 369.786 indexed (370.939 raw; 124.399 unique) | 31/31 indexed chapters audited |

Summary of HANDBOOK geostatistical sharpness, biophysical calibration,
inter-regional seam harmonisation and pycnophylactic subadministrative
audit metrics.

## Geostatistical and Subadministrative Calibration Summary

HANDBOOK’s continuous 5-arcminute population rasters span 128 canonical
benchmark years from 10000BC to 2025AD over 168.112 base benchmark cells
(204.015 active mask cells across the expanded territorial domain).
Non-stationary Matérn ($\nu = 3/2$) kriging was calibrated across 3.416
domestic HydroBASINS catchments (1.948 active) and 834 cross-frontier
conditioning catchments, achieving global unclamped short-range
correlation scale $\tau_1 = 1,511$ (effective calibrated
$\tau_1 = 1,35$, long-range $\tau_2 = 2,9025$, nugget ratio
$c_0 = 0,04$, residual R² = 0,9992 to 0,9994). Biophysical
agro-ecological calibration isolated strictly to HANDBOOK pruned 24.181
hyper-arid non-oasis highway noise pixels whilst elevating mid-altitude
orographic highlands (600 to 2.550 metres) and restricting strong
fluvial concentration to true perennial alluvial basins. Pycnophylactic
subadministrative disaggregation enforced mass conservation across 29
historical pre-1950 divisions and 2.629 rasterised modern ADM2 and ADM1
units (2.699 matched polygons across 26 ISO3 jurisdictions) over 83
benchmark years (65.864 unit-year checks, 100% pass rate, maximum
relative error 5,85e-08). Together, these checks demonstrate that
HANDBOOK’s 5-arcminute population grids compose continuously alongside
POLARIS, SARAY, INDUS and JADE without border discontinuities or urban
backprojection bias across the Afro-Eurasian arid belt.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-KleinGoldewijk2010" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">Goldewijk, Kees Klein, et al.
“Long-Term Dynamic Modeling of Global Population and Built-up Area in a
Spatially Explicit Way: HYDE 3.1.” *The Holocene*, vol. 20, no. 4, 2010,
pp. 565-73, <https://doi.org/10.1177/0959683609356587>.</span>

</div>

<div id="ref-KleinGoldewijk2011" class="csl-entry">

<span class="csl-left-margin">2.
</span><span class="csl-right-inline">Goldewijk, Kees Klein, et al. “The
HYDE 3.1 Spatially Explicit Database of Human-Induced Global Land-Use
Change over the Past 12,000 Years.” *Global Ecology and Biogeography*,
vol. 20, no. 1, 2011, pp. 73-86,
<https://doi.org/10.1111/j.1466-8238.2010.00587.x>.</span>

</div>

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">3.
</span><span class="csl-right-inline">Goldewijk, Kees Klein, et al.
“Anthropogenic Land Use Estimates for the Holocene – HYDE 3.2.” *Earth
System Science Data*, vol. 9, no. 2, 2017, pp. 927-53,
<https://doi.org/10.5194/essd-9-927-2017>.</span>

</div>

<div id="ref-PaciorekSchervish2006" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">Paciorek, Christopher J., and Mark
J. Schervish. “Spatial Modelling Using a New Class of Nonstationary
Covariance Functions.” *Environmetrics*, vol. 17, no. 5, 2006, pp.
483-506, <https://doi.org/10.1002/env.785>.</span>

</div>

<div id="ref-Palmisano2022NERD" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">Palmisano, Alessio, et al.
“Holocene Regional Population Dynamics and Climatic Trends in the Near
East: A First Comparison Using Archaeo-Demographic Proxies.” *Quaternary
Science Reviews*, vol. 252, 2021, p. 106739,
<https://doi.org/10.1016/j.quascirev.2020.106739>.</span>

</div>

<div id="ref-Runfola2020GeoBoundaries" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Runfola, Daniel, et al.
“geoBoundaries: A Global Database of Political Administrative
Boundaries.” *PLOS ONE*, vol. 15, no. 4, 2020, p. e0231866,
<https://doi.org/10.1371/journal.pone.0231866>.</span>

</div>

<div id="ref-Karpat1985Ottoman" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Karpat, Kemal H. *Ottoman
Population, 1830-1914: Demographic and Social Characteristics*.
University of Wisconsin Press, 1985,
<https://uwpress.wisc.edu/books/0726.htm>.</span>

</div>

<div id="ref-Troinitsky1905" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">Troinitsky, Nikolai
Aleksandrovich. “Pervaya Vseobshchaya Perepis Naseleniya Rossiiskoi
Imperii 1897 Goda.” *Central Statistical Committee of the Ministry of
Internal Affairs*, 1905,
<https://www.demoscope.ru/weekly/ssp/rus_gub_97.php>.</span>

</div>

<div id="ref-Borsch2005BlackDeath" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Borsch, Stuart J. *The Black Death
in Egypt and England: A Comparative Study*. University of Texas Press,
2005, <https://doi.org/10.7560/706170>.</span>

</div>

<div id="ref-Pamuk2007BlackDeath" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">Pamuk, Sevket. “The Black Death
and the Origins of the Great Divergence Across Europe, 1300-1600.”
*European Review of Economic History*, vol. 11, no. 3, 2007, pp.
289-317, <https://doi.org/10.1017/S1361491607002031>.</span>

</div>

<div id="ref-McEvedyJones1978" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">McEvedy, Colin, and Richard Jones.
*Atlas of World Population History*. Penguin Books, 1978,
<https://openlibrary.org/works/OL4253035W>.</span>

</div>

<div id="ref-Maddison2001" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Maddison, Angus. *The World
Economy: A Millennial Perspective*. OECD Publishing, 2001,
<https://doi.org/10.1787/9789264189980-en>.</span>

</div>

<div id="ref-LiviBacci2007" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">Livi-Bacci, Massimo. “A Concise
History of World Population.” *Wiley-Blackwell*, 2017,
<https://doi.org/10.1002/9781119406822>.</span>

</div>

<div id="ref-Adams1981Heartland" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Adams, Robert McCormick.
*Heartland of Cities: Surveys of Ancient Settlement and Land Use on the
Central Floodplain of the Euphrates*. University of Chicago Press, 1981,
<https://isac.uchicago.edu/research/publications/misc/heartland-cities>.</span>

</div>

<div id="ref-BagnallFrier1994" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Bagnall, Roger S., and Bruce W.
Frier. “The Demography of Roman Egypt.” *Cambridge Studies in
Population, Economy and Society in Past Time*, 1994,
<https://doi.org/10.1017/CBO9780511584053>.</span>

</div>

<div id="ref-Scheidel2001Death" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Scheidel, Walter. *Death on the
Nile: Disease and the Demography of Roman Egypt*. Brill, 2001,
<https://doi.org/10.1163/9789004350946>.</span>

</div>

<div id="ref-Giosan2025Morphodyna" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline">Giosan, Liviu, and Reed Charles
Goodman. “Morphodynamic Foundations of Sumer.” *PLoS ONE*, 2025,
<https://doi.org/10.1371/journal.pone.0329084>.</span>

</div>

<div id="ref-Saatsaz2023Technology" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Saatsaz, Masoud, and Abolfazl
Rezaei. “The Technology, Management, and Culture of Water in Ancient
Iran from Prehistoric Times to the Islamic Golden Age.” *Humanities and
Social Sciences Communications*, 2023,
<https://doi.org/10.1057/s41599-023-01617-x>.</span>

</div>

<div id="ref-Maher2012Twenty" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Maher, Lisa, et al. “Twenty
Thousand-Year-Old Huts at a Hunter-Gatherer Settlement in Eastern
Jordan.” *PLoS ONE*, 2012,
<https://doi.org/10.1371/journal.pone.0031447>.</span>

</div>

<div id="ref-Finlayson2011Architectu" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Finlayson, Bill, et al.
“Architecture, Sedentism, and Social Complexity at Pre-Pottery Neolithic
a WF16, Southern Jordan.” *Proceedings of the National Academy of
Sciences*, 2011, <https://doi.org/10.1073/pnas.1017642108>.</span>

</div>

<div id="ref-Bogaard2017Agricultur" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Bogaard, Amy, et al. “Agricultural
Innovation and Resilience in a Long-Lived Early Farming Community: The
1,500-Year Sequence at Neolithic to Early Chalcolithic Çatalhöyük,
Central Anatolia.” *Anatolian Studies*, 2017,
<https://doi.org/10.1017/s0066154617000072>.</span>

</div>

<div id="ref-Santana2021Multi" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Santana, Jonathan, et al.
“Multi-Isotope Evidence of Population Aggregation in the Natufian and
Scant Migration During the Early Neolithic of the Southern Levant.”
*Scientific Reports*, 2021,
<https://doi.org/10.1038/s41598-021-90795-2>.</span>

</div>

<div id="ref-Algaze2005Sumerian" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Algaze, Guillermo. “The Sumerian
Takeoff.” *Structure and Dynamics eJournal of Anthropological and
Related Sciences*, 2005, <https://doi.org/10.5070/sd911003264>.</span>

</div>

<div id="ref-Ur2010Cycles" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Ur, Jason A. “Cycles of
Civilization in Northern Mesopotamia, 4400–2000 BC.” *Journal of
Archaeological Research*, 2010,
<https://doi.org/10.1007/s10814-010-9041-y>.</span>

</div>

<div id="ref-Moeller2015Archaeolog" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">Moeller, Nadine. “The Archaeology
of Urbanism in Ancient Egypt: From the Predynastic Period to the End of
the Middle Kingdom.” *Cambridge University Press eBooks*, 2015,
<https://doi.org/10.1017/cbo9781139942119>.</span>

</div>

<div id="ref-Massa2020Landscape" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Massa, Michele, et al. “A
Landscape-Oriented Approach to Urbanisation and Early State Formation on
the Konya and Karaman Plains, Turkey.” *Anatolian Studies*, 2020,
<https://doi.org/10.1017/s0066154620000034>.</span>

</div>

<div id="ref-Mrozewicz2013Flavian" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Mrozewicz, Leszek. “Flavian
Urbanization of Africa.” *Studia Europaea Gnesnensia*, 2013,
<https://doi.org/10.14746/seg.2013.7.11>.</span>

</div>

<div id="ref-Jimenez2022Food" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Jiménez, Joan Campmany, et al.
“Food Security in Roman Palmyra (Syria) in Light of Paleoclimatological
Evidence and Its Historical Implications.” *PLoS ONE*, 2022,
<https://doi.org/10.1371/journal.pone.0273241>.</span>

</div>

<div id="ref-Bosworth2007Historic" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Bosworth, Clifford Edmund.
*Historic Cities of the Islamic World*. Brill, 2007,
<https://doi.org/10.1163/ej.9789004153882.i-616>.</span>

</div>

<div id="ref-Fenwick2020Ifriqiya" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Fenwick, Corisande. “Ifriqiya and
the Central Maghreb.” *Oxford University Press eBooks*, 2020,
<https://doi.org/10.1093/oxfordhb/9780199987870.013.9>.</span>

</div>

<div id="ref-Katie2021Cities" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Campbell, Katie. “Cities and the
Mongol Conquest: Urban Change in Central Asia 1200-1400.” *Oxford
University Research Archive (ORA) (University of Oxford)*, 2021,
<https://doi.org/10.5287/ora-qqxgykxeb>.</span>

</div>

<div id="ref-Palmisano2022Data" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">Palmisano, Alessio, et al. “The
Near East Radiocarbon Dates (NERD) Database.” *Journal of Open
Archaeology Data*, vol. 10, 2022, p. 2,
<https://doi.org/10.5334/joad.90>.</span>

</div>

<div id="ref-BirchChapman2017Estimating" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Birch-Chapman, Shannon, et al.
“Estimating Population Size, Density and Dynamics of Pre-Pottery
Neolithic Villages in the Central and Southern Levant: An Analysis of
Beidha, Southern Jordan.” *Levant*, 2017,
<https://doi.org/10.1080/00758914.2017.1287813>.</span>

</div>

<div id="ref-Ozel2004Population" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Özel, Oktay. “POPULATION CHANGES
IN OTTOMAN ANATOLIA DURING THE 16 TH AND 17 TH CENTURIES: THE
‘DEMOGRAPHIC CRISIS’ RECONSIDERED.” *International Journal Middle East
Studies*, 2004, <https://doi.org/10.1017/s0020743804362021>.</span>

</div>

<div id="ref-Behar1995Ottoman" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Behar, Cem. “The Population of the
Ottoman Empire and Turkey, 1500-1927.” *State Institute of Statistics
Historical Statistics Series*, 1996, <https://www.tuik.gov.tr/>.</span>

</div>

<div id="ref-Kabaday2024Nineteenth" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Kabadayı, Mustafa Erdem, and Efe
Erünal. “A Nineteenth-Century Urban Ottoman Population Micro Dataset:
Data Extraction and Relational Database Curation from the 1840s
Pre-Census Bursa Population Registers.” *Scientific Data*, 2024,
<https://doi.org/10.1038/s41597-024-03381-2>.</span>

</div>

<div id="ref-Saleh2013Egypt" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Saleh, Mohamed. “A Pre-Colonial
Population Brought to Light: Digitization of the Nineteenth-Century
Egyptian Censuses.” *Historical Methods: A Journal of Quantitative and
Interdisciplinary History*, vol. 46, no. 1, 2013, pp. 5-18,
<https://doi.org/10.1080/01615440.2012.695285>.</span>

</div>

<div id="ref-Kumon2023Middle" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Kumon, Yuzuru, and Mohamed Saleh.
“The Middle‐eastern Marriage Pattern? Malthusian Dynamics in
Nineteenth‐century Egypt.” *The Economic History Review*, 2023,
<https://doi.org/10.1111/ehr.13242>.</span>

</div>

<div id="ref-Amrahov2023Ethnic" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">Amrahov, Ziyad. “The Ethnic
Composition of the Population of Irevan Uyezd (1850-1917) (on the Bases
of Russian Language Sources).” *Journal of Migration and Settlement
Studies*, 2023, <https://doi.org/10.29329/jomiss.2023.560.6>.</span>

</div>

<div id="ref-Kateb2001Algeria" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Kateb, Kamel. “Europeens,
Indigenes Et Juifs En Algerie (1830-1962): Representations Et Realites
Des Populations.” *INED Travaux Et Documents*, 2001,
<https://www.ined.fr/en/publications/editions/cahiers-de-l-ined/>.</span>

</div>

<div id="ref-Antonelli2024Accounting" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Antonelli, Valerio, et al.
“Accounting for Colonial Domination in Liberal and Fascist Italy,
1912–1941.” *Accounting History*, 2024,
<https://doi.org/10.1177/10323732241237792>.</span>

</div>

<div id="ref-AbbasiShavazi2009Iran" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">Abbasi-Shavazi, Mohammad Jalal, et
al. “The Fertility Transition in Iran: Revolution and Reproduction.”
*Springer Demography Series*, 2009,
<https://doi.org/10.1007/978-90-481-3198-3>.</span>

</div>

<div id="ref-Fargues2011GCC" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline">Fargues, Philippe. “Immigration
Without Inclusion: Non-Nationals in Nation-Building in the Gulf States.”
*Asian and Pacific Migration Journal*, vol. 20, no. 3–4, 2011, pp.
273-92, <https://doi.org/10.1177/011719681102000302>.</span>

</div>

<div id="ref-CourbageTodd2011" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Courbage, Youssef, and Emmanuel
Todd. “A Convergence of Civilizations: The Transformation of Muslim
Societies Around the World.” *Columbia University Press*, 2011,
<https://doi.org/10.7312/cour15016>.</span>

</div>

<div id="ref-Cetorelli2014Effect" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Cetorelli, Valeria. “The Effect on
Fertility of the 2003–2011 War in Iraq.” *Population and Development
Review*, 2014,
<https://doi.org/10.1111/j.1728-4457.2014.00001.x>.</span>

</div>

<div id="ref-Eddisford2017Vernacular" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Eddisford, Daniel Morgan, and
Robert Andrew Carter. “The Vernacular Architecture of Doha, Qatar.”
*Post-Medieval Archaeology*, 2017,
<https://doi.org/10.1080/00794236.2017.1320918>.</span>

</div>

<div id="ref-AlShehabi2026Labour" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">AlShehabi, Omar Hesham. “Labour
Importism: Its Rise and Reproduction in the Arab Gulf States.” *Third
World Quarterly*, 2026,
<https://doi.org/10.1080/01436597.2026.2639443>.</span>

</div>

<div id="ref-Hubschmann2010Inhabited" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Hubschmann, Caroline. “Who
Inhabited Dakhleh Oasis? Searching for an Oasis Identity in Pharaonic
Egypt.” *Papers from the Institute of Archaeology*, 2010,
<https://doi.org/10.5334/pia.341>.</span>

</div>

<div id="ref-Fenwick2022Medieval" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Fenwick, Corisande, et al.
“Medieval Boom in the North-West Sahara: Evolving Oasis Landscapes in
the Wadi Draa, Morocco (c.700–1500 AD).” *Journal of Islamic
Archaeology*, 2022, <https://doi.org/10.1558/jia.20440>.</span>

</div>

<div id="ref-Bigon2022Tracing" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Bigon, Liora, and Edna Langenthal.
“Tracing Trade and Settlement Infrastructures in the Judaic Material
Culture of Tafilalt, Southeastern Morocco.” *Heritage*, 2022,
<https://doi.org/10.3390/heritage5040196>.</span>

</div>

<div id="ref-Passon2020Places" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline"><span class="nocase">Passon,
Jacqueline, et al.</span> “Places of Trade, Communication and
Religion—Important Oases.” *Springer eBooks*, 2020,
<https://doi.org/10.1007/978-3-030-00145-2_6>.</span>

</div>

<div id="ref-Lindsay2026Towards" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">Lindsay, Ian. “Towards a Holistic
Perspective of Settlement and Sociopolitics Among Late Bronze Age and
Iron 1 (1500–800 BC) Hillforts in the Armenian Highlands.” *Journal of
Archaeological Research*, 2026,
<https://doi.org/10.1007/s10814-026-09228-1>.</span>

</div>

<div id="ref-Renette2023Historical" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Renette, Steve. “The Historical
Geography of Western Iran: An Archaeological Perspective on the Location
of Kimaš.” *BRILL eBooks*, 2023,
<https://doi.org/10.1163/9789004541436_010>.</span>

</div>

<div id="ref-Mohammadifar2025Redefining" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Mohammadifar, Yaghoub, and Saeed
Broshan. “Redefining the Middle Elamite Territorial Landscape in the
Central Zagros Corridor: Four Archaeological Sites from Sahneh,
Kermanshah.” *Parseh Journal of Archaeological Studies*, 2025,
<https://doi.org/10.66224/pjas.294.1455>.</span>

</div>

<div id="ref-Marchetti2024Long" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Marchetti, Nicolo’, et al.
“Long-Term Urban and Population Trends in the Southern Mesopotamian
Floodplains.” *Journal of Archaeological Research*, 2024,
<https://doi.org/10.1007/s10814-024-09197-3>.</span>

</div>

<div id="ref-Marchetti2019Rise" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Marchetti, Nicolo’, et al. “The
Rise of Urbanized Landscapes in Mesopotamia: The QADIS Integrated Survey
Results and the Interpretation of Multi-Layered Historical Landscapes.”
*Zeitschrift Für Assyriologie Und Vorderasiatische Archäologie*, 2019,
<https://doi.org/10.1515/za-2019-0016>.</span>

</div>

<div id="ref-Ur2014Households" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Ur, Jason A. “Households and the
Emergence of Cities in Ancient Mesopotamia.” *Cambridge Archaeological
Journal*, 2014, <https://doi.org/10.1017/s095977431400047x>.</span>

</div>

<div id="ref-McMahon2019Early" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">McMahon, Augusta. “Early Urbanism
in Northern Mesopotamia.” *Journal of Archaeological Research*, 2019,
<https://doi.org/10.1007/s10814-019-09136-7>.</span>

</div>

<div id="ref-Lawrence2021Urban" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">Lawrence, Dan, et al. “Collapse
and Continuity: A Multi-Proxy Reconstruction of Settlement Organization
and Population Trajectories in the Northern Fertile Crescent During the
4.2kya Rapid Climate Change Event.” *PLOS ONE*, vol. 16, no. 1, 2021, p.
e0244871, <https://doi.org/10.1371/journal.pone.0244871>.</span>

</div>

<div id="ref-Palmisano2019Holocene" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Palmisano, Alessio, et al.
“Holocene Landscape Dynamics and Long-Term Population Trends in the
Levant.” *The Holocene*, 2019,
<https://doi.org/10.1177/0959683619826642>.</span>

</div>

<div id="ref-Manning2020Beyond" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Manning, Sturt W., et al. “Beyond
Megadrought and Collapse in the Northern Levant: The Chronology of Tell
Tayinat and Two Historical Inflection Episodes, Around 4.2ka BP, and
Following 3.2ka BP.” *PLoS ONE*, 2020,
<https://doi.org/10.1371/journal.pone.0240799>.</span>

</div>

<div id="ref-Palmisano2017Confrontin" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Palmisano, Alessio. “Confronting
Scales of Settlement Hierarchy in State-Level Societies: Upper
Mesopotamia and Central Anatolia in the Middle Bronze Age.” *Journal of
Archaeological Science Reports*, 2017,
<https://doi.org/10.1016/j.jasrep.2017.05.029>.</span>

</div>

<div id="ref-Massa2017Change" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Massa, Michele, and Alessio
Palmisano. “Change and Continuity in the Long-Distance Exchange Networks
Between Western/Central Anatolia, Northern Levant and Northern
Mesopotamia, c.3200–1600 BCE.” *Journal of Anthropological Archaeology*,
2017, <https://doi.org/10.1016/j.jaa.2017.12.003>.</span>

</div>

<div id="ref-Osborne2020City" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Osborne, James F., et al. “The
City of Hartapu: Results of the Türkmen-Karahöyük Intensive Survey
Project.” *Anatolian Studies*, 2020,
<https://doi.org/10.1017/s0066154620000046>.</span>

</div>

<div id="ref-Altinisik2022CTurkey" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline"><span class="nocase">Altinisik, N.
Ezgi, et al.</span> “A Genomic Snapshot of Demographic and Cultural
Dynamism in Upper Mesopotamia During the Neolithic Transition.” *Science
Advances*, vol. 8, no. 44, 2022, p. eabo3609,
<https://doi.org/10.1126/sciadv.abo3609>.</span>

</div>

<div id="ref-Roberts2017Human" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Roberts, Neil, et al. “Human
Responses and Non-Responses to Climatic Variations During the Last
Glacial-Interglacial Transition in the Eastern Mediterranean.”
*Quaternary Science Reviews*, 2017,
<https://doi.org/10.1016/j.quascirev.2017.09.011>.</span>

</div>

<div id="ref-Borrell2015Synchronou" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">Borrell, Ferrán, et al.
“Synchronous Environmental and Cultural Change in the Emergence of
Agricultural Economies 10,000 Years Ago in the Levant.” *PLoS ONE*,
2015, <https://doi.org/10.1371/journal.pone.0134810>.</span>

</div>

<div id="ref-Love2003Questionin" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Love, Serena. “Questioning the
Location of the Old Kingdom Capital of Memphis, Egypt.” *Papers from the
Institute of Archaeology*, 2003, <https://doi.org/10.5334/236>.</span>

</div>

<div id="ref-Toonen2021Hydro" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Toonen, Willem H. J., et al. “The
Hydro‐geomorphological Setting of the Old Kingdom Town of Al‐ashmūnayn
in the Egyptian Nile Valley.” *Geoarchaeology*, 2021,
<https://doi.org/10.1002/gea.21894>.</span>

</div>

<div id="ref-Ghoneim2024Egyptian" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">Ghoneim, Eman M., et al. “The
Egyptian Pyramid Chain Was Built Along the Now Abandoned Ahramat Nile
Branch.” *Communications Earth & Environment*, 2024,
<https://doi.org/10.1038/s43247-024-01379-7>.</span>

</div>

<div id="ref-Bagnall2020Missing" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">Bagnall, Roger S. “Missing Females
in Roman Egypt.” *Scripta Classica Israelica*, 2020,
<https://doi.org/10.71043/sci.v16i.4251>.</span>

</div>

<div id="ref-Moyne2023EcologicalFlexibility" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Moyne, Charles Le, et al.
“Ecological Flexibility and Adaptation to Past Climate Change in the
Middle Nile Valley: A Multiproxy Investigation of Dietary Shifts Between
the Neolithic and Kerma Periods at Kadruka 1 and Kadruka 21.” *PLOS
ONE*, 2023, <https://doi.org/10.1371/journal.pone.0280347>.</span>

</div>

<div id="ref-Guilbault2026EmbodimentAnd" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Guilbault, Kari A., and Michele R.
Buzon. “Embodiment and Identity in Nubia and the Middle Nile Valley from
Antiquity Through the Medieval Period.” *Frontiers in Environmental
Archaeology*, 2026, <https://doi.org/10.3389/fearc.2026.1952313>.</span>

</div>

<div id="ref-Nasreldein2026ContinuityChange" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Nasreldein, Mohammed, et al.
“Continuity or Change in the Transition to Islam? A Diachronic
Assessment of Agricultural Production at Old Dongola, Northern Sudan
(14th–18th Centuries CE).” *PLOS One*, 2026,
<https://doi.org/10.1371/journal.pone.0353303>.</span>

</div>

<div id="ref-DumperStanley2007" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Dumper, Michael R. T., and Bruce
E. Stanley. *Cities of the Middle East and North Africa: A Historical
Encyclopedia*. ABC-CLIO, 2007,
<https://openlibrary.org/works/OL8266586W>.</span>

</div>

<div id="ref-Mokranova2025Material" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Mokránová, Katarína, and Margreet
L. Steiner. “Material Entanglements in the Early Islamic Southern Levant
(Ad 650-1000): A View from the Rural Site of Tell Abu Sarbut, Jordan.”
*Medieval and Post-Medieval Mediterranean Archaeology*, 2025,
<https://doi.org/10.1484/m.mpas-eb.5.150671>.</span>

</div>

<div id="ref-Biezeveld2025Quantifyin" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Biezeveld, Irini, and Bleda S.
Dürıng. “Quantifying the Late Islamic Occupation Peak: The Case of the
Upper Falaj Al-Muʿtarid.” *Medieval and Post-Medieval Mediterranean
Archaeology*, 2025, <https://doi.org/10.1484/m.mpas-eb.5.150674>.</span>

</div>

<div id="ref-Navruz2024Historical" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Navruz, Mücahit. “A Historical
Perspective Through the Lens of the Islamic City Theory: Konya Example.”
*Kent Akademisi*, 2024, <https://doi.org/10.35674/kent.1449053>.</span>

</div>

<div id="ref-McCarthy1983Muslims" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">McCarthy, Justin. *Muslims and
Minorities: The Population of Ottoman Anatolia and the End of the
Empire*. New York University Press, 1983,
<https://nyupress.org/9780814753903/muslims-and-minorities/>.</span>

</div>

<div id="ref-Bulut2022Portrait" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">Bulut, Mustafa. “Portrait of an
Ottoman Province: Social and Economic Characteristics of the Population
in Diyarbakir Province Towards the End of the 19th Century.” *Bulletin
of Economic Theory and Analysis*, 2022,
<https://doi.org/10.25229/beta.1116166>.</span>

</div>

<div id="ref-Morita2021" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Morita, Madoka. “Neighbourhoods of
the Ottoman Imperial Capital Istanbul: Order and Territorial Communities
(1703-54).” *Institutional Repositories DataBase (IRDB)*, 2021,
<https://doi.org/10.15083/0002008564>.</span>

</div>

<div id="ref-Ibishov2023Migrations" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Ibishov, Salman. “MIGRATIONS OF
THE POPULATION BETWEEN SOUTH AND NORTH OF AZERBAIJAN DURING THE TSARIST
RUSSIAN COLONIAL RULE.” *Reconstructing the Past Journal of Historical
Studies*, 2023, <https://doi.org/10.54414/ifjx3090>.</span>

</div>

<div id="ref-Shafiyev2015Russian" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Shafiyev, Farid. “The
Russian-Soviet Resettlement Policies and Their Implications for
Ethno-Territorial Conflicts in the South Caucasus.” *Carleton
University’s Institutional Repository (MacOdrum Library, Carleton
University)*, 2015, <https://doi.org/10.22215/etd/2015-11840>.</span>

</div>

<div id="ref-Taghiyeva2026Social" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Taghiyeva, Irada. “Social and
Economic Life in Azerbaijan Under Tsarist Rule: Demographic, Rural, and
Urban Perspectives (1840–1917).” *Scholarly Monograph*, 2026,
<https://doi.org/10.69043/ep19ww72>.</span>

</div>

<div id="ref-Anderson1990Growth" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Anderson, Barbara A., and Brian D.
Silver. “Growth and Diversity of the Population of the Soviet Union.”
*The Annals of the American Academy of Political and Social Science*,
1990, <https://doi.org/10.1177/0002716290510001012>.</span>

</div>

<div id="ref-Haas2022Migration" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Haas, Michiel de, and Ewout
Frankema. “Migration in Africa: Shifting Patterns of Mobility from the
19th to the 21st Century.” *Routledge eBooks*, 2022,
<https://doi.org/10.4324/9781003225027>.</span>

</div>

<div id="ref-Haas2025Intra" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">Haas, Michiel de, and Ewout
Frankema. “The Age of Intra-African Migration: Shifting Patterns of
Regional Mobility Between Two Global Diasporas, 1850–1960.” *Comparative
Migration Studies*, 2025,
<https://doi.org/10.1186/s40878-025-00448-w>.</span>

</div>

<div id="ref-Pesaresi2024GHSL" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Pesaresi, Martino, et al.
“Advances on the Global Human Settlement Layer by Joint Assessment of
Earth Observation and Population Survey Data.” *International Journal of
Digital Earth*, vol. 17, no. 1, 2024, p. 2390454,
<https://doi.org/10.1080/17538947.2024.2390454>.</span>

</div>

<div id="ref-Baysal2022Urbanizati" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Baysal, Tahir, and Mehmet Kıvrak.
“Urbanization Process in Turkey and Examination of the Relationship
Between the GDP Data of Provinces and the Migration Rates of Provinces
by Clustering Analysis.” *Süleyman Demirel Üniversitesi Vizyoner
Dergisi*, 2022, <https://doi.org/10.21076/vizyoner.1025279>.</span>

</div>

<div id="ref-Annamoradnejad2024Influentia" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">Annamoradnejad, Rahimberdi, and
Taher Safarrad. “INFLUENTIAL ELEMENTS IN THE DEVELOPMENT OF IRAN’s URBAN
POPULATION.” *Malaysian Journal of Tropical Geography (MJTG)*, 2024,
<https://doi.org/10.22452/mjtg.vol50no1.3>.</span>

</div>

<div id="ref-Taiema2023Urban" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Taiema, Fatma saber. “An Analysis
of the Urban System in Daqahlia Governorate, Egypt (1947-2017).”
*Dirasat Human and Social Sciences*, 2023,
<https://doi.org/10.35516/hum.v50i4.5638>.</span>

</div>

<div id="ref-Saidi2025Role" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Saidi, Feyrouz Ahlam, and Ikram
Saidi. “The Role of Smaller Towns in Algeria: An Urban and Economic
Perspective.” *Journal for Geography*, 2025,
<https://doi.org/10.18690/rg.20.2.5023>.</span>

</div>

<div id="ref-Crassard2013Beyond" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">Crassard, Rémy, et al. “Beyond the
Levant: First Evidence of a Pre-Pottery Neolithic Incursion into the
Nefud Desert, Saudi Arabia.” *PLoS ONE*, 2013,
<https://doi.org/10.1371/journal.pone.0068061>.</span>

</div>

<div id="ref-Petrie2026Hills" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Petrie, Cameron A., et al. “Over
the Hills and Far Away: Modeling Mobility and Connectivity Across the
Iranian Plateau in Late Prehistory (c. 10,000–2000 BC) Using
Multi-Factor Probabilistic Corridors.” *Journal of Archaeological
Research*, 2026, <https://doi.org/10.1007/s10814-026-09221-8>.</span>

</div>

<div id="ref-Allen2023Economic" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Allen, Robert Colby, et al. “The
Economic Origins of Government.” *American Economic Review*, 2023,
<https://doi.org/10.1257/aer.20201919>.</span>

</div>

<div id="ref-Chelazzi2026Emergence" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Chelazzi, Francesca, and Dan
Lawrence. “The Emergence of Urban Scaling in Ancient Southwest Asia.”
*PLoS ONE*, 2026, <https://doi.org/10.1371/journal.pone.0355479>.</span>

</div>

<div id="ref-Kohler2017Developmen" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Köhler, Christiana E. “The
Development of Social Complexity in Early Egypt. A View from the
Perspective of the Settlements and Material Culture of the Nile Valley.”
*Ägypten Und Levante*, 2017,
<https://doi.org/10.1553/aeundl27s335>.</span>

</div>

<div id="ref-Willems2013Nomarchs" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Willems, Harco. “Nomarchs and
Local Potentates: The Provincial Administration in the Middle Kingdom.”
*BRILL eBooks*, 2013,
<https://doi.org/10.1163/9789004250086_011>.</span>

</div>

<div id="ref-Dabbs2025Mortality" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Dabbs, Gretchen R., and Anna
Stevens. “Mortality Crisis at Akhetaten? Amarna and the Bioarchaeology
of the Late Bronze Age Mediterranean Epidemic.” *American Journal of
Archaeology*, 2025, <https://doi.org/10.1086/736705>.</span>

</div>

<div id="ref-Eshel2024Thousand" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Eshel, Tzilla, et al. “One
Thousand Years of Mediterranean Silver Trade to the Levant: A Review and
Synthesis of Analytical Studies.” *Journal of Archaeological Research*,
2024, <https://doi.org/10.1007/s10814-024-09200-x>.</span>

</div>

<div id="ref-Keswani1997Hierarchie" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">Keswani, Priscilla Schuster.
“Hierarchies, Heterarchies, and Urbanization Processes: The View from
Bronze Age Cyprus.” *Journal of Mediterranean Archaeology*, 1997,
<https://doi.org/10.1558/jmea.v9i2.211>.</span>

</div>

<div id="ref-Carlsen2022Roman" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Carlsen, Jesper. “Roman Imperial
Administration.” *Wiley eBooks*, 2022,
<https://doi.org/10.1002/9781119071754.ch9>.</span>

</div>

<div id="ref-Toumi2025Agricultur" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline"><span class="nocase">Toumi,
Mohammed, and D. Semicha fayza</span>. “Agricultural Policy in the
Maghreb During the Severan Era (193–235 CE).” *Lex Localis - Journal of
Local Self-Government*, 2025,
<https://doi.org/10.52152/tmy8cs58>.</span>

</div>

<div id="ref-Zakrzewski2025Defining" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">Zakrzewski, Piotr. “Defining the
Limes: Roman Military Presence and the Shaping of Imperial Frontiers
During the Principate.” *Polish Archaeology in the Mediterranean*, 2025,
<https://doi.org/10.37343/uw.2083-537x.pam34.1.03>.</span>

</div>

<div id="ref-Franklin2017Examining" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Franklin, Kathryn J., et al.
“Examining the Late Medieval Village from the Case at Ambroyi, Armenia.”
*Journal of Near Eastern Studies*, 2017,
<https://doi.org/10.1086/690559>.</span>

</div>

<div id="ref-Yusif2025Reflection" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">Yusif, Turkan Ahmadova.
“REFLECTIONS OF INFORMATION ABOUT THE HISTORY OF GANJA CITY (9TH–17TH
CENTURIES) IN HISTORICAL SOURCES.” *Baltic Journal of Legal and Social
Sciences*, 2025, <https://doi.org/10.30525/2592-8813-2025-4-24>.</span>

</div>

<div id="ref-Sires2025Those" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Sires, Jeannette Plummer, and
Gonzalo José Linares Matás. “‘Those Who Were Bound Together’:
Illuminating Almoravid Imperial Entanglements.” *Azania Archaeological
Research in Africa*, 2025,
<https://doi.org/10.1080/0067270x.2025.2513184>.</span>

</div>

<div id="ref-John2022Urban" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">John, Caitlin. “Urban Space, Power
and People Through the Optic of Cemeteries in Late Medieval Cairo and
Paris.” *Urban History*, 2022,
<https://doi.org/10.1017/s0963926822000360>.</span>

</div>

<div id="ref-Rapoport2007Women" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">Rapoport, Yossef. “Women and
Gender in Mamluk Society: An Overview.” *Knowledge@UChicago (University
of Chicago)*, 2007, <https://doi.org/10.6082/3nm4y-e9e07>.</span>

</div>

<div id="ref-GonzalezRuibal2017SudansEastern" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Gonzalez-Ruibal, Alfredo, and
Alvaro Falquina. “In Sudan’s Eastern Borderland: Frontier Societies of
the Qwara Region (Ca. AD 600–1850).” *Journal of African Archaeology*,
vol. 15, 2017, pp. 173-201,
<https://doi.org/10.1163/21915784-12340011>.</span>

</div>

<div id="ref-Hanedar2017Transporta" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Hanedar, Avni Önder, and Sezgin
Uysal. “Transportation Infrastructure and Economic Growth in a
Dissolving Country: (Ir)relevance of Railroads in the Ottoman Empire.”
*Economic History of Developing Regions*, 2017,
<https://doi.org/10.1080/20780389.2020.1757424>.</span>

</div>

<div id="ref-Kondo2002Iranian" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">Kondo, Nobuaki. “IRANIAN HISTORY.”
*Orient*, 2002, <https://doi.org/10.5356/orient1960.37.49>.</span>

</div>

<div id="ref-Taji2026Most" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Taji, Zohreh, et al. “The Most
Important Factors Influencing the Iranian Famine During the First World
War.” *Journal of Historical Research Law and Policy*, 2026,
<https://doi.org/10.61838/jhrlp.188>.</span>

</div>

<div id="ref-Greenshields2025Settlment" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">Greenshields, Thomas Hugh. “The
Settlment of Armenian Refugees in Syria and Lebanon 1915-1939.”
*Scholarly Monograph*, 2025, <https://doi.org/10.62811/hup.032>.</span>

</div>

<div id="ref-Marom2021Jind" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Marom, Roy. “Jindās: A History of
Lydda’s Rural Hinterland in the 15th to the 20th Centuries CE.” *Lod
Lydda Diospolis –Studies on the Archaeology the History and the Heritage
of the City of Lod and Its Vicinity*, 2021,
<https://doi.org/10.66333/diospolis.2022.01>.</span>

</div>

<div id="ref-Scott2001Mortality" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">Scott, Anne Patricia. “Mortality
Transition and Family Formation in Two Quarters of Gaza City.” *LSHTM
Research Online (London School of Hygiene and Tropical Medicine)*, 2001,
<https://doi.org/10.17037/pubs.04653638>.</span>

</div>

<div id="ref-AlKuwari2025Tribal" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">Al-Kuwari, Maryam. “Tribal
Reawakening and the Future of State-Building in Kuwait and Qatar.” *Gulf
Studies*, 2025, <https://doi.org/10.1007/978-981-97-9663-2>.</span>

</div>

<div id="ref-Altaweel2015Evaluating" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">Altaweel, Mark R, et al.
“Evaluating Settlement Structures in the Ancient Near East Using Spatial
Interaction Entropy Maximization.” *Structure and Dynamics eJournal of
Anthropological and Related Sciences*, 2015,
<https://doi.org/10.5070/sd981028281>.</span>

</div>

<div id="ref-Mitchell2021Church" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">Mitchell, Stephen, et al. “Church
Building and Wine Making East of Ankara. Regional Aspects of Central
Anatolia in the Early Byzantine Period.” *Gephyra*, 2021,
<https://doi.org/10.37095/gephyra.875328>.</span>

</div>

<div id="ref-Issawi1982Economic" class="csl-entry">

<span class="csl-left-margin">120.
</span><span class="csl-right-inline">Issawi, Charles. *An Economic
History of the Middle East and North Africa*. Columbia University Press,
1982, <https://doi.org/10.7312/issa90310>.</span>

</div>

<div id="ref-Ustaoglu2021Reconstruc" class="csl-entry">

<span class="csl-left-margin">121.
</span><span class="csl-right-inline">Ustaoğlu, Eda, and Mustafa Erdem
Kabadayı. “Reconstruction of Residential Land Cover and Spatial Analysis
of Population in Bursa Region (Turkey) in the Mid-Nineteenth Century.”
*Land*, 2021, <https://doi.org/10.3390/land10101077>.</span>

</div>

<div id="ref-Doignon2021Spatial" class="csl-entry">

<span class="csl-left-margin">122.
</span><span class="csl-right-inline">Doignon, Yoann, et al. “The
Spatial Diffusion of Fertility Decline in Egypt (1950–2006).” *Genus*,
2021, <https://doi.org/10.1186/s41118-021-00131-9>.</span>

</div>

<div id="ref-Paredes2025Rural" class="csl-entry">

<span class="csl-left-margin">123.
</span><span class="csl-right-inline">Paredes, Elena, et al.
“Rural-Urban Migration Dynamics and Impact on Agricultural Land
Conversion in the Nile Valley.” *International Journal of Geography
Geology and Environment*, 2025,
<https://doi.org/10.22271/27067483.2025.v7.i2b.575>.</span>

</div>

<div id="ref-OuadahBedidi2013Fertility" class="csl-entry">

<span class="csl-left-margin">124.
</span><span class="csl-right-inline">Ouadah‐Bedidi, Zahia, and Jacques
Vallin. “Fertility and Population Policy in Algeria: Discrepancies
Between Planning and Outcomes.” *Population and Development Review*,
2013, <https://doi.org/10.1111/j.1728-4457.2013.00559.x>.</span>

</div>

<div id="ref-Conte2024Marriage" class="csl-entry">

<span class="csl-left-margin">125.
</span><span class="csl-right-inline">Conte, Édouard. “‘Marriage Crisis’
or ‘Reproductive Revolution’? North Africa’s Eventful Demographic
Transition.” *Afriche e Orienti*, 2024,
<https://doi.org/10.23810/aeoxxvii202325>.</span>

</div>

<div id="ref-Erfani2011Fertility" class="csl-entry">

<span class="csl-left-margin">126.
</span><span class="csl-right-inline">Erfani, Amir. “The Fertility
Transition in Iran: Revolution and Reproduction.” *Canadian Studies in
Population*, 2011, <https://doi.org/10.25336/p69k79>.</span>

</div>

<div id="ref-Erfani2015Family" class="csl-entry">

<span class="csl-left-margin">127.
</span><span class="csl-right-inline">Erfani, Amir. “Family Planning and
Women’s Educational Advancement in Tehran, Iran.” *Canadian Studies in
Population*, 2015, <https://doi.org/10.25336/p6k31p>.</span>

</div>

<div id="ref-Alptekin2024Three" class="csl-entry">

<span class="csl-left-margin">128.
</span><span class="csl-right-inline">Alptekin, Musa Yavuz. “Three
Stages of the Dispersion of the Kurdish Population into Anatolia in the
Post-World War II Era.” *Codrul Cosminului*, 2024,
<https://doi.org/10.4316/cc.2024.01.09>.</span>

</div>

<div id="ref-Dito2013Arab" class="csl-entry">

<span class="csl-left-margin">129.
</span><span class="csl-right-inline">Dito, Mohammed. “Arab Gulf
Cooperation Council in Southwest Asia Migration.” *The Encyclopedia of
Global Human Migration*, 2013,
<https://doi.org/10.1002/9781444351071.wbeghm034>.</span>

</div>

<div id="ref-Wagle2024Labor" class="csl-entry">

<span class="csl-left-margin">130.
</span><span class="csl-right-inline">Wagle, Udaya R. “Labor Migration,
Remittances, and the Economy in the Gulf Cooperation Council Region.”
*Comparative Migration Studies*, 2024,
<https://doi.org/10.1186/s40878-024-00390-3>.</span>

</div>

<div id="ref-Wojtaszek2025Isolated" class="csl-entry">

<span class="csl-left-margin">131.
</span><span class="csl-right-inline">Wojtaszek, Aleksandra, et al.
“Isolated Resilience: Urban Situation in Baghdad Under International
Sanctions (1990-2003).” *Journal of Urban History*, 2025,
<https://doi.org/10.1177/00961442251372939>.</span>

</div>

<div id="ref-Znad2024Conflicts" class="csl-entry">

<span class="csl-left-margin">132.
</span><span class="csl-right-inline">Znad, Ola Sad. “Conflicts &
Immigration Impacts on Built Environment: A Case Study of Arab Marshes
in Iraq.” *Journal of Geoscience and Environment Protection*, 2024,
<https://doi.org/10.4236/gep.2024.129003>.</span>

</div>

<div id="ref-Verdiyeva2019Population" class="csl-entry">

<span class="csl-left-margin">133.
</span><span class="csl-right-inline">Verdiyeva, Nailya. “How the
Population of the Republic of Azerbaijan Is Ageing: Causes and Potential
for Social and Economic Development.” *Population and Economics*, 2019,
<https://doi.org/10.3897/popecon.3.e47233>.</span>

</div>

<div id="ref-Kacka2021Migration" class="csl-entry">

<span class="csl-left-margin">134.
</span><span class="csl-right-inline">Kącka, Katarzyna, and Joanna
Piechowiak-Lamparska. “Migration Processes in the Light of Frozen
Conflicts in the South Caucasus.” *Archiwum Emigracji*, 2021,
<https://doi.org/10.12775/ae.2020.023>.</span>

</div>

<div id="ref-Knudsen2024Urban" class="csl-entry">

<span class="csl-left-margin">135.
</span><span class="csl-right-inline">Knudsen, Are John, and Sarah A.
Tobin. “URBAN DISPLACEMENT.” *Berghahn Books*, 2024,
<https://doi.org/10.3167/9781805393016>.</span>

</div>

<div id="ref-Bartolo2024Demography" class="csl-entry">

<span class="csl-left-margin">136.
</span><span class="csl-right-inline">Bartolo, Giuseppe De. “Demography
and the Israeli-Palestinian Conflict.” *Sociology Study*, 2024,
<https://doi.org/10.17265/2159-5526/2024.06.002>.</span>

</div>

</div>
