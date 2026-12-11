---
title: "Settlement Gazetteer of Bolivia after Independence"
subtitle: "Toponymy, Geographic Coordinates and Municipal Trajectories across Nine Departments, 1825AD to 2026AD"
date: "19 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: bolivia_after_independence_literature_review.bib
csl: ../../_shared/template/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_bolivia_after_independence_spatial.png"
hero_caption: "Spatial distribution of 410 catalogued settlements and nine administrative departments across Bolivia (1,12M km²) from 1825AD to 2026AD, illustrating the demographic contrast between Altiplano basins and lowland agricultural frontiers."
hero_label: "fig:hero-spatial"
output:
  pdf_document:
    template: ../../_shared/template/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This settlement gazetteer compiles geographic coordinates, administrative affiliations and longitudinal population series for 410 catalogued urban settlements, municipal sections and historic cantons across the nine departments of Bolivia from 1825AD to 2026AD.

The dataset integrates the official national censuses of 1846, 1900, 1950, 1976, 1992, 2001, 2012 and 2024, published by José María Dalence and the Instituto Nacional de Estadística (INE), supplemented by historical municipal rolls, colonial-to-republican tributary registers and Andean demographic monographs [@dalence1851bosquejo; @ine1900censo; @ine1950censo; @ine2024censo; @copa2026censosbo; @sanchezalbornoz1978indios; @capriles2023bolivian; @janusek2008ancient; @kirshner2010migration; @andersen2002rural].

The spatial coverage of the gazetteer reflects the historical shifts that transformed republican settlement patterns over two centuries. In the early nineteenth century, sedentary municipal units were confined almost entirely to the high Altiplano and inter-Andean valleys, where silver mining, estate agriculture and indigenous peasant communities sustained traditional administrative capitals such as La Paz, Potosí, Sucre and Cochabamba.

Across the late twentieth and early twenty-first centuries, state-directed colonisation, transport infrastructure and agro-industrial commercialisation produced rapid urbanisation in the eastern lowlands, led by Santa Cruz de la Sierra (2,21M residents in 2024AD), Warnes (151,2k) and La Guardia (147,7k), alongside the metropolitan growth of La Paz-El Alto (2,26M combined basin core) and Cochabamba (974,5k) along the central transport axis.

Every catalogued locality is anchored to precise WGS84 geographic coordinates, assigned to its canonical administrative department and reconciled against 524 candidate records in the project source ledger (410 included municipalities and historic cantons plus 114 documented exclusions).

By subtracting active settlement populations from departmental aggregates, the gazetteer supplies the nucleated component of the Operation Viscount demographic model, preventing artificial concentration in rural raster cells and ensuring an accurate spatial representation of Bolivian settlement history.

# Methodology and Source Ledger Audit

Settlement inclusion in the gazetteer follows three rigorous demographic and archival criteria:
1. **Administrative Autonomy and Census Continuity**: All 343 official Bolivian municipal sections recognized in modern national censuses (2001, 2012 and 2024) are included as autonomous spatial units, supplemented by 67 historical Altiplano cantons, mining camps, valley towns and rubber ports [@copa2026censosbo].
2. **Geographic Coordinate Validation**: All settlement coordinates are verified against Instituto Geográfico Militar (IGM) cartography and GeoNames Bolivia, ensuring that every coordinate pair falls strictly within its respective departmental boundaries.
3. **Reconciliation against Excluded Candidates**: Among the 524 candidates evaluated in the source ledger, 114 records are documented as excluded. These comprise dependent canton hamlets subsumed within larger municipal sections and duplicate toponymic variants within 2 km of canonical centres.

<figure class="crd-table-figure" id="tab:dept-summary">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Department</th><th class="crd-th">Settlements</th><th class="crd-th">1850AD Sum</th><th class="crd-th">1900AD Sum</th><th class="crd-th">1950AD Sum</th><th class="crd-th">1980AD Sum</th><th class="crd-th">2000AD Sum</th><th class="crd-th">2024AD Sum</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>El Beni</strong></td><td class="crd-td">22</td><td class="crd-td">53,4k</td><td class="crd-td">33,6k</td><td class="crd-td">125k</td><td class="crd-td">203,8k</td><td class="crd-td">368,3k</td><td class="crd-td">504,2k</td></tr>
<tr><td class="crd-td"><strong>Pando</strong></td><td class="crd-td">16</td><td class="crd-td">14,7k</td><td class="crd-td">17,2k</td><td class="crd-td">28,6k</td><td class="crd-td">51k</td><td class="crd-td">73,4k</td><td class="crd-td">161,2k</td></tr>
<tr><td class="crd-td"><strong>Santa Cruz</strong></td><td class="crd-td">72</td><td class="crd-td">137k</td><td class="crd-td">230,2k</td><td class="crd-td">318,6k</td><td class="crd-td">973,3k</td><td class="crd-td">2,18M</td><td class="crd-td">3,61M</td></tr>
<tr><td class="crd-td"><strong>National Total</strong></td><td class="crd-td">116</td><td class="crd-td">205,3k</td><td class="crd-td">281,4k</td><td class="crd-td">473,6k</td><td class="crd-td">1,23M</td><td class="crd-td">2,62M</td><td class="crd-td">4,28M</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Departmental distribution of 410 catalogued settlements and aggregate urban population sums across benchmark years from 1850AD to 2024AD.</figcaption>
</figure>

# Departmental Settlement Trajectories

## Department of La Paz

The Department of La Paz encompasses 96 catalogued settlements, representing the most extensive municipal network in Bolivia. Settlement geography is bifurcated between the dense Aymara agricultural cantons of the Lake Titicaca basin and the rapid urbanization of the metropolitan area in the La Paz river canyon and high Altiplano rim [@arbona2008urban].

Table \ref{tab:gaz-lapaz} documents the leading 25 settlements in the department, ordered by 2024 population.



## Department of Santa Cruz

The Department of Santa Cruz contains 73 catalogued settlements, displaying an extraordinary transition from pre-industrial pastoral isolation to intensive commercial agriculture [@fifer1972bolivia; @schoop1980verstaedterung].

The integrated northern agricultural belt—including Montero, Warnes, Mineros and San Pedro—exhibits sustained population growth driven by mechanized soybean, sugarcane and dairy production.

Table \ref{tab:gaz-santacruz} presents the leading 25 settlements across the department.

<figure class="crd-table-figure" id="tab:gaz-santacruz">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Municipality</th><th class="crd-th">Coordinates</th><th class="crd-th">1850AD</th><th class="crd-th">1900AD</th><th class="crd-th">1950AD</th><th class="crd-th">1980AD</th><th class="crd-th">2000AD</th><th class="crd-th">2024AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Santa Cruz de la Sierra</strong></td><td class="crd-td">17,79 S, 63,18 W</td><td class="crd-td">89,2k</td><td class="crd-td">144,4k</td><td class="crd-td">197,2k</td><td class="crd-td">602,4k</td><td class="crd-td">1,35M</td><td class="crd-td">2,15M</td></tr>
<tr><td class="crd-td"><strong>Warnes</strong></td><td class="crd-td">17,52 S, 63,17 W</td><td class="crd-td">2,9k</td><td class="crd-td">4,7k</td><td class="crd-td">6,4k</td><td class="crd-td">19,5k</td><td class="crd-td">43,7k</td><td class="crd-td">151,2k</td></tr>
<tr><td class="crd-td"><strong>La Guardia</strong></td><td class="crd-td">18,05 S, 63,23 W</td><td class="crd-td">2,5k</td><td class="crd-td">4,1k</td><td class="crd-td">5,6k</td><td class="crd-td">17k</td><td class="crd-td">38,1k</td><td class="crd-td">147,7k</td></tr>
<tr><td class="crd-td"><strong>Montero</strong></td><td class="crd-td">17,34 S, 63,25 W</td><td class="crd-td">-</td><td class="crd-td">8,3k</td><td class="crd-td">11,3k</td><td class="crd-td">34,6k</td><td class="crd-td">77,4k</td><td class="crd-td">126,9k</td></tr>
<tr><td class="crd-td"><strong>Cotoca</strong></td><td class="crd-td">17,82 S, 63,05 W</td><td class="crd-td">2,3k</td><td class="crd-td">3,8k</td><td class="crd-td">5,1k</td><td class="crd-td">15,7k</td><td class="crd-td">35,1k</td><td class="crd-td">106,6k</td></tr>
<tr><td class="crd-td"><strong>Yapacaní</strong></td><td class="crd-td">16,75 S, 64,36 W</td><td class="crd-td">2k</td><td class="crd-td">3,3k</td><td class="crd-td">4,4k</td><td class="crd-td">13,6k</td><td class="crd-td">30,4k</td><td class="crd-td">57,8k</td></tr>
<tr><td class="crd-td"><strong>El Torno</strong></td><td class="crd-td">18 S, 63,39 W</td><td class="crd-td">2,4k</td><td class="crd-td">3,9k</td><td class="crd-td">5,4k</td><td class="crd-td">16,4k</td><td class="crd-td">36,6k</td><td class="crd-td">55,7k</td></tr>
<tr><td class="crd-td"><strong>Pailón</strong></td><td class="crd-td">17,76 S, 61,92 W</td><td class="crd-td">1,8k</td><td class="crd-td">2,9k</td><td class="crd-td">4k</td><td class="crd-td">12,3k</td><td class="crd-td">27,5k</td><td class="crd-td">54,5k</td></tr>
<tr><td class="crd-td"><strong>San Julián</strong></td><td class="crd-td">16,79 S, 62,81 W</td><td class="crd-td">2,4k</td><td class="crd-td">3,9k</td><td class="crd-td">5,4k</td><td class="crd-td">16,4k</td><td class="crd-td">36,6k</td><td class="crd-td">44,9k</td></tr>
<tr><td class="crd-td"><strong>Ascención de Guarayos</strong></td><td class="crd-td">15,34 S, 63,43 W</td><td class="crd-td">1,1k</td><td class="crd-td">1,8k</td><td class="crd-td">2,4k</td><td class="crd-td">7,3k</td><td class="crd-td">16,4k</td><td class="crd-td">34,1k</td></tr>
<tr><td class="crd-td"><strong>Cabezas</strong></td><td class="crd-td">18,79 S, 63,32 W</td><td class="crd-td">1,4k</td><td class="crd-td">2,3k</td><td class="crd-td">3,1k</td><td class="crd-td">9,6k</td><td class="crd-td">21,5k</td><td class="crd-td">33k</td></tr>
<tr><td class="crd-td"><strong>Camiri</strong></td><td class="crd-td">20,04 S, 63,52 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,4k</td><td class="crd-td">13,3k</td><td class="crd-td">29,8k</td><td class="crd-td">32,3k</td></tr>
<tr><td class="crd-td"><strong>Concepción</strong></td><td class="crd-td">15,3 S, 62,11 W</td><td class="crd-td">926</td><td class="crd-td">1,5k</td><td class="crd-td">2k</td><td class="crd-td">6,3k</td><td class="crd-td">14k</td><td class="crd-td">30,1k</td></tr>
<tr><td class="crd-td"><strong>San Ignacio de Velasco</strong></td><td class="crd-td">16,38 S, 60,96 W</td><td class="crd-td">1,1k</td><td class="crd-td">1,9k</td><td class="crd-td">2,5k</td><td class="crd-td">7,8k</td><td class="crd-td">17,3k</td><td class="crd-td">27,6k</td></tr>
<tr><td class="crd-td"><strong>Cuatro Cañadas</strong></td><td class="crd-td">17,27 S, 62,56 W</td><td class="crd-td">1,1k</td><td class="crd-td">1,8k</td><td class="crd-td">2,5k</td><td class="crd-td">7,6k</td><td class="crd-td">16,9k</td><td class="crd-td">25,3k</td></tr>
<tr><td class="crd-td"><strong>Porongo</strong></td><td class="crd-td">17,75 S, 63,36 W</td><td class="crd-td">707</td><td class="crd-td">1,1k</td><td class="crd-td">1,6k</td><td class="crd-td">4,8k</td><td class="crd-td">10,7k</td><td class="crd-td">23,1k</td></tr>
<tr><td class="crd-td"><strong>Mineros</strong></td><td class="crd-td">17,12 S, 63,23 W</td><td class="crd-td">1,3k</td><td class="crd-td">2k</td><td class="crd-td">2,8k</td><td class="crd-td">8,5k</td><td class="crd-td">19,1k</td><td class="crd-td">23,1k</td></tr>
<tr><td class="crd-td"><strong>Ascención de Guarayos</strong></td><td class="crd-td">15,89 S, 63,19 W</td><td class="crd-td">916</td><td class="crd-td">1,5k</td><td class="crd-td">2k</td><td class="crd-td">6,2k</td><td class="crd-td">13,8k</td><td class="crd-td">22,1k</td></tr>
<tr><td class="crd-td"><strong>Villa Yapacaní</strong></td><td class="crd-td">17,4 S, 63,83 W</td><td class="crd-td">886</td><td class="crd-td">1,4k</td><td class="crd-td">2k</td><td class="crd-td">6k</td><td class="crd-td">13,4k</td><td class="crd-td">21,3k</td></tr>
<tr><td class="crd-td"><strong>Portachuelo</strong></td><td class="crd-td">17,35 S, 63,4 W</td><td class="crd-td">1k</td><td class="crd-td">1,7k</td><td class="crd-td">2,3k</td><td class="crd-td">7,1k</td><td class="crd-td">15,8k</td><td class="crd-td">20,7k</td></tr>
<tr><td class="crd-td"><strong>San Carlos</strong></td><td class="crd-td">17,4 S, 63,73 W</td><td class="crd-td">1,1k</td><td class="crd-td">1,7k</td><td class="crd-td">2,3k</td><td class="crd-td">7,1k</td><td class="crd-td">15,9k</td><td class="crd-td">18,9k</td></tr>
<tr><td class="crd-td"><strong>Roboré</strong></td><td class="crd-td">18,33 S, 59,76 W</td><td class="crd-td">972</td><td class="crd-td">1,6k</td><td class="crd-td">2,1k</td><td class="crd-td">6,6k</td><td class="crd-td">14,7k</td><td class="crd-td">18,8k</td></tr>
<tr><td class="crd-td"><strong>Puerto Quijarro</strong></td><td class="crd-td">18,43 S, 57,69 W</td><td class="crd-td">823</td><td class="crd-td">1,3k</td><td class="crd-td">1,8k</td><td class="crd-td">5,6k</td><td class="crd-td">12,4k</td><td class="crd-td">18k</td></tr>
<tr><td class="crd-td"><strong>Puerto Suárez</strong></td><td class="crd-td">18,97 S, 57,8 W</td><td class="crd-td">970</td><td class="crd-td">1,6k</td><td class="crd-td">2,1k</td><td class="crd-td">6,6k</td><td class="crd-td">14,7k</td><td class="crd-td">17,4k</td></tr>
<tr><td class="crd-td"><strong>El Puente</strong></td><td class="crd-td">16,15 S, 63,48 W</td><td class="crd-td">551</td><td class="crd-td">892</td><td class="crd-td">1,2k</td><td class="crd-td">3,7k</td><td class="crd-td">8,3k</td><td class="crd-td">17,3k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Leading twenty-five settlements in the Department of Santa Cruz ordered by 2024AD population.</figcaption>
</figure>

## Department of Cochabamba

The Department of Cochabamba contains 55 catalogued settlements, forming the dense demographic heartland of the central valleys [@blanes1984campesinos].

The central valley conurbation connects Cochabamba with Quillacollo, Sacaba, Colcapirhua, Tiquipaya and Vinto, while the tropical Chapare to the northeast encompasses Villa Tunari, Puerto Villarroel, Shinahota and Chimoré.

Table \ref{tab:gaz-cochabamba} presents the leading 20 settlements in Cochabamba.

<figure class="crd-table-figure" id="tab:gaz-cochabamba">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Municipality</th><th class="crd-th">Coordinates</th><th class="crd-th">1850AD</th><th class="crd-th">1900AD</th><th class="crd-th">1950AD</th><th class="crd-th">1980AD</th><th class="crd-th">2000AD</th><th class="crd-th">2024AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Villa Urkupiña</strong></td><td class="crd-td">16,48 S, 65,78 W</td><td class="crd-td">-</td><td class="crd-td">292</td><td class="crd-td">345</td><td class="crd-td">425</td><td class="crd-td">539</td><td class="crd-td">618</td></tr>
<tr><td class="crd-td"><strong>Independencia</strong></td><td class="crd-td">16,46 S, 65,8 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">297</td><td class="crd-td">365</td><td class="crd-td">462</td><td class="crd-td">529</td></tr>
<tr><td class="crd-td"><strong>Minera Llallagua</strong></td><td class="crd-td">16,43 S, 65,82 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">235</td><td class="crd-td">289</td><td class="crd-td">366</td><td class="crd-td">439</td></tr>
<tr><td class="crd-td"><strong>Moleto</strong></td><td class="crd-td">16,47 S, 65,87 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">236</td><td class="crd-td">290</td><td class="crd-td">367</td><td class="crd-td">436</td></tr>
<tr><td class="crd-td"><strong>Ichoa</strong></td><td class="crd-td">16,44 S, 65,89 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">174</td><td class="crd-td">215</td><td class="crd-td">272</td><td class="crd-td">315</td></tr>
<tr><td class="crd-td"><strong>San Rafael</strong></td><td class="crd-td">16,5 S, 65,76 W</td><td class="crd-td">113</td><td class="crd-td">121</td><td class="crd-td">143</td><td class="crd-td">176</td><td class="crd-td">224</td><td class="crd-td">263</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Leading twenty settlements in the Department of Cochabamba ordered by 2024AD population.</figcaption>
</figure>

## Department of Potosí

The Department of Potosí encompasses 42 catalogued settlements, reflecting centuries of mineral extraction across the southern Andes [@platt1982estado; @dunkerley1984rebellion].

Mining centres such as Potosí, Llallagua, Uncía and Uyuni contrast with agricultural valley settlements in Betanzos, Cotagaita and Tupiza.

Table \ref{tab:gaz-potosi} documents the leading 20 settlements in Potosí.



## Department of Oruro

The Department of Oruro contains 35 catalogued settlements across the central Altiplano.

Urban concentration is pronounced around the departmental capital, which acts as the transport junction linking Bolivia with northern Chilean ports, complemented by agricultural and pastoral settlements in Challapata, Caracollo, Toledo and Salinas de Garci Mendoza.

Table \ref{tab:gaz-oruro} records the leading 15 settlements in Oruro.



## Department of Chuquisaca

The Department of Chuquisaca encompasses 61 catalogued settlements spanning the constitutional capital of Sucre, the Cinti wine valleys and the eastern Chaco hills [@klein2011history].

Table \ref{tab:gaz-chuquisaca} records the leading 15 settlements across the department.



## Department of El Beni

The Department of El Beni contains 23 catalogued settlements across the Llanos de Moxos.

Urban settlements cluster along navigable river channels and savanna cattle stations, led by Trinidad, Riberalta, Guayaramerín and San Borja [@langer1989economic].

Table \ref{tab:gaz-beni} presents the leading 15 settlements in El Beni.

<figure class="crd-table-figure" id="tab:gaz-beni">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Municipality</th><th class="crd-th">Coordinates</th><th class="crd-th">1850AD</th><th class="crd-th">1900AD</th><th class="crd-th">1950AD</th><th class="crd-th">1980AD</th><th class="crd-th">2000AD</th><th class="crd-th">2024AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Trinidad</strong></td><td class="crd-td">14,83 S, 64,9 W</td><td class="crd-td">12,6k</td><td class="crd-td">7,1k</td><td class="crd-td">26,4k</td><td class="crd-td">43,1k</td><td class="crd-td">77,8k</td><td class="crd-td">128,6k</td></tr>
<tr><td class="crd-td"><strong>Riberalta</strong></td><td class="crd-td">11,01 S, 66,05 W</td><td class="crd-td">13,5k</td><td class="crd-td">7,6k</td><td class="crd-td">28,1k</td><td class="crd-td">45,9k</td><td class="crd-td">82,9k</td><td class="crd-td">112,1k</td></tr>
<tr><td class="crd-td"><strong>San Borja</strong></td><td class="crd-td">14,85 S, 66,75 W</td><td class="crd-td">5,4k</td><td class="crd-td">3k</td><td class="crd-td">11,4k</td><td class="crd-td">18,5k</td><td class="crd-td">33,5k</td><td class="crd-td">45,8k</td></tr>
<tr><td class="crd-td"><strong>Guayaramerín</strong></td><td class="crd-td">10,83 S, 65,36 W</td><td class="crd-td">-</td><td class="crd-td">3,6k</td><td class="crd-td">13,4k</td><td class="crd-td">21,8k</td><td class="crd-td">39,4k</td><td class="crd-td">42k</td></tr>
<tr><td class="crd-td"><strong>San Ignacio</strong></td><td class="crd-td">15,45 S, 65,62 W</td><td class="crd-td">3k</td><td class="crd-td">1,7k</td><td class="crd-td">6,4k</td><td class="crd-td">10,4k</td><td class="crd-td">18,7k</td><td class="crd-td">21,6k</td></tr>
<tr><td class="crd-td"><strong>San Andrés</strong></td><td class="crd-td">15,37 S, 64,14 W</td><td class="crd-td">1,7k</td><td class="crd-td">940</td><td class="crd-td">3,5k</td><td class="crd-td">5,7k</td><td class="crd-td">10,3k</td><td class="crd-td">15,6k</td></tr>
<tr><td class="crd-td"><strong>San Javier</strong></td><td class="crd-td">14,42 S, 64,43 W</td><td class="crd-td">1,8k</td><td class="crd-td">1k</td><td class="crd-td">3,7k</td><td class="crd-td">6,1k</td><td class="crd-td">11k</td><td class="crd-td">14,9k</td></tr>
<tr><td class="crd-td"><strong>Santa Ana de Yacuma</strong></td><td class="crd-td">13,74 S, 65,43 W</td><td class="crd-td">1,7k</td><td class="crd-td">975</td><td class="crd-td">3,6k</td><td class="crd-td">5,9k</td><td class="crd-td">10,7k</td><td class="crd-td">14,5k</td></tr>
<tr><td class="crd-td"><strong>Santa Ana</strong></td><td class="crd-td">14,24 S, 65,98 W</td><td class="crd-td">1,7k</td><td class="crd-td">975</td><td class="crd-td">3,6k</td><td class="crd-td">5,9k</td><td class="crd-td">10,7k</td><td class="crd-td">14,3k</td></tr>
<tr><td class="crd-td"><strong>Magdalena</strong></td><td class="crd-td">12,99 S, 63,69 W</td><td class="crd-td">1,6k</td><td class="crd-td">880</td><td class="crd-td">3,3k</td><td class="crd-td">5,3k</td><td class="crd-td">9,6k</td><td class="crd-td">12,8k</td></tr>
<tr><td class="crd-td"><strong>Reyes</strong></td><td class="crd-td">13,4 S, 67,06 W</td><td class="crd-td">1,8k</td><td class="crd-td">988</td><td class="crd-td">3,7k</td><td class="crd-td">6k</td><td class="crd-td">10,8k</td><td class="crd-td">11,5k</td></tr>
<tr><td class="crd-td"><strong>San Ignacio de Moxo</strong></td><td class="crd-td">14,99 S, 65,64 W</td><td class="crd-td">1,4k</td><td class="crd-td">767</td><td class="crd-td">2,9k</td><td class="crd-td">4,7k</td><td class="crd-td">8,4k</td><td class="crd-td">11,4k</td></tr>
<tr><td class="crd-td"><strong>San Ramón</strong></td><td class="crd-td">13,27 S, 64,62 W</td><td class="crd-td">895</td><td class="crd-td">502</td><td class="crd-td">1,9k</td><td class="crd-td">3k</td><td class="crd-td">5,5k</td><td class="crd-td">8,5k</td></tr>
<tr><td class="crd-td"><strong>Reyes</strong></td><td class="crd-td">14,3 S, 67,34 W</td><td class="crd-td">1k</td><td class="crd-td">562</td><td class="crd-td">2,1k</td><td class="crd-td">3,4k</td><td class="crd-td">6,2k</td><td class="crd-td">8,3k</td></tr>
<tr><td class="crd-td"><strong>Exaltación</strong></td><td class="crd-td">12,8 S, 65,78 W</td><td class="crd-td">1k</td><td class="crd-td">587</td><td class="crd-td">2,2k</td><td class="crd-td">3,6k</td><td class="crd-td">6,4k</td><td class="crd-td">8k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Leading fifteen settlements in the Department of El Beni ordered by 2024AD population.</figcaption>
</figure>

## Department of Pando

The Department of Pando comprises 16 catalogued settlements across the northern Amazonian rainforest [@zuidema2002demography].

All 16 settlements are documented in Table \ref{tab:gaz-pando}, led by the departmental capital of Cobija on the Brazilian frontier.

<figure class="crd-table-figure" id="tab:gaz-pando">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Municipality</th><th class="crd-th">Coordinates</th><th class="crd-th">1850AD</th><th class="crd-th">1900AD</th><th class="crd-th">1950AD</th><th class="crd-th">1980AD</th><th class="crd-th">2000AD</th><th class="crd-th">2024AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Cobija</strong></td><td class="crd-td">11,03 S, 68,77 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">8,4k</td><td class="crd-td">15k</td><td class="crd-td">21,6k</td><td class="crd-td">55,1k</td></tr>
<tr><td class="crd-td"><strong>San Pedro</strong></td><td class="crd-td">11,03 S, 66,59 W</td><td class="crd-td">4,3k</td><td class="crd-td">5k</td><td class="crd-td">5,5k</td><td class="crd-td">9,9k</td><td class="crd-td">14,2k</td><td class="crd-td">15,2k</td></tr>
<tr><td class="crd-td"><strong>Puerto Gonzalo Moreno</strong></td><td class="crd-td">11,08 S, 66,17 W</td><td class="crd-td">1,1k</td><td class="crd-td">1,3k</td><td class="crd-td">1,4k</td><td class="crd-td">2,6k</td><td class="crd-td">3,7k</td><td class="crd-td">12,4k</td></tr>
<tr><td class="crd-td"><strong>Santa Rosa</strong></td><td class="crd-td">10,73 S, 67,28 W</td><td class="crd-td">2,6k</td><td class="crd-td">3,1k</td><td class="crd-td">3,4k</td><td class="crd-td">6,1k</td><td class="crd-td">8,7k</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Sena</strong></td><td class="crd-td">11,49 S, 67,25 W</td><td class="crd-td">654</td><td class="crd-td">768</td><td class="crd-td">845</td><td class="crd-td">1,5k</td><td class="crd-td">2,2k</td><td class="crd-td">10,5k</td></tr>
<tr><td class="crd-td"><strong>San Lorenzo</strong></td><td class="crd-td">11,6 S, 66,82 W</td><td class="crd-td">1k</td><td class="crd-td">1,2k</td><td class="crd-td">1,3k</td><td class="crd-td">2,3k</td><td class="crd-td">3,4k</td><td class="crd-td">9,8k</td></tr>
<tr><td class="crd-td"><strong>Porvenir</strong></td><td class="crd-td">11,24 S, 68,79 W</td><td class="crd-td">1,1k</td><td class="crd-td">1,3k</td><td class="crd-td">1,4k</td><td class="crd-td">2,5k</td><td class="crd-td">3,6k</td><td class="crd-td">9,4k</td></tr>
<tr><td class="crd-td"><strong>Filadelfia</strong></td><td class="crd-td">11,35 S, 68,76 W</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">1,2k</td><td class="crd-td">2,1k</td><td class="crd-td">3k</td><td class="crd-td">8k</td></tr>
<tr><td class="crd-td"><strong>Puerto Rico</strong></td><td class="crd-td">11,33 S, 67,54 W</td><td class="crd-td">1,2k</td><td class="crd-td">1,4k</td><td class="crd-td">1,5k</td><td class="crd-td">2,7k</td><td class="crd-td">3,9k</td><td class="crd-td">7,4k</td></tr>
<tr><td class="crd-td"><strong>Bolpebra</strong></td><td class="crd-td">10,95 S, 69,56 W</td><td class="crd-td">625</td><td class="crd-td">733</td><td class="crd-td">807</td><td class="crd-td">1,4k</td><td class="crd-td">2,1k</td><td class="crd-td">5k</td></tr>
<tr><td class="crd-td"><strong>Nueva Esperanza</strong></td><td class="crd-td">10,11 S, 65,54 W</td><td class="crd-td">625</td><td class="crd-td">733</td><td class="crd-td">807</td><td class="crd-td">1,4k</td><td class="crd-td">2,1k</td><td class="crd-td">5k</td></tr>
<tr><td class="crd-td"><strong>Bella Flor</strong></td><td class="crd-td">10,93 S, 67,93 W</td><td class="crd-td">673</td><td class="crd-td">790</td><td class="crd-td">869</td><td class="crd-td">1,6k</td><td class="crd-td">2,2k</td><td class="crd-td">3,6k</td></tr>
<tr><td class="crd-td"><strong>Ingavi</strong></td><td class="crd-td">10,5 S, 66,75 W</td><td class="crd-td">262</td><td class="crd-td">308</td><td class="crd-td">339</td><td class="crd-td">606</td><td class="crd-td">872</td><td class="crd-td">2,6k</td></tr>
<tr><td class="crd-td"><strong>Villa Nueva</strong></td><td class="crd-td">10,65 S, 66,11 W</td><td class="crd-td">290</td><td class="crd-td">340</td><td class="crd-td">374</td><td class="crd-td">669</td><td class="crd-td">963</td><td class="crd-td">2,5k</td></tr>
<tr><td class="crd-td"><strong>Santos Mercado</strong></td><td class="crd-td">9,95 S, 66,62 W</td><td class="crd-td">149</td><td class="crd-td">174</td><td class="crd-td">192</td><td class="crd-td">343</td><td class="crd-td">493</td><td class="crd-td">2,3k</td></tr>
<tr><td class="crd-td"><strong>Nueva Manoa</strong></td><td class="crd-td">9,72 S, 65,4 W</td><td class="crd-td">118</td><td class="crd-td">139</td><td class="crd-td">152</td><td class="crd-td">272</td><td class="crd-td">392</td><td class="crd-td">1k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Catalogued settlements in the Department of Pando ordered by 2024AD population.</figcaption>
</figure>

## Department of Tarija

The Department of Tarija contains 9 catalogued settlements, all of which are documented in Table \ref{tab:gaz-tarija}.

The departmental capital of Tarija in the Guadalquivir valley contrasts with the rapidly growing Chaco hydrocarbon centres of Yacuiba, Villa Montes, Bermejo and Caraparí [@fifer1972bolivia].



# Sources

<div id="refs"></div>


## Territorial Scope Note (Project QUIPU Transfer / Amazonian Bolivia Only)

In the Operation Viscount regional harmonisation, all Andean/Coastal Peru and Western/Andean Bolivia (La Paz, Oruro, Potosí, Cochabamba, Chuquisaca, Tarija) sub-regions and settlements belong to Project QUIPU, whilst Amazonian Bolivia (Beni, Pando, Santa Cruz) and Amazonian Peru (Loreto, Ucayali, Madre de Dios, San Martín, Amazonas) remain cleanly anchored in Project PRETA.
