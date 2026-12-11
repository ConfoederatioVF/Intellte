---
title: "Ancient Afghanistan, Bactria and Arachosia"
subtitle: "Holocene, Oxus Civilisation, Achaemenid, Greco-Bactrian and Kushan Demography (10000BC to 632AD)"
date: "01 December 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: ancient_afghanistan_bactria_literature_review.bib
csl: ../../_shared/template/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_ancient_afghanistan_bactria.png"
hero_caption: "Transferred Afghanistan catchments and 351 catalogued settlements consolidated from Operation Viscount into Project SARAY (-10000 to 632)."
hero_label: "fig:hero-ancient_afghanistan_bactria"
header-includes:
  - \renewcommand{\topfraction}{0.88}
  - \renewcommand{\bottomfraction}{0.82}
  - \renewcommand{\textfraction}{0.08}
  - \renewcommand{\floatpagefraction}{0.75}
  - \raggedbottom
output:
  pdf_document:
    template: ../../_shared/template/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This monograph consolidates the historical demographic gazetteer and sub-regional areal population series for Afghanistan within Project SARAY across -10000 to 632, integrating 351 coordinate-anchored settlements transferred cleanly from Project HANDBOOK [@Bosworth2007Historic]. Spatial allocation separates the Hindu Kush and Bactrian Oxus slope (8943 cells at 5-arcminute resolution) from the Kabul, Aria, Helmand and Arachosia oasis basins (59 cells), conserving mass along cross-border Khorasan and Sistan frontiers.

# Sub-Regional Population Synthesis

<figure class="crd-table-figure" id="tab:ancient_afghanistan_bactria-sub">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Subregion</th><th class="crd-th">Cells</th><th class="crd-th">Start</th><th class="crd-th">End</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kandahar and Helmand</strong></td><td class="crd-td">2386</td><td class="crd-td">8k</td><td class="crd-td">330,3k</td></tr>
<tr><td class="crd-td"><strong>Kabul and Eastern Provinces</strong></td><td class="crd-td">1918</td><td class="crd-td">24,5k</td><td class="crd-td">1,01M</td></tr>
<tr><td class="crd-td"><strong>Afghan Turkestan (Balkh and Badakhshan)</strong></td><td class="crd-td">1638</td><td class="crd-td">13,3k</td><td class="crd-td">548,6k</td></tr>
<tr><td class="crd-td"><strong>Herat and Western Provinces</strong></td><td class="crd-td">1537</td><td class="crd-td">5,9k</td><td class="crd-td">241,8k</td></tr>
<tr><td class="crd-td"><strong>Hazarajat and Central Highlands</strong></td><td class="crd-td">1523</td><td class="crd-td">9k</td><td class="crd-td">370,6k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Sub-regional population totals transferred to Project SARAY.</figcaption>
</figure>

# Evidence and Settlement Gazetteer

The paired JSON gazetteer (`ancient_afghanistan_bactria_settlements.json`) retains all 351 archaeological and historical settlements inside Afghanistan with exact source attributions, coordinates and time series inherited from the prior continental corpus without regression.
