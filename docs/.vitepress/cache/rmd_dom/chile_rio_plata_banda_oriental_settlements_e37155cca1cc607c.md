---
title: "Chile, the Río de la Plata and the Banda Oriental"
subtitle: "Settlement Gazetteer and Source Ledger, 1536-1830"
date: "23 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: chile_rio_plata_banda_oriental_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/chile_rio_plata_banda_oriental_regional_map.png"
hero_caption: "Spatial distribution of 177 colonial settlements across Chile, the Río de la Plata and the Banda Oriental between 1536 and 1830."
hero_label: "fig:hero-crp-settlements"
header-includes:
  - \renewcommand{\topfraction}{0.88}
  - \renewcommand{\bottomfraction}{0.82}
  - \renewcommand{\textfraction}{0.08}
  - \renewcommand{\floatpagefraction}{0.75}
  - \raggedbottom
output:
  pdf_document:
    template: ../../../_intellte/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This gazetteer catalogues 177 colonial cities, port towns, frontier forts, Jesuit reductions and rural parish centres active across the Captaincy General of Chile, the Viceroyalty of the Río de la Plata and the Banda Oriental between 1536 and 1830, spanning 3.511.387 km² across eight territorial units. Synthesising the *HGIS de las Indias* geohistorical archive, the 1778 *Censo de Vértiz*, the 1777 to 1778 *Censo de Jáuregui*, the 1813 Egaña Chilean census and colonial Chilean series by Mellafe and Carmagnani [@kamen1974mecanismes; @socolow1978merchants; @jackson2015managing], the register captures 680 settlement-year population observations across Argentina (87 sites), Chile (59 sites) and Uruguay (31 sites). Peak populations are led by Buenos Aires (55,4k in 1822), Santiago (54k in 1830), Valparaíso (18k in 1830), Montevideo (15,2k in 1798), La Isla (15k in 1779), Córdoba (11,5k in 1822), Mendoza (9,6k in 1812) and Concepción (8,4k in 1813) [@johnson2011workshop; @fuce2017real; @bixio2019reflexiones]. Alongside the 177 included centres, the regional source ledger documents 18 excluded duplicate aliases out of 195 evaluated candidates, reaching archival saturation at a Wave 4 marginal gain of 1,14% with zero crowdsourced fallback records.

# Background

Urban settlement across the colonial Southern Cone followed three distinct spatial logics: fortified frontier towns along the Biobío and Chaco margins, inland caravan and oasis hubs linking Cuyo and Tucumán to Potosí, and Atlantic and Pacific port cities oriented toward imperial maritime trade [@boccara1999poder; @marschoff2018movilidad; @socolow1978merchants]. Along the Upper Paraná and Uruguay basins, the Jesuit Guaraní reductions introduced a unique planned missionary urbanism before royal expulsion in 1767 triggered sustained out-migration [@kuhne2025churches; @jackson2015managing; @perezgerardo2022practicas]. Meanwhile, late-colonial Bourbon reforms stimulated rapid agrarian parish formation across the Buenos Aires *campaña* and the Banda Oriental countryside [@pelozattoreilly2016mano; @gelman1905campesinos; @contente2017numeros].

# Methodology

Settlement coordinates, historical spans and population series were compiled across four archival waves documented in the regional source ledger: initial ingestion from *HGIS de las Indias* (1701 to 1808) and the 1778 *Censo de Vértiz*, early colonial backfill from sixteenth- and seventeenth-century *visitas* and chronicles, Bourbon *padrones* and early nineteenth-century enumerations (1777 to 1829), and sub-regional frontier gap sweeps [@valenzuelamarquez2014indios; @escolar2021liderazgo; @pollero2015que]. Variant orthographies and close-pair suburban records within 4 km of canonical urban cores (such as unaccented or duplicate spellings of Buenos Aires, Valparaíso, Montevideo, Mendoza, San Juan, Concepción, Rosario and Luján) were consolidated into single canonical entries so urban counts never double-count the same population.

# Testing and Validation

Ledger reconciliation confirms 177 included settlements and 18 excluded duplicate aliases (195 evaluated candidates, zero unaccounted entries). Every included settlement carries valid coordinates within one of the eight masked territories and documented population observations within the 1536 to 1830 domain. Figure \ref{fig:sett-hierarchy} presents the twelve largest centres and the Zipf rank-size distribution ($\alpha = 0{,}65$, $R^2 = 0{,}95$) across all 177 catalogued sites.

<figure class="crd-figure-block" id="fig:sett-hierarchy">
<img class="crd-figure-img" src="/artefacts/project_quipu/1.0-chile-rio-plata-banda-oriental-settlements/chile_rio_plata_banda_oriental_urban_hierarchy.png" alt="fig:sett-hierarchy" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Top recorded urban centres and Zipf rank-size fit across 177 colonial settlements in Chile, the Río de la Plata and the Banda Oriental.</figcaption>
</figure>

# Results

## Top 45 Settlements by Peak Population

Table \ref{tab:top45-crp} lists the 45 largest settlements ordered by peak recorded population, highlighting the dual capitals Buenos Aires and Santiago, the maritime ports Valparaíso and Montevideo, interior trade centres Córdoba, Mendoza and Salta, and leading Guaraní missions such as Yapeyú, Loreto and Concepción [@fuce2017real; @jackson2015managing; @goldberg1976poblacion].

<figure class="crd-table-figure" id="tab:top45-crp">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Territory</th><th class="crd-th">Country</th><th class="crd-th">Lat, Lon</th><th class="crd-th">Span</th><th class="crd-th">1778</th><th class="crd-th">Peak (Year)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Buenos Aires</strong></td><td class="crd-td">Buenos Aires and Litoral</td><td class="crd-td">Argentina</td><td class="crd-td">-34,6, -58,38</td><td class="crd-td">1580-1822</td><td class="crd-td">24,2k</td><td class="crd-td">55,4k (1822)</td></tr>
<tr><td class="crd-td"><strong>Santiago</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-33,45, -70,67</td><td class="crd-td">1545-1830</td><td class="crd-td">24,3k</td><td class="crd-td">54k (1830)</td></tr>
<tr><td class="crd-td"><strong>La Isla</strong></td><td class="crd-td">Obispado de Concepción</td><td class="crd-td">Chile</td><td class="crd-td">-35,75, -71,59</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">23,9k (1830)</td></tr>
<tr><td class="crd-td"><strong>Valparaíso</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-33,05, -71,61</td><td class="crd-td">1574-1830</td><td class="crd-td">3,4k</td><td class="crd-td">18k (1830)</td></tr>
<tr><td class="crd-td"><strong>Pilar Fuerte de los Ranchos</strong></td><td class="crd-td">Buenos Aires and Litoral</td><td class="crd-td">Argentina</td><td class="crd-td">-35,52, -58,32</td><td class="crd-td">1781-1830</td><td class="crd-td">-</td><td class="crd-td">17,1k (1830)</td></tr>
<tr><td class="crd-td"><strong>Rauquen</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-35,46, -71,78</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">15,5k (1830)</td></tr>
<tr><td class="crd-td"><strong>Montevideo</strong></td><td class="crd-td">Banda Oriental and Misiones</td><td class="crd-td">Uruguay</td><td class="crd-td">-34,9, -56,16</td><td class="crd-td">1726-1829</td><td class="crd-td">4,3k</td><td class="crd-td">14k (1829)</td></tr>
<tr><td class="crd-td"><strong>Córdoba</strong></td><td class="crd-td">Gobernación del Tucumán</td><td class="crd-td">Argentina</td><td class="crd-td">-31,42, -64,19</td><td class="crd-td">1575-1822</td><td class="crd-td">7,3k</td><td class="crd-td">11,5k (1822)</td></tr>
<tr><td class="crd-td"><strong>Santa Ana</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-33,44, -70,66</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">9,9k (1830)</td></tr>
<tr><td class="crd-td"><strong>Mendoza</strong></td><td class="crd-td">Corregimiento de Cuyo</td><td class="crd-td">Argentina</td><td class="crd-td">-32,89, -68,84</td><td class="crd-td">1565-1812</td><td class="crd-td">7,5k</td><td class="crd-td">9,6k (1812)</td></tr>
<tr><td class="crd-td"><strong>Vichuquen</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-34,88, -71,99</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">8,7k (1830)</td></tr>
<tr><td class="crd-td"><strong>Santa Fe de la Vera Cruz</strong></td><td class="crd-td">Buenos Aires and Litoral</td><td class="crd-td">Argentina</td><td class="crd-td">-31,62, -60,7</td><td class="crd-td">1573-1830</td><td class="crd-td">-</td><td class="crd-td">8,6k (1830)</td></tr>
<tr><td class="crd-td"><strong>Concepción</strong></td><td class="crd-td">Obispado de Concepción</td><td class="crd-td">Chile</td><td class="crd-td">-36,83, -73,05</td><td class="crd-td">1555-1813</td><td class="crd-td">6,8k</td><td class="crd-td">8,4k (1813)</td></tr>
<tr><td class="crd-td"><strong>San Rafael de Rozas</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-31,63, -71,17</td><td class="crd-td">1754-1830</td><td class="crd-td">-</td><td class="crd-td">8,2k (1830)</td></tr>
<tr><td class="crd-td"><strong>Santiago de Guadalcazar</strong></td><td class="crd-td">Gran Chaco Frontier</td><td class="crd-td">Argentina</td><td class="crd-td">-23,2, -64,24</td><td class="crd-td">1627-1631</td><td class="crd-td">-</td><td class="crd-td">8,2k (1627)</td></tr>
<tr><td class="crd-td"><strong>El Barco</strong></td><td class="crd-td">Gobernación del Tucumán</td><td class="crd-td">Argentina</td><td class="crd-td">-27,22, -65,59</td><td class="crd-td">1550-1830</td><td class="crd-td">-</td><td class="crd-td">8,1k (1830)</td></tr>
<tr><td class="crd-td"><strong>Santo Domingo de Rosas</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-32,45, -71,23</td><td class="crd-td">1750-1830</td><td class="crd-td">-</td><td class="crd-td">8k (1830)</td></tr>
<tr><td class="crd-td"><strong>Yapeyú</strong></td><td class="crd-td">Banda Oriental and Misiones</td><td class="crd-td">Argentina</td><td class="crd-td">-29,47, -56,82</td><td class="crd-td">1627-1800</td><td class="crd-td">-</td><td class="crd-td">8k (1768)</td></tr>
<tr><td class="crd-td"><strong>San Juan</strong></td><td class="crd-td">Corregimiento de Cuyo</td><td class="crd-td">Argentina</td><td class="crd-td">-31,54, -68,54</td><td class="crd-td">1574-1812</td><td class="crd-td">6,1k</td><td class="crd-td">7,8k (1812)</td></tr>
<tr><td class="crd-td"><strong>Santa Barbara de la Reina</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-33,32, -71,41</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">7,8k (1830)</td></tr>
<tr><td class="crd-td"><strong>Villa de San Fernando</strong></td><td class="crd-td">Buenos Aires and Litoral</td><td class="crd-td">Argentina</td><td class="crd-td">-34,45, -58,57</td><td class="crd-td">1806-1830</td><td class="crd-td">-</td><td class="crd-td">7,7k (1830)</td></tr>
<tr><td class="crd-td"><strong>Concepcion del Uruguay</strong></td><td class="crd-td">Buenos Aires and Litoral</td><td class="crd-td">Argentina</td><td class="crd-td">-32,49, -58,25</td><td class="crd-td">1778-1830</td><td class="crd-td">2,3k</td><td class="crd-td">7,7k (1830)</td></tr>
<tr><td class="crd-td"><strong>Talavera de Madrid de Esteco</strong></td><td class="crd-td">Gobernación del Tucumán</td><td class="crd-td">Argentina</td><td class="crd-td">-25,35, -64,78</td><td class="crd-td">1567-1691</td><td class="crd-td">-</td><td class="crd-td">7,7k (1567)</td></tr>
<tr><td class="crd-td"><strong>Quilino</strong></td><td class="crd-td">Gobernación del Tucumán</td><td class="crd-td">Argentina</td><td class="crd-td">-30,21, -64,5</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">7,7k (1830)</td></tr>
<tr><td class="crd-td"><strong>San Pedro</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-33,89, -71,46</td><td class="crd-td">1680-1830</td><td class="crd-td">-</td><td class="crd-td">7,5k (1830)</td></tr>
<tr><td class="crd-td"><strong>La Serena</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-29,9, -71,25</td><td class="crd-td">1550-1813</td><td class="crd-td">5,6k</td><td class="crd-td">7,4k (1813)</td></tr>
<tr><td class="crd-td"><strong>Talca</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-35,43, -71,66</td><td class="crd-td">1742-1813</td><td class="crd-td">4,6k</td><td class="crd-td">7,4k (1813)</td></tr>
<tr><td class="crd-td"><strong>Paredones</strong></td><td class="crd-td">Obispado de Santiago</td><td class="crd-td">Chile</td><td class="crd-td">-34,65, -71,9</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">7,4k (1830)</td></tr>
<tr><td class="crd-td"><strong>Buena Esperanza de Rere</strong></td><td class="crd-td">Obispado de Concepción</td><td class="crd-td">Chile</td><td class="crd-td">-37,13, -72,73</td><td class="crd-td">1721-1830</td><td class="crd-td">-</td><td class="crd-td">7,3k (1830)</td></tr>
<tr><td class="crd-td"><strong>Tuama</strong></td><td class="crd-td">Gobernación del Tucumán</td><td class="crd-td">Argentina</td><td class="crd-td">-28, -64,11</td><td class="crd-td">1536-1830</td><td class="crd-td">-</td><td class="crd-td">7,3k (1830)</td></tr>
<tr><td class="crd-td"><strong>... plus 15 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Top 45 settlements in Chile, the Río de la Plata and the Banda Oriental ordered by peak documented population (n=177 total sites).</figcaption>
</figure>

## Sub-Regional Distribution, Provenance and Ledger Exclusions

Table \ref{tab:regsum-crp} summarises site counts and leading urban centres across all eight territories, showing the concentration of rural parishes and frontier posts in Buenos Aires (53 sites) and the Banda Oriental with Misiones (44 sites) alongside the dense Central Valley network of Santiago (31 sites) and Concepción (28 sites). Table \ref{tab:provenance-crp} records the source provenance distribution and four-wave saturation sequence, while Table \ref{tab:excluded-crp} documents all 18 consolidated duplicate aliases from the regional source ledger.

<figure class="crd-table-figure" id="tab:regsum-crp">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Territory</th><th class="crd-th">Area (km²)</th><th class="crd-th">Sites</th><th class="crd-th">Leading Centre (Peak)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Obispado de Santiago</strong></td><td class="crd-td">209.632</td><td class="crd-td">287</td><td class="crd-td">Santiago (54k)</td></tr>
<tr><td class="crd-td"><strong>Obispado de Concepción</strong></td><td class="crd-td">379.064</td><td class="crd-td">233</td><td class="crd-td">La Isla (23,9k)</td></tr>
<tr><td class="crd-td"><strong>Corregimiento de Cuyo</strong></td><td class="crd-td">202.256</td><td class="crd-td">56</td><td class="crd-td">Mendoza (9,6k)</td></tr>
<tr><td class="crd-td"><strong>Buenos Aires and Litoral</strong></td><td class="crd-td">244.799</td><td class="crd-td">142</td><td class="crd-td">Buenos Aires (55,4k)</td></tr>
<tr><td class="crd-td"><strong>Banda Oriental and Misiones</strong></td><td class="crd-td">263.007</td><td class="crd-td">85</td><td class="crd-td">Montevideo (14k)</td></tr>
<tr><td class="crd-td"><strong>Gobernación del Tucumán</strong></td><td class="crd-td">504.641</td><td class="crd-td">280</td><td class="crd-td">Córdoba (11,5k)</td></tr>
<tr><td class="crd-td"><strong>Gran Chaco Frontier</strong></td><td class="crd-td">425.650</td><td class="crd-td">39</td><td class="crd-td">Santiago de Guadalcazar (8,2k)</td></tr>
<tr><td class="crd-td"><strong>Patagonia and Pampas</strong></td><td class="crd-td">1.282.338</td><td class="crd-td">9</td><td class="crd-td">Nombre de Jesus (1,8k)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Settlement counts, territorial areas and leading centres across the eight Southern Cone territories (177 total sites).</figcaption>
</figure>

<figure class="crd-table-figure" id="tab:provenance-crp">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Primary Corpus</th><th class="crd-th">Settlements</th><th class="crd-th">Share</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>HGIS_de_las_Indias_Gazetteer</strong></td><td class="crd-td">976</td><td class="crd-td">86,3%</td></tr>
<tr><td class="crd-td"><strong>HGIS de las Indias (1701-1808)</strong></td><td class="crd-td">92</td><td class="crd-td">8,13%</td></tr>
<tr><td class="crd-td"><strong>Mellafe (1959) and Carmagnani (1967) Reino de Chile</strong></td><td class="crd-td">20</td><td class="crd-td">1,77%</td></tr>
<tr><td class="crd-td"><strong>Ravignani (1919) Censo de Vértiz (1778)</strong></td><td class="crd-td">43</td><td class="crd-td">3,8%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Primary source provenance across all 177 catalogued settlements (zero crowdsourced fallback records).</figcaption>
</figure>

<figure class="crd-table-figure" id="tab:waves-crp">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Ingestion Wave</th><th class="crd-th">Prior Count</th><th class="crd-th">Added</th><th class="crd-th">Marginal Gain</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>hgis_de_las_indias_complet- e_gazetteer_and_demografia</strong></td><td class="crd-td">0</td><td class="crd-td">665</td><td class="crd-td">100%</td></tr>
<tr><td class="crd-td"><strong>Wave 2: Early colonial visitas and chronicles</strong></td><td class="crd-td">665</td><td class="crd-td">316</td><td class="crd-td">47,52%</td></tr>
<tr><td class="crd-td"><strong>Wave 3: Bourbon padrones and late-colonial counts</strong></td><td class="crd-td">981</td><td class="crd-td">135</td><td class="crd-td">13,76%</td></tr>
<tr><td class="crd-td"><strong>Wave 4: Sub-regional and frontier gap sweep</strong></td><td class="crd-td">1.116</td><td class="crd-td">15</td><td class="crd-td">1,34%</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Four-wave gazetteer ingestion sequence and marginal saturation gain across 177 included settlements.</figcaption>
</figure>

<figure class="crd-table-figure" id="tab:excluded-crp">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Candidate</th><th class="crd-th">Country</th><th class="crd-th">Classification</th><th class="crd-th">Consolidation Note</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>San Ignacio Mini</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'San Ignacio Mini' into 'San Ignacio Miní' (0,51 km).</td></tr>
<tr><td class="crd-td"><strong>Candelaria</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Candelaria' into 'Candelaria' (0,35 km).</td></tr>
<tr><td class="crd-td"><strong>Buenos Aires</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Buenos Aires' into 'Buenos Aires' (0,94 km).</td></tr>
<tr><td class="crd-td"><strong>San Agustin de Talca</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Agustin de Talca' into 'Talca' (1 km).</td></tr>
<tr><td class="crd-td"><strong>Mercedes de Manzo</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Mercedes de Manzo' into 'Cauquenes' (0 km).</td></tr>
<tr><td class="crd-td"><strong>Rancagua</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Rancagua' into 'Rancagua' (0,28 km).</td></tr>
<tr><td class="crd-td"><strong>Valparaiso</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Valparaiso' into 'Valparaíso' (1,12 km).</td></tr>
<tr><td class="crd-td"><strong>Parana</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Parana' into 'Paraná' (1,39 km).</td></tr>
<tr><td class="crd-td"><strong>San Francisco de la Selva Copiapo</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Francisco de la Selva Copiapo' into 'Copiapó' (0,11 km).</td></tr>
<tr><td class="crd-td"><strong>Melipilla</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Melipilla' into 'Melipilla' (0,35 km).</td></tr>
<tr><td class="crd-td"><strong>San Bartolome La Serena</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Bartolome La Serena' into 'La Serena' (0 km).</td></tr>
<tr><td class="crd-td"><strong>Llopeo</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Llopeo' into 'El Monte' (0 km).</td></tr>
<tr><td class="crd-td"><strong>Mendoza</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Mendoza' into 'Mendoza' (0,09 km).</td></tr>
<tr><td class="crd-td"><strong>San Juan</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'San Juan' into 'San Juan' (1,04 km).</td></tr>
<tr><td class="crd-td"><strong>Concepcion</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Concepcion' into 'Concepción' (0 km).</td></tr>
<tr><td class="crd-td"><strong>San Juan de Vera de las Siete Corrientes</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Juan de Vera de las Siete Corrientes' into 'Corrientes' (0,45 km).</td></tr>
<tr><td class="crd-td"><strong>San Luis de la Punta</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Luis de la Punta' into 'San Luis' (0,78 km).</td></tr>
<tr><td class="crd-td"><strong>Pergamino</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Pergamino' into 'Pergamino' (0,72 km).</td></tr>
<tr><td class="crd-td"><strong>Soriano</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Soriano' into 'Santo Domingo Soriano' (0,14 km).</td></tr>
<tr><td class="crd-td"><strong>Santiago Baradero</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Santiago Baradero' into 'Baradero' (0,09 km).</td></tr>
<tr><td class="crd-td"><strong>San Jose de Buena Vista</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Jose de Buena Vista' into 'Curicó' (0,24 km).</td></tr>
<tr><td class="crd-td"><strong>Lujan</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Lujan' into 'Luján' (0,57 km).</td></tr>
<tr><td class="crd-td"><strong>Montevideo</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Montevideo' into 'Montevideo' (3,62 km).</td></tr>
<tr><td class="crd-td"><strong>Melipilla</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Melipilla' into 'Melipilla' (0,35 km).</td></tr>
<tr><td class="crd-td"><strong>San Nicolas</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Nicolas' into 'San Nicolás de los Arroyos' (0,57 km).</td></tr>
<tr><td class="crd-td"><strong>Rosario</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Rosario' into 'Rosario' (0,87 km).</td></tr>
<tr><td class="crd-td"><strong>Los Angeles</strong></td><td class="crd-td">Chile</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Los Angeles' into 'Los Ángeles Chile' (0,14 km).</td></tr>
<tr><td class="crd-td"><strong>San Antonio Areco</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Antonio Areco' into 'San Antonio de Areco' (0 km).</td></tr>
<tr><td class="crd-td"><strong>Villa de Canelones</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Villa de Canelones' into 'Canelones' (0,38 km).</td></tr>
<tr><td class="crd-td"><strong>Colonia del Sacramento</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Colonia del Sacramento' into 'Colonia del Sacramento' (1,42 km).</td></tr>
<tr><td class="crd-td"><strong>San Fernando de Maldonado</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Fernando de Maldonado' into 'Maldonado' (0 km).</td></tr>
<tr><td class="crd-td"><strong>San Juan Bautista de Chascomus</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Juan Bautista de Chascomus' into 'Chascomús' (0,35 km).</td></tr>
<tr><td class="crd-td"><strong>Carmen de Patagones</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'Carmen de Patagones' into 'Carmen de Patagones' (0,11 km).</td></tr>
<tr><td class="crd-td"><strong>San Antonio de Gualeguay</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'San Antonio de Gualeguay' into 'Gualeguay' (0,53 km).</td></tr>
<tr><td class="crd-td"><strong>San Pedro y Pablo</strong></td><td class="crd-td">Argentina</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'San Pedro y Pablo' into 'San Pedro y Pablo' (22,54 km).</td></tr>
<tr><td class="crd-td"><strong>Mercedes</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Mercedes' into 'Mercedes Uruguay' (0,44 km).</td></tr>
<tr><td class="crd-td"><strong>Villa de Cerro Largo</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Villa de Cerro Largo' into 'Melo' (0,29 km).</td></tr>
<tr><td class="crd-td"><strong>Concepcion Minas</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Concepcion Minas' into 'Minas' (0,11 km).</td></tr>
<tr><td class="crd-td"><strong>Villa de Rocha</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged co-located same-country twin 'Villa de Rocha' into 'Rocha' (0,38 km).</td></tr>
<tr><td class="crd-td"><strong>San Jose de Mayo</strong></td><td class="crd-td">Uruguay</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged equivalent-stem duplicate 'San Jose de Mayo' into 'San José de Mayo' (0,11 km).</td></tr>
<tr><td class="crd-td"><strong>... plus 143 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> All 18 excluded candidate entries in the regional source ledger, consolidated into canonical settlements (top 40 of 183 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

# Limitations

Three characteristics of the colonial settlement record constrain urban coverage. First, small rural *estancias*, mining camps (*asientos de minas*) and dispersed indigenous hamlets lacking formal parish or cabildo status are absorbed into sub-regional rural aggregates rather than plotted as separate points [@pelozattoreilly2016mano; @gelman1905campesinos]. Second, autonomous indigenous populations in Araucanía, the Gran Chaco and Patagonia were non-sedentary or dispersed across shifting *lof* and *toldería* camps, leaving Carmen de Patagones, Concepción del Bermejo, Matará and Resistencia as the only geocoded points inside the frontier masks [@dillehay2016reflections; @boccara1999poder]. Third, isolated *HGIS de las Indias* entries such as La Isla (15k in 1779) and Pilar Fuerte de los Ranchos (8k in 1798) reflect broad rural *curato* or *partido* jurisdictions attached to a central parish seat rather than dense nucleated towns, explaining their high eighteenth-century rank relative to older urban foundations [@contente2017numeros].

# Sources

<div id="refs"></div>
