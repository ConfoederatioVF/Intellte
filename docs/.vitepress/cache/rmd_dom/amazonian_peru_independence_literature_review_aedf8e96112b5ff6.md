---
title: "Amazonian Peru after Independence"
subtitle: "Loreto, Ucayali, Madre de Dios, San Martín and Amazonas Censuses, 1821-2026"
date: "01 December 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: amazonian_peru_independence_literature_review.bib
csl: ../../_shared/template/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_amazonian_peru_independence_spatial.png"
hero_caption: "Departmental divisions and 1179 catalogued settlements across Amazonian Peru from 1821 to 2026."
hero_label: "fig:hero-amazonian-peru"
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

This monograph documents the post-independence spatial demography and settlement gazetteer of Amazonian Peru (Loreto, Ucayali, Madre de Dios, San Martín and Amazonas) within Project PRETA from 1821 to 2026, uniting 1179 coordinate-anchored settlements partitioned cleanly from Project QUIPU along departmental boundaries [@INEI2018Peru].

# Departmental Population Series

<figure class="crd-table-figure" id="tab:amz-peru-dept">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Department</th><th class="crd-th">Cells</th><th class="crd-th">Start</th><th class="crd-th">End</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Amazonas</strong></td><td class="crd-td">497</td><td class="crd-td">34,2k</td><td class="crd-td">467,7k</td></tr>
<tr><td class="crd-td"><strong>Loreto</strong></td><td class="crd-td">4473</td><td class="crd-td">61,1k</td><td class="crd-td">1,03M</td></tr>
<tr><td class="crd-td"><strong>Madre de Dios</strong></td><td class="crd-td">990</td><td class="crd-td">2,7k</td><td class="crd-td">208,7k</td></tr>
<tr><td class="crd-td"><strong>San Martín</strong></td><td class="crd-td">601</td><td class="crd-td">24,9k</td><td class="crd-td">967,9k</td></tr>
<tr><td class="crd-td"><strong>Ucayali</strong></td><td class="crd-td">1240</td><td class="crd-td">13,3k</td><td class="crd-td">623,9k</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Departmental population totals across Amazonian Peru (Project PRETA).</figcaption>
</figure>

# Gazetteer Continuity

All 1179 Amazonian Peru settlements in `amazonian_peru_independence_settlements.json` preserve exact coordinates, historical names, censuses and source citations transferred without loss from the Peruvian national compilation.
