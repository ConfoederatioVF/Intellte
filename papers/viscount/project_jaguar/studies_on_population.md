Studies on Population
================
Aust Kätzchen
23 November 2026















- [Abstract](#abstract)
- [Background](#background)
- [Methodology](#methodology)
  - [Canonical 14-Chapter Architecture and Areal
    Masking](#canonical-14-chapter-architecture-and-areal-masking)
  - [Archaeological Substrata and Non-Stationary Matérn
    Kriging](#archaeological-substrata-and-non-stationary-matérn-kriging)
  - [Non-Anachronistic Historical GIS Sub-Administrative
    Architecture](#non-anachronistic-historical-gis-sub-administrative-architecture)
  - [Evidence-Only Settlement Gazetteers and Metropolitan
    Reconciliation](#evidence-only-settlement-gazetteers-and-metropolitan-reconciliation)
- [Testing and Validation](#testing-and-validation)
- [Results](#results)
  - [Long-Run Holocene Demographic Trajectory
    (10000BC-2025)](#long-run-holocene-demographic-trajectory-10000bc-2025)
  - [Conquest Collapse and Colonial Restructuring
    (1492-1898)](#conquest-collapse-and-colonial-restructuring-1492-1898)
  - [Modern Census Expansion and Urban Hierarchy Evolution
    (1821-2025)](#modern-census-expansion-and-urban-hierarchy-evolution-1821-2025)
  - [Comparative Benchmarking against Global Historical
    Compendia](#comparative-benchmarking-against-global-historical-compendia)
- [Limitations](#limitations)
- [Conclusion](#conclusion)
- [Appendix](#appendix)
- [Sources](#sources)
- [Footnotes](#footnotes)

# Abstract

Reconstructing long-run human population across Mesoamerica, the Central
American isthmus, the Antilles and Bermuda requires bridging three
structurally dissimilar evidentiary worlds: prehistoric archaeological
settlement surveys and radiocarbon sequences, sixteenth- to
nineteenth-century colonial fiscal, parish and plantation enumerations,
and republican to contemporary national censuses. Global gridded
datasets such as HYDE allocate historical national totals onto
5-arcminute grids using biophysical suitability rules and static
fractional weights [\[1\]](#ref-KleinGoldewijk2017), whereas continental
demographic syntheses report aggregate trajectories inside modern
sovereign boundaries
[\[2\]](#ref-McEvedyJones1978)[\[3\]](#ref-Maddison2001)[\[4\]](#ref-LiviBacci2007).
Across a 2,92M km² domain stretching from the arid basins of northern
Mexico and the volcanic highlands of Mesoamerica to the lowland karst of
the Maya Petén, the Chibchan isthmus and the Antillean island arc,
backward projection of contemporary national borders and modern urban
weights distorts both pre-Columbian settlement geography and the
spatially asymmetric collapse after 1492. JAGUAR resolves these
distortions from 10000BC to 2025 through a bottom-up spatial-demographic
reconstruction uniting archaeological site density, dual land-use
priors, period-authentic historical administrative boundaries and
evidence-only settlement gazetteers.

JAGUAR integrates 28 constituent chapter documents (14 regional and
chronological literature reviews paired with 14 coordinate-anchored
settlement gazetteers), supported by 238 SHA-256-unique open-access
scholarly PDFs, 15.401 populated settlement trajectories drawn from
63.093 raw chapter gazetteer records (14.702 city-proper records and 699
preserved extra-municipal suburbs under municipal non-decomposition for
unified Ciudad de México) and 3.785 primary historical
sub-administrative enumerations spanning 543 administrative units and 29
territorial regimes across all 118 Common Era HYDE epochs from 1AD to
2025. Pre-statistical surfaces combine 11.970 domestic archaeological
sites (19,98 times the baseline radiocarbon inventory, 99,19% primary
regional institutional provenance and 0,0% crowd-sourced fallback) plus
1.248 CENTAUR northern frontier buffer sites across 1.673 dual HYDE 3.5
and KK10 catchments within a non-stationary Matérn ($\nu = 3/2$)
residual kriging model calibrated across 45.239 regional-plus-buffer
cells enclosing 35.104 domestic terrestrial cells ($\tau_1 = 1,3355$,
$\tau_2 = 2,8713$, zero uninhabitable landmass leakage). From 1500 to
2025, pycnophylactic mass-conserving dasymetric scaling across
non-anachronistic historical GIS boundaries achieves a maximum
sub-administrative unit relative error of 0,0000000576 across 103 scaled
rasters.

Across the 2,92M km² JAGUAR domain, gridded population rose from 480,1k
in 10000BC and 1,39M in 6000BC to 2,93M by 1000BC as sedentary maize
farming consolidated across the Mexican highlands, Oaxaca, the Gulf
coast and the Maya lowlands. Classic and Post-Classic urbanisation
carried domain totals from 2,03M in 1AD and 2,95M in 1000AD to 4,99M in
1500AD, before Eurasian pathogens, famine and colonial disruption halved
the gridded population to 2,50M by 1600AD (with steeper local collapses
exceeding 80% in the Greater Antilles and tropical coastal lowlands).
Colonial demographic recovery and transatlantic plantation settlement
restored domain numbers to 4,69M in 1700, 6,18M in 1800 and 7,23M in
1850; republican census harmonisation and twentieth-century mortality
decline then lifted JAGUAR totals to 17,67M in 1900, 40,56M in 1950,
137,20M in 1990, 189,89M in 2010 and 201,93M in 2025.

<img src="figures/jaguar_areal_coverage_hero.png" width="100%" style="display: block; margin: auto;" />

# Background

Long-run population reconstruction across Mexico, Central America, the
Caribbean and Bermuda poses four distinct cartographic and statistical
problems that global gridded inventories cannot resolve cleanly from
national-level series alone
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-McEvedyJones1978)[\[3\]](#ref-Maddison2001).
Unlike temperate Eurasian river plains where demographic centres
remained spatially persistent across millennia, the JAGUAR macro-region
underwent three radical geographical inversions between the mid-Holocene
and the twenty-first century.

Pre-Columbian demographic density did not align with contemporary
sovereign frontiers or modern industrial coastlines. Dense Formative,
Classic and Post-Classic societies concentrated in highland volcanic
basins (the Basin of Mexico, the Puebla-Tlaxcala valley, Oaxaca and the
Guatemalan highlands), fertile Gulf alluvial corridors, the karst
lowlands of the Petén and northern Yucatán, and the coastal and interior
valleys of Hispaniola and Puerto Rico
[\[5\]](#ref-SandersParsonsSantley1979)[\[6\]](#ref-Kowalewski1989)[\[7\]](#ref-Blanton1999)[\[8\]](#ref-CulbertRice1990)[\[9\]](#ref-KeeganHofman2017).
Ancient mitochondrial and nuclear genomic series confirm deep regional
population continuity and early demographic structuring across these
highland and coastal corridors
[\[10\]](#ref-Gonzalezmartin2015Demographic)[\[11\]](#ref-Villaislas2023Demographic).
Modern borders such as the straight-line boundaries separating Mexico,
Guatemala and Belize across the Petén forest, or the northern meridian
separating Baja California from Sonora, cut directly through unified
pre-Columbian hydrological and cultural zones. When gridded
reconstructions disaggregate modern country totals backward into 1000BC
or 800AD, artificial density cliffs emerge along geometric lines that
did not exist before nineteenth- and twentieth-century treaties.

The sixteenth-century demographic collapse following European contact
was neither uniform across space nor synchronous across ecological zones
[\[12\]](#ref-BorahCook1963)[\[13\]](#ref-CookBorah1971)[\[14\]](#ref-Denevan1992)[\[15\]](#ref-Whitmore1992)[\[16\]](#ref-Koch2019).
In the Greater Antilles, epidemic mortality, forced labour and early
colonial landscape transformation eliminated the vast majority of the
indigenous Taíno population within two generations of 1492
[\[17\]](#ref-Sauer1966)[\[18\]](#ref-Henige1978)[\[19\]](#ref-LiviBacci2003)[\[20\]](#ref-AndersonCordova2017)[\[21\]](#ref-Hooghiemstra2018Columbus)[\[22\]](#ref-Carrasquillo2019Creacio).
On the Mesoamerican mainland, repeated epidemics of smallpox, measles
and haemorrhagic *huey cocoliztli* (including documented *Salmonella
enterica* outbreaks during megadrought intervals) struck tropical coasts
and highland basins with sharply differing intensities between 1519 and
1650
[\[23\]](#ref-Gibson1964)[\[24\]](#ref-Brooks1993)[\[25\]](#ref-Mccaa1999Siglo)[\[26\]](#ref-AcunaSoto2002)[\[27\]](#ref-Vagene2018)[\[28\]](#ref-Carabes2021Changes)[\[29\]](#ref-Fernandez2023Epidemias)[\[30\]](#ref-Lovell1989Supervivientes)[\[31\]](#ref-Lovell1992)[\[32\]](#ref-Newson1986).
Representing this transformation through a single national multiplier
erases the divergence between depopulated lowlands (such as the Petén,
Veracruz and Hispaniola), resilient indigenous highland cores (such as
Oaxaca, Chiapas and the Cuchumatán mountains) and newly founded colonial
silver-mining cities across the Bajío and northern Zacatecas
[\[33\]](#ref-Brading1971)[\[34\]](#ref-Gerhard1993)[\[35\]](#ref-MinoGrijalva2001).

Between 1650 and 1898 the Caribbean basin experienced a second
demographic inversion driven by the transatlantic slave trade and
imperial sugar economies
[\[36\]](#ref-EltisRichardson2010)[\[37\]](#ref-EngermanHigman1997)[\[38\]](#ref-Higman1984).
Small islands that had held modest pre-contact numbers or had been
nearly emptied after 1520 (Barbados, Jamaica, Martinique, Guadeloupe,
Saint-Domingue and western Cuba) rapidly attained some of the highest
rural densities in the Western Hemisphere, while Bermuda developed a
distinct maritime parish demography in the western Atlantic
[\[39\]](#ref-Kuczynski1953)[\[40\]](#ref-Roberts1957)[\[41\]](#ref-Deason2012Interdisciplinary)[\[42\]](#ref-Geggus1997)[\[43\]](#ref-Geggus2020Impact)[\[44\]](#ref-MoreauStMery1797).
Accurate spatial gridding across this period requires island-specific
colonial enumerations and period-authentic imperial frontiers, including
the 1697-1795 Hispaniola partition and the 1822-1844 Haitian unification
of the island, rather than late twentieth-century Caribbean state
aggregates.

Modern census integration across 37 sovereign and dependent
jurisdictions suffers from inconsistent urban definitions and
administrative fragmentation. In Mexico, treating the 16 constituent
*alcaldías* of Ciudad de México as separate cities artificially
dismantles the hemisphere’s largest highland metropolis, whereas
conflating municipal-level totals with city-proper cores distorts
rank-size scaling across Central America and the Antilles
[\[45\]](#ref-Unikel1976)[\[46\]](#ref-Garza2003)[\[47\]](#ref-Aguilar2022Peri)[\[48\]](#ref-Maria2017Central)[\[49\]](#ref-INEGICPV2021)[\[50\]](#ref-CONAPO2023).
JAGUAR addresses all four challenges simultaneously, maintaining
continuous northern frontier harmonisation along the 250 km US-Mexico
seam with CENTAUR while preserving strictly regional archaeological,
colonial and republican statistical foundations.

# Methodology

## Canonical 14-Chapter Architecture and Areal Masking

JAGUAR partitions its 2,92M km² terrestrial domain (exact area 2.923.591
km², covering 35.104 domestic 5-arcminute cells inside a 45.239-cell
regional-plus-buffer kriging matrix) into 14 chronological and regional
chapters arranged into three major historical groups (Table 1 and Figure
1). Every chapter pairs a regional demographic literature review with a
coordinate-anchored settlement gazetteer, a 4320x2160 pixel equal-area
mask, a vector sub-regional partition, a provenance ledger and an
archived scholarly library of 16 to 18 unique open-access PDFs across at
least nine distinct institutional domains.

The first five chapters cover Pre-Columbian societies from 10000BC to
European contact. Chapter 1 spans Pre-Columbian Mesoamerica to 1200AD
across 1,79M km² and seven non-Maya ecological zones derived strictly
from organic HydroBASINS watershed divides, tracing Palaeoindian
foraging through Olmec, Teotihuacan, Zapotec and Toltec urbanism
[\[51\]](#ref-Diehl2004)[\[52\]](#ref-Pool2007)[\[53\]](#ref-Baizabal2019Asentamiento)[\[54\]](#ref-Millon1973)[\[55\]](#ref-Cowgill2015)[\[56\]](#ref-Carballo2010Advances)[\[57\]](#ref-Mastache2002)[\[58\]](#ref-Stuardo2005Archaeological).
Chapter 2 isolates the Classic and Post-Classic Maya lands
(2000BC-1524AD, 471,0k km², six ecological zones) across northern
Yucatán, the Petén-Usumacinta basin, Belize, highland Chiapas, highland
Guatemala and the Motagua-Copán corridor with zero modern international
straight lines
[\[8\]](#ref-CulbertRice1990)[\[59\]](#ref-SharerTraxler2006)[\[60\]](#ref-HoustonInomata2009)[\[61\]](#ref-Chase2016Caracol)[\[62\]](#ref-Canuto2018)[\[63\]](#ref-Ringle2021Lidar)[\[64\]](#ref-Sprajc2022Archaeological)[\[65\]](#ref-Hutson2009Midiendo).
Chapter 3 models the Aztec Empire and Late Post-Classic Mexico
(1200AD-1519AD, 1,79M km², eight indigenous polity zones separating the
Basin of Mexico, Tlaxcala, Purépecha Michoacán, Mixtec-Zapotec Oaxaca,
the Huasteca, West Mexico and Aridoamerica)
[\[66\]](#ref-Carrasco1999)[\[67\]](#ref-Pollard1993)[\[68\]](#ref-Pezzutti2007Steps)[\[69\]](#ref-Bush2007Architectural)[\[70\]](#ref-Harris2019Viewed)[\[71\]](#ref-Smith2008AztecCity)[\[72\]](#ref-Berdan2014)[\[73\]](#ref-Lugo2019Nonlinearity)[\[74\]](#ref-Arcuri2003Trade).
Chapters 4 and 5 extend coverage across Pre-Columbian Lower Central
America (10000BC-1502AD, 386,9k km², six Chibchan and isthmian watershed
zones from eastern Honduras to Gran Darién) and the Pre-Columbian
Caribbean Islands (5000BC-1492AD, 321,0k km², seven archipelagic zones
from western Cuba and Hispaniola to the Lucayan Bahamas, Lesser Antilles
and Trinidad)
[\[75\]](#ref-Cooke2005)[\[76\]](#ref-Hoopes2005)[\[77\]](#ref-Herrera2018Alla)[\[78\]](#ref-Fisher2016Identifying)[\[79\]](#ref-Cohen2025Integrating)[\[80\]](#ref-Brodie2016Early)[\[81\]](#ref-Fonseca2017Poblacio)[\[82\]](#ref-Rouse1992)[\[83\]](#ref-Wilson2007)[\[84\]](#ref-Siegel2015)[\[85\]](#ref-Schroeder2018Origins)[\[86\]](#ref-Laffoon2017Multi)[\[87\]](#ref-Laffoon2018Data)[\[88\]](#ref-Hofman2012Life)[\[89\]](#ref-Samson2015Resilience).

Chapters 6 through 10 document Conquest, demographic collapse and
colonial restructuring between 1492 and 1898. Chapter 6 captures
Conquest and Collapse in Mexico and Central America (1518-1650, 2,60M
km², seven early colonial *audiencia* and frontier zones), while Chapter
9 tracks the Spanish Conquest of the Indigenous Caribbean across the
Antilles (1492-1650, 321,0k km², six zones anchored on the *Audiencia de
Santo Domingo*)
[\[13\]](#ref-CookBorah1971)[\[15\]](#ref-Whitmore1992)[\[19\]](#ref-LiviBacci2003)[\[90\]](#ref-Montemayor2024Geographical)[\[91\]](#ref-Salvador2013Clero)[\[92\]](#ref-DeaganCruxent2002)[\[93\]](#ref-Chinea2021Fronteras)[\[94\]](#ref-Slayton2020Modeling)[\[95\]](#ref-Hofman2020Island).
Chapters 7 and 8 then trace the mature colonial administrations of the
Viceroyalty of New Spain (1535-1821, 1,97M km², 12 Bourbon intendancies
and *Provincias Internas*) and the Captaincy General of Guatemala and
Central America including Chiapas, Panama and early British Honduras
(1524-1821, 682,9k km², eight zones with an organic Honduras-Mosquitia
watershed divide)
[\[34\]](#ref-Gerhard1993)[\[96\]](#ref-Gerhard1962)[\[97\]](#ref-Porras1994Poblacio)[\[98\]](#ref-Collhurtado1999Mineri)[\[99\]](#ref-Sanchez2000Algunas)[\[100\]](#ref-Zevallos1999Movimento)[\[101\]](#ref-MacLeod1973)[\[102\]](#ref-Wortman1982)[\[103\]](#ref-Osegueda2024Migrar)[\[104\]](#ref-Wainwright2020Colonial)[\[105\]](#ref-Gali2026Historical)[\[106\]](#ref-HallPerezBrignoli2003).
Chapter 10 spans the Colonial Caribbean Plantation Era (1650-1898,
321,6k km², nine imperial zones including the historical 1697-1795
Hispaniola frontier and Bermuda at 32,3°N, 64,8°W)
[\[37\]](#ref-EngermanHigman1997)[\[38\]](#ref-Higman1984)[\[42\]](#ref-Geggus1997)[\[107\]](#ref-Radburn2019Gold)[\[108\]](#ref-Metzlar2024Unravelling)[\[109\]](#ref-Pluskota2020Freedom)[\[110\]](#ref-Palsson2021Diversity).

Finally, Chapters 11 through 14 cover Republican, Post-Emancipation and
Modern Census demography through 2025: Mexico after Independence
(Chapter 11, 1821-2025, 2,06M km², nine federal macro-zones covering all
32 states), the Central American Republics after Independence including
the 1903-1979 Panama Canal Zone footprint (Chapter 12, 1821-2025, 587,3k
km², eight zones), the Greater Antilles in the Modern Era across Cuba,
Haiti, the Dominican Republic, Jamaica and Puerto Rico (Chapter 13,
1838-2025, 253,7k km², seven zones) and the Lesser Antilles, Bahamas,
Trinidad and Bermuda (Chapter 14, 1838-2025, 67,8k km², ten island
groupings)
[\[111\]](#ref-INEGICensos1996)[\[112\]](#ref-Alba1982)[\[113\]](#ref-PerezBrignoli2010)[\[114\]](#ref-DiazBriquets1983)[\[115\]](#ref-VazquezCalzada1988)[\[116\]](#ref-Bureau2012Census)[\[117\]](#ref-Celade2020Observatorio)[\[118\]](#ref-Celade2024Observatorio)[\[119\]](#ref-BSOBermuda2018).

| Ch. | Regional or Chronological Module | Span | Area (km²) | Zones | Setts | Zipf | PDFs |
|:---|:---|:---|:---|:---|:---|:---|:---|
| **01** | Pre-Columbian Mesoamerica to AD 1200 | 10000BC-1200 | 1,79M | 7 | 336 | 1,09 | 17 |
| **02** | Classic and Post-Classic Maya Lands | 2000BC-1524 | 471k | 6 | 122 | 0,69 | 18 |
| **03** | The Aztec Empire and Late Post-Classic Mexico | 1200-1519 | 1,79M | 8 | 289 | 0,86 | 16 |
| **04** | Pre-Columbian Lower Central America | 10000BC-1502 | 386,9k | 6 | 112 | 0,45 | 18 |
| **05** | Pre-Columbian Caribbean Islands | 5000BC-1492 | 321k | 7 | 102 | 0,46 | 18 |
| **06** | Conquest and Collapse in Mexico and Central America | 1518-1650 | 2,6M | 7 | 99 | 0,74 | 17 |
| **07** | Viceroyalty of New Spain | 1535-1821 | 1,97M | 12 | 826 | 0,67 | 17 |
| **08** | Captaincy General of Guatemala and Central America | 1524-1821 | 682,9k | 8 | 190 | 0,9 | 16 |
| **09** | Spanish Conquest of the Indigenous Caribbean | 1492-1650 | 321k | 6 | 86 | 0,62 | 16 |
| **10** | Colonial Caribbean Plantation Era | 1650-1898 | 321,6k | 9 | 143 | 0,75 | 18 |
| **11** | Mexico after Independence | 1821-2025 | 2,06M | 9 | 12.140 | 0,95 | 17 |
| **12** | Central American Republics after Independence | 1821-2025 | 587,3k | 8 | 469 | 0,92 | 16 |
| **13** | Greater Antilles in the Modern Era | 1838-2025 | 253,7k | 7 | 292 | 1,05 | 17 |
| **14** | Lesser Antilles, Bahamas, Trinidad and Bermuda | 1838-2025 | 67,8k | 10 | 195 | 0,95 | 17 |

Canonical 14-chapter itinerary of JAGUAR showing chronological spans,
equal-area footprints, regional zones, settlement counts, rank-size
exponents and archived scholarly PDFs.

## Archaeological Substrata and Non-Stationary Matérn Kriging

Pre-statistical spatial surfaces from 10000BC through 1850AD, together
with rural sub-district weights in later epochs, rely on a continental
archaeological corpus compiled specifically for JAGUAR without any
crowd-sourced demographic reliance. Across all 35 countries and
territories in the domain, ingestion and cross-repository deduplication
yielded 11.970 unique domestic archaeological sites, representing 19,98
times the baseline global radiocarbon inventory of 599 deduplicated
sites. Of these domestic records, 11.873 sites (99,19%) derive from 15
distinct primary regional monographs and national heritage registers
(11.743 monograph sites, 130 national heritage register sites and 97
radiocarbon database anchors), with 0,0% crowd-sourced fallback. By
macro-jurisdiction, Mexico contributes 8.619 sites (99,95% primary
regional across ten sources), Central America contributes 2.969 sites
(99,56% primary regional across nine sources) and the Caribbean and
Bermuda contribute 382 sites (79,06% primary regional across seven
sources). To prevent boundary edge effects along the northern desert
seam, 1.248 CENTAUR frontier sites within a 250 km northern buffer
across the US Southwest, Texas and southern California join the kriging
matrix (13.218 total sites, Table 2).

The principal archaeological archives include the Witschey and Brown
FAMSI MayaGIS Electronic Atlas (3.246 sites), the UCSB Maya Forest GIS
(2.424 sites), the sixteenth-century *Relaciones Geográficas* and *Suma
de Visitas* historical gazetteer from Digging into Early Colonial Mexico
(2.416 sites), the Harvard Dataverse Archaeological Atlas of Published
Excavations (1.572 sites), the Basin of Mexico Settlement Pattern Survey
(1.292 sites), the University of Pittsburgh Comparative Archaeology
Database regional surveys across Nicaragua, Costa Rica, Panama, Chiapas
and Veracruz (348 sites), the Southwest Social Networks database for
Chihuahua and Sonora (294 sites), the Allen Ancient DNA Resource (73
directly dated sites including pre-contact Caribbean genomic samples),
the Mexican INAH official register (70 sites), the DANS NEXUS1492
Montecristi Coast survey in the northern Dominican Republic (69 sites),
UNESCO World Heritage properties (31 sites), audited archaeological
sites from the US National Park Service NRHP register in Puerto Rico and
the US Virgin Islands (24 sites) and early colonial surveyed parishes of
Bermuda (eight sites)
[\[5\]](#ref-SandersParsonsSantley1979)[\[120\]](#ref-Fernandes2021)[\[121\]](#ref-Nagele2020)[\[122\]](#ref-Fitzpatrick2015).
Pre-kriging cleaning merged 11.126 cross-repository duplicates, stripped
257 natural physiographic features from the colonial gazetteer and 382
non-archaeological modern buildings from Caribbean registers, replaced
164 placeholder register dates and collapsed 864 stacked island-centroid
radiocarbon records while matching 41 fuzzed Caribbean radiocarbon dates
to true field coordinates.

Site intensities were aggregated onto 1.673 domestic geodesic Voronoi
catchments (1.449 active domestic catchments, 86,61% catchment coverage
ratio, median radius 21,65 km, 90th-percentile radius 31,95 km) plus 144
CENTAUR frontier catchments, paired with dual HYDE 3.5 and KK10
biophysical suitability covariates [\[1\]](#ref-KleinGoldewijk2017).
Across nine chronological strata (Palaeoindian-Archaic, Early-Middle
Pre-Classic Olmec, Late Pre-Classic Teotihuacan rise, Classic
Mesoamerica and Maya peak, Epi-Classic and Early Post-Classic Toltec,
Late Post-Classic Aztec and Taíno, Conquest epidemic collapse, Bourbon
colonial plantation and Independence pre-census), JAGUAR fits weighted
least-squares environmental trend models (habitability, natural
vegetation, ecological productivity, fluvial proximity and coastal
access) and interpolates log-intensity residuals via non-stationary
Matérn ($\nu = 3/2$) kriging across 45.239 regional-plus-buffer cells
[\[123\]](#ref-PaciorekSchervish2006). Calibration yields a domain-mean
dimensionless short-range correlation parameter of $\tau_1 = 1,3355$ and
long-range $\tau_2 = 2,8713$ ($\tau_1 = 1,2196$ and effective
short-range scale 26,40 km in the Palaeoindian-Archaic stratum;
$\tau_1 = 1,35$, $\tau_2 = 2,9025$ and effective short-range scales
34,05 km to 37,09 km across the remaining eight strata), with a
nugget-to-sill ratio of 0,04 and component weights $c_1 = 0,80$ and
$c_2 = 0,20$ alongside a two-cell urban mask buffer to prevent
twentieth-century metropolitan sprawl from back-projecting into
pre-industrial strata (Figure 2).

The fitted weighted least-squares covariate coefficients trace clear
ecological transitions across the Holocene without requiring manual
regional tuning. During the Palaeoindian-Archaic horizon
(10000BC-3000BC), coastal access ($\beta_4 = 0,0837$) and fluvial
proximity ($\beta_3 = 0,0483$) exert their strongest pre-agricultural
spatial pull alongside baseline habitability, natural vegetation and
ecological productivity (0,0100 each), reflecting foraging mobility
along estuaries, highland lake margins and alluvial corridors. As
highland rain-fed and terraced agriculture intensified from the
Pre-Classic through the Late Post-Classic, coastal weights declined
monotonically from 0,0511 (Early-Middle Pre-Classic Olmec) and 0,0504
(Late Pre-Classic) to 0,0333 (Classic Maya peak) and 0,0100 (Epi-Classic
Toltec and Late Post-Classic Aztec-Taíno), registering the consolidation
of demographic mass inside interior volcanic valleys and karst uplands.
Immediately following 1519, sixteenth-century demographic collapse and
early Spanish port-and-road reorganisation drove a transient rebound in
fluvial ($\beta_3 = 0,0633$), coastal ($\beta_4 = 0,0626$) and
habitability ($\beta_0 = 0,0121$) weights during the Conquest stratum
before coastal pull moderated to 0,0314 during the Bourbon plantation
era and returned to 0,0100 on the eve of independence.

| Macro-Jurisdiction | Sites | Primary Regional | Regional Share | Crowd | Sources |
|:---|:---|:---|:---|:---|:---|
| **Mexico** | 8.619 | 8.615 | 99,95% | 0% | 10 |
| **Central America** | 2.969 | 2.956 | 99,56% | 0% | 9 |
| **Caribbean and Bermuda** | 382 | 302 | 79,06% | 0% | 7 |
| **Domestic JAGUAR Total** | 11.970 | 11.873 | 99,19% | 0% | 15 |
| **CENTAUR Northern Buffer (250 km)** | 1.248 | 1.017 | 81,49% | 0% | 2 |

Archaeological site provenance and primary institutional coverage across
the three JAGUAR macro-jurisdictions and the northern CENTAUR frontier
buffer.

<img src="figures/jaguar_kriging_diagnostics.png" width="100%" style="display: block; margin: auto;" />

## Non-Anachronistic Historical GIS Sub-Administrative Architecture

Across all 118 overlapping Common Era HYDE epochs from 1AD to 2025,
JAGUAR replaces uniform national downscaling with a strictly
non-anachronistic historical GIS architecture spanning 29 distinct
boundary regimes, 60 primary statistical and archival sources, 543
enumerated administrative units and 3.785 primary sub-administrative
observations (5.768 total compiled rows) across 37 jurisdictions (Table
3, Table 4 and Figure 3). Every polygon geometry matches the authentic
territorial boundaries of its epoch, prohibiting backward projection of
twentieth-century provincial or state splits into colonial or
nineteenth-century rasters.

Prior to 1500, sub-regional partitions follow pure organic HydroBASINS
watersheds across Mexico and Central America alongside intact island
territories across the Caribbean and Bermuda (27 active units in 1500).
In 1600, colonial *audiencias* and early Spanish governorships (33
active units) preserve a unified Baja California peninsula without the
modern 28°N boundary and exclude any anachronistic Belize enclave. By
1700-1800, coverage expands to 57-59 units capturing the 12 Bourbon
intendancies and *Provincias Internas* of New Spain (anchored on
Gerhard’s 1742 reconstruction, the 1790 Revillagigedo census and
Humboldt’s 1803 tables), the provinces of the Captaincy General of
Guatemala (Juarros 1808 and Bishop Cortés y Larraz returns), divided
colonial Hispaniola along its 1697-1795 frontier, four Cuban
jurisdictions and British, French, Dutch and Danish plantation islands
[\[39\]](#ref-Kuczynski1953)[\[96\]](#ref-Gerhard1962)[\[124\]](#ref-SPPRevillagigedo1977)[\[125\]](#ref-Hidalgo2024Michoaca)[\[126\]](#ref-Humboldt1811)[\[127\]](#ref-Juarros1808)[\[128\]](#ref-DanishWestIndies1912).

Following independence, territorial snapshots follow constitutional
realignments closely: the 1824 Mexican Constitution states (unified
Occidente combining Sonora and Sinaloa, unified Yucatán and undivided
Estado de México) alongside Haiti’s 1822-1844 unification of Hispaniola;
mid-nineteenth-century creation of Guerrero and Campeche (147 active
units in 1850); late nineteenth-century republican censuses including
Busto (1880), García Cubas (1884), Costa Rica (1864-1892), Honduras
(1881-1895), Guatemala (1893) and the 1899 US War Department censuses of
Cuba and Puerto Rico (297-302 active units in 1890-1900)
[\[129\]](#ref-Busto1880)[\[130\]](#ref-GarciaCubas1884)[\[131\]](#ref-Davidson2002)[\[132\]](#ref-USWarDeptCuba1900)[\[133\]](#ref-USWarDeptPR1900).
Twentieth-century snapshots introduce Quintana Roo only after 1902, the
Panama Canal Zone strictly from 1903 to 1979 (reverting to Panama in
1980), the 28°N Baja California partition only after 1931, and modern
splits including Cuba’s Artemisa and Mayabeque provinces after 2011 and
Panamá Oeste after 2014
[\[134\]](#ref-INEGIEHM2015)[\[135\]](#ref-USCensusCanalZone1973)[\[136\]](#ref-ONEICuba2014)[\[137\]](#ref-INECPanama2023).
Within every polygon across all 103 post-1500 scaled rasters,
pycnophylactic dasymetric scaling iteratively adjusts 5-arcminute
suitability cells so cell sums reproduce every recorded
sub-administrative total.

| Historical Census Series | Year Span | Territories | Units | Observations |
|:---|:---|:---|:---|:---|
| **Colonial New Spain (1570-1810)** | 1570-1803 | 1 | 17 | 33 |
| **Colonial Central America (1778-1816)** | 1778-1816 | 8 | 22 | 23 |
| **Colonial Caribbean and Bermuda (1655-1899)** | 1655-1891 | 21 | 26 | 127 |
| **Mexican Republic (1820-1889)** | 1803-1894 | 1 | 28 | 432 |
| **Mexico INEGI Censuses (1895-2020)** | 1895-2020 | 1 | 33 | 507 |
| **Central American Republics (1864-2024)** | 1864-2024 | 7 | 104 | 870 |
| **Greater Antilles Historic (1899-1979)** | 1899-2020 | 4 | 30 | 148 |
| **Greater Antilles Modern (1935-2023)** | 1911-2022 | 4 | 76 | 464 |
| **Lesser Antilles, Bahamas and Bermuda (1900-2025)** | 1890-2025 | 24 | 207 | 1.181 |

Compiled primary historical GIS sub-administrative census series across
the 29 non-anachronistic territorial regimes of JAGUAR (543 units and
3.785 observations across 37 jurisdictions).

<img src="figures/jaguar_subadmin_coverage.png" width="100%" style="display: block; margin: auto;" />

| Year | Units | Direct | Scaled Pop. | Boundary Regime Features |
|:---|:---|:---|:---|:---|
| **1500** | 27 | 0 | 5,81M | Organic HydroBASINS watersheds and pre-contact Antilles |
| **1600** | 33 | 10 | 2,56M | Early colonial audiencias; unified Baja California; zero Belize wedge |
| **1700** | 57 | 5 | 5,7M | New Spain intendancy precursors, Guatemala and plantation islands |
| **1800** | 59 | 26 | 6,99M | Bourbon intendancies, Revillagigedo-Humboldt, divided Hispaniola |
| **1850** | 147 | 44 | 7,51M | Early Mexican states (Guerrero, Campeche), post-1844 Hispaniola split |
| **1900** | 302 | 88 | 18,26M | Full republican censuses; unified Baja and pre-1902 Yucatán |
| **1930** | 306 | 154 | 27,81M | Quintana Roo active; unified Baja; Panama Canal Zone active |
| **1950** | 307 | 191 | 40,56M | Post-1931 split Baja California; 32 Mexican states; Canal Zone active |
| **1990** | 302 | 262 | 137,2M | Post-1979 Canal Zone returned to Panama; contemporary NSO grids |
| **2020** | 307 | 263 | 200,79M | Post-2011 Artemisa-Mayabeque and post-2014 Panamá Oeste active |

Representative historical GIS boundary snapshots across the 103
post-1500 pycnophylactic scaling epochs showing active units, direct
enumerations and non-anachronistic territorial features.

## Evidence-Only Settlement Gazetteers and Metropolitan Reconciliation

Across all 14 chapters, JAGUAR compiles 15.401 strictly evidence-based
populated settlement trajectories (14.702 city-proper records and 699
preserved extra-municipal suburbs, selected from 63.093 raw chapter
gazetteer entries) with zero synthetic interpolation and 0,0%
crowd-sourced demographic authority. Primary harvest ingested 125 raw
archival and statistical files (141,6 MB) containing 792.805 official
and academic demographic rows: 762.027 raw INEGI ITER locality records
spanning 1990-2020 across 297.902 unique Mexican localities
(consolidated to 12.383 localities of at least 1.000 inhabitants or
municipal seats), 683 historical city-year records from INEGI
*Estadísticas Históricas de México* (31 cities, 1742-2010), 1.651
colonial settlements from HGIS de las Indias, 2.512 UNSD Demographic
Yearbook city-year records, 4.827 HDX/OCHA sub-national census rows
across Central America and the Caribbean, 1.640 US Census Puerto Rico
records, 494 US Virgin Islands records, 68 INSEE French Antilles commune
returns and national census publications from every Caribbean and
isthmian statistical office
[\[49\]](#ref-INEGICPV2021)[\[134\]](#ref-INEGIEHM2015)[\[138\]](#ref-UNSDHistorical2000)[\[139\]](#ref-USCensusPR2024)[\[140\]](#ref-USCensusUSVI2021)[\[141\]](#ref-Bureau2003Census)[\[142\]](#ref-Census1992Census)[\[143\]](#ref-INSEEDOM2024)[\[144\]](#ref-Celade2016Development).

To avoid municipal distortion in major conurbations, JAGUAR enforces
strict municipal non-decomposition paired with a three-phase
metropolitan reconciliation protocol. Under municipal non-decomposition,
unified Ciudad de México consolidates all 16 constituent *alcaldías* of
the former Distrito Federal as a single city-proper entity (8,24M in
1990, 8,61M in 2000, 8,85M in 2010 and 9,21M in 2020), preventing
artificial fragmentation of the national capital while preserving 657
extra-municipal suburbs across the surrounding Valley of Mexico,
Guadalajara, Monterrey and Puebla metropolitan belts (plus 17 suburbs in
Central America, 17 in the Greater Antilles and eight in the Lesser
Antilles, Bahamas and Bermuda) as subordinate records linked explicitly
to their host cores. Phase 1 normalises city-proper census boundaries;
Phase 2 deduplicates variant spellings and merges overlapping municipal
tracts within metropolitan cores; Phase 3 reconciles city-proper
trajectories against aggregate sub-administrative and national totals so
urban shares never exceed their enclosing district populations.

# Testing and Validation

Quantitative evaluation of JAGUAR rests on five diagnostic criteria
covering archaeological provenance, Matérn kriging fidelity,
sub-administrative mass conservation, northern frontier continuity and
settlement gazetteer integrity (Table 5).

Archaeological substrata audits confirm 11.970 unique domestic sites
(19,98 times the 599-site radiocarbon baseline, far above the 2,5 times
threshold), 99,19% primary regional institutional provenance overall
(99,95% in Mexico, 99,56% in Central America and 79,06% in the Caribbean
and Bermuda), 0,0% crowd-sourced records across every jurisdiction, zero
null or malformed dates and zero out-of-mask domestic points. Across all
1.673 domestic Voronoi catchments, 1.449 catchments (86,61%) carry
active archaeological site observations, complemented by 144 northern
buffer catchments populated by 1.248 CENTAUR sites.

Non-stationary Matérn ($\nu = 3/2$) kriging calibration across the
45.239-cell regional-plus-buffer grid (encompassing all 35.104 domestic
terrestrial cells) achieved residual variogram fits of $R^2 = 0,9991$ to
0,9996 across all nine chronological strata, with effective short-range
scales of 26,40 km in the Palaeoindian-Archaic stratum and 34,05 km to
37,09 km across the eight subsequent strata (domain-mean dimensionless
$\tau_1 = 1,3355$, $\tau_2 = 2,8713$, nugget-to-sill ratio 0,04) and
0,0000 uninhabitable landmass leakage. Visual and texture inspection of
the 5-arcminute outputs confirms crisp topographic alignment along the
Trans-Mexican Volcanic Belt, Oaxaca valleys, Yucatán-Petén lowlands and
Antillean coastlines, with zero isotropic Voronoi blobs, zero Manhattan
diamond artefacts, high-pass spatial contrast averaging 0,3232 on kriged
surfaces (0,3154 on final scaled rasters) and maximum directional
anisotropy of 1,2239.

Automated pycnophylactic checks across all 103 post-1500 scaled rasters
(1500 to 2025) demonstrate strict mass conservation: actual raster sums
match target administrative totals to eight significant figures in every
year, with a worst sub-administrative unit relative error of
0,0000000576 and a worst country-level relative error of 0,0000000522
(nearly five orders of magnitude tighter than the 0,001 tolerance).
Separate mask inspection checked all 14 chapter masks and 11 historical
sub-administrative regime snapshots (1500 through 2020) for zero
anachronistic state borders, zero coastal gaps and intact 10x Bermuda
insets.

Northern frontier harmonisation blends 322 border pixels along the Rio
Grande, Sonoran and Baja California seam with CENTAUR across 52 time
steps, eliminating cross-border density discontinuities between northern
Mexico and the southwestern United States. Parallel settlement gazetteer
audits confirm all 14 chapters pass integrity checks (15.401 populated
trajectories from 63.093 raw gazetteer records, zero empty regional
zones, zero crowd-sourced population figures, unified Ciudad de México
non-decomposition and 238 SHA-256-unique archived scholarly PDFs with a
minimum of 16 PDFs and nine institutional domains per chapter).

| Diagnostic Metric | Observed Value | Benchmark Criterion |
|:---|:---|:---|
| **Domestic archaeological sites (c14 multiplier)** | 11.970 (19,98x) | \>= 2,5x radiocarbon baseline |
| **Primary regional provenance and crowd fallback** | 99,19% / 0% | \>= 50% regional / \<= 25% crowd |
| **Dual HYDE 3.5 + KK10 catchments (active ratio)** | 1.673 (86,61%) | 100% dual-prior compliance |
| **Matérn kriging scale (tau1) and residual R²** | 1,3355 / 0,9991-0,9996 | 0,8-1,6 / \>= 0,95 |
| **Uninhabitable leakage and max anisotropy** | 0 / 1,2239 | \<= 0,02 / \<= 1,5 |
| **HGIS pycnophylactic max unit rel. error (103 yrs)** | 0,0000000576 | \<= 0,001 across all years |
| **CENTAUR northern frontier buffer and seam pixels** | 1.248 sites / 322 px | 250 km buffer, 52 steps |
| **Evidence-only settlement trajectories (suburbs)** | 15.401 (699 suburbs) | 0% crowd pop., 0 empty zones |
| **Archived open-access PDFs (min per chapter)** | 238 PDFs (min 16, 9 dom.) | \>= 15 PDFs, \>= 5 domains |

Quantitative diagnostics for archaeological substrata, non-stationary
Matérn kriging, pycnophylactic historical GIS scaling, frontier
harmonisation and settlement gazetteers.

# Results

## Long-Run Holocene Demographic Trajectory (10000BC-2025)

JAGUAR resolves four structural demographic epochs across Mexico,
Central America, the Caribbean Islands and Bermuda over the past twelve
millennia (Figure 4 and Table 6). During the Palaeoindian and Archaic
transition (10000BC-3000BC), hunter-gatherer and incipient horticultural
populations across the 2,92M km² domain expanded from 480,1k in 10000BC
(0,16 inhabitants/km²) and 649,0k in 8000BC to 1,39M in 6000BC, dipping
during mid-Holocene arid phases to 900,2k in 5000BC and 1,10M in 4000BC
before recovering to 1,72M by 3000BC. Early settlement clustered around
highland lacustrine basins in central Mexico, Tehuacán, Oaxaca, coastal
Veracruz and Chiapas estuaries, the Pacific Nicaraguan and Panamanian
land bridge and early Lithic-Archaic shell-midden camps reaching Cuba
and Hispaniola after 5000BC
[\[75\]](#ref-Cooke2005)[\[84\]](#ref-Siegel2015)[\[121\]](#ref-Nagele2020)[\[122\]](#ref-Fitzpatrick2015).

Sedentary maize agriculture, ceramic village networks and Formative
state formation (3000BC-1AD) lifted gridded population from 1,87M in
2000BC to 2,93M by 1000BC (1,00 inhabitant/km²). Along the humid Gulf
littoral, Olmec monumental centres at San Lorenzo and La Venta
established the earliest Mesoamerican regional hierarchies, while Monte
Albán consolidated the Valley of Oaxaca, Cuicuilco and Cholula expanded
across central highland basins, and Pre-Classic Maya centres such as El
Mirador and Nakbe rose across the karst Petén
[\[6\]](#ref-Kowalewski1989)[\[7\]](#ref-Blanton1999)[\[51\]](#ref-Diehl2004)[\[52\]](#ref-Pool2007)[\[59\]](#ref-SharerTraxler2006)[\[145\]](#ref-Pachecofores2025Radiogenic)[\[146\]](#ref-Williams2025Testing)[\[147\]](#ref-PlunketUrunuela2012).
Simultaneously, Ceramic Age Saladoid seafarers migrated northward from
the Orinoco delta through Trinidad and the Lesser Antilles into Puerto
Rico and Hispaniola, initiating dense horticultural village life across
the islands
[\[9\]](#ref-KeeganHofman2017)[\[82\]](#ref-Rouse1992)[\[148\]](#ref-Curet2005)[\[149\]](#ref-Boomert2016)[\[150\]](#ref-Morenoestrada2013Reconstructing).

<img src="figures/jaguar_longrun_trajectory.png" width="100%" style="display: block; margin: auto;" />

During the Classic and Post-Classic millennia (1AD-1500AD), the gridded
series records steady urban intensification punctuated by regional
reorganisations. Domain population moved from 2,03M in 1AD and 2,03M in
500AD to 2,27M in 600AD, 2,43M in 800AD, 2,95M in 1000AD, 3,24M in
1200AD, 4,39M in 1400AD and a pre-contact crest of 4,99M in 1500AD (1,71
inhabitants/km²). Beneath that smooth macro-regional aggregate,
constituent chapters capture sharp regional cycles: Teotihuacan grew to
over 100k inhabitants in the Basin of Mexico before its sixth-century
contraction
[\[54\]](#ref-Millon1973)[\[55\]](#ref-Cowgill2015)[\[151\]](#ref-Carballo2016);
Classic Maya population peaked across the central and southern lowlands
around 700AD-800AD (Chapter 2 reaching 1,33M across 471,0k km²,
corroborated by airborne LiDAR terrace and causeway surveys across
northern Guatemala and Belize) before Terminal Classic drought,
political conflict and ecological reorganisation shifted Maya
demographic weight toward northern Yucatán and Mayapán
[\[62\]](#ref-Canuto2018)[\[152\]](#ref-Turner1990)[\[153\]](#ref-Webster2002)[\[154\]](#ref-Kennett2012)[\[155\]](#ref-Kennett2022Drought)[\[156\]](#ref-Morfin2013Mayas)[\[157\]](#ref-ChaseChase2012)[\[158\]](#ref-MassonPeraza2014)[\[159\]](#ref-Harvey2020Palynological).
In central Mexico, Toltec Tula bridged the Epi-Classic transition before
Late Post-Classic demographic expansion under the Aztec Triple Alliance
and the Purépecha state lifted Chapter 3 to 3,20M by 1500AD, anchored on
Tenochtitlan’s chinampa-fed metropolitan basin
[\[160\]](#ref-Healan2012)[\[161\]](#ref-Calnek1972)[\[162\]](#ref-Offner1983)[\[163\]](#ref-Hassig1985)[\[164\]](#ref-Rojas2012)[\[165\]](#ref-Smith2012Aztecs).
Across Lower Central America and the Antilles, Chibchan chiefdoms
(Chapter 4, peaking at 521,5k) and Ostionoid-Taíno *cacicazgos* (Chapter
5, 238,3k in the conservative gridded baseline) sustained dispersed
coastal and interior agricultural hierarchies
[\[166\]](#ref-Helms1979)[\[167\]](#ref-Lange1992)[\[168\]](#ref-QuilterHoopes2003)[\[169\]](#ref-Sheets2002)[\[170\]](#ref-Joyce1991)[\[171\]](#ref-Rios2024Poblado)[\[172\]](#ref-Sion2023Transicio)[\[173\]](#ref-Whitehead1995).

| Year | Population | Inhab./km² | Demographic Horizon |
|:---|:---|:---|:---|
| **10000BC** | 480,1k | 0,16 | Palaeoindian foraging across highland lakes and coastal estuaries |
| **6000BC** | 1,39M | 0,48 | Mid-Holocene Archaic horticulture and early Antillean camps |
| **3000BC** | 1,72M | 0,59 | Sedentary maize village emergence and early coastal fisheries |
| **1000BC** | 2,93M | 1 | Formative Olmec, Zapotec, Pre-Classic Maya and Saladoid expansion |
| **1AD** | 2,03M | 0,69 | Late Pre-Classic urbanisation and early Teotihuacan consolidation |
| **600AD** | 2,27M | 0,78 | Classic Teotihuacan, Monte Albán and lowland Maya florescence |
| **1000AD** | 2,95M | 1,01 | Epi-Classic Toltec transition and northern Yucatán urban shift |
| **1400AD** | 4,39M | 1,5 | Late Post-Classic Aztec Triple Alliance, Purépecha and Taíno |
| **1500AD** | 4,99M | 1,71 | Pre-contact eve across Mesoamerica, isthmus and Antilles |
| **1600AD** | 2,5M | 0,85 | Post-conquest epidemic trough across New Spain and Antilles |
| **1700** | 4,69M | 1,6 | Colonial demographic stabilisation and plantation expansion |
| **1800** | 6,18M | 2,11 | Late Bourbon intendancies, Captaincy General and sugar peak |
| **1850** | 7,23M | 2,47 | Early republican Mexico, isthmian states and post-emancipation islands |
| **1900** | 17,67M | 6,04 | Full national census harmonisation (INEGI, War Dept., isthmus) |
| **1950** | 40,56M | 13,87 | Mid-century mortality decline and rapid metropolitan urbanisation |
| **1990** | 137,2M | 46,93 | Late twentieth-century peak fertility transition and suburbanisation |
| **2025** | 201,93M | 69,07 | Contemporary census stabilisation and demographic ageing |

Consolidated JAGUAR gridded population totals and mean densities across
2,92M km² from 10000BC to 2025.

## Conquest Collapse and Colonial Restructuring (1492-1898)

The sixteenth century represents the deepest demographic contraction in
the twelve-millennium series. In the gridded benchmark, domain
population fell from 4,99M in 1500AD to 2,50M in 1600AD, a century-scale
halving that conceals steeper short-run collapses documented in Chapters
6 and 9 between initial contact and the late sixteenth-century nadir
[\[12\]](#ref-BorahCook1963)[\[13\]](#ref-CookBorah1971)[\[14\]](#ref-Denevan1992)[\[16\]](#ref-Koch2019).
Across Mesoamerica and Central America (Chapter 6, dropping from 4,08M
in 1518 to 2,99M by 1650 after deeper interim troughs in 1580-1620),
successive waves of smallpox (1520), measles (1531) and *cocoliztli*
epidemics (1545 and 1576) struck simultaneously with colonial
*congregación* resettlement, tribute extraction and severe
sixteenth-century drought
[\[15\]](#ref-Whitmore1992)[\[23\]](#ref-Gibson1964)[\[26\]](#ref-AcunaSoto2002)[\[27\]](#ref-Vagene2018)[\[174\]](#ref-Farriss1984)[\[175\]](#ref-Newson1987).
Across the Greater Antilles (Chapter 9), indigenous depopulation was
virtually total within decades of Spanish settlement at La Isabela and
Santo Domingo, leaving early colonial island totals reliant on modest
Iberian and enslaved African arrivals until the mid-seventeenth century
[\[17\]](#ref-Sauer1966)[\[19\]](#ref-LiviBacci2003)[\[20\]](#ref-AndersonCordova2017)[\[92\]](#ref-DeaganCruxent2002)[\[176\]](#ref-AguirreBeltran1946).

Colonial demographic recovery reshaped the spatial geography of the
entire macro-region between 1650 and 1821. In the Viceroyalty of New
Spain (Chapter 7), gridded totals climbed from 1,78M in 1600 to 4,57M by
1820 as mestizo and recovered indigenous populations expanded across the
Bajío, Guadalajara, Puebla, Michoacán and northern silver-mining
provinces of Guanajuato, Zacatecas and San Luis Potosí
[\[33\]](#ref-Brading1971)[\[35\]](#ref-MinoGrijalva2001)[\[126\]](#ref-Humboldt1811)[\[177\]](#ref-RabellRomero1990).
In the Captaincy General of Guatemala (Chapter 8), population rose from
519,0k in 1600 to 1,25M in 1820 (peaking at 1,34M prior to late-colonial
smallpox outbreaks and volcanic disruptions), centred on the Guatemalan
highlands, Santiago de Guatemala, San Salvador and Costa Rica’s Central
Valley while Panama’s transit economy fluctuated with transatlantic
galleon traffic
[\[101\]](#ref-MacLeod1973)[\[102\]](#ref-Wortman1982)[\[113\]](#ref-PerezBrignoli2010)[\[178\]](#ref-Lutz1994)[\[179\]](#ref-Lovell2021Destroying)[\[180\]](#ref-JaenSuarez1978).
Meanwhile, the Colonial Caribbean Plantation Era (Chapter 10)
transformed island demography from 475,4k in 1700 to 1,24M in 1890
through forced African migration (over four million captives disembarked
across the Caribbean), creating extraordinarily dense sugar societies in
French Saint-Domingue prior to the Haitian Revolution, British Jamaica
and Barbados, and nineteenth-century Spanish Cuba and Puerto Rico
[\[36\]](#ref-EltisRichardson2010)[\[37\]](#ref-EngermanHigman1997)[\[38\]](#ref-Higman1984)[\[40\]](#ref-Roberts1957)[\[42\]](#ref-Geggus1997)[\[181\]](#ref-MoyaPons1995)[\[182\]](#ref-Nicholls1979).

## Modern Census Expansion and Urban Hierarchy Evolution (1821-2025)

Between 1850 and 2025, JAGUAR population expanded nearly
twenty-eight-fold in the gridded series, from 7,23M in 1850 and 8,81M in
1890 to 17,67M in 1900 (when full national republican censuses replace
colonial fiscal back-projections across Mexico, Cuba, Puerto Rico and
Central America), 19,59M in 1910, 22,32M in 1920 (registering excess
mortality, displacement and fertility deficits from the Mexican
Revolution and the 1918 influenza pandemic), 27,18M in 1930, 33,16M in
1940 and 40,56M in 1950
[\[111\]](#ref-INEGICensos1996)[\[112\]](#ref-Alba1982)[\[183\]](#ref-McCaa2003)[\[184\]](#ref-Escamillaguerrero2025Impact).
Post-1950 public health expansion, antibiotics, sanitation and
rural-to-urban migration drove rapid demographic growth across all four
modern macro-modules (Table 7): domain population surged to 60,27M in
1960, 77,89M in 1970, 105,92M in 1980, 137,20M in 1990, 164,88M in 2000
and 189,89M in 2010, before fertility decline and out-migration from
Puerto Rico, Cuba and smaller islands slowed growth toward a peak of
208,18M in 2019 and a stabilised census level of 201,93M in 2025
[\[50\]](#ref-CONAPO2023)[\[139\]](#ref-USCensusPR2024)[\[185\]](#ref-Glei2021Mexican)[\[186\]](#ref-INEGuatemala2019)[\[187\]](#ref-INEHonduras2015)[\[188\]](#ref-INIDENicaragua2006)[\[189\]](#ref-INECCostaRica2023)[\[190\]](#ref-DIGESTYC2024)[\[191\]](#ref-SIBBelize2024)[\[192\]](#ref-ONEDomRep2023)[\[193\]](#ref-IHSIHaiti2015)[\[194\]](#ref-STATINJamaica2012).

Across the Lesser Antilles, Bahamas, Trinidad and Bermuda (Chapter 14),
twentieth-century census series capture striking insular divergence:
hydrocarbon industrialisation lifted Trinidad and Tobago above 1,3M
while tourism and financial services expanded the Bahamas, Cayman
Islands, Aruba and Bermuda
[\[119\]](#ref-BSOBermuda2018)[\[195\]](#ref-CSOTrinidad2012)[\[196\]](#ref-NSIBahamas2023)[\[197\]](#ref-ESOCayman2022)[\[198\]](#ref-CBSAruba2022),
whereas volcanic eruptions on Montserrat after 1995 and sustained
emigration held Dominica, Saint Vincent, Barbados, Saint Lucia, Grenada,
Antigua and Saint Kitts near modest twentieth-century ceilings
[\[199\]](#ref-BSSBarbados2023)[\[200\]](#ref-SDMontserrat2019)[\[201\]](#ref-CSODominica2012)[\[202\]](#ref-CSOGrenada2023)[\[203\]](#ref-CSOStLucia2023)[\[204\]](#ref-SOStVincent2014)[\[205\]](#ref-DSStKittsNevis2024)[\[206\]](#ref-SDAntigua2014),
alongside slower demographic trajectories across Anguilla, the British
Virgin Islands, the Turks and Caicos Islands and the Dutch Caribbean
islands
[\[207\]](#ref-ASDAnguilla2012)[\[208\]](#ref-CSOBVI2014)[\[209\]](#ref-DEPSTurksCaicos2014)[\[210\]](#ref-CBSCuracao2024)[\[211\]](#ref-CBSNethAntilles2002)[\[212\]](#ref-CBSNetherlands2025)[\[213\]](#ref-STATSintMaarten2018)[\[214\]](#ref-Jurgens2024There)[\[215\]](#ref-Simonsen2025Introduction).

Sub-national spatial reallocation within the four contemporary modules
was equally pronounced after 1950. Inside Mexico (Chapter 11, rising
from 4,82M in 1830 to 118,78M in 2025 across 12.140 settlements),
industrial manufacturing along the northern border corridor (Monterrey,
Tijuana, Ciudad Juárez and Mexicali), internal rural-to-urban streams,
international labour emigration and coastal tourism in Quintana Roo
shifted growth away from purely central highland dominance even as the
Valley of Mexico conurbation expanded beyond 20M inhabitants across
unified Ciudad de México and its surrounding municipalities in Estado de
México and Hidalgo
[\[45\]](#ref-Unikel1976)[\[46\]](#ref-Garza2003)[\[49\]](#ref-INEGICPV2021)[\[50\]](#ref-CONAPO2023)[\[216\]](#ref-Pimienta2011Internal)[\[217\]](#ref-Hanson2005Emigration).
Across the Central American Republics (Chapter 12, expanding from 1,17M
in 1830 to 45,27M in 2025), steep childhood mortality declines and rapid
urbanisation in Guatemala, El Salvador and Costa Rica’s Central Valley
contrasted sharply with sparsely populated Caribbean rainforests in
Petén, Mosquitia, eastern Nicaragua and Darién, while civil conflict and
emigration reshaped Salvadoran and Nicaraguan cohorts and Panama’s
demographic mass remained anchored along the trans-isthmian corridor
between Panama City and Colón
[\[137\]](#ref-INECPanama2023)[\[186\]](#ref-INEGuatemala2019)[\[187\]](#ref-INEHonduras2015)[\[188\]](#ref-INIDENicaragua2006)[\[189\]](#ref-INECCostaRica2023)[\[190\]](#ref-DIGESTYC2024)[\[191\]](#ref-SIBBelize2024)[\[218\]](#ref-Acevedo2024Emigration)[\[219\]](#ref-Rosas1988Mortalidad)[\[220\]](#ref-Rosas1988Mortalidadb)[\[221\]](#ref-Barahona2006Familias)[\[222\]](#ref-Glei2019Costa).
In the Greater Antilles (Chapter 13, 805,6k in 1840 to 36,95M in 2025),
post-1980 trajectories diverged sharply: rapid demographic ageing and
emigration slowed Cuba and reduced Puerto Rico from its 2004 peak,
whereas Haiti and the Dominican Republic sustained strong natural
increase alongside cross-border migration across Hispaniola
[\[114\]](#ref-DiazBriquets1983)[\[115\]](#ref-VazquezCalzada1988)[\[136\]](#ref-ONEICuba2014)[\[139\]](#ref-USCensusPR2024)[\[192\]](#ref-ONEDomRep2023)[\[193\]](#ref-IHSIHaiti2015)[\[194\]](#ref-STATINJamaica2012)[\[223\]](#ref-Hiortlorenzen2015Envejecimiento)[\[224\]](#ref-Song2023Aging)[\[225\]](#ref-Cabral1995Migracio).

| Modern Census Module | Area (km²) | Opening Pop. | 2025 Pop. | Setts | Suburbs |
|:---|:---|:---|:---|:---|:---|
| **Mexico after Independence** | 2,06M | 4,82M (1830) | 118,78M | 12.140 | 657 |
| **Central American Republics after Independence** | 587,3k | 1,17M (1830) | 45,27M | 469 | 17 |
| **Greater Antilles in the Modern Era** | 253,7k | 805,6k (1840) | 36,95M | 292 | 17 |
| **Lesser Antilles, Bahamas, Trinidad and Bermuda** | 67,8k | 163,1k (1840) | 3,34M | 195 | 8 |

Modern macro-regional demographic expansion across the four republican
and contemporary census chapters of JAGUAR (1830-2025).

Rank-size analysis of the 15.401 populated settlement trajectories
reveals a long-run structural steepening of the urban hierarchy across
JAGUAR (Figure 5). Pre-Columbian lowland and archipelagic settlement
systems without a single imperial capital exhibited shallow rank-size
slopes: $\alpha = 0,45$ ($R^2 = 0,97$) in Lower Central America,
$\alpha = 0,46$ ($R^2 = 0,97$) in the Pre-Columbian Caribbean and
$\alpha = 0,69$ ($R^2 = 0,99$) across the polycentric Classic Maya
lowlands. By contrast, highland imperial basins already displayed steep
primacy, with $\alpha = 1,09$ ($R^2 = 0,88$) in Chapter 1 (dominated by
Teotihuacan) and $\alpha = 0,86$ ($R^2 = 0,75$) in Late Post-Classic
Mexico (dominated by Tenochtitlan). During the colonial period,
administrative decentralisation across *audiencias*, silver-mining towns
and competing island sugar ports kept rank-size exponents moderate
($\alpha = 0,62$ to 0,90, including 0,67 across 826 settlements in New
Spain). Modern industrialisation, railway networks and post-1950
metropolitan primacy pushed every modern chapter close to or above
classic Zipf scaling: $\alpha = 0,95$ in Mexico after Independence
(12.140 settlements anchored by unified Ciudad de México, Guadalajara,
Monterrey, Puebla and Tijuana), $\alpha = 0,92$ in Central America,
$\alpha = 1,05$ in the Greater Antilles (Havana, Santo Domingo,
Port-au-Prince, San Juan and Kingston) and $\alpha = 0,95$ across the
Lesser Antilles, Bahamas, Trinidad and Bermuda
[\[45\]](#ref-Unikel1976)[\[46\]](#ref-Garza2003)[\[226\]](#ref-Chandler1987)[\[227\]](#ref-Modelski2003).

<img src="figures/jaguar_urban_hierarchy_evolution.png" width="100%" style="display: block; margin: auto;" />

## Comparative Benchmarking against Global Historical Compendia

Benchmarking JAGUAR against global historical demographic
reconstructions illustrates both macro-level alignment and decisive
sub-regional refinement (Table 8). For the pre-contact millennia,
JAGUAR’s gridded trajectory (2,93M in 1000BC, 2,03M in 1AD, 2,95M in
1000AD and 4,99M in 1500AD) sits squarely within the
conservative-to-moderate range of global baselines such as McEvedy and
Jones (1978), Maddison (2001) and HYDE 3.2, while individual chapter
syntheses document higher regional peak estimates in the Basin of
Mexico, Oaxaca and the Classic Maya lowlands where archaeological
settlement surveys and LiDAR coverage support denser local
reconstructions
[\[1\]](#ref-KleinGoldewijk2017)[\[2\]](#ref-McEvedyJones1978)[\[3\]](#ref-Maddison2001)[\[14\]](#ref-Denevan1992)[\[62\]](#ref-Canuto2018).

The decisive gain of JAGUAR lies in spatial distribution between 1000BC
and 1950. Rather than projecting twentieth-century Mexican states,
post-1903 Canal Zone divisions or modern Caribbean metropolitan
densities backward onto pre-industrial landscapes, JAGUAR anchors
prehistoric surfaces on 11.970 audited archaeological sites and dual
HYDE 3.5 plus KK10 land-use priors, then transitions across 29 strictly
non-anachronistic administrative regimes tied to 3.785 primary colonial
and republican enumerations. Consequently, the resulting 5-arcminute
rasters preserve the Classic Maya lowland peak and Terminal Classic
shift to Yucatán, the sixteenth-century divergence between depopulated
tropical lowlands and highland Mesoamerican cores, the
eighteenth-century Bajío mining boom and Antillean plantation surge, and
modern metropolitan clustering around unified Ciudad de México,
Monterrey, Guadalajara, Guatemala City, San José, Havana and Santo
Domingo.

| Year | JAGUAR | Primary Regional Evidentiary Pillar |
|:---|:---|:---|
| **10000BC** | 480,1k | Palaeoindian-Archaic radiocarbon and basin surveys |
| **1000BC** | 2,93M | Olmec, Oaxaca, Pre-Classic Maya and Saladoid corpora |
| **1AD** | 2,03M | Teotihuacan, Monte Albán and MayaGIS kriging |
| **1000AD** | 2,95M | Toltec, Yucatán, Chibchan and Ostionoid site networks |
| **1500AD** | 4,99M | Aztec tribute rolls, Rel. Geográficas and watershed masks |
| **1600AD** | 2,5M | Early colonial audiencias, Suma de Visitas and parish rolls |
| **1700** | 4,69M | Colonial New Spain, Guatemala and early plantation counts |
| **1800** | 6,18M | Revillagigedo 1790, Humboldt 1803, Juarros and sugar censuses |
| **1900** | 17,67M | INEGI 1895-1900, War Dept. Cuba/PR 1899, isthmian censuses |
| **1950** | 40,56M | National post-war censuses across 307 active HGIS units |
| **2000** | 164,88M | INEGI ITER, US Census PR/USVI, INSEE and NSO censuses |
| **2025** | 201,93M | Contemporary national censuses and CONAPO/NSO projections |

Benchmark summary of JAGUAR gridded population totals and primary
regional evidentiary pillars from 10000BC to 2025.

# Limitations

Four structural limitations merit transparent documentation for
downstream spatial modellers and historians. First, prehistoric and
contact-eve population totals across Mesoamerica and the Caribbean
remain one of the most contested quantitative debates in historical
demography
[\[12\]](#ref-BorahCook1963)[\[14\]](#ref-Denevan1992)[\[18\]](#ref-Henige1978)[\[19\]](#ref-LiviBacci2003)[\[24\]](#ref-Brooks1993).
While non-stationary Matérn kriging over 11.970 regional archaeological
sites constrains relative spatial gradients far more tightly than
biophysical priors alone, absolute domain totals prior to 1500AD carry
substantial structural uncertainty (±30% to ±50% across highland
Mesoamerica and wider relative intervals in Hispaniola and the Maya
lowlands depending on household occupancy multipliers and site
contemporaneity assumptions). Readers examining high-count versus
low-count contact estimates should consult Chapters 1 through 6 and
Chapter 9 directly, where both conservative gridded totals and
upper-bound archaeological reconstructions are tabulated side by side.

Second, archaeological survey coverage remains uneven across
environments. Open highland basins (the Basin of Mexico and Valley of
Oaxaca) and densely surveyed Maya zones (FAMSI MayaGIS and UCSB Maya
Forest GIS) yield dense site registries, whereas humid Caribbean
rainforests in Mosquitia, eastern Panama, Darién and portions of Cuba
and Haiti suffer from lower ground-survey visibility and heavier
reliance on radiocarbon anchors (accounting for the Caribbean’s 79,06%
regional monograph share versus 99,95% in Mexico and 99,56% in Central
America). Dual HYDE 3.5 and KK10 covariates mitigate under-surveyed
zones during kriging, yet small interior islands and dense tropical
canopies retain wider local prediction variance than surveyed Mexican
basins.

Third, transition discontinuities appear in the continuous gridded
series where historical statistical regimes shift abruptly, most visibly
between 1890 (8,81M) and 1900 (17,67M), and in minor
census-to-projection adjustments between 2019 (208,18M) and 2020
(200,79M). The 1890-1900 step reflects the simultaneous entry of full
national sub-administrative census tables across Mexico (1895/1900),
Cuba (1899), Puerto Rico (1899) and Central America replacing coarser
colonial and nineteenth-century fiscal interpolations in the underlying
global baseline; researchers analysing continuous nineteenth-century
national growth rates should therefore rely on the individual country
census tables compiled in Chapters 7, 8, 10, 11, 12, 13 and 14 rather
than differencing raw gridded sums across the 1890-1900 boundary.

Fourth, historical sub-administrative boundary resolution expands
progressively over time. While modern snapshots deploy 302 to 307 active
sub-administrative units with up to 263 direct census enumerations,
early colonial snapshots between 1500 and 1750 necessarily rely on
coarser *audiencia*, provincial and island-level polygons (27 to 59
active units), delegating intra-provincial rural allocation to the
kriged archaeological and environmental suitability surfaces.

# Conclusion

JAGUAR establishes an integrated, bottom-up historical population
reconstruction across 2,92M km² spanning Mexico, Central America, the
Caribbean Islands and Bermuda from 10000BC to 2025. By uniting 14
chronological and regional chapters, 238 unique open-access scholarly
PDFs, 11.970 primary archaeological sites (plus 1.248 CENTAUR northern
frontier buffer sites) calibrated via non-stationary Matérn
($\nu = 3/2$) kriging across 1.673 dual HYDE 3.5 and KK10 catchments and
45.239 regional-plus-buffer cells ($\tau_1 = 1,3355$,
$\tau_2 = 2,8713$), 29 strictly non-anachronistic historical GIS
administrative regimes covering all 118 Common Era HYDE steps with
pycnophylactic mass conservation (0,0000000576 worst unit relative
error) and 15.401 evidence-only populated settlement trajectories drawn
from 63.093 raw gazetteer records (preserving unified Ciudad de México
and 699 extra-municipal suburbs), JAGUAR resolves persistent spatial
anachronisms in global historical gridding. All 128 output population
rasters are harmonised along the 322-pixel northern CENTAUR seam for
direct integration into pan-American and global Holocene demographic
syntheses.

# Appendix

All 14 constituent regional chapters are organised into three thematic
directories under JAGUAR: Pre-Columbian societies (Chapters 1-5:
Mesoamerica to 1200AD, Classic and Post-Classic Maya Lands, Aztec Empire
and Late Post-Classic Mexico, Lower Central America and Pre-Columbian
Caribbean Islands), Conquest and Colonial regimes (Chapters 6-10:
Conquest and Collapse in Mexico and Central America, Viceroyalty of New
Spain, Captaincy General of Guatemala, Spanish Conquest of the
Indigenous Caribbean and Colonial Caribbean Plantation Era) and Modern
and Census jurisdictions (Chapters 11-14: Mexico after Independence,
Central American Republics, Greater Antilles in the Modern Era and
Lesser Antilles, Bahamas, Trinidad and Bermuda). Each chapter directory
archives its paired literature review and settlement gazetteer
manuscripts, equal-area raster and vector sub-regional masks,
machine-readable settlement trajectories, source saturation ledgers,
visual inspection records and open-access PDF bibliography.

# Sources

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-KleinGoldewijk2017" class="csl-entry">

<span class="csl-left-margin">1.
</span><span class="csl-right-inline">Klein Goldewijk, Kees, et al.
“<span class="nocase">Anthropogenic land use estimates for the Holocene
– HYDE 3.2</span>.” *Earth System Science Data*, 2017,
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
Economy: A Millennial Perspective*. OECD Development Centre, 2001,
<https://doi.org/10.1787/9789264189980-en>.</span>

</div>

<div id="ref-LiviBacci2007" class="csl-entry">

<span class="csl-left-margin">4.
</span><span class="csl-right-inline">Livi-Bacci, Massimo.
*<span class="nocase">A Concise History of World Population</span>*.
Blackwell Publishing, 2007,
<https://doi.org/10.1002/9781118294406>.</span>

</div>

<div id="ref-SandersParsonsSantley1979" class="csl-entry">

<span class="csl-left-margin">5.
</span><span class="csl-right-inline">Sanders, William T., et al.
*<span class="nocase">The Basin of Mexico: Ecological Processes in the
Evolution of a Civilization</span>*. Academic Press, 1979,
<https://www.sciencedirect.com/book/9780126184501>.</span>

</div>

<div id="ref-Kowalewski1989" class="csl-entry">

<span class="csl-left-margin">6.
</span><span class="csl-right-inline">Kowalewski, Stephen A., et al.
*<span class="nocase">Monte Albán’s Hinterland, Part II: Prehispanic
Settlement Patterns in Tlacolula, Etla, and Ocotlán, the Valley of
Oaxaca, Mexico</span>*. University of Michigan Museum of Anthropology,
1989, <https://doi.org/10.3998/mpub.11395313>.</span>

</div>

<div id="ref-Blanton1999" class="csl-entry">

<span class="csl-left-margin">7.
</span><span class="csl-right-inline">Blanton, Richard E., et al.
*Ancient Oaxaca: The Monte Albán State*. Cambridge University Press,
1999, <https://doi.org/10.1017/CBO9780511607844>.</span>

</div>

<div id="ref-CulbertRice1990" class="csl-entry">

<span class="csl-left-margin">8.
</span><span class="csl-right-inline">Culbert, T. Patrick, and Don S.
Rice. *<span class="nocase">Precolumbian Population History in the Maya
Lowlands</span>*. University of New Mexico Press, 1990,
<https://unmpress.com/>.</span>

</div>

<div id="ref-KeeganHofman2017" class="csl-entry">

<span class="csl-left-margin">9.
</span><span class="csl-right-inline">Keegan, William F., and Corinne L.
Hofman. *<span class="nocase">The Caribbean before Columbus</span>*.
Oxford University Press, 2017,
<https://doi.org/10.1093/acprof:oso/9780190605247.001.0001>.</span>

</div>

<div id="ref-Gonzalezmartin2015Demographic" class="csl-entry">

<span class="csl-left-margin">10.
</span><span class="csl-right-inline">González-Martín, Antonio, et al.
“<span class="nocase">Demographic History of Indigenous Populations in
Mesoamerica Based on mtDNA Sequence Data</span>.” *PLOS ONE*, 2015,
<https://doi.org/10.1371/journal.pone.0131791>.</span>

</div>

<div id="ref-Villaislas2023Demographic" class="csl-entry">

<span class="csl-left-margin">11.
</span><span class="csl-right-inline">Villa-Islas, Viridiana, et al.
“<span class="nocase">Demographic history and genetic structure in
pre-Hispanic Central Mexico</span>.” *Science*, 2023,
<https://doi.org/10.1126/science.add6142>.</span>

</div>

<div id="ref-BorahCook1963" class="csl-entry">

<span class="csl-left-margin">12.
</span><span class="csl-right-inline">Borah, Woodrow, and Sherburne F.
Cook. *<span class="nocase">The Aboriginal Population of Central Mexico
on the Eve of the Spanish Conquest</span>*. University of California
Press, 1963, <https://www.ucpress.edu/>.</span>

</div>

<div id="ref-CookBorah1971" class="csl-entry">

<span class="csl-left-margin">13.
</span><span class="csl-right-inline">Cook, Sherburne F., and Woodrow
Borah. *<span class="nocase">Essays in Population History: Mexico and
the Caribbean, Volume I</span>*. University of California Press, 1971,
<https://www.ucpress.edu/>.</span>

</div>

<div id="ref-Denevan1992" class="csl-entry">

<span class="csl-left-margin">14.
</span><span class="csl-right-inline">Denevan, William M.
*<span class="nocase">The Native Population of the Americas in
1492</span>*. University of Wisconsin Press, 1992,
<https://uwpress.wisc.edu/>.</span>

</div>

<div id="ref-Whitmore1992" class="csl-entry">

<span class="csl-left-margin">15.
</span><span class="csl-right-inline">Whitmore, Thomas M.
*<span class="nocase">Disease and Death in Early Colonial Mexico:
Simulating Amerindian Depopulation</span>*. Westview Press, 1992,
<https://doi.org/10.4324/9780429042584>.</span>

</div>

<div id="ref-Koch2019" class="csl-entry">

<span class="csl-left-margin">16.
</span><span class="csl-right-inline">Koch, Alexander, et al.
“<span class="nocase">Earth system impacts of the European arrival and
Great Dying in the Americas after 1492</span>.” *Quaternary Science
Reviews*, 2019,
<https://doi.org/10.1016/j.quascirev.2018.12.004>.</span>

</div>

<div id="ref-Sauer1966" class="csl-entry">

<span class="csl-left-margin">17.
</span><span class="csl-right-inline">Sauer, Carl Ortwin. *The Early
Spanish Main*. University of California Press, 1966,
<https://www.ucpress.edu/>.</span>

</div>

<div id="ref-Henige1978" class="csl-entry">

<span class="csl-left-margin">18.
</span><span class="csl-right-inline">Henige, David.
“<span class="nocase">On the Contact Population of Hispaniola: History
as Higher Mathematics</span>.” *Hispanic American Historical Review*,
1978, <https://doi.org/10.1215/00182168-58.2.217>.</span>

</div>

<div id="ref-LiviBacci2003" class="csl-entry">

<span class="csl-left-margin">19.
</span><span class="csl-right-inline">Livi-Bacci, Massimo.
“<span class="nocase">Return to Hispaniola: Reassessing a Demographic
Catastrophe</span>.” *Hispanic American Historical Review*, 2003,
<https://doi.org/10.1215/00182168-83-1-3>.</span>

</div>

<div id="ref-AndersonCordova2017" class="csl-entry">

<span class="csl-left-margin">20.
</span><span class="csl-right-inline">Anderson-Córdova, Karen F.
*<span class="nocase">Surviving Spanish Conquest: Indian Fight, Flight,
and Cultural Transformation in Hispaniola and Puerto Rico</span>*.
University of Alabama Press, 2017, <https://www.uapress.ua.edu/>.</span>

</div>

<div id="ref-Hooghiemstra2018Columbus" class="csl-entry">

<span class="csl-left-margin">21.
</span><span class="csl-right-inline">Hooghiemstra, H., et al.
“<span class="nocase">Columbus’ environmental impact in the New World:
Land use change in the Yaque River valley, Dominican Republic</span>.”
*The Holocene*, 2018, <https://doi.org/10.1177/0959683618788732>.</span>

</div>

<div id="ref-Carrasquillo2019Creacio" class="csl-entry">

<span class="csl-left-margin">22.
</span><span class="csl-right-inline">Carrasquillo, Rosa Elena.
“<span class="nocase">La creación del primer paisaje colonial español en
las Américas, Santo Domingo, 1492-1548</span>.” *Antípoda: Revista de
Antropología y Arqueología*, 2019,
<https://doi.org/10.7440/antipoda36.2019.04>.</span>

</div>

<div id="ref-Gibson1964" class="csl-entry">

<span class="csl-left-margin">23.
</span><span class="csl-right-inline">Gibson, Charles.
*<span class="nocase">The Aztecs Under Spanish Rule: A History of the
Indians of the Valley of Mexico, 1519-1810</span>*. Stanford University
Press, 1964, <https://www.sup.org/>.</span>

</div>

<div id="ref-Brooks1993" class="csl-entry">

<span class="csl-left-margin">24.
</span><span class="csl-right-inline">Brooks, Francis J.
“<span class="nocase">Revising the Conquest of Mexico: Smallpox,
Sources, and Populations</span>.” *Journal of Interdisciplinary
History*, 1993, <https://doi.org/10.2307/205099>.</span>

</div>

<div id="ref-Mccaa1999Siglo" class="csl-entry">

<span class="csl-left-margin">25.
</span><span class="csl-right-inline">McCaa, Robert.
“<span class="nocase">¿Fue el siglo XVI una catástrofe demográfica para
México? Una respuesta basada en la demografía histórica no
cuantitativa</span>.” *Papeles de Población*, 1999,
<http://www.redalyc.org/articulo.oa?id=11202108>.</span>

</div>

<div id="ref-AcunaSoto2002" class="csl-entry">

<span class="csl-left-margin">26.
</span><span class="csl-right-inline">Acuna-Soto, Rodolfo, et al.
“<span class="nocase">Megadrought and Megadeath in 16th Century
Mexico</span>.” *Emerging Infectious Diseases*, 2002,
<https://doi.org/10.3201/eid0804.010175>.</span>

</div>

<div id="ref-Vagene2018" class="csl-entry">

<span class="csl-left-margin">27.
</span><span class="csl-right-inline">Vågene, Åshild J., et al.
“<span class="nocase">Salmonella enterica genomes from victims of a
major sixteenth-century epidemic in Mexico</span>.” *Nature Ecology &
Evolution*, 2018, <https://doi.org/10.1038/s41559-017-0446-6>.</span>

</div>

<div id="ref-Carabes2021Changes" class="csl-entry">

<span class="csl-left-margin">28.
</span><span class="csl-right-inline">Cárabes, Oscar René Benavides, and
Carlos Viesca Treviño. “<span class="nocase">Changes in indigenous dress
and the cocoliztli epidemic of 1544-1548 in New Spain</span>.” *Social
Medicine*, 2021,
<https://doi.org/10.71164/socialmedicine.v14i1.2021.1305>.</span>

</div>

<div id="ref-Fernandez2023Epidemias" class="csl-entry">

<span class="csl-left-margin">29.
</span><span class="csl-right-inline">Fernández, Andrés Calderón, and
Ernest Sánchez Santiró. “<span class="nocase">Epidemias, población y
tributo en Nueva España en el siglo XVI</span>.” *Tzintzun. Revista de
Estudios Históricos*, 2023,
<https://doi.org/10.35830/treh.vi78.1688>.</span>

</div>

<div id="ref-Lovell1989Supervivientes" class="csl-entry">

<span class="csl-left-margin">30.
</span><span class="csl-right-inline">Lovell, W. George. “SUPERVIVIENTES
DE LA CONQUISTA. LOS MAYAS DE GUATEMALA EN PERSPECTIVA HISTORICA.”
*Anuario de Estudios Centroamericanos*, 1989,
<https://doi.org/10.15517/aeca.v15i1.3236>.</span>

</div>

<div id="ref-Lovell1992" class="csl-entry">

<span class="csl-left-margin">31.
</span><span class="csl-right-inline">Lovell, W. George.
*<span class="nocase">Conquest and Survival in Colonial Guatemala: A
Historical Geography of the Cuchumatán Highlands, 1500-1821</span>*.
McGill-Queen’s University Press, 1992, <https://www.mqup.ca/>.</span>

</div>

<div id="ref-Newson1986" class="csl-entry">

<span class="csl-left-margin">32.
</span><span class="csl-right-inline">Newson, Linda A.
*<span class="nocase">The Cost of Conquest: Indian Decline in Honduras
under Spanish Rule</span>*. Westview Press, 1986,
<https://doi.org/10.4324/9780429309823>.</span>

</div>

<div id="ref-Brading1971" class="csl-entry">

<span class="csl-left-margin">33.
</span><span class="csl-right-inline">Brading, D. A.
*<span class="nocase">Miners and Merchants in Bourbon Mexico,
1763-1810</span>*. Cambridge University Press, 1971,
<https://www.cambridge.org/>.</span>

</div>

<div id="ref-Gerhard1993" class="csl-entry">

<span class="csl-left-margin">34.
</span><span class="csl-right-inline">Gerhard, Peter.
*<span class="nocase">A Guide to the Historical Geography of New
Spain</span>*. University of Oklahoma Press, 1993,
<https://www.oupress.com/>.</span>

</div>

<div id="ref-MinoGrijalva2001" class="csl-entry">

<span class="csl-left-margin">35.
</span><span class="csl-right-inline">Miño Grijalva, Manuel.
*<span class="nocase">El mundo novohispano: Población, ciudades y
economía, siglos XVII y XVIII</span>*. El Colegio de México / Fondo de
Cultura Económica, 2001, <https://www.colmex.mx/>.</span>

</div>

<div id="ref-EltisRichardson2010" class="csl-entry">

<span class="csl-left-margin">36.
</span><span class="csl-right-inline">Eltis, David, and David
Richardson. *<span class="nocase">Atlas of the Transatlantic Slave
Trade</span>*. Yale University Press, 2010,
<https://yalebooks.yale.edu/>.</span>

</div>

<div id="ref-EngermanHigman1997" class="csl-entry">

<span class="csl-left-margin">37.
</span><span class="csl-right-inline">Engerman, Stanley L., and Barry W.
Higman. *<span class="nocase">The Demographic Structure of the Caribbean
Slave Societies in the Eighteenth and Nineteenth Centuries, in General
History of the Caribbean Vol. III</span>*. UNESCO Publishing / Macmillan
Caribbean, London, 1997, <https://unesdoc.unesco.org/>.</span>

</div>

<div id="ref-Higman1984" class="csl-entry">

<span class="csl-left-margin">38.
</span><span class="csl-right-inline">Higman, Barry W.
*<span class="nocase">Slave Populations of the British Caribbean,
1807–1834</span>*. Johns Hopkins University Press, Baltimore, 1984,
<https://www.press.jhu.edu/>.</span>

</div>

<div id="ref-Kuczynski1953" class="csl-entry">

<span class="csl-left-margin">39.
</span><span class="csl-right-inline">Kuczynski, Robert René.
*<span class="nocase">Demographic Survey of the British Colonial Empire,
Volume III: West Indian and American Territories</span>*. Oxford
University Press (Royal Institute of International Affairs), London,
1953, <https://archive.org/details/demographicsurve03kucz>.</span>

</div>

<div id="ref-Roberts1957" class="csl-entry">

<span class="csl-left-margin">40.
</span><span class="csl-right-inline">Roberts, George W.
*<span class="nocase">The Population of Jamaica: An Analysis of Its
Structure and Growth</span>*. Cambridge University Press, Cambridge,
1957, <https://www.cambridge.org/>.</span>

</div>

<div id="ref-Deason2012Interdisciplinary" class="csl-entry">

<span class="csl-left-margin">41.
</span><span class="csl-right-inline">Deason, Michael Leo, et al.
“<span class="nocase">Interdisciplinary approach to the demography of
Jamaica</span>.” *BMC Evolutionary Biology*, 2012,
<https://doi.org/10.1186/1471-2148-12-24>.</span>

</div>

<div id="ref-Geggus1997" class="csl-entry">

<span class="csl-left-margin">42.
</span><span class="csl-right-inline">Geggus, David P.
*<span class="nocase">Slavery, War, and Revolution in the Greater
Caribbean, 1789–1815 / Saint-Domingue on the Eve of the Haitian
Revolution</span>*. Johns Hopkins University Press / University of
Florida, 1997, <https://www.press.jhu.edu/>.</span>

</div>

<div id="ref-Geggus2020Impact" class="csl-entry">

<span class="csl-left-margin">43.
</span><span class="csl-right-inline">Geggus, David Patrick.
“<span class="nocase">The Impact of the Haitian Revolution in the
Atlantic World</span>.” *University of South Carolina Press eBooks*,
2020, <https://doi.org/10.1353/book73025>.</span>

</div>

<div id="ref-MoreauStMery1797" class="csl-entry">

<span class="csl-left-margin">44.
</span><span class="csl-right-inline">Moreau de Saint-Méry, Médéric
Louis Élie. *<span class="nocase">Description topographique, physique,
civile, politique et historique de la partie française de l’isle
Saint-Domingue</span>*. Philadelphia (reprinted Société Française
d’Histoire d’Outre-Mer, 1958), 1797,
<https://archive.org/details/descriptiontopog01more>.</span>

</div>

<div id="ref-Unikel1976" class="csl-entry">

<span class="csl-left-margin">45.
</span><span class="csl-right-inline">Unikel, Luis, et al.
*<span class="nocase">El desarrollo urbano de México: Diagnóstico e
implicaciones futuras</span>*. El Colegio de México, 1976,
<https://www.colmex.mx/>.</span>

</div>

<div id="ref-Garza2003" class="csl-entry">

<span class="csl-left-margin">46.
</span><span class="csl-right-inline">Garza, Gustavo.
*<span class="nocase">La urbanización de México en el siglo XX</span>*.
El Colegio de México, 2003, <https://www.colmex.mx/>.</span>

</div>

<div id="ref-Aguilar2022Peri" class="csl-entry">

<span class="csl-left-margin">47.
</span><span class="csl-right-inline">Aguilar, Adrián Guillermo, et al.
“<span class="nocase">Peri-Urbanization and Land Use Fragmentation in
Mexico City. Informality, Environmental Deterioration, and Ineffective
Urban Policy</span>.” *Frontiers in Sustainable Cities*, 2022,
<https://doi.org/10.3389/frsc.2022.790474>.</span>

</div>

<div id="ref-Maria2017Central" class="csl-entry">

<span class="csl-left-margin">48.
</span><span class="csl-right-inline">Maria, Augustin, et al.
“<span class="nocase">Central America Urbanization Review: Making Cities
Work for Central America</span>.” *World Bank, Washington, DC eBooks*,
2017, <https://doi.org/10.1596/978-1-4648-0985-9>.</span>

</div>

<div id="ref-INEGICPV2021" class="csl-entry">

<span class="csl-left-margin">49.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Geografía (INEGI). “<span class="nocase">Censo de Población y Vivienda
2020 – Tabulados del Cuestionario Básico: Población total por entidad
federativa</span>.” INEGI, Aguascalientes, México, 2021,
<https://www.inegi.org.mx/contenidos/programas/ccpv/2020/tabulados/cpv2020_b_eum_01_poblacion.xlsx>.</span>

</div>

<div id="ref-CONAPO2023" class="csl-entry">

<span class="csl-left-margin">50.
</span><span class="csl-right-inline">Consejo Nacional de Población
(CONAPO). “<span class="nocase">Conciliación Demográfica de 1950 a 2019
y Proyecciones de la Población de México 2020-2070</span>.” Secretaría
de Gobernación, México, 2023, <https://www.gob.mx/conapo>.</span>

</div>

<div id="ref-Diehl2004" class="csl-entry">

<span class="csl-left-margin">51.
</span><span class="csl-right-inline">Diehl, Richard A.
*<span class="nocase">The Olmecs: America’s First Civilization</span>*.
Thames; Hudson, 2004, <https://thamesandhudson.com/>.</span>

</div>

<div id="ref-Pool2007" class="csl-entry">

<span class="csl-left-margin">52.
</span><span class="csl-right-inline">Pool, Christopher A.
*<span class="nocase">Olmec Archaeology and Early Mesoamerica</span>*.
Cambridge University Press, 2007,
<https://doi.org/10.1017/CBO9781139167147>.</span>

</div>

<div id="ref-Baizabal2019Asentamiento" class="csl-entry">

<span class="csl-left-margin">53.
</span><span class="csl-right-inline">Baizabal, Virginia Arieta.
“ASENTAMIENTO Y DINÁMICA POBLACIONAL OLMECA EN LA REGIÓN DE CAPOACAN,
VERACRUZ.” *Clio Arqueológica*, 2019,
<https://doi.org/10.20891/clio.v34n2p207-234>.</span>

</div>

<div id="ref-Millon1973" class="csl-entry">

<span class="csl-left-margin">54.
</span><span class="csl-right-inline">Millon, René.
*<span class="nocase">Urbanization at Teotihuacan, Mexico, Volume 1: The
Teotihuacan Map</span>*. University of Texas Press, 1973,
<https://utpress.utexas.edu/>.</span>

</div>

<div id="ref-Cowgill2015" class="csl-entry">

<span class="csl-left-margin">55.
</span><span class="csl-right-inline">Cowgill, George L.
*<span class="nocase">Ancient Teotihuacan: Early Urbanism in Central
Mexico</span>*. Cambridge University Press, 2015,
<https://doi.org/10.1017/CBO9781139046817>.</span>

</div>

<div id="ref-Carballo2010Advances" class="csl-entry">

<span class="csl-left-margin">56.
</span><span class="csl-right-inline">Carballo, David M.
“<span class="nocase">Advances in the Household Archaeology of Highland
Mesoamerica</span>.” *Journal of Archaeological Research*, 2010,
<https://doi.org/10.1007/s10814-010-9045-7>.</span>

</div>

<div id="ref-Mastache2002" class="csl-entry">

<span class="csl-left-margin">57.
</span><span class="csl-right-inline">Mastache, Alba Guadalupe, et al.
*<span class="nocase">Ancient Tollan: Tula and the Toltec
Heartland</span>*. University Press of Colorado, 2002,
<https://upcolorado.com/>.</span>

</div>

<div id="ref-Stuardo2005Archaeological" class="csl-entry">

<span class="csl-left-margin">58.
</span><span class="csl-right-inline">Stuardo, Rodrigo Liendo.
“<span class="nocase">An archaeological study of settlement distribution
in the Palenque area, Chiapas, Mexico</span>.” *Anthropological
Notebooks*, 2005,
<https://anthropological-notebooks.zrc-sazu.si/Notebooks/article/view/403>.</span>

</div>

<div id="ref-SharerTraxler2006" class="csl-entry">

<span class="csl-left-margin">59.
</span><span class="csl-right-inline">Sharer, Robert J., and Loa P.
Traxler. *The Ancient Maya*. Stanford University Press, 2006,
<https://www.sup.org/>.</span>

</div>

<div id="ref-HoustonInomata2009" class="csl-entry">

<span class="csl-left-margin">60.
</span><span class="csl-right-inline">Houston, Stephen D., and Takeshi
Inomata. *The Classic Maya*. Cambridge University Press, 2009,
<https://www.cambridge.org/>.</span>

</div>

<div id="ref-Chase2016Caracol" class="csl-entry">

<span class="csl-left-margin">61.
</span><span class="csl-right-inline">Chase, Diane Z., and Arlen F.
Chase. “<span class="nocase">Caracol, Belize, and Changing Perceptions
of Ancient Maya Society</span>.” *Journal of Archaeological Research*,
2016, <https://doi.org/10.1007/s10814-016-9101-z>.</span>

</div>

<div id="ref-Canuto2018" class="csl-entry">

<span class="csl-left-margin">62.
</span><span class="csl-right-inline">Canuto, Marcello A., et al.
“<span class="nocase">Ancient lowland Maya complexity as revealed by
airborne laser scanning of northern Guatemala</span>.” *Science*, 2018,
<https://doi.org/10.1126/science.aau0137>.</span>

</div>

<div id="ref-Ringle2021Lidar" class="csl-entry">

<span class="csl-left-margin">63.
</span><span class="csl-right-inline">Ringle, William M., et al.
“<span class="nocase">Lidar survey of ancient Maya settlement in the
Puuc region of Yucatan, Mexico</span>.” *PLoS ONE*, 2021,
<https://doi.org/10.1371/journal.pone.0249314>.</span>

</div>

<div id="ref-Sprajc2022Archaeological" class="csl-entry">

<span class="csl-left-margin">64.
</span><span class="csl-right-inline">Šprajc, Ivan, et al.
“<span class="nocase">Archaeological landscape, settlement dynamics, and
sociopolitical organization in the Chactún area of the central Maya
Lowlands</span>.” *PLoS ONE*, 2022,
<https://doi.org/10.1371/journal.pone.0262921>.</span>

</div>

<div id="ref-Hutson2009Midiendo" class="csl-entry">

<span class="csl-left-margin">65.
</span><span class="csl-right-inline">Hutson, Scott, et al.
“<span class="nocase">Midiendo una metrópoli: metodología y asentamiento
en Chunchucmil, Yucatán</span>.” *Estudios de Cultura Maya*, 2009,
<http://www.scielo.org.mx/scielo.php?script=sci_arttext&pid=S0185-25742009000100001>.</span>

</div>

<div id="ref-Carrasco1999" class="csl-entry">

<span class="csl-left-margin">66.
</span><span class="csl-right-inline">Carrasco, Pedro.
*<span class="nocase">The Tenochca Empire of Ancient Mexico: The Triple
Alliance of Tenochtitlan, Tetzcoco, and Tlacopan</span>*. University of
Oklahoma Press, 1999, <https://www.oupress.com/>.</span>

</div>

<div id="ref-Pollard1993" class="csl-entry">

<span class="csl-left-margin">67.
</span><span class="csl-right-inline">Pollard, Helen Perlstein.
*<span class="nocase">Taríacuri’s Legacy: The Prehispanic Tarascan
State</span>*. University of Oklahoma Press, 1993,
<https://www.oupress.com/>.</span>

</div>

<div id="ref-Pezzutti2007Steps" class="csl-entry">

<span class="csl-left-margin">68.
</span><span class="csl-right-inline">Pezzutti, Florencia, et al.
“<span class="nocase">The steps of kings: terraced landscapes in the
Lake Pátzcuaro Basin, Michoacán, México</span>.” *Digital Collections of
Colorado (Colorado State University)*, 2007,
<https://doi.org/10.25675/3.018730>.</span>

</div>

<div id="ref-Bush2007Architectural" class="csl-entry">

<span class="csl-left-margin">69.
</span><span class="csl-right-inline">Bush, Jason W., et al.
“<span class="nocase">Architectural patterning in the Purepecha
heartland: an intrasite settlement study at the urban center of Sacapu
Angamuco, Michoacán, México</span>.” *Digital Collections of Colorado
(Colorado State University)*, 2007,
<https://doi.org/10.25675/3.018998>.</span>

</div>

<div id="ref-Harris2019Viewed" class="csl-entry">

<span class="csl-left-margin">70.
</span><span class="csl-right-inline">Harris, Edwin, et al.
“<span class="nocase">Viewed from above: extracting the built
environment from the ancient Purépecha site of Angamuco through
development of a new methodology</span>.” *Digital Collections of
Colorado (Colorado State University)*, 2019,
<https://doi.org/10.25675/3.021436>.</span>

</div>

<div id="ref-Smith2008AztecCity" class="csl-entry">

<span class="csl-left-margin">71.
</span><span class="csl-right-inline">Smith, Michael E. *Aztec
City-State Capitals*. University Press of Florida, 2008,
<https://upf.com/>.</span>

</div>

<div id="ref-Berdan2014" class="csl-entry">

<span class="csl-left-margin">72.
</span><span class="csl-right-inline">Berdan, Frances F.
*<span class="nocase">Aztec Archaeology and Ethnohistory</span>*.
Cambridge University Press, 2014,
<https://doi.org/10.1017/CBO9781139017046>.</span>

</div>

<div id="ref-Lugo2019Nonlinearity" class="csl-entry">

<span class="csl-left-margin">73.
</span><span class="csl-right-inline">Lugo, Igor, and Martha G.
Alatriste-Contreras. “<span class="nocase">Nonlinearity and distance of
ancient routes in the Aztec Empire</span>.” *PLOS ONE*, 2019,
<https://doi.org/10.1371/journal.pone.0218593>.</span>

</div>

<div id="ref-Arcuri2003Trade" class="csl-entry">

<span class="csl-left-margin">74.
</span><span class="csl-right-inline">Arcuri, Marcia M.
“<span class="nocase">Trade, tribute and market: the role of the
pochteca in the organization of the Mexica State</span>.” *Revista Do
Museu de Arqueologia e Etnologia*, 2003,
<https://doi.org/10.11606/issn.2448-1750.revmae.2003.109487>.</span>

</div>

<div id="ref-Cooke2005" class="csl-entry">

<span class="csl-left-margin">75.
</span><span class="csl-right-inline">Cooke, Richard.
“<span class="nocase">Prehistory of Native Americans on the Central
American Land Bridge: Colonization, Dispersal, and Divergence</span>.”
*Journal of Archaeological Research*, 2005,
<https://doi.org/10.1007/s10804-005-2486-4>.</span>

</div>

<div id="ref-Hoopes2005" class="csl-entry">

<span class="csl-left-margin">76.
</span><span class="csl-right-inline">Hoopes, John W.
“<span class="nocase">The Emergence of Social Complexity in the Chibchan
World of Southern Central America and Northern Colombia, AD
300-600</span>.” *Journal of Archaeological Research*, 2005,
<https://doi.org/10.1007/s10814-005-0809-4>.</span>

</div>

<div id="ref-Herrera2018Alla" class="csl-entry">

<span class="csl-left-margin">77.
</span><span class="csl-right-inline">Herrera, Mauricio Murillo.
“<span class="nocase">Más allá de los peregrinos y el oro: el desarrollo
social precolombino en Costa Rica, Panamá y el norte de
Colombia</span>.” *Revista Do Museu de Arqueologia e Etnologia*, 2018,
<https://doi.org/10.11606/issn.2448-1750.revmae.2018.151522>.</span>

</div>

<div id="ref-Fisher2016Identifying" class="csl-entry">

<span class="csl-left-margin">78.
</span><span class="csl-right-inline">Fisher, Christopher T., et al.
“<span class="nocase">Identifying Ancient Settlement Patterns through
LiDAR in the Mosquitia Region of Honduras</span>.” *PLoS ONE*, 2016,
<https://doi.org/10.1371/journal.pone.0159890>.</span>

</div>

<div id="ref-Cohen2025Integrating" class="csl-entry">

<span class="csl-left-margin">79.
</span><span class="csl-right-inline">Cohen, Anna S., et al.
“<span class="nocase">Integrating remote datasets to identify precontact
architecture and settlement patterns along the Wampu River system,
Eastern Honduras</span>.” *PLOS One*, 2025,
<https://doi.org/10.1371/journal.pone.0335239>.</span>

</div>

<div id="ref-Brodie2016Early" class="csl-entry">

<span class="csl-left-margin">80.
</span><span class="csl-right-inline">Brodie, Laura, et al.
“<span class="nocase">Early social complexity at Bolas, Costa Rica:
First year southern Costa Rica archaeological project (Scrap)
results</span>.” *Arqueología*, 2016,
<https://doi.org/10.34096/arqueologia.t22.n2.3237>.</span>

</div>

<div id="ref-Fonseca2017Poblacio" class="csl-entry">

<span class="csl-left-margin">81.
</span><span class="csl-right-inline">Fonseca, Juan Carlos Solórzano.
“<span class="nocase">La población indígena de Costa Rica en el siglo
XVI al momento del contacto con los europeos</span>.” *Anuario de
Estudios Centroamericanos*, 2017,
<https://doi.org/10.15517/aeca.v43i0.31561>.</span>

</div>

<div id="ref-Rouse1992" class="csl-entry">

<span class="csl-left-margin">82.
</span><span class="csl-right-inline">Rouse, Irving.
*<span class="nocase">The Tainos: Rise and Decline of the People Who
Greeted Columbus</span>*. Yale University Press, 1992,
<https://yalebooks.yale.edu/>.</span>

</div>

<div id="ref-Wilson2007" class="csl-entry">

<span class="csl-left-margin">83.
</span><span class="csl-right-inline">Wilson, Samuel M.
*<span class="nocase">The Archaeology of the Caribbean</span>*.
Cambridge University Press, 2007,
<https://doi.org/10.1017/CBO9780511816505>.</span>

</div>

<div id="ref-Siegel2015" class="csl-entry">

<span class="csl-left-margin">84.
</span><span class="csl-right-inline">Siegel, Peter E., et al.
“<span class="nocase">Paleoenvironmental evidence for first human
colonization of the eastern Caribbean</span>.” *Quaternary Science
Reviews*, 2015,
<https://doi.org/10.1016/j.quascirev.2015.10.014>.</span>

</div>

<div id="ref-Schroeder2018Origins" class="csl-entry">

<span class="csl-left-margin">85.
</span><span class="csl-right-inline">Schroeder, Hannes, et al.
“<span class="nocase">Origins and genetic legacies of the Caribbean
Taino</span>.” *Proceedings of the National Academy of Sciences*, 2018,
<https://doi.org/10.1073/pnas.1716839115>.</span>

</div>

<div id="ref-Laffoon2017Multi" class="csl-entry">

<span class="csl-left-margin">86.
</span><span class="csl-right-inline">Laffoon, Jason E., et al.
“<span class="nocase">A Multi-Isotope Investigation of Human and Dog
Mobility and Diet in the Pre-Colonial Antilles</span>.” *Environmental
Archaeology*, 2017,
<https://doi.org/10.1080/14614103.2017.1322831>.</span>

</div>

<div id="ref-Laffoon2018Data" class="csl-entry">

<span class="csl-left-margin">87.
</span><span class="csl-right-inline">Laffoon, Jason E., and Thomas P.
Leppard. “<span class="nocase">87Sr/86Sr data indicate human
post-juvenile residence mobility decreases over time-elapsed since
initial Holocene island colonization in the Pacific and
Caribbean</span>.” *Archaeological and Anthropological Sciences*, 2018,
<https://doi.org/10.1007/s12520-018-0623-9>.</span>

</div>

<div id="ref-Hofman2012Life" class="csl-entry">

<span class="csl-left-margin">88.
</span><span class="csl-right-inline">Hofman, Corinne L., et al.
“<span class="nocase">Life and death at precolumbian Lavoutte, Saint
Lucia, Lesser Antilles</span>.” *Journal of Field Archaeology*, 2012,
<https://doi.org/10.1179/0093469012z.00000000020>.</span>

</div>

<div id="ref-Samson2015Resilience" class="csl-entry">

<span class="csl-left-margin">89.
</span><span class="csl-right-inline">Samson, Alice, et al.
“<span class="nocase">Resilience in Pre-Columbian Caribbean
House-Building: Dialogue Between Archaeology and Humanitarian
Shelter</span>.” *Human Ecology*, 2015,
<https://doi.org/10.1007/s10745-015-9741-5>.</span>

</div>

<div id="ref-Montemayor2024Geographical" class="csl-entry">

<span class="csl-left-margin">90.
</span><span class="csl-right-inline">Montemayor, Julián.
“<span class="nocase">The Geographical relations in the 16th century.
Changes in agriculture in New Spain half a century after the
conquest</span>.” *Anuario Histórico Ibérico Anuário Histórico Ibérico*,
2024, <https://doi.org/10.31338/ahi.2024.3.10>.</span>

</div>

<div id="ref-Salvador2013Clero" class="csl-entry">

<span class="csl-left-margin">91.
</span><span class="csl-right-inline">Salvador, Rodolfo Aguirre.
“<span class="nocase">El clero de Nueva España y las congregaciones de
indios: de la evangelización inicial al III Concilio Provincial mexicano
de 1585</span>.” *Revista Complutense de Historia de América*, 2013,
<https://doi.org/10.5209/rev_rcha.2013.v39.42681>.</span>

</div>

<div id="ref-DeaganCruxent2002" class="csl-entry">

<span class="csl-left-margin">92.
</span><span class="csl-right-inline">Deagan, Kathleen, and José María
Cruxent. *<span class="nocase">Columbus’s Outpost among the Taínos:
Spain and America at La Isabela, 1493-1498</span>*. Yale University
Press, 2002, <https://yalebooks.yale.edu/>.</span>

</div>

<div id="ref-Chinea2021Fronteras" class="csl-entry">

<span class="csl-left-margin">93.
</span><span class="csl-right-inline">Chinea, Jorge Luis.
“<span class="nocase">FRONTERAS POROSAS, DESTINOS COMPARTIDOS: notas
sobre los vínculos históricos entre Puerto Rico y La Española/Santo
Domingo desde la época precolonial hasta la consolidación del control
colonial español, ca. 1550</span>.” *Revista Brasileira Do Caribe*,
2021,
<https://periodicoseletronicos.ufma.br/index.php/rbrascaribe/article/view/17651>.</span>

</div>

<div id="ref-Slayton2020Modeling" class="csl-entry">

<span class="csl-left-margin">94.
</span><span class="csl-right-inline">Slayton, Emma R.
“<span class="nocase">Modeling Amerindian Sea Travel in the Early
Colonial Caribbean</span>.” *Digital Humanities Quarterly*, 2020,
<https://doi.org/10.63744/yd4bg58fwfx2>.</span>

</div>

<div id="ref-Hofman2020Island" class="csl-entry">

<span class="csl-left-margin">95.
</span><span class="csl-right-inline">Hofman, Corinne L., et al.
“<span class="nocase">Island networks: Transformations of
inter-community social relationships in the Lesser Antilles at the
advent of European colonialism</span>.” *The Journal of Island and
Coastal Archaeology*, 2020,
<https://doi.org/10.1080/15564894.2020.1748770>.</span>

</div>

<div id="ref-Gerhard1962" class="csl-entry">

<span class="csl-left-margin">96.
</span><span class="csl-right-inline">Gerhard, Peter.
*<span class="nocase">México en 1742</span>*. Editorial José Porrúa e
Hijos, México, 1962, <https://openlibrary.org/works/OL1802685W>.</span>

</div>

<div id="ref-Porras1994Poblacio" class="csl-entry">

<span class="csl-left-margin">97.
</span><span class="csl-right-inline">Porras, Agustín Grajales.
“<span class="nocase">La población de la Intendencia de Puebla en las
postrimerías del régimen colonial</span>.” *Secuencia*, 1994,
<https://doi.org/10.18234/secuencia.v0i29.466>.</span>

</div>

<div id="ref-Collhurtado1999Mineri" class="csl-entry">

<span class="csl-left-margin">98.
</span><span class="csl-right-inline">Coll-Hurtado, Atlántida, and María
Teresa Sánchez Salazar. “<span class="nocase">La minería en el Obispado
de Michoacán a mediados del siglo XVIII</span>.” *Investigaciones
Geográficas*, 1999, <https://doi.org/10.14350/rig.59087>.</span>

</div>

<div id="ref-Sanchez2000Algunas" class="csl-entry">

<span class="csl-left-margin">99.
</span><span class="csl-right-inline">Sánchez, Lilia V. Oliver.
“<span class="nocase">Algunas aportaciones de la demografía histórica en
el occidente de México. Siglos XVIII y XIX</span>.” *Papeles de
Población*, 2000,
<http://www.redalyc.org/articulo.oa?id=11202608>.</span>

</div>

<div id="ref-Zevallos1999Movimento" class="csl-entry">

<span class="csl-left-margin">100.
</span><span class="csl-right-inline">Perez Zevallos, Juan Manuel.
“<span class="nocase">El movimento de poblacion como estrategia de
sobrevivencia de los indios en la Nueva España</span>.” *Estudos Ibero
Americanos*, 1999,
<https://revistaseletronicas.pucrs.br/ojs/index.php/iberoamericana/article/view/25505/14902>.</span>

</div>

<div id="ref-MacLeod1973" class="csl-entry">

<span class="csl-left-margin">101.
</span><span class="csl-right-inline">MacLeod, Murdo J. *Spanish Central
America: A Socioeconomic History, 1520-1720*. University of California
Press, 1973, <https://www.ucpress.edu/>.</span>

</div>

<div id="ref-Wortman1982" class="csl-entry">

<span class="csl-left-margin">102.
</span><span class="csl-right-inline">Wortman, Miles L.
*<span class="nocase">Government and Society in Central America,
1680-1840</span>*. Columbia University Press, 1982,
<https://cup.columbia.edu/>.</span>

</div>

<div id="ref-Osegueda2024Migrar" class="csl-entry">

<span class="csl-left-margin">103.
</span><span class="csl-right-inline">Osegueda, José Ricardo Castellón.
“<span class="nocase">Migrar en la Centroamérica del pasado. Reino de
Guatemala, fin de la era colonial</span>.” *Cuadernos Inter c a Mbio
Sobre Centroamérica y El Caribe*, 2024,
<https://doi.org/10.15517/ca.v21i1.61777>.</span>

</div>

<div id="ref-Wainwright2020Colonial" class="csl-entry">

<span class="csl-left-margin">104.
</span><span class="csl-right-inline">Wainwright, Joel D.
“<span class="nocase">The Colonial Origins of the State in Southern
Belize</span>.” *Anuario de Estudios Centroamericanos*, 2020,
<https://doi.org/10.15517/aeca.v46i0.45072>.</span>

</div>

<div id="ref-Gali2026Historical" class="csl-entry">

<span class="csl-left-margin">105.
</span><span class="csl-right-inline">Gali, Oriol Ambrogio, et al.
“<span class="nocase">Historical Droughts in British Colonial Belize
(1771–1981)</span>.” *Climate of the Past*, 2026,
<https://doi.org/10.5194/cp-22-25-2026>.</span>

</div>

<div id="ref-HallPerezBrignoli2003" class="csl-entry">

<span class="csl-left-margin">106.
</span><span class="csl-right-inline">Hall, Carolyn, and Héctor Pérez
Brignoli (cartography by John V. Cotter).
*<span class="nocase">Historical Atlas of Central America</span>*.
University of Oklahoma Press, Norman, 2003,
<https://www.oupress.com/9780806130385/historical-atlas-of-central-america/>.</span>

</div>

<div id="ref-Radburn2019Gold" class="csl-entry">

<span class="csl-left-margin">107.
</span><span class="csl-right-inline">Radburn, Nicholas, and Justin
Roberts. “<span class="nocase">Gold versus Life: Jobbing Gangs and
British Caribbean Slavery</span>.” *The William and Mary Quarterly*,
2019, <https://doi.org/10.5309/willmaryquar.76.2.0223>.</span>

</div>

<div id="ref-Metzlar2024Unravelling" class="csl-entry">

<span class="csl-left-margin">108.
</span><span class="csl-right-inline">Metzlar, Wieke Elien, and Nadeche
Diepgrond. “<span class="nocase">Unravelling Mortality in Enslavement.
Patterns and Determinants of Mortality Among the Enslaved Population of
Curaçao, 1839–1863</span>.” *Historical Life Course Studies*, 2024,
<https://doi.org/10.51964/hlcs18310>.</span>

</div>

<div id="ref-Pluskota2020Freedom" class="csl-entry">

<span class="csl-left-margin">109.
</span><span class="csl-right-inline">Pluskota, Marion.
“<span class="nocase">Freedom of Movement, Access to the Urban Centres,
and Abolition of Slavery in the French Caribbean</span>.” *International
Review of Social History*, 2020,
<https://doi.org/10.1017/s0020859020000103>.</span>

</div>

<div id="ref-Palsson2021Diversity" class="csl-entry">

<span class="csl-left-margin">110.
</span><span class="csl-right-inline">Pålsson, Åle.
“<span class="nocase">Diversity and division: Digital mapping of
censuses in the Swedish Caribbean, 1835–1872</span>.” *Atlantic
Studies*, 2021, <https://doi.org/10.1080/14788810.2021.1991772>.</span>

</div>

<div id="ref-INEGICensos1996" class="csl-entry">

<span class="csl-left-margin">111.
</span><span class="csl-right-inline">Dirección General de Estadística /
INEGI. *<span class="nocase">Estados Unidos Mexicanos: Cien años de
censos de población (Censos Generales de Población 1895, 1900, 1910,
1921–2010)</span>*. INEGI, Aguascalientes, México, 1996,
<https://www.inegi.org.mx/programas/ccpv/>.</span>

</div>

<div id="ref-Alba1982" class="csl-entry">

<span class="csl-left-margin">112.
</span><span class="csl-right-inline">Alba, Francisco.
*<span class="nocase">The Population of Mexico: Trends, Issues, and
Policies</span>*. Transaction Publishers, 1982,
<https://doi.org/10.4324/9781351303002>.</span>

</div>

<div id="ref-PerezBrignoli2010" class="csl-entry">

<span class="csl-left-margin">113.
</span><span class="csl-right-inline">Pérez Brignoli, Héctor.
*<span class="nocase">La población de Costa Rica, 1750-2000: Una
historia experimental</span>*. Editorial Universidad de Costa Rica,
2010, <https://editorial.ucr.ac.cr/>.</span>

</div>

<div id="ref-DiazBriquets1983" class="csl-entry">

<span class="csl-left-margin">114.
</span><span class="csl-right-inline">Díaz-Briquets, Sergio.
*<span class="nocase">The Health Revolution in Cuba</span>*. University
of Texas Press, 1983, <https://doi.org/10.7560/750715>.</span>

</div>

<div id="ref-VazquezCalzada1988" class="csl-entry">

<span class="csl-left-margin">115.
</span><span class="csl-right-inline">Vázquez Calzada, José L.
*<span class="nocase">La población de Puerto Rico y su trayectoria
histórica</span>*. Escuela Graduada de Salud Pública, Universidad de
Puerto Rico, 1988, <https://rcm.upr.edu/>.</span>

</div>

<div id="ref-Bureau2012Census" class="csl-entry">

<span class="csl-left-margin">116.
</span><span class="csl-right-inline">United States Census Bureau.
“<span class="nocase">2010 Census of Population and Housing: Puerto Rico
Summary Population and Housing Characteristics (CPH-1-53)</span>.” *U.S.
Department of Commerce, Economics and Statistics Administration*, 2012,
<https://www2.census.gov/library/publications/2012/dec/cph-1-53.pdf>.</span>

</div>

<div id="ref-Celade2020Observatorio" class="csl-entry">

<span class="csl-left-margin">117.
</span><span class="csl-right-inline">CELADE, CEPAL /.
“<span class="nocase">Observatorio Demográfico de América Latina y el
Caribe 2019: Proyecciones de población = Demographic Observatory of
Latin America and the Caribbean 2019: Population projections</span>.”
*UN ECLAC / CEPAL-CELADE*, 2020,
<https://hdl.handle.net/11362/45198>.</span>

</div>

<div id="ref-Celade2024Observatorio" class="csl-entry">

<span class="csl-left-margin">118.
</span><span class="csl-right-inline">CELADE, CEPAL /.
“<span class="nocase">Observatorio Demográfico de América Latina y el
Caribe 2023. La dinámica demográfica de América Latina y su impacto en
la fuerza de trabajo</span>.” *UN ECLAC / CEPAL-CELADE*, 2024,
<https://hdl.handle.net/11362/68798>.</span>

</div>

<div id="ref-BSOBermuda2018" class="csl-entry">

<span class="csl-left-margin">119.
</span><span class="csl-right-inline">Department of Statistics,
Government of Bermuda. “<span class="nocase">Population and Housing
Censuses of Bermuda (1843–2016)</span>.” Government of Bermuda,
Hamilton, 2018, <https://www.gov.bm/department/statistics>.</span>

</div>

<div id="ref-Fernandes2021" class="csl-entry">

<span class="csl-left-margin">120.
</span><span class="csl-right-inline">Fernandes, Daniel M., et al.
“<span class="nocase">A genetic history of the pre-contact
Caribbean</span>.” *Nature*, 2021,
<https://doi.org/10.1038/s41586-020-03053-2>.</span>

</div>

<div id="ref-Nagele2020" class="csl-entry">

<span class="csl-left-margin">121.
</span><span class="csl-right-inline">Nägele, Kathrin, et al.
“<span class="nocase">Genomic insights into the early peopling of the
Caribbean</span>.” *Science*, 2020,
<https://doi.org/10.1126/science.aba8697>.</span>

</div>

<div id="ref-Fitzpatrick2015" class="csl-entry">

<span class="csl-left-margin">122.
</span><span class="csl-right-inline">Fitzpatrick, Scott M.
“<span class="nocase">The Pre-Columbian Caribbean: Colonization,
Population Dispersal, and Island Adaptations</span>.” *PaleoAmerica*,
2015, <https://doi.org/10.1179/2055557115Y.0000000010>.</span>

</div>

<div id="ref-PaciorekSchervish2006" class="csl-entry">

<span class="csl-left-margin">123.
</span><span class="csl-right-inline">Paciorek, Christopher J., and Mark
J. Schervish. “<span class="nocase">Spatial modelling using a new class
of nonstationary covariance functions</span>.” *Environmetrics*, 2006,
<https://doi.org/10.1002/env.785>.</span>

</div>

<div id="ref-SPPRevillagigedo1977" class="csl-entry">

<span class="csl-left-margin">124.
</span><span class="csl-right-inline">Secretaría de Programación y
Presupuesto (SPP) / Dirección General de Estadística.
*<span class="nocase">Primer Censo de Población de la Nueva España,
1790. Censo de Revillagigedo, ’Un censo condenado’</span>*. Secretaría
de Programación y Presupuesto, México, 1977,
<https://www.inegi.org.mx/>.</span>

</div>

<div id="ref-Hidalgo2024Michoaca" class="csl-entry">

<span class="csl-left-margin">125.
</span><span class="csl-right-inline">San Nicolás de Hidalgo,
Universidad Michoacana de, and Oziel Talavera Ibarra.
“<span class="nocase">Michoacán en el Censo de Revillagigedo de 1790.
Cotejo con los datos de Martínez de Lejarza de 1822</span>.” *Letras
Históricas*, 2024, <https://doi.org/10.31836/lh.30.7445>.</span>

</div>

<div id="ref-Humboldt1811" class="csl-entry">

<span class="csl-left-margin">126.
</span><span class="csl-right-inline">Humboldt, Alexander von.
*<span class="nocase">Essai politique sur le royaume de la
Nouvelle-Espagne (Book III, Chapter VIII: Statistical Tables of
Intendancies, 1803)</span>*. F. Schoell, Paris, 1811,
<https://archive.org/details/essaipolitiquesu01humb>.</span>

</div>

<div id="ref-Juarros1808" class="csl-entry">

<span class="csl-left-margin">127.
</span><span class="csl-right-inline">Juarros, Domingo.
*<span class="nocase">Compendio de la historia de la Ciudad de Guatemala
(Vols. I–II)</span>*. Imprenta de Ignacio Beteta, Guatemala, 1808,
<https://catalog.hathitrust.org/Record/001249987>.</span>

</div>

<div id="ref-DanishWestIndies1912" class="csl-entry">

<span class="csl-left-margin">128.
</span><span class="csl-right-inline">Det Statistiske Departement
(Statistics Denmark) / Rigsarkivet. “<span class="nocase">Folketællinger
i Dansk Vestindien (Censuses of the Danish West Indies,
1773–1911)</span>.” Statistics Denmark, Copenhagen, 1912,
<https://www.sa.dk/>.</span>

</div>

<div id="ref-Busto1880" class="csl-entry">

<span class="csl-left-margin">129.
</span><span class="csl-right-inline">Busto, Emiliano.
*<span class="nocase">Estadística de la República Mexicana (Anexo No. 3
a la Memoria de Hacienda 1877-1878)</span>*. Imprenta de Ignacio
Cumplido, México, 1880,
<https://catalog.hathitrust.org/Record/001164196>.</span>

</div>

<div id="ref-GarciaCubas1884" class="csl-entry">

<span class="csl-left-margin">130.
</span><span class="csl-right-inline">García Cubas, Antonio.
*<span class="nocase">Cuadro geográfico, estadístico, descriptivo e
histórico de los Estados Unidos Mexicanos</span>*. Oficina Tipográfica
de la Secretaría de Fomento, México, 1884,
<https://catalog.hathitrust.org/Record/001164201>.</span>

</div>

<div id="ref-Davidson2002" class="csl-entry">

<span class="csl-left-margin">131.
</span><span class="csl-right-inline">Davidson, William V.
*<span class="nocase">Honduras: Estructura territorial y estadística
según Censo 1895</span>*. Academia Hondureña de Geografía e Historia,
Tegucigalpa, 2002, <https://www.worldcat.org/title/52040376>.</span>

</div>

<div id="ref-USWarDeptCuba1900" class="csl-entry">

<span class="csl-left-margin">132.
</span><span class="csl-right-inline">United States War Department, H.
Gannett, Office Director Census of Cuba (J. P. Sanger.
*<span class="nocase">Report on the Census of Cuba, 1899</span>*.
Government Printing Office, Washington, D.C., 1900,
<https://archive.org/details/reportoncensusof00unitrich>.</span>

</div>

<div id="ref-USWarDeptPR1900" class="csl-entry">

<span class="csl-left-margin">133.
</span><span class="csl-right-inline">United States War Department, H.
Gannett, Office Director Census of Porto Rico (J. P. Sanger.
*<span class="nocase">Report on the Census of Porto Rico, 1899</span>*.
Government Printing Office, Washington, D.C., 1900,
<https://archive.org/details/reportoncensusof00unit>.</span>

</div>

<div id="ref-INEGIEHM2015" class="csl-entry">

<span class="csl-left-margin">134.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Geografía (INEGI). “<span class="nocase">Estadísticas históricas de
México 2014 – Capítulo 1: Población (Cuadros 1.1 y 1.19–1.50)</span>.”
INEGI, Aguascalientes, México, 2015,
<https://www.inegi.org.mx/contenidos/productos/prod_serv/contenidos/espanol/bvinegi/productos/nueva_estruc/HyM2014/1.%20Poblacion.pdf>.</span>

</div>

<div id="ref-USCensusCanalZone1973" class="csl-entry">

<span class="csl-left-margin">135.
</span><span class="csl-right-inline">United States Bureau of the Census
/ Isthmian Canal Commission. “<span class="nocase">Census of the Canal
Zone (1912) and U.S. Decennial Censuses of the Panama Canal Zone
(1920–1970)</span>.” U.S. Government Printing Office, Washington, D.C.,
1973,
<https://www.census.gov/library/publications/decennial.html>.</span>

</div>

<div id="ref-ONEICuba2014" class="csl-entry">

<span class="csl-left-margin">136.
</span><span class="csl-right-inline">Oficina Nacional de Estadística e
Información (ONEI) Cuba. “<span class="nocase">Censos de Población y
Viviendas de Cuba (1907, 1919, 1931, 1943, 1953, 1970, 1981, 2002,
2012)</span>.” ONEI, La Habana, 2014, <https://www.onei.gob.cu/>.</span>

</div>

<div id="ref-INECPanama2023" class="csl-entry">

<span class="csl-left-margin">137.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Censo (INEC) Panamá. “<span class="nocase">Censos Nacionales de
Población y Vivienda de Panamá (1911, 1920, 1930, 1940, 1950, 1960,
1970, 1980, 1990, 2000, 2010, XII Censo 2023)</span>.” Contraloría
General de la República / INEC, Panamá, 2023,
<https://www.inec.gob.pa/>.</span>

</div>

<div id="ref-UNSDHistorical2000" class="csl-entry">

<span class="csl-left-margin">138.
</span><span class="csl-right-inline">United Nations Statistics Division
(UNSD). “Demographic Yearbook Historical Supplement (1948–1997) &
Population Censuses’ Datasets.” United Nations, New York, 2000,
<https://unstats.un.org/unsd/demographic-social/products/dyb/>.</span>

</div>

<div id="ref-USCensusPR2024" class="csl-entry">

<span class="csl-left-margin">139.
</span><span class="csl-right-inline">United States Bureau of the
Census. “<span class="nocase">Decennial Censuses of Puerto Rico
(1910–2020) and Vintage 2023 Municipio Population Estimates Base
(prm-est2023-pop.xlsx)</span>.” U.S. Census Bureau, Washington, D.C.,
2024,
<https://www2.census.gov/programs-surveys/popest/tables/2020-2023/municipios/totals/prm-est2023-pop.xlsx>.</span>

</div>

<div id="ref-USCensusUSVI2021" class="csl-entry">

<span class="csl-left-margin">140.
</span><span class="csl-right-inline">United States Bureau of the
Census. “<span class="nocase">Census of the Virgin Islands of the United
States (Special Census 1917 & Decennial Censuses 1930–2020)</span>.”
U.S. Census Bureau, Washington, D.C., 2021,
<https://www.census.gov/programs-surveys/decennial-census/decade/2020/planning-management/release/2020-island-areas-data.html>.</span>

</div>

<div id="ref-Bureau2003Census" class="csl-entry">

<span class="csl-left-margin">141.
</span><span class="csl-right-inline">United States Census Bureau.
“<span class="nocase">2000 Census of Population and Housing: U.S. Virgin
Islands Population and Housing Profile (PHC-4-VI)</span>.” *U.S.
Department of Commerce, Economics and Statistics Administration*, 2003,
<https://www2.census.gov/library/publications/2003/dec/phc-4-vi.pdf>.</span>

</div>

<div id="ref-Census1992Census" class="csl-entry">

<span class="csl-left-margin">142.
</span><span class="csl-right-inline">United States Bureau of the
Census. “<span class="nocase">1990 Census of Population and Housing:
Social and Economic Characteristics, Virgin Islands of the United States
(1990 CP-2-55)</span>.” *U.S. Department of Commerce, Bureau of the
Census*, 1992,
<https://www2.census.gov/library/publications/decennial/1990/cp-2/cp-2-55.pdf>.</span>

</div>

<div id="ref-INSEEDOM2024" class="csl-entry">

<span class="csl-left-margin">143.
</span><span class="csl-right-inline">Institut National de la
Statistique et des Études Économiques (INSEE).
“<span class="nocase">Recensements de la population – Séries historiques
Guadeloupe, Martinique, Saint-Martin et Saint-Barthélemy
(1936–2023)</span>.” INSEE, Paris, 2024, <https://www.insee.fr/>.</span>

</div>

<div id="ref-Celade2016Development" class="csl-entry">

<span class="csl-left-margin">144.
</span><span class="csl-right-inline">CELADE, CEPAL /.
“<span class="nocase">The development of population projections for the
Turks and Caicos Islands 2012-2027</span>.” *UN ECLAC / CEPAL-CELADE*,
2016, <https://hdl.handle.net/11362/40406>.</span>

</div>

<div id="ref-Pachecofores2025Radiogenic" class="csl-entry">

<span class="csl-left-margin">145.
</span><span class="csl-right-inline">Pacheco-Forés, Sofía I., et al.
“<span class="nocase">Radiogenic strontium isotope variability in the
Valley of Oaxaca: A predictive isoscape for Mesoamerican paleomobility
studies</span>.” *PLoS ONE*, 2025,
<https://doi.org/10.1371/journal.pone.0338628>.</span>

</div>

<div id="ref-Williams2025Testing" class="csl-entry">

<span class="csl-left-margin">146.
</span><span class="csl-right-inline">Williams, Alice, and Alex Mesoudi.
“<span class="nocase">Testing the effect of circumscription on the
evolution of social complexity in the Valley of Oaxaca, Mexico, using
agent-based models</span>.” *Journal of Archaeological Science Reports*,
2025, <https://doi.org/10.1016/j.jasrep.2025.105147>.</span>

</div>

<div id="ref-PlunketUrunuela2012" class="csl-entry">

<span class="csl-left-margin">147.
</span><span class="csl-right-inline">Plunket, Patricia, and Gabriela
Uruñuela. *<span class="nocase">Where East Meets West: Cholula and the
Formative-Classic Transition</span>*. Dumbarton Oaks Research Library,
2012, <https://www.doaks.org/>.</span>

</div>

<div id="ref-Curet2005" class="csl-entry">

<span class="csl-left-margin">148.
</span><span class="csl-right-inline">Curet, L. Antonio.
*<span class="nocase">Caribbean Paleodemography: Population, Culture
History, and Sociopolitical Processes in Ancient Puerto Rico</span>*.
University of Alabama Press, 2005, <https://www.uapress.ua.edu/>.</span>

</div>

<div id="ref-Boomert2016" class="csl-entry">

<span class="csl-left-margin">149.
</span><span class="csl-right-inline">Boomert, Arie.
*<span class="nocase">The Indigenous Peoples of Trinidad and Tobago:
From the First Settlers until Today</span>*. Sidestone Press, 2016,
<https://www.sidestone.com/>.</span>

</div>

<div id="ref-Morenoestrada2013Reconstructing" class="csl-entry">

<span class="csl-left-margin">150.
</span><span class="csl-right-inline">Moreno-Estrada, Andrés, et al.
“<span class="nocase">Reconstructing the Population Genetic History of
the Caribbean</span>.” *PLoS Genetics*, 2013,
<https://doi.org/10.1371/journal.pgen.1003925>.</span>

</div>

<div id="ref-Carballo2016" class="csl-entry">

<span class="csl-left-margin">151.
</span><span class="csl-right-inline">Carballo, David M.
*<span class="nocase">Urbanization and Religion in Ancient Central
Mexico</span>*. Oxford University Press, 2016,
<https://doi.org/10.1093/acprof:oso/9780190251062.001.0001>.</span>

</div>

<div id="ref-Turner1990" class="csl-entry">

<span class="csl-left-margin">152.
</span><span class="csl-right-inline">Turner, B. L.
“<span class="nocase">Population Reconstruction for the Central Maya
Lowlands: 1000 B.C. to A.D. 1500</span>.” *Annals of the Association of
American Geographers*, 1990,
<https://doi.org/10.1111/j.1467-8306.1990.tb01875.x>.</span>

</div>

<div id="ref-Webster2002" class="csl-entry">

<span class="csl-left-margin">153.
</span><span class="csl-right-inline">Webster, David.
*<span class="nocase">The Fall of the Ancient Maya: Solving the Mystery
of the Maya Collapse</span>*. Thames; Hudson, 2002,
<https://thamesandhudson.com/>.</span>

</div>

<div id="ref-Kennett2012" class="csl-entry">

<span class="csl-left-margin">154.
</span><span class="csl-right-inline">Kennett, Douglas J., et al.
“<span class="nocase">Development and Disintegration of Maya Political
Systems in Response to Climate Change</span>.” *Science*, 2012,
<https://doi.org/10.1126/science.1226299>.</span>

</div>

<div id="ref-Kennett2022Drought" class="csl-entry">

<span class="csl-left-margin">155.
</span><span class="csl-right-inline">Kennett, Douglas J., et al.
“<span class="nocase">Drought-Induced Civil Conflict Among the Ancient
Maya</span>.” *Nature Communications*, 2022,
<https://doi.org/10.1038/s41467-022-31522-x>.</span>

</div>

<div id="ref-Morfin2013Mayas" class="csl-entry">

<span class="csl-left-margin">156.
</span><span class="csl-right-inline">Morfín, Lourdes Márquez, and PhD.
Carmen Obdulia Lascano Espinoza. “<span class="nocase">Los mayas del
Clásico Tardío y Terminal. Una propuesta acerca de la dinámica
demográfica de algunos grupos mayas prehispánicos: Jaina, Palenque y
Copán</span>.” *Estudios de Cultura Maya*, 2013,
<https://doi.org/10.1016/s0185-2574(13)71386-8>.</span>

</div>

<div id="ref-ChaseChase2012" class="csl-entry">

<span class="csl-left-margin">157.
</span><span class="csl-right-inline">Chase, Arlen F., et al.
“<span class="nocase">Geospatial revolution and remote sensing LiDAR in
Mesoamerican archaeology</span>.” *Proceedings of the National Academy
of Sciences*, 2012, <https://doi.org/10.1073/pnas.1205198109>.</span>

</div>

<div id="ref-MassonPeraza2014" class="csl-entry">

<span class="csl-left-margin">158.
</span><span class="csl-right-inline">Masson, Marilyn A., and Carlos
Peraza Lope. *<span class="nocase">Kukulcan’s Realm: Urban Life at
Ancient Mayapán</span>*. University Press of Colorado, 2014,
<https://doi.org/10.5876/9781607323204>.</span>

</div>

<div id="ref-Harvey2020Palynological" class="csl-entry">

<span class="csl-left-margin">159.
</span><span class="csl-right-inline">Harvey, William J., et al.
“<span class="nocase">A palynological perspective on the impacts of
European contact: Historic deforestation, ranching and agriculture
surrounding the Cuchumatanes Highlands, Guatemala</span>.” *Vegetation
History and Archaeobotany*, 2020,
<https://doi.org/10.1007/s00334-020-00790-2>.</span>

</div>

<div id="ref-Healan2012" class="csl-entry">

<span class="csl-left-margin">160.
</span><span class="csl-right-inline">Healan, Dan M.
“<span class="nocase">The Archaeology of Tula, Hidalgo, Mexico</span>.”
*Journal of Archaeological Research*, 2012,
<https://doi.org/10.1007/s10814-011-9052-3>.</span>

</div>

<div id="ref-Calnek1972" class="csl-entry">

<span class="csl-left-margin">161.
</span><span class="csl-right-inline">Calnek, Edward E.
“<span class="nocase">Settlement Pattern and Chinampa Agriculture at
Tenochtitlan</span>.” *American Antiquity*, 1972,
<https://doi.org/10.2307/278892>.</span>

</div>

<div id="ref-Offner1983" class="csl-entry">

<span class="csl-left-margin">162.
</span><span class="csl-right-inline">Offner, Jerome A.
*<span class="nocase">Law and Politics in Aztec Texcoco</span>*.
Cambridge University Press, 1983, <https://www.cambridge.org/>.</span>

</div>

<div id="ref-Hassig1985" class="csl-entry">

<span class="csl-left-margin">163.
</span><span class="csl-right-inline">Hassig, Ross.
*<span class="nocase">Trade, Tribute, and Transportation: The
Sixteenth-Century Political Economy of the Valley of Mexico</span>*.
University of Oklahoma Press, 1985, <https://www.oupress.com/>.</span>

</div>

<div id="ref-Rojas2012" class="csl-entry">

<span class="csl-left-margin">164.
</span><span class="csl-right-inline">Rojas, José Luis de.
*<span class="nocase">Tenochtitlan: Capital of the Aztec Empire</span>*.
University Press of Florida, 2012,
<https://doi.org/10.5744/florida/9780813042206.001.0001>.</span>

</div>

<div id="ref-Smith2012Aztecs" class="csl-entry">

<span class="csl-left-margin">165.
</span><span class="csl-right-inline">Smith, Michael E. *The Aztecs*.
Wiley-Blackwell, 2012, <https://www.wiley.com/>.</span>

</div>

<div id="ref-Helms1979" class="csl-entry">

<span class="csl-left-margin">166.
</span><span class="csl-right-inline">Helms, Mary W.
*<span class="nocase">Ancient Panama: Chiefs in Search of Power</span>*.
University of Texas Press, 1979,
<https://doi.org/10.7560/738171>.</span>

</div>

<div id="ref-Lange1992" class="csl-entry">

<span class="csl-left-margin">167.
</span><span class="csl-right-inline">Lange, Frederick W.
*<span class="nocase">Wealth and Hierarchy in the Intermediate
Area</span>*. Dumbarton Oaks Research Library, 1992,
<https://www.doaks.org/>.</span>

</div>

<div id="ref-QuilterHoopes2003" class="csl-entry">

<span class="csl-left-margin">168.
</span><span class="csl-right-inline">Quilter, Jeffrey, and John W.
Hoopes. *<span class="nocase">Gold and Power in Ancient Costa Rica,
Panama, and Colombia</span>*. Dumbarton Oaks Research Library, 2003,
<https://www.doaks.org/>.</span>

</div>

<div id="ref-Sheets2002" class="csl-entry">

<span class="csl-left-margin">169.
</span><span class="csl-right-inline">Sheets, Payson.
*<span class="nocase">Before the Volcano Erupted: The Ancient Cerén
Village in Central America</span>*. University of Texas Press, 2002,
<https://doi.org/10.7560/777613>.</span>

</div>

<div id="ref-Joyce1991" class="csl-entry">

<span class="csl-left-margin">170.
</span><span class="csl-right-inline">Joyce, Rosemary A.
*<span class="nocase">Cerro Palenque: Power and Identity on the Maya
Periphery</span>*. University of Texas Press, 1991,
<https://doi.org/10.7560/711402>.</span>

</div>

<div id="ref-Rios2024Poblado" class="csl-entry">

<span class="csl-left-margin">171.
</span><span class="csl-right-inline">Ríos, Leonardo Daniel Lechado, et
al. “<span class="nocase">Un poblado prehispánico jerarquizado en Santa
María de Nueva Segovia, Nicaragua, 300 al 995dc</span>.” *Revista
Científica Estelí*, 2024,
<https://doi.org/10.5377/esteli.v13i51.18998>.</span>

</div>

<div id="ref-Sion2023Transicio" class="csl-entry">

<span class="csl-left-margin">172.
</span><span class="csl-right-inline">Sion, Julien.
“<span class="nocase">La transición Clásico/Posclásico en Los Naranjos
(Honduras): Entre rupturas y nuevas interacciones / Classic/Posclassic
transition in Los Naranjos (Honduras): Between ruptures and new
interactions</span>.” *Revista Trace*, 2023,
<https://doi.org/10.22134/trace.84.2023.851>.</span>

</div>

<div id="ref-Whitehead1995" class="csl-entry">

<span class="csl-left-margin">173.
</span><span class="csl-right-inline">Whitehead, Neil L.
*<span class="nocase">Wolves from the Sea: Readings in the Anthropology
of the Native Caribbean</span>*. KITLV Press, 1995,
<https://brill.com/>.</span>

</div>

<div id="ref-Farriss1984" class="csl-entry">

<span class="csl-left-margin">174.
</span><span class="csl-right-inline">Farriss, Nancy M.
*<span class="nocase">Maya Society under Colonial Rule: The Collective
Enterprise of Survival</span>*. Princeton University Press, 1984,
<https://doi.org/10.1515/9780691235400>.</span>

</div>

<div id="ref-Newson1987" class="csl-entry">

<span class="csl-left-margin">175.
</span><span class="csl-right-inline">Newson, Linda A.
*<span class="nocase">Indian Survival in Colonial Nicaragua</span>*.
University of Oklahoma Press, 1987, <https://www.oupress.com/>.</span>

</div>

<div id="ref-AguirreBeltran1946" class="csl-entry">

<span class="csl-left-margin">176.
</span><span class="csl-right-inline">Aguirre Beltrán, Gonzalo.
*<span class="nocase">La población negra de México, 1519-1810: Estudio
etnohistórico</span>*. Ediciones Fuente Cultural (reprinted Fondo de
Cultura Económica, 1972), 1946,
<https://www.fondodeculturaeconomica.com/>.</span>

</div>

<div id="ref-RabellRomero1990" class="csl-entry">

<span class="csl-left-margin">177.
</span><span class="csl-right-inline">Rabell Romero, Cecilia Andrea.
*<span class="nocase">La población novohispana a la luz de los registros
parroquiales: Avances y perspectivas de investigación</span>*.
Universidad Nacional Autónoma de México, 1990,
<https://www.iis.unam.mx/>.</span>

</div>

<div id="ref-Lutz1994" class="csl-entry">

<span class="csl-left-margin">178.
</span><span class="csl-right-inline">Lutz, Christopher H.
*<span class="nocase">Santiago de Guatemala, 1541-1773: City, Caste, and
the Colonial Experience</span>*. University of Oklahoma Press, 1994,
<https://www.oupress.com/>.</span>

</div>

<div id="ref-Lovell2021Destroying" class="csl-entry">

<span class="csl-left-margin">179.
</span><span class="csl-right-inline">Lovell, W. George.
“<span class="nocase">Destroying Generation after Generation: Outbreaks
of Smallpox in the Cuchumatán Highlands of Guatemala
(1780-1810)</span>.” *Storicamente*, 2021,
<https://doi.org/10.52056/9788833138732/03>.</span>

</div>

<div id="ref-JaenSuarez1978" class="csl-entry">

<span class="csl-left-margin">180.
</span><span class="csl-right-inline">Jaén Suárez, Omar.
*<span class="nocase">La población del Istmo de Panamá del siglo XVI al
siglo XX: Estudio sobre la población y los modos de organización de las
economías, las sociedades y los espacios geográficos</span>*. Impresora
de la Nación, Panamá, 1978, <https://binal.ac.pa/>.</span>

</div>

<div id="ref-MoyaPons1995" class="csl-entry">

<span class="csl-left-margin">181.
</span><span class="csl-right-inline">Moya Pons, Frank.
*<span class="nocase">The Dominican Republic: A National History /
Manual de Historia Dominicana</span>*. Markus Wiener Publishers,
Princeton, 1995, <https://www.worldcat.org/title/31816236>.</span>

</div>

<div id="ref-Nicholls1979" class="csl-entry">

<span class="csl-left-margin">182.
</span><span class="csl-right-inline">Nicholls, David.
*<span class="nocase">From Dessalines to Duvalier: Race, Colour and
National Independence in Haiti</span>*. Cambridge University Press,
Cambridge, 1979, <https://www.cambridge.org/>.</span>

</div>

<div id="ref-McCaa2003" class="csl-entry">

<span class="csl-left-margin">183.
</span><span class="csl-right-inline">McCaa, Robert.
“<span class="nocase">Missing Millions: The Demographic Costs of the
Mexican Revolution</span>.” *Mexican Studies / Estudios Mexicanos*,
2003, <https://doi.org/10.1525/msem.2003.19.2.367>.</span>

</div>

<div id="ref-Escamillaguerrero2025Impact" class="csl-entry">

<span class="csl-left-margin">184.
</span><span class="csl-right-inline">Escamilla-Guerrero, David, et al.
“<span class="nocase">The impact of violence on the dynamics of
migration: Evidence from the Mexican Revolution</span>.” *Journal of
Development Economics*, 2025,
<https://doi.org/10.1016/j.jdeveco.2025.103515>.</span>

</div>

<div id="ref-Glei2021Mexican" class="csl-entry">

<span class="csl-left-margin">185.
</span><span class="csl-right-inline">Glei, Dana A., et al.
“<span class="nocase">Mexican mortality 1990-2016: Comparison of
unadjusted and adjusted estimates</span>.” *Demographic Research*, 2021,
<https://doi.org/10.4054/demres.2021.44.30>.</span>

</div>

<div id="ref-INEGuatemala2019" class="csl-entry">

<span class="csl-left-margin">186.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
(INE) Guatemala. “<span class="nocase">Censos Nacionales de Población y
Habitación (1893/1898, 1940, 1950, 1964, 1973, 1981, 1994, 2002, XII
Censo 2018)</span>.” INE, Ciudad de Guatemala, 2019,
<https://www.ine.gob.gt/>.</span>

</div>

<div id="ref-INEHonduras2015" class="csl-entry">

<span class="csl-left-margin">187.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
(INE) Honduras. “<span class="nocase">Censos Nacionales de Población y
Vivienda de Honduras (1881, 1910, 1916, 1930, 1940, 1950, 1961, 1974,
1988, 2001, XVII Censo 2013)</span>.” INE, Tegucigalpa, 2015,
<https://www.ine.gob.hn/>.</span>

</div>

<div id="ref-INIDENicaragua2006" class="csl-entry">

<span class="csl-left-margin">188.
</span><span class="csl-right-inline">Instituto Nacional de Información
de Desarrollo (INIDE) Nicaragua. “<span class="nocase">Censos Nacionales
de Población y Vivienda de Nicaragua (1940, 1950, 1963, 1971, 1995, VIII
Censo 2005)</span>.” INIDE, Managua, 2006,
<https://www.inide.gob.ni/>.</span>

</div>

<div id="ref-INECCostaRica2023" class="csl-entry">

<span class="csl-left-margin">189.
</span><span class="csl-right-inline">Instituto Nacional de Estadística
y Censos (INEC) Costa Rica. “<span class="nocase">Censos Nacionales de
Población de Costa Rica (1864, 1883, 1892, 1927, 1950, 1963, 1973, 1984,
2000, 2011, 2022)</span>.” INEC, San José, 2023,
<https://www.inec.cr/>.</span>

</div>

<div id="ref-DIGESTYC2024" class="csl-entry">

<span class="csl-left-margin">190.
</span><span class="csl-right-inline">Dirección General de Estadística y
Censos (DIGESTYC) / Banco Central de Reserva (BCR) – ONEC.
“<span class="nocase">Censos Nacionales de Población y Vivienda de El
Salvador (1930, 1950, 1961, 1971, 1992, 2007, VII Censo 2024)</span>.”
BCR / ONEC, San Salvador, 2024, <https://onec.bcr.gob.sv/>.</span>

</div>

<div id="ref-SIBBelize2024" class="csl-entry">

<span class="csl-left-margin">191.
</span><span class="csl-right-inline">Statistical Institute of Belize
(SIB) / Colonial Office British Honduras.
“<span class="nocase">Population and Housing Censuses of British
Honduras / Belize (1790–2022)</span>.” Statistical Institute of Belize,
Belmopan, 2024, <https://sib.org.bz/>.</span>

</div>

<div id="ref-ONEDomRep2023" class="csl-entry">

<span class="csl-left-margin">192.
</span><span class="csl-right-inline">Oficina Nacional de Estadística
(ONE) República Dominicana. “<span class="nocase">Censos Nacionales de
Población y Vivienda (I Censo 1920, 1935, 1950, 1960, 1970, 1981, 1993,
2002, 2010, X Censo 2022)</span>.” ONE, Santo Domingo, 2023,
<https://www.one.gob.do/>.</span>

</div>

<div id="ref-IHSIHaiti2015" class="csl-entry">

<span class="csl-left-margin">193.
</span><span class="csl-right-inline">Institut Haïtien de Statistique et
d’Informatique (IHSI). “<span class="nocase">Recensements Généraux de la
Population et de l’Habitat (1950, 1971, 1982, 2003) et Population Totale
par Département (2015)</span>.” IHSI, Port-au-Prince, 2015,
<https://ihsi.gouv.ht/>.</span>

</div>

<div id="ref-STATINJamaica2012" class="csl-entry">

<span class="csl-left-margin">194.
</span><span class="csl-right-inline">Statistical Institute of Jamaica
(STATIN). “<span class="nocase">Population and Housing Censuses of
Jamaica (1844–2011)</span>.” STATIN, Kingston, 2012,
<https://statinja.gov.jm/>.</span>

</div>

<div id="ref-CSOTrinidad2012" class="csl-entry">

<span class="csl-left-margin">195.
</span><span class="csl-right-inline">Trinidad, Central Statistical
Office (CSO) of, and Tobago. “<span class="nocase">Population and
Housing Censuses of Trinidad and Tobago (1851–2011)</span>.” Ministry of
Planning; Sustainable Development, Port of Spain, 2012,
<https://cso.gov.tt/>.</span>

</div>

<div id="ref-NSIBahamas2023" class="csl-entry">

<span class="csl-left-margin">196.
</span><span class="csl-right-inline">Bahamas National Statistical
Institute (formerly Department of Statistics).
“<span class="nocase">Census of Population and Housing of The Bahamas
(1845–2022)</span>.” Bahamas National Statistical Institute, Nassau,
2023, <https://www.bahamas.gov.bs/>.</span>

</div>

<div id="ref-ESOCayman2022" class="csl-entry">

<span class="csl-left-margin">197.
</span><span class="csl-right-inline">Economics, and Government of the
Cayman Islands Statistics Office (ESO). “<span class="nocase">Population
and Housing Censuses of the Cayman Islands (1911–2021)</span>.” ESO
Cayman Islands, George Town, 2022, <https://www.eso.ky/>.</span>

</div>

<div id="ref-CBSAruba2022" class="csl-entry">

<span class="csl-left-margin">198.
</span><span class="csl-right-inline">Central Bureau of Statistics (CBS)
Aruba. “<span class="nocase">Population and Housing Censuses of Aruba
(1991, 2000, 2010, 2020)</span>.” CBS Aruba, Oranjestad, 2022,
<https://cbs.aw/>.</span>

</div>

<div id="ref-BSSBarbados2023" class="csl-entry">

<span class="csl-left-margin">199.
</span><span class="csl-right-inline">Barbados Statistical Service
(BSS). “<span class="nocase">Population and Housing Censuses of Barbados
(1844–2021)</span>.” Barbados Statistical Service, Bridgetown, 2023,
<https://stats.gov.bb/>.</span>

</div>

<div id="ref-SDMontserrat2019" class="csl-entry">

<span class="csl-left-margin">200.
</span><span class="csl-right-inline">Statistics Department, Government
of Montserrat. “<span class="nocase">Population and Housing Censuses of
Montserrat (1946–2018)</span>.” Government of Montserrat, Brades, 2019,
<https://statistics.gov.ms/>.</span>

</div>

<div id="ref-CSODominica2012" class="csl-entry">

<span class="csl-left-margin">201.
</span><span class="csl-right-inline">Central Statistical Office (CSO)
of Dominica. “<span class="nocase">Population and Housing Censuses of
the Commonwealth of Dominica (1946–2011)</span>.” CSO Dominica, Roseau,
2012, <https://stats.gov.dm/>.</span>

</div>

<div id="ref-CSOGrenada2023" class="csl-entry">

<span class="csl-left-margin">202.
</span><span class="csl-right-inline">Central Statistical Office (CSO)
of Grenada. “<span class="nocase">Population and Housing Censuses of
Grenada (1970–2022)</span>.” CSO Grenada, St. George’s, 2023,
<https://stats.gov.gd/>.</span>

</div>

<div id="ref-CSOStLucia2023" class="csl-entry">

<span class="csl-left-margin">203.
</span><span class="csl-right-inline">Central Statistical Office (CSO)
of Saint Lucia. “<span class="nocase">Population and Housing Censuses of
Saint Lucia (1970–2022)</span>.” CSO Saint Lucia, Castries, 2023,
<https://www.stats.gov.lc/>.</span>

</div>

<div id="ref-SOStVincent2014" class="csl-entry">

<span class="csl-left-margin">204.
</span><span class="csl-right-inline">Statistical Office, Government of
Saint Vincent, and the Grenadines. “<span class="nocase">Population and
Housing Censuses of Saint Vincent and the Grenadines
(1970–2012)</span>.” Statistical Office, Kingstown, 2014,
<https://stats.gov.vc/>.</span>

</div>

<div id="ref-DSStKittsNevis2024" class="csl-entry">

<span class="csl-left-margin">205.
</span><span class="csl-right-inline">Department of Statistics,
Federation of Saint Kitts, and Nevis. “<span class="nocase">Population
and Housing Censuses of Saint Kitts and Nevis (1946–2022)</span>.”
Department of Statistics, Basseterre, 2024,
<https://www.stats.gov.kn/>.</span>

</div>

<div id="ref-SDAntigua2014" class="csl-entry">

<span class="csl-left-margin">206.
</span><span class="csl-right-inline">Statistics Division, Ministry of
Finance, et al. “<span class="nocase">Population and Housing Censuses of
Antigua and Barbuda (1946–2011)</span>.” Government of Antigua; Barbuda,
St. John’s, 2014, <https://statistics.gov.ag/>.</span>

</div>

<div id="ref-ASDAnguilla2012" class="csl-entry">

<span class="csl-left-margin">207.
</span><span class="csl-right-inline">Anguilla Statistics Department.
“<span class="nocase">Anguilla Population and Housing Censuses (1974,
1984, 1992, 2001, 2011)</span>.” Government of Anguilla, The Valley,
2012, <https://statistics.gov.ai/>.</span>

</div>

<div id="ref-CSOBVI2014" class="csl-entry">

<span class="csl-left-margin">208.
</span><span class="csl-right-inline">Central Statistics Office,
Government of the Virgin Islands (BVI). “<span class="nocase">Population
and Housing Censuses of the British Virgin Islands (1901–2010)</span>.”
Government of the Virgin Islands, Road Town, 2014,
<https://bvi.gov.vg/>.</span>

</div>

<div id="ref-DEPSTurksCaicos2014" class="csl-entry">

<span class="csl-left-margin">209.
</span><span class="csl-right-inline">Economic Planning, Department of,
et al. “<span class="nocase">Population and Housing Censuses of the
Turks and Caicos Islands (1960–2012)</span>.” Government of Turks;
Caicos Islands, Grand Turk, 2014, <https://www.gov.tc/stats/>.</span>

</div>

<div id="ref-CBSCuracao2024" class="csl-entry">

<span class="csl-left-margin">210.
</span><span class="csl-right-inline">Central Bureau of Statistics (CBS)
Curaçao. “<span class="nocase">Population and Housing Censuses of
Curaçao (2011, 2023)</span>.” CBS Curaçao, Willemstad, 2024,
<https://www.cbs.cw/>.</span>

</div>

<div id="ref-CBSNethAntilles2002" class="csl-entry">

<span class="csl-left-margin">211.
</span><span class="csl-right-inline">Centraal Bureau voor de Statistiek
(CBS) Nederlandse Antillen. “<span class="nocase">Volkstellingen /
Population and Housing Censuses of the Netherlands Antilles (1960, 1972,
1981, 1992, 2001)</span>.” CBS Netherlands Antilles, Willemstad, 2002,
<https://www.cbs.cw/>.</span>

</div>

<div id="ref-CBSNetherlands2025" class="csl-entry">

<span class="csl-left-margin">212.
</span><span class="csl-right-inline">Centraal Bureau voor de Statistiek
(CBS) Netherlands. “<span class="nocase">Caribbean Netherlands;
population; sex, age, marital status (StatLine Table 83698ENG,
2011–2025)</span>.” Statistics Netherlands (CBS), The Hague, 2025,
<https://opendata.cbs.nl/ODataApi/odata/83698ENG/TypedDataSet>.</span>

</div>

<div id="ref-STATSintMaarten2018" class="csl-entry">

<span class="csl-left-margin">213.
</span><span class="csl-right-inline">Department of Statistics (STAT)
Sint Maarten. “<span class="nocase">Population and Housing Census 2011 &
Population Register Series</span>.” STAT Sint Maarten, Philipsburg,
2018, <https://stat.gov.sx/>.</span>

</div>

<div id="ref-Jurgens2024There" class="csl-entry">

<span class="csl-left-margin">214.
</span><span class="csl-right-inline">Jurgens, Sharona S., et al.
“<span class="nocase">Are there limits to growth of tourism on the
Caribbean islands? Case-study Aruba</span>.” *Frontiers in Sustainable
Tourism*, 2024, <https://doi.org/10.3389/frsut.2024.1292383>.</span>

</div>

<div id="ref-Simonsen2025Introduction" class="csl-entry">

<span class="csl-left-margin">215.
</span><span class="csl-right-inline">Simonsen, Gunvor, et al.
“<span class="nocase">Introduction: Small Islands, Proximity and
Connection in the Eastern Caribbean</span>.” *Journal of Caribbean
History*, 2025, <https://doi.org/10.1353/jch.2025.a1000352>.</span>

</div>

<div id="ref-Pimienta2011Internal" class="csl-entry">

<span class="csl-left-margin">216.
</span><span class="csl-right-inline">Pimienta, Rodrigo, et al.
“<span class="nocase">Internal Migration in Mexico in the year
2000</span>.” *Perspectivas Sociales = Social Perspectives*, 2011,
<http://eprints.uanl.mx/8781/1/Internal%20Migration%20in%20Mexico%20in%20the%20year%202000.pdf>.</span>

</div>

<div id="ref-Hanson2005Emigration" class="csl-entry">

<span class="csl-left-margin">217.
</span><span class="csl-right-inline">Hanson, Gordon.
“<span class="nocase">Emigration, Labor Supply, and Earnings in
Mexico</span>.” *National Bureau of Economic Research*, 2005,
<https://doi.org/10.3386/w11412>.</span>

</div>

<div id="ref-Acevedo2024Emigration" class="csl-entry">

<span class="csl-left-margin">218.
</span><span class="csl-right-inline">Acevedo, Jesse.
“<span class="nocase">Why Emigration Is Costly for Incumbents: the Case
of El Salvador</span>.” *Revista Latinoamericana de Opinión Pública*,
2024, <https://doi.org/10.14201/rlop.31820>.</span>

</div>

<div id="ref-Rosas1988Mortalidad" class="csl-entry">

<span class="csl-left-margin">219.
</span><span class="csl-right-inline">Behm Rosas, Hugo, et al.
“<span class="nocase">La mortalidad en la niñez en Centroamérica, Panamá
y Belice: El Salvador 1970-1984</span>.” *UN ECLAC / CEPAL-CELADE*,
1988, <https://hdl.handle.net/11362/32609>.</span>

</div>

<div id="ref-Rosas1988Mortalidadb" class="csl-entry">

<span class="csl-left-margin">220.
</span><span class="csl-right-inline">Behm Rosas, Hugo, et al.
“<span class="nocase">La mortalidad en la niñez en Centroamérica, Panamá
y Belice: Nicaragua 1970-1986</span>.” *UN ECLAC / CEPAL-CELADE*, 1988,
<https://hdl.handle.net/11362/32607>.</span>

</div>

<div id="ref-Barahona2006Familias" class="csl-entry">

<span class="csl-left-margin">221.
</span><span class="csl-right-inline">Barahona, Milagros.
“<span class="nocase">Familias, hogares, dinámica demográfica,
vulnerabilidad y pobreza en Nicaragua</span>.” *UN ECLAC /
CEPAL-CELADE*, 2006, <https://hdl.handle.net/11362/7205>.</span>

</div>

<div id="ref-Glei2019Costa" class="csl-entry">

<span class="csl-left-margin">222.
</span><span class="csl-right-inline">Glei, Dana A., et al.
“<span class="nocase">Costa Rican mortality 1950-2013: An evaluation of
data quality and trends compared with other countries</span>.”
*Demographic Research*, 2019,
<https://doi.org/10.4054/demres.2019.40.29>.</span>

</div>

<div id="ref-Hiortlorenzen2015Envejecimiento" class="csl-entry">

<span class="csl-left-margin">223.
</span><span class="csl-right-inline">Hiort-Lorenzen, Cristina
López-Calleja, and Blanca Morejón Seijas.
“<span class="nocase">Envejecimiento demográfico y migración interna de
personas con 60 años y más de edad en Cuba y países de América
Latina</span>.” *Población y Salud En Mesoamérica*, 2015,
<https://doi.org/http://dx.doi.org/10.15517/psm.v12i2.17381>.</span>

</div>

<div id="ref-Song2023Aging" class="csl-entry">

<span class="csl-left-margin">224.
</span><span class="csl-right-inline">Song, Jiachen.
“<span class="nocase">Aging in Cuba and Its Response</span>.” *Academic
Journal of Humanities & Social Sciences*, 2023,
<https://doi.org/10.25236/ajhss.2023.060203>.</span>

</div>

<div id="ref-Cabral1995Migracio" class="csl-entry">

<span class="csl-left-margin">225.
</span><span class="csl-right-inline">Cabral, Carlos Dore.
“<span class="nocase">Migración, raza y etnia al interior de la
periferia (O los haitianos en la República Dominicana) : contexto
teórico</span>.” *Ciencia y Sociedad*, 1995,
<https://doi.org/10.22206/cys.1995.v20i2.pp235-52>.</span>

</div>

<div id="ref-Chandler1987" class="csl-entry">

<span class="csl-left-margin">226.
</span><span class="csl-right-inline">Chandler, Tertius.
*<span class="nocase">Four Thousand Years of Urban Growth: An Historical
Census</span>*. St. David’s University Press, 1987,
<https://archive.org/details/fourthousandyear00chan>.</span>

</div>

<div id="ref-Modelski2003" class="csl-entry">

<span class="csl-left-margin">227.
</span><span class="csl-right-inline">Modelski, George.
*<span class="nocase">World Cities: -3000 to 2000</span>*. FAROS 2000,
2003, <https://faculty.washington.edu/modelski/>.</span>

</div>

</div>

# Footnotes

All geographic areas are computed in equal-area projection across the
4320x2160 5-arcminute global grid; numeric formatting throughout follows
European decimal commas and full-stop thousands separators with semantic
magnitude suffixes (k and M). In the gridded time series, the year key
labelled 1AD corresponds to the canonical HYDE year 0 epoch, and all
dates after 1600 omit era suffixes except where needed for chronological
clarity across pre-Columbian and colonial transitions.
