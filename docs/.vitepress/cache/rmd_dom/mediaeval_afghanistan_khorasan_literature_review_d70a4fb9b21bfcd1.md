---
title: "Mediaeval Afghanistan and Eastern Khorasan"
subtitle: "Early Islamic Tokharistan, Ghaznavids, Ghurids and Timurid Herat to 1747AD"
date: "01 December 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: mediaeval_afghanistan_khorasan_literature_review.bib
csl: ../../_shared/template/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_mediaeval_afghanistan_khorasan.png"
hero_caption: "Transferred Afghanistan catchments and 1455 catalogued settlements consolidated from Operation Viscount into Project SARAY (632 to 1747)."
hero_label: "fig:hero-mediaeval_afghanistan_khorasan"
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

This monograph consolidates the historical demographic gazetteer and sub-regional areal population series for Afghanistan within Project SARAY across 632 to 1747, integrating 1455 coordinate-anchored settlements transferred cleanly from Project HANDBOOK [@Bosworth2007Historic]. Spatial allocation separates the Hindu Kush and Bactrian Oxus slope (8942 cells at 5-arcminute resolution) from the Kabul, Aria, Helmand and Arachosia oasis basins (60 cells), conserving mass along cross-border Khorasan and Sistan frontiers.

# Sub-Regional Population Synthesis

<figure class="crd-table-figure" id="tab:mediaeval_afghanistan_khorasan-sub">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Subregion</th><th class="crd-th">Cells</th><th class="crd-th">Start</th><th class="crd-th">End</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Kandahar and Helmand</strong></td><td class="crd-td">2386</td><td class="crd-td">347,3k</td><td class="crd-td">451,3k</td></tr>
<tr><td class="crd-td"><strong>Kabul and Eastern Provinces</strong></td><td class="crd-td">1918</td><td class="crd-td">941,1k</td><td class="crd-td">1,22M</td></tr>
<tr><td class="crd-td"><strong>Afghan Turkestan (Balkh and Badakhshan)</strong></td><td class="crd-td">1638</td><td class="crd-td">571,1k</td><td class="crd-td">742,1k</td></tr>
<tr><td class="crd-td"><strong>Herat and Western Provinces</strong></td><td class="crd-td">1537</td><td class="crd-td">266,8k</td><td class="crd-td">346,7k</td></tr>
<tr><td class="crd-td"><strong>Hazarajat and Central Highlands</strong></td><td class="crd-td">1523</td><td class="crd-td">374,7k</td><td class="crd-td">486,9k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Sub-regional population totals transferred to Project SARAY.</figcaption>
</figure>

# Evidence and Settlement Gazetteer

The paired JSON gazetteer (`mediaeval_afghanistan_khorasan_settlements.json`) retains all 1455 archaeological and historical settlements inside Afghanistan with exact source attributions, coordinates and time series inherited from the prior continental corpus without regression.
