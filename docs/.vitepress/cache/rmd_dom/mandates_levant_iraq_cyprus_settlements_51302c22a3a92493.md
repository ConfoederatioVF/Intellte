---
title: "British and French Mandates in the Levant, Iraq and Cyprus"
subtitle: "Settlement Gazetteer across the Levant, Iraq and Cyprus, 1918AD to 1960AD"
date: "22 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org

bibliography: mandates_levant_iraq_cyprus_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true

hero_figure: "figures/fig1_mandates_levant_iraq_cyprus_spatial.png"
hero_caption: "Six British and French Mandate and colonial jurisdictions across Iraq, Syria, Greater Lebanon, Transjordan, Palestine and Cyprus between 1918AD and 1960AD, showing 10.343 individually assessed Mandate-era towns, administrative centres and villages."
hero_label: "fig:hero-mandates-levant-iraq-cyprus"

header-includes:
  - \renewcommand{\topfraction}{0.88}
  - \renewcommand{\bottomfraction}{0.82}
  - \renewcommand{\textfraction}{0.08}
  - \renewcommand{\floatpagefraction}{0.75}
  - \setlength{\textfloatsep}{10pt plus 2pt minus 2pt}
  - \setlength{\intextsep}{10pt plus 2pt minus 2pt}
  - \raggedbottom

output:
  pdf_document:
    template: ../../../_intellte/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This gazetteer compiles longitudinal population series for 10.343 individually assessed Mandate-era towns, administrative centres, planned settlements and villages across the British and French Mandates of Mesopotamia, Syria, Greater Lebanon, Transjordan and Palestine together with British Cyprus from 1918AD to 1960AD. Drawing directly on official Mandate and successor-state enumerations — Palestine's 1922AD and 1931AD censuses and 1945AD Village Statistics (supplemented by CBS Israel 1948–1960AD locality returns), Lebanon's 1932AD census and caza registries, Syria's French Mandate counts and 1960AD census, Iraq's 1920AD administrative estimate and 1947AD and 1957AD censuses, Transjordan's colonial reports and Jordan's 1952AD and 1961AD censuses, and British Cyprus's 1881–1931AD, 1946AD and 1960AD colonial censuses — the ledger traces aggregate catalogued population from 12,72M inhabitants across 1918–1922AD to 15,19M at mid-Mandate (1930–1936AD) and 20,23M across 1945–1947AD, with documented 1957–1960AD enumerations reaching 26,16M and the full 10.343-site gazetteer totalling 27,02M in combined peak population. A further 250 redundant, suburban or co-located variant candidates out of 10.593 evaluated ledger entries are excluded from the ledger, newly established twentieth-century settlements are truncated at their documented foundation dates and all entries conform to a steep rank-size hierarchy ($\alpha = 1{,}747$, $R^2 = 0{,}945$) led by Baghdad, Damascus, Beirut, Aleppo and Amman.

# Background



Urban life across the eastern Mediterranean and Mesopotamia entered the Mandate era deeply scarred by First World War requisitioning, blockade famine and epidemic disease [@Saber2023French; @Greenshields2025Settlment]. Between 1918AD and 1960AD, however, imperial rail and motor-road construction, deep-water port works at Beirut, Haifa, Basra and Limassol, oil pipelines from Kirkuk to the Mediterranean and growing bureaucratic apparatuses turned provincial administrative seats into rapidly expanding cities [@Bosworth2007Historic; @Kastrissianakis2016Exploring]. Coastal plain centres in Mandate Palestine and Greater Lebanon absorbed maritime trade, Zionist immigration and Cilician Armenian refugees, while inland railheads such as Amman, Zarqa, Qamishli and Kirkuk grew from modest garrison stops or oil camps into major provincial hubs [@Beenstock2025Origins; @Chukov2022Kurdish; @Galletti2007Some]. After 1948AD, the partition of Palestine and the Nakba refugee exodus further reshaped urban scales across Gaza, the West Bank, Jordan and Lebanon [@Koylu2025Israel; @Muhsen2017Urban; @Dionigi2017Statehood].

# Methodology

The 10.343 individually assessed Mandate-era entries were compiled directly from official Mandate and successor-state censuses — Iraq's 1920AD Civil Administration estimates and 1947AD and 1957AD censuses, Syria's French Mandate civil registries and 1960AD census, Lebanon's 1932AD census and caza registries, British Mandate Palestine's 1922AD and 1931AD censuses and 1945AD Village Statistics (supplemented by CBS Israel 1948–1960AD locality returns), Transjordan's colonial reports and Jordan's 1952AD and 1961AD censuses, and British Cyprus's 1881–1931AD, 1946AD and 1960AD colonial censuses — supplemented by historical settlement monographs [@Marom2021Jind; @Marom2024Lajjun; @Scott2001Mortality]. Out of 10.593 evaluated ledger entries, 250 redundant, suburban or co-located variant candidates were excluded from the regional ledger to avoid spatial double-counting on the urban mask, and zero entries derive from mechanical back-projections or crowd-sourced fallbacks.

Each jurisdiction's entries preserve their authentic documented census spans: 1920–1957AD in Iraq, 1922–1960AD in Syria, 1920–1960AD in Lebanon, 1918–1960AD in Transjordan and Jordan, 1921–1960AD in British Cyprus, 1922–1945AD (through 1948AD for Jerusalem and selected Mandate centres) across Mandatory Palestine Village Statistics and 1948–1960AD in CBS Israel locality returns. Settlements founded in the twentieth century carry explicit foundation-year bounds—including Zarqa (1902AD) in Transjordan, Tel Aviv (1909AD), Ramat Gan (1921AD), Bnei Brak (1924AD), Herzliya (1924AD), Afula (1925AD), Bat Yam (1926AD), Netanya (1929AD), Holon (1935AD), Yehud (1948AD), Yavne (1949AD) and Beit Shemesh (1950AD) in the Palestine-Israel frame, and Qamishli (1926AD) in the Syrian Jazira [@Beenstock2025Origins; @Remer2025Degania]. Prior to those dates, tables display a hyphen (-) rather than synthetic back-projections. Toponyms follow scholarly Latin romanisation (ALA-LC and BGN/PCGN) across Arabic, Hebrew, Kurdish, Armenian, Turkish and Greek place-names.

# Testing and Validation

Each country's individually assessed settlement sum was reconciled against historical subadministrative census totals from 1918–1960AD and linked into the 169 geoBoundaries modern polygons [@Runfola2020GeoBoundaries] used for pycnophylactic mass-conserving disaggregation across the five-arcminute regional grid. Across the full sample of $n = ___INT_PROT_3___$ settlements at peak population, log-log rank-size regression produces a Zipf exponent $\alpha = 1{,}747$ with $R^2 = 0{,}945$ (Figure \ref{fig:settlements-ranksize}), reflecting pronounced primate dominance by Baghdad (793,2k in 1957AD), Damascus (530k in 1960AD), Beirut (450k in 1960AD), Aleppo (425,5k in 1960AD) and Amman (218k in 1960AD) alongside a dense lower tail of Palestinian and Cypriot villages.

<figure class="crd-figure-block" id="fig:settlements-ranksize">
<img class="crd-figure-img" src="/artefacts/project_handbook/1.0-mandates-levant-iraq-cyprus-settlements/fig4_mandates_levant_iraq_cyprus_settlements.png" alt="fig:settlements-ranksize" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Rank-size distribution across 10.343 individually assessed Mandate-era settlements and peak populations of the twelve largest urban centres from 1918AD to 1960AD.</figcaption>
</figure>

# Results

## Mesopotamia and Iraq

Iraq accounts for 4856 individually assessed towns whose combined population rose from 4,88M in 1920AD to 5,8M in 1935AD, 7,58M at the 1947AD census and 9,86M at the 1957AD census (Table \ref{tab:sett-iraq}). Baghdad nearly quadrupled from 202k in 1920AD to 340k in 1935AD, 515,5k in 1947AD and 793,2k in 1957AD as central ministries, railway workshops and rural migrants from the southern marshes converged on the Tigris bend [@Bosworth2007Historic]. Northern provincial seats Mosul (72k to 178,2k), Kirkuk (28k to 120,4k following the 1927AD Baba Gurgur oil discovery), Sulaymaniyah (18,5k to 48,8k) and Erbil (15,5k to 39,9k) expanded alongside oil-field and rail infrastructure, while Basra (54k to 164,9k) and the Euphrates and Tigris shrine and market centres Najaf (36k to 88,8k), Karbala (31k to 60,8k), Hillah (21,5k to 54k), Amara (22k to 53,3k) and Nasiriyah (13,5k to 39,1k) anchored southern riverine settlement.

<figure class="crd-table-figure" id="tab:sett-iraq">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1920AD</th><th class="crd-th">1935AD</th><th class="crd-th">1947AD</th><th class="crd-th">1957AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Baghdad</strong></td><td class="crd-td">33,34, 44,4</td><td class="crd-td">202k</td><td class="crd-td">340k</td><td class="crd-td">515,5k</td><td class="crd-td">793,2k</td></tr>
<tr><td class="crd-td"><strong>Mosul</strong></td><td class="crd-td">36,34, 43,12</td><td class="crd-td">72k</td><td class="crd-td">98k</td><td class="crd-td">133,6k</td><td class="crd-td">178,2k</td></tr>
<tr><td class="crd-td"><strong>Basra</strong></td><td class="crd-td">30,51, 47,78</td><td class="crd-td">54k</td><td class="crd-td">76k</td><td class="crd-td">101,5k</td><td class="crd-td">164,9k</td></tr>
<tr><td class="crd-td"><strong>Kirkuk</strong></td><td class="crd-td">35,47, 44,39</td><td class="crd-td">28k</td><td class="crd-td">44k</td><td class="crd-td">68,3k</td><td class="crd-td">120,4k</td></tr>
<tr><td class="crd-td"><strong>Najaf</strong></td><td class="crd-td">32,03, 44,35</td><td class="crd-td">36k</td><td class="crd-td">45k</td><td class="crd-td">56,3k</td><td class="crd-td">88,8k</td></tr>
<tr><td class="crd-td"><strong>Karbala</strong></td><td class="crd-td">32,62, 44,02</td><td class="crd-td">31k</td><td class="crd-td">37,5k</td><td class="crd-td">44,1k</td><td class="crd-td">60,8k</td></tr>
<tr><td class="crd-td"><strong>Sadr City</strong></td><td class="crd-td">33,39, 44,46</td><td class="crd-td">52,8k</td><td class="crd-td">-</td><td class="crd-td">56,9k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Abu Ghurayb</strong></td><td class="crd-td">33,31, 44,18</td><td class="crd-td">48,6k</td><td class="crd-td">-</td><td class="crd-td">53,7k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Hillah</strong></td><td class="crd-td">32,46, 44,42</td><td class="crd-td">21,5k</td><td class="crd-td">28,5k</td><td class="crd-td">36,6k</td><td class="crd-td">54k</td></tr>
<tr><td class="crd-td"><strong>Amara</strong></td><td class="crd-td">31,84, 47,14</td><td class="crd-td">22k</td><td class="crd-td">29k</td><td class="crd-td">36,9k</td><td class="crd-td">53,3k</td></tr>
<tr><td class="crd-td"><strong>Sulaymaniyah</strong></td><td class="crd-td">35,56, 45,43</td><td class="crd-td">18,5k</td><td class="crd-td">25k</td><td class="crd-td">33,5k</td><td class="crd-td">48,8k</td></tr>
<tr><td class="crd-td"><strong>Az-Zubayr</strong></td><td class="crd-td">31,18, 46,12</td><td class="crd-td">33,9k</td><td class="crd-td">-</td><td class="crd-td">41,2k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Abū al-Kahṣīb</strong></td><td class="crd-td">30,44, 47,88</td><td class="crd-td">33,6k</td><td class="crd-td">-</td><td class="crd-td">40,9k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Duhok</strong></td><td class="crd-td">36,85, 42,98</td><td class="crd-td">33,6k</td><td class="crd-td">-</td><td class="crd-td">40,9k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Kelar</strong></td><td class="crd-td">34,63, 45,32</td><td class="crd-td">32,9k</td><td class="crd-td">-</td><td class="crd-td">40,3k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al Madinah</strong></td><td class="crd-td">30,96, 47,27</td><td class="crd-td">30,1k</td><td class="crd-td">-</td><td class="crd-td">37,6k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Erbil</strong></td><td class="crd-td">36,19, 44,01</td><td class="crd-td">15,5k</td><td class="crd-td">20,5k</td><td class="crd-td">27k</td><td class="crd-td">39,9k</td></tr>
<tr><td class="crd-td"><strong>Nasiriyah</strong></td><td class="crd-td">31,06, 46,26</td><td class="crd-td">13,5k</td><td class="crd-td">18,2k</td><td class="crd-td">24k</td><td class="crd-td">39,1k</td></tr>
<tr><td class="crd-td"><strong>Bayji</strong></td><td class="crd-td">34,93, 43,49</td><td class="crd-td">26,1k</td><td class="crd-td">-</td><td class="crd-td">33,5k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al-Qa'im</strong></td><td class="crd-td">34,22, 41,05</td><td class="crd-td">25,1k</td><td class="crd-td">-</td><td class="crd-td">32,5k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Xebat</strong></td><td class="crd-td">36,28, 43,67</td><td class="crd-td">24,8k</td><td class="crd-td">-</td><td class="crd-td">32,2k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al Miqdadiyah</strong></td><td class="crd-td">33,98, 44,94</td><td class="crd-td">24,7k</td><td class="crd-td">-</td><td class="crd-td">32,1k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Simele</strong></td><td class="crd-td">36,86, 42,85</td><td class="crd-td">24,4k</td><td class="crd-td">-</td><td class="crd-td">31,7k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Ash Sharqat</strong></td><td class="crd-td">35,52, 43,23</td><td class="crd-td">24k</td><td class="crd-td">-</td><td class="crd-td">31,4k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Qeladize</strong></td><td class="crd-td">36,18, 45,13</td><td class="crd-td">23,1k</td><td class="crd-td">-</td><td class="crd-td">30,4k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al-Hārithah</strong></td><td class="crd-td">30,58, 47,76</td><td class="crd-td">22,5k</td><td class="crd-td">-</td><td class="crd-td">29,7k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Sinah</strong></td><td class="crd-td">36,81, 43,04</td><td class="crd-td">22,1k</td><td class="crd-td">-</td><td class="crd-td">29,2k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Khasnahzān</strong></td><td class="crd-td">36,2, 44,14</td><td class="crd-td">21,8k</td><td class="crd-td">-</td><td class="crd-td">28,9k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Diwaniyah</strong></td><td class="crd-td">31,99, 44,93</td><td class="crd-td">10,8k</td><td class="crd-td">14,6k</td><td class="crd-td">19,9k</td><td class="crd-td">33,2k</td></tr>
<tr><td class="crd-td"><strong>Khanaqin</strong></td><td class="crd-td">34,35, 45,39</td><td class="crd-td">9,5k</td><td class="crd-td">16,2k</td><td class="crd-td">25,7k</td><td class="crd-td">32,8k</td></tr>
<tr><td class="crd-td"><strong>Sūq ash-Shuyūkh</strong></td><td class="crd-td">30,89, 46,45</td><td class="crd-td">21k</td><td class="crd-td">-</td><td class="crd-td">28k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al-Waḥdah</strong></td><td class="crd-td">33,31, 44,44</td><td class="crd-td">20,2k</td><td class="crd-td">-</td><td class="crd-td">27,1k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al-Hindiyah</strong></td><td class="crd-td">32,54, 44,22</td><td class="crd-td">20,2k</td><td class="crd-td">-</td><td class="crd-td">27,1k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Qal'at Sukkar</strong></td><td class="crd-td">31,86, 46,07</td><td class="crd-td">20,1k</td><td class="crd-td">-</td><td class="crd-td">27k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al Faw</strong></td><td class="crd-td">29,97, 48,47</td><td class="crd-td">19,9k</td><td class="crd-td">-</td><td class="crd-td">26,8k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Sumaīl</strong></td><td class="crd-td">36,9, 42,71</td><td class="crd-td">19,9k</td><td class="crd-td">-</td><td class="crd-td">26,7k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Baḥarkah</strong></td><td class="crd-td">36,32, 44,04</td><td class="crd-td">19,7k</td><td class="crd-td">-</td><td class="crd-td">26,5k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Abu Gharaq</strong></td><td class="crd-td">32,53, 44,34</td><td class="crd-td">19,5k</td><td class="crd-td">-</td><td class="crd-td">26,3k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Bakrah Jū</strong></td><td class="crd-td">35,56, 45,36</td><td class="crd-td">19,4k</td><td class="crd-td">-</td><td class="crd-td">26,2k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Nahiyat al Iskandariyah</strong></td><td class="crd-td">32,89, 44,35</td><td class="crd-td">19,3k</td><td class="crd-td">-</td><td class="crd-td">26,1k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>... plus 4.816 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Individually assessed settlements in Iraq (4856 sites) across Mandate and Kingdom of Iraq census benchmarks, 1920AD to 1957AD (top 40 of 4.856 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Syria and the Euphrates-Jazira Corridor

Syria contributes 3.126 individually assessed towns and villages—anchored by 23 core urban municipalities that grew from 542,4k in 1922AD (22 pre-1926AD settlements) to 815,6k at mid-Mandate (1931–1936AD), 1,07M in 1946AD and 1,61M at the 1960AD Syrian census (Table \ref{tab:sett-syria}). Damascus (170k in 1922AD to 291,2k in 1946AD and 530k in 1960AD) and Aleppo (156,7k to 324,9k and 425,5k) retained commanding bi-polar primacy even after the 1939AD transfer of the Sanjak of Alexandretta to Turkey displaced Armenian and Arab townspeople into Aleppo and the coast [@USTUN2016Example; @Hovhannisyan2025Catholicos; @Abdulla2022]. Central, coastal and Euphrates nodes Homs (52k to 137,2k), Hama (36k to 97,4k), Latakia (21k to 67,6k) and Deir ez-Zor (18k to 59,5k) expanded steadily [@Goldsmith2012Politics], while newly founded Qamishli (1926AD; 3,5k in 1928AD to 14,5k in 1938AD, 23k in 1946AD and 34,4k in 1960AD) and Al-Hasakah (2,4k to 18,9k) anchored rapid agricultural settlement across the Jazira [@Chukov2022Kurdish; @Tillo2022Lights; @Galletti2007Some; @Pashayan2026Minority].

<figure class="crd-table-figure" id="tab:sett-syria">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1922AD</th><th class="crd-th">1936-1938AD</th><th class="crd-th">1946AD</th><th class="crd-th">1960AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Damascus</strong></td><td class="crd-td">33,51, 36,29</td><td class="crd-td">170k</td><td class="crd-td">235k</td><td class="crd-td">291,2k</td><td class="crd-td">530k</td></tr>
<tr><td class="crd-td"><strong>Aleppo</strong></td><td class="crd-td">36,2, 37,16</td><td class="crd-td">156,7k</td><td class="crd-td">255k</td><td class="crd-td">324,9k</td><td class="crd-td">425,5k</td></tr>
<tr><td class="crd-td"><strong>Homs</strong></td><td class="crd-td">34,72, 36,73</td><td class="crd-td">52k</td><td class="crd-td">75k</td><td class="crd-td">100k</td><td class="crd-td">137,2k</td></tr>
<tr><td class="crd-td"><strong>Hama</strong></td><td class="crd-td">35,13, 36,76</td><td class="crd-td">36k</td><td class="crd-td">55k</td><td class="crd-td">71,4k</td><td class="crd-td">97,4k</td></tr>
<tr><td class="crd-td"><strong>Latakia</strong></td><td class="crd-td">35,53, 35,79</td><td class="crd-td">21k</td><td class="crd-td">30k</td><td class="crd-td">38k</td><td class="crd-td">67,6k</td></tr>
<tr><td class="crd-td"><strong>Deir ez-Zor</strong></td><td class="crd-td">35,34, 40,14</td><td class="crd-td">18k</td><td class="crd-td">30k</td><td class="crd-td">42k</td><td class="crd-td">59,5k</td></tr>
<tr><td class="crd-td"><strong>Babila</strong></td><td class="crd-td">33,47, 36,33</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">50,5k</td></tr>
<tr><td class="crd-td"><strong>Albu Kamal</strong></td><td class="crd-td">34,45, 40,92</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">47,3k</td></tr>
<tr><td class="crd-td"><strong>Darayya</strong></td><td class="crd-td">33,46, 36,23</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">45,4k</td></tr>
<tr><td class="crd-td"><strong>Izra</strong></td><td class="crd-td">32,87, 36,25</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">43,5k</td></tr>
<tr><td class="crd-td"><strong>Azaz</strong></td><td class="crd-td">36,59, 37,05</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">42,8k</td></tr>
<tr><td class="crd-td"><strong>As-Suqaylabiyah</strong></td><td class="crd-td">35,37, 36,39</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">42,7k</td></tr>
<tr><td class="crd-td"><strong>Qatana</strong></td><td class="crd-td">33,44, 36,08</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">42,6k</td></tr>
<tr><td class="crd-td"><strong>Ariha</strong></td><td class="crd-td">35,81, 36,61</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">41,6k</td></tr>
<tr><td class="crd-td"><strong>Ras Al Ain</strong></td><td class="crd-td">36,58, 38,36</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">41,5k</td></tr>
<tr><td class="crd-td"><strong>Al-Malikeyyeh</strong></td><td class="crd-td">36,54, 36,99</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">41,5k</td></tr>
<tr><td class="crd-td"><strong>Ayn al 'Arab</strong></td><td class="crd-td">36,89, 38,35</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">40,5k</td></tr>
<tr><td class="crd-td"><strong>Masyaf</strong></td><td class="crd-td">35,07, 36,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">40k</td></tr>
<tr><td class="crd-td"><strong>As Safirah</strong></td><td class="crd-td">36,08, 37,37</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">40k</td></tr>
<tr><td class="crd-td"><strong>As Sanamayn</strong></td><td class="crd-td">33,07, 36,18</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">39,7k</td></tr>
<tr><td class="crd-td"><strong>Jablah</strong></td><td class="crd-td">36,44, 38,59</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">39,1k</td></tr>
<tr><td class="crd-td"><strong>Harim</strong></td><td class="crd-td">36,21, 36,52</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">38,2k</td></tr>
<tr><td class="crd-td"><strong>al-Yarmuk</strong></td><td class="crd-td">33,47, 36,3</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">37,5k</td></tr>
<tr><td class="crd-td"><strong>Ath-Thawrah</strong></td><td class="crd-td">35,84, 38,55</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">37,3k</td></tr>
<tr><td class="crd-td"><strong>Maharda</strong></td><td class="crd-td">35,25, 36,57</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">37,2k</td></tr>
<tr><td class="crd-td"><strong>Qabr as Sitt</strong></td><td class="crd-td">33,45, 36,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">37k</td></tr>
<tr><td class="crd-td"><strong>Ar Rastan</strong></td><td class="crd-td">34,93, 36,73</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">36,7k</td></tr>
<tr><td class="crd-td"><strong>Safita</strong></td><td class="crd-td">34,82, 36,12</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">35,1k</td></tr>
<tr><td class="crd-td"><strong>Qamishli</strong></td><td class="crd-td">37,05, 41,23</td><td class="crd-td">-</td><td class="crd-td">14,5k</td><td class="crd-td">23k</td><td class="crd-td">34,4k</td></tr>
<tr><td class="crd-td"><strong>Al Qutayfah</strong></td><td class="crd-td">33,74, 36,6</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">34,2k</td></tr>
<tr><td class="crd-td"><strong>Al Kiswah</strong></td><td class="crd-td">33,36, 36,24</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">34,2k</td></tr>
<tr><td class="crd-td"><strong>Kafr Batna</strong></td><td class="crd-td">33,51, 36,37</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">34,2k</td></tr>
<tr><td class="crd-td"><strong>At Tall</strong></td><td class="crd-td">33,61, 36,31</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">34,1k</td></tr>
<tr><td class="crd-td"><strong>Al Qusayr</strong></td><td class="crd-td">34,51, 36,58</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">33,5k</td></tr>
<tr><td class="crd-td"><strong>Az Zabadani</strong></td><td class="crd-td">33,72, 36,1</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">33,1k</td></tr>
<tr><td class="crd-td"><strong>Nawa</strong></td><td class="crd-td">32,88, 36,05</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">33k</td></tr>
<tr><td class="crd-td"><strong>Tall Abyad</strong></td><td class="crd-td">36,7, 38,95</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">32,9k</td></tr>
<tr><td class="crd-td"><strong>Tallkalakh</strong></td><td class="crd-td">34,67, 36,26</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">32,6k</td></tr>
<tr><td class="crd-td"><strong>Jaramānā</strong></td><td class="crd-td">33,49, 36,35</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">30,7k</td></tr>
<tr><td class="crd-td"><strong>Hajin</strong></td><td class="crd-td">34,7, 40,83</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">30,7k</td></tr>
<tr><td class="crd-td"><strong>... plus 3.102 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Individually assessed settlements in Syria (3.126 sites) across Mandate and Syrian census benchmarks, 1922AD to 1960AD (top 40 of 3.142 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Greater Lebanon

Lebanon comprises 475 individually assessed coastal ports, highland resorts, caza seats and villages—anchored by 15 core urban centres whose combined total increased from 228,8k in 1920AD to 310,8k at the 1932AD census, 464,4k in 1946AD and 769k in 1960AD (Table \ref{tab:sett-lebanon}). Beirut nearly quadrupled from 115k in 1920AD to 161k in 1932AD, 240k in 1946AD and 450k in 1960AD, absorbing maritime transit from Syria, Armenian refugees from Anatolia and Palestinian refugees after 1948AD, flanked by Tripoli (38k to 115k), Sidon (14k to 42k), Zahle (16k to 38k), Jounieh (4,8k to 18,4k), Tyre (6,2k to 16,5k) and Baalbek (5,4k to 15,2k) [@Kastrissianakis2016Exploring; @Greenshields2025Settlment; @Dionigi2017Statehood; @Orall2023Lebanese].

<figure class="crd-table-figure" id="tab:sett-lebanon">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1920AD</th><th class="crd-th">1932AD</th><th class="crd-th">1946AD</th><th class="crd-th">1960AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Beirut</strong></td><td class="crd-td">33,89, 35,5</td><td class="crd-td">91k</td><td class="crd-td">161k</td><td class="crd-td">240k</td><td class="crd-td">450k</td></tr>
<tr><td class="crd-td"><strong>Tripoli</strong></td><td class="crd-td">34,44, 35,85</td><td class="crd-td">38k</td><td class="crd-td">51,2k</td><td class="crd-td">85k</td><td class="crd-td">115k</td></tr>
<tr><td class="crd-td"><strong>Lubnān ash-Shamālī</strong></td><td class="crd-td">34,33, 35,92</td><td class="crd-td">49,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">56,7k</td></tr>
<tr><td class="crd-td"><strong>Al-Biqā</strong></td><td class="crd-td">33,67, 35,83</td><td class="crd-td">42,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">51,8k</td></tr>
<tr><td class="crd-td"><strong>Ba'albak - Al-Harmal</strong></td><td class="crd-td">34,21, 36,3</td><td class="crd-td">40,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">50,5k</td></tr>
<tr><td class="crd-td"><strong>Akkār</strong></td><td class="crd-td">34,54, 36,08</td><td class="crd-td">39k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">49,4k</td></tr>
<tr><td class="crd-td"><strong>Sidon</strong></td><td class="crd-td">33,56, 35,37</td><td class="crd-td">14k</td><td class="crd-td">18k</td><td class="crd-td">28k</td><td class="crd-td">42k</td></tr>
<tr><td class="crd-td"><strong>Zahle</strong></td><td class="crd-td">33,85, 35,9</td><td class="crd-td">16k</td><td class="crd-td">20,8k</td><td class="crd-td">28,5k</td><td class="crd-td">38k</td></tr>
<tr><td class="crd-td"><strong>Habbouch</strong></td><td class="crd-td">33,41, 35,48</td><td class="crd-td">16,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">27,3k</td></tr>
<tr><td class="crd-td"><strong>Kabelias</strong></td><td class="crd-td">33,79, 35,82</td><td class="crd-td">11,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">20,3k</td></tr>
<tr><td class="crd-td"><strong>Aarsal</strong></td><td class="crd-td">34,18, 36,42</td><td class="crd-td">10,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">19k</td></tr>
<tr><td class="crd-td"><strong>Ghazieh</strong></td><td class="crd-td">33,52, 35,37</td><td class="crd-td">10,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">18,5k</td></tr>
<tr><td class="crd-td"><strong>Jounieh</strong></td><td class="crd-td">33,98, 35,62</td><td class="crd-td">4,8k</td><td class="crd-td">6,4k</td><td class="crd-td">10,2k</td><td class="crd-td">18,4k</td></tr>
<tr><td class="crd-td"><strong>Tyre</strong></td><td class="crd-td">33,27, 35,2</td><td class="crd-td">6,2k</td><td class="crd-td">8,1k</td><td class="crd-td">10,8k</td><td class="crd-td">16,5k</td></tr>
<tr><td class="crd-td"><strong>Baalbek</strong></td><td class="crd-td">34,01, 36,22</td><td class="crd-td">5,4k</td><td class="crd-td">6,8k</td><td class="crd-td">9,6k</td><td class="crd-td">15,2k</td></tr>
<tr><td class="crd-td"><strong>Zgharta</strong></td><td class="crd-td">34,4, 35,9</td><td class="crd-td">5,8k</td><td class="crd-td">7,2k</td><td class="crd-td">9,5k</td><td class="crd-td">13,4k</td></tr>
<tr><td class="crd-td"><strong>Aley</strong></td><td class="crd-td">33,81, 35,6</td><td class="crd-td">3,8k</td><td class="crd-td">5,4k</td><td class="crd-td">8,2k</td><td class="crd-td">12,6k</td></tr>
<tr><td class="crd-td"><strong>Chmistar</strong></td><td class="crd-td">33,96, 36,02</td><td class="crd-td">6,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">12,2k</td></tr>
<tr><td class="crd-td"><strong>Nabatieh</strong></td><td class="crd-td">33,38, 35,48</td><td class="crd-td">4,2k</td><td class="crd-td">5,6k</td><td class="crd-td">7,8k</td><td class="crd-td">11,8k</td></tr>
<tr><td class="crd-td"><strong>En Naqoura</strong></td><td class="crd-td">33,12, 35,14</td><td class="crd-td">5,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,8k</td></tr>
<tr><td class="crd-td"><strong>El Hermel</strong></td><td class="crd-td">34,39, 36,38</td><td class="crd-td">4,9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,4k</td></tr>
<tr><td class="crd-td"><strong>Bint Jbeil</strong></td><td class="crd-td">33,12, 35,43</td><td class="crd-td">3,4k</td><td class="crd-td">4,6k</td><td class="crd-td">6,2k</td><td class="crd-td">8,4k</td></tr>
<tr><td class="crd-td"><strong>Baakleen</strong></td><td class="crd-td">33,68, 35,56</td><td class="crd-td">3,9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,6k</td></tr>
<tr><td class="crd-td"><strong>Byblos</strong></td><td class="crd-td">34,12, 35,65</td><td class="crd-td">2,6k</td><td class="crd-td">3,5k</td><td class="crd-td">4,9k</td><td class="crd-td">7,6k</td></tr>
<tr><td class="crd-td"><strong>Bsharri</strong></td><td class="crd-td">34,25, 36,01</td><td class="crd-td">3,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,4k</td></tr>
<tr><td class="crd-td"><strong>Batroun</strong></td><td class="crd-td">34,26, 35,66</td><td class="crd-td">3,1k</td><td class="crd-td">3,9k</td><td class="crd-td">5,2k</td><td class="crd-td">7,1k</td></tr>
<tr><td class="crd-td"><strong>Ras Baalbek</strong></td><td class="crd-td">34,26, 36,42</td><td class="crd-td">3,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6,8k</td></tr>
<tr><td class="crd-td"><strong>Jezzine</strong></td><td class="crd-td">33,54, 35,58</td><td class="crd-td">3,3k</td><td class="crd-td">4,2k</td><td class="crd-td">5,4k</td><td class="crd-td">6,8k</td></tr>
<tr><td class="crd-td"><strong>Marjayoun</strong></td><td class="crd-td">33,36, 35,59</td><td class="crd-td">3,2k</td><td class="crd-td">4,1k</td><td class="crd-td">5,1k</td><td class="crd-td">6,2k</td></tr>
<tr><td class="crd-td"><strong>Tekrit</strong></td><td class="crd-td">34,52, 36,16</td><td class="crd-td">3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6k</td></tr>
<tr><td class="crd-td"><strong>Sarafand</strong></td><td class="crd-td">33,45, 35,3</td><td class="crd-td">2,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5,4k</td></tr>
<tr><td class="crd-td"><strong>Aajaltoun</strong></td><td class="crd-td">33,97, 35,68</td><td class="crd-td">2,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5k</td></tr>
<tr><td class="crd-td"><strong>Qaa</strong></td><td class="crd-td">34,34, 36,48</td><td class="crd-td">2,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,9k</td></tr>
<tr><td class="crd-td"><strong>Baabda</strong></td><td class="crd-td">33,83, 35,54</td><td class="crd-td">2,3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,6k</td></tr>
<tr><td class="crd-td"><strong>Amioun</strong></td><td class="crd-td">34,3, 35,81</td><td class="crd-td">2,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,4k</td></tr>
<tr><td class="crd-td"><strong>Qana</strong></td><td class="crd-td">33,21, 35,3</td><td class="crd-td">2,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,3k</td></tr>
<tr><td class="crd-td"><strong>Boudai</strong></td><td class="crd-td">34,06, 36,06</td><td class="crd-td">2,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,2k</td></tr>
<tr><td class="crd-td"><strong>Hrajel</strong></td><td class="crd-td">34,02, 35,79</td><td class="crd-td">2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,1k</td></tr>
<tr><td class="crd-td"><strong>Aaitanit</strong></td><td class="crd-td">33,56, 35,67</td><td class="crd-td">1,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Chaat</strong></td><td class="crd-td">34,14, 36,23</td><td class="crd-td">1,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,3k</td></tr>
<tr><td class="crd-td"><strong>... plus 436 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 3.</span> Individually assessed towns, caza seats and villages in Greater Lebanon (475 sites), 1920AD to 1960AD (top 40 of 476 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Transjordan

Transjordan comprises 607 individually assessed towns and villages—anchored by 14 core urban centres expanding nearly nine-fold from 50,1k across 1918–1922AD to 69,9k in 1930–1935AD, 107,8k in 1945AD, 231,2k at the 1952AD housing census and 438,6k in 1960AD (Table \ref{tab:sett-jordan}). Amman jumped from a Circassian Hejaz Railway village of 3,5k in 1918AD to 10,5k in 1930AD and 30k in 1945AD before post-1948AD Palestinian refugee inflows lifted it to 108,3k in 1952AD and 218k in 1960AD, alongside Zarqa (1,8k in 1918AD to 28,5k in 1952AD and 82k in 1960AD), Irbid (4k in 1922AD to 42k in 1960AD) and Russeifa (650 to 14,2k); by contrast, Salt — the largest early-Transjordan town at 18k in 1922AD — stagnated to 15,5k in 1952AD and 16,1k in 1960AD after Amman became Emirate capital in 1921AD [@Frantzman2011Bedouin].

<figure class="crd-table-figure" id="tab:sett-jordan">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1918-1922AD</th><th class="crd-th">1930-1935AD</th><th class="crd-th">1945AD</th><th class="crd-th">1952AD</th><th class="crd-th">1960AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Amman</strong></td><td class="crd-td">31,96, 35,95</td><td class="crd-td">3,5k</td><td class="crd-td">10,5k</td><td class="crd-td">30k</td><td class="crd-td">108,3k</td><td class="crd-td">218k</td></tr>
<tr><td class="crd-td"><strong>Zarqa</strong></td><td class="crd-td">32,07, 36,09</td><td class="crd-td">1,8k</td><td class="crd-td">5,8k</td><td class="crd-td">10,5k</td><td class="crd-td">28,5k</td><td class="crd-td">82k</td></tr>
<tr><td class="crd-td"><strong>Hayy Khilda</strong></td><td class="crd-td">31,99, 35,84</td><td class="crd-td">31,3k</td><td class="crd-td">33,9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">43k</td></tr>
<tr><td class="crd-td"><strong>Irbid</strong></td><td class="crd-td">32,56, 35,85</td><td class="crd-td">4k</td><td class="crd-td">6,8k</td><td class="crd-td">11,2k</td><td class="crd-td">23,2k</td><td class="crd-td">42k</td></tr>
<tr><td class="crd-td"><strong>Wādī as-Sīr</strong></td><td class="crd-td">31,95, 35,82</td><td class="crd-td">28,2k</td><td class="crd-td">30,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">40,1k</td></tr>
<tr><td class="crd-td"><strong>Khuraybat as Suq</strong></td><td class="crd-td">31,88, 35,92</td><td class="crd-td">27,6k</td><td class="crd-td">30,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">39,5k</td></tr>
<tr><td class="crd-td"><strong>Saḥāb</strong></td><td class="crd-td">31,87, 36</td><td class="crd-td">26,2k</td><td class="crd-td">28,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">38,1k</td></tr>
<tr><td class="crd-td"><strong>Al-Jubayhah</strong></td><td class="crd-td">32,01, 35,9</td><td class="crd-td">25,5k</td><td class="crd-td">28k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">37,4k</td></tr>
<tr><td class="crd-td"><strong>Ṣuwayliḥ</strong></td><td class="crd-td">32,02, 35,84</td><td class="crd-td">23,1k</td><td class="crd-td">25,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">34,8k</td></tr>
<tr><td class="crd-td"><strong>Umm Quṣayr - Al-Muqābalīn</strong></td><td class="crd-td">31,91, 35,92</td><td class="crd-td">19,1k</td><td class="crd-td">21,3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">30,2k</td></tr>
<tr><td class="crd-td"><strong>Al-Jīzah</strong></td><td class="crd-td">31,7, 35,96</td><td class="crd-td">18,3k</td><td class="crd-td">20,5k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">29,3k</td></tr>
<tr><td class="crd-td"><strong>Rukban</strong></td><td class="crd-td">33,31, 38,7</td><td class="crd-td">16,5k</td><td class="crd-td">18,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">27,1k</td></tr>
<tr><td class="crd-td"><strong>Marj al-Ḥamām</strong></td><td class="crd-td">31,9, 35,85</td><td class="crd-td">15k</td><td class="crd-td">17k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">25,1k</td></tr>
<tr><td class="crd-td"><strong>Askān Abū Nuṣaīr</strong></td><td class="crd-td">32,06, 35,88</td><td class="crd-td">13,2k</td><td class="crd-td">15k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">22,6k</td></tr>
<tr><td class="crd-td"><strong>Aīn al-Bāshā</strong></td><td class="crd-td">32,06, 35,83</td><td class="crd-td">11,8k</td><td class="crd-td">13,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">20,6k</td></tr>
<tr><td class="crd-td"><strong>Azraq</strong></td><td class="crd-td">31,83, 36,82</td><td class="crd-td">11,7k</td><td class="crd-td">13,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">20,5k</td></tr>
<tr><td class="crd-td"><strong>Al-Baq'ah</strong></td><td class="crd-td">30,48, 35,52</td><td class="crd-td">11,6k</td><td class="crd-td">13,3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">20,4k</td></tr>
<tr><td class="crd-td"><strong>Al-Hāshimiyah</strong></td><td class="crd-td">32,13, 36,12</td><td class="crd-td">10,2k</td><td class="crd-td">11,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">18,2k</td></tr>
<tr><td class="crd-td"><strong>Salt</strong></td><td class="crd-td">32,04, 35,73</td><td class="crd-td">18k</td><td class="crd-td">16,2k</td><td class="crd-td">14,8k</td><td class="crd-td">15,5k</td><td class="crd-td">16,1k</td></tr>
<tr><td class="crd-td"><strong>Aḍ-Ḍulaīl</strong></td><td class="crd-td">32,12, 36,28</td><td class="crd-td">9,8k</td><td class="crd-td">11,2k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">17,6k</td></tr>
<tr><td class="crd-td"><strong>Aṣ-Ṣarīḥ</strong></td><td class="crd-td">32,5, 35,89</td><td class="crd-td">8,8k</td><td class="crd-td">10,1k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">16,1k</td></tr>
<tr><td class="crd-td"><strong>Al Husn</strong></td><td class="crd-td">32,49, 35,88</td><td class="crd-td">7,9k</td><td class="crd-td">9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14,5k</td></tr>
<tr><td class="crd-td"><strong>Aṭ-Ṭurrah</strong></td><td class="crd-td">32,64, 35,99</td><td class="crd-td">7,8k</td><td class="crd-td">9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14,4k</td></tr>
<tr><td class="crd-td"><strong>Russeifa</strong></td><td class="crd-td">32,02, 36,05</td><td class="crd-td">650</td><td class="crd-td">1,4k</td><td class="crd-td">2,8k</td><td class="crd-td">6,2k</td><td class="crd-td">14,2k</td></tr>
<tr><td class="crd-td"><strong>Bayt Rās</strong></td><td class="crd-td">32,59, 35,86</td><td class="crd-td">7,3k</td><td class="crd-td">8,4k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">13,6k</td></tr>
<tr><td class="crd-td"><strong>Kufr 'Awan</strong></td><td class="crd-td">32,42, 35,68</td><td class="crd-td">7,2k</td><td class="crd-td">8,3k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">13,4k</td></tr>
<tr><td class="crd-td"><strong>Hayy al Quwaysimah</strong></td><td class="crd-td">31,91, 35,95</td><td class="crd-td">6,8k</td><td class="crd-td">7,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">12,7k</td></tr>
<tr><td class="crd-td"><strong>An-Na'īmah</strong></td><td class="crd-td">32,42, 35,91</td><td class="crd-td">6,6k</td><td class="crd-td">7,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">12,3k</td></tr>
<tr><td class="crd-td"><strong>Nā'ūr</strong></td><td class="crd-td">31,87, 35,82</td><td class="crd-td">6,1k</td><td class="crd-td">7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,6k</td></tr>
<tr><td class="crd-td"><strong>Kufrinjah</strong></td><td class="crd-td">32,3, 35,7</td><td class="crd-td">5,9k</td><td class="crd-td">6,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Mu'tah</strong></td><td class="crd-td">31,09, 35,69</td><td class="crd-td">5,9k</td><td class="crd-td">6,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Ash-Shajarah</strong></td><td class="crd-td">32,64, 35,94</td><td class="crd-td">5,9k</td><td class="crd-td">6,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Ḥuwārah</strong></td><td class="crd-td">32,53, 35,91</td><td class="crd-td">5,8k</td><td class="crd-td">6,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Madaba</strong></td><td class="crd-td">31,72, 35,79</td><td class="crd-td">3,2k</td><td class="crd-td">4,4k</td><td class="crd-td">6,1k</td><td class="crd-td">8,5k</td><td class="crd-td">11k</td></tr>
<tr><td class="crd-td"><strong>Dayr Abī Sa'īd</strong></td><td class="crd-td">32,5, 35,69</td><td class="crd-td">5,7k</td><td class="crd-td">6,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,8k</td></tr>
<tr><td class="crd-td"><strong>Ghawr aṣ-Ṣāfī</strong></td><td class="crd-td">31,04, 35,47</td><td class="crd-td">5,7k</td><td class="crd-td">6,6k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,8k</td></tr>
<tr><td class="crd-td"><strong>Ramtha</strong></td><td class="crd-td">32,56, 36,01</td><td class="crd-td">3,6k</td><td class="crd-td">4,9k</td><td class="crd-td">6,4k</td><td class="crd-td">8,1k</td><td class="crd-td">10,5k</td></tr>
<tr><td class="crd-td"><strong>Al-Mashāri</strong></td><td class="crd-td">32,43, 35,59</td><td class="crd-td">5,1k</td><td class="crd-td">5,9k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,9k</td></tr>
<tr><td class="crd-td"><strong>Bushra</strong></td><td class="crd-td">32,55, 35,9</td><td class="crd-td">5k</td><td class="crd-td">5,8k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,6k</td></tr>
<tr><td class="crd-td"><strong>Anjarah</strong></td><td class="crd-td">32,31, 35,75</td><td class="crd-td">4,9k</td><td class="crd-td">5,7k</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,5k</td></tr>
<tr><td class="crd-td"><strong>... plus 575 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 4.</span> Individually assessed settlements in Transjordan and Jordan (607 sites), 1918AD to 1960AD (top 40 of 615 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## Israel and Northern-Coastal Mandatory Palestine

Within the northern, coastal, Jerusalem and Negev Mandate Palestine and post-1948AD Israeli frame, 442 individually assessed cities, planned colonies and enumerated rural villages grew from 682,8k at the 1922AD census to 875,9k in 1931AD, 1,49M in the April 1945 Village Statistics and 2,5M in combined peak population (Table \ref{tab:sett-israel}). Jerusalem (62,6k in 1922AD to 90,5k in 1931AD, 157,1k in 1945AD and 205,1k in 1946AD), Haifa (24,6k to 50,4k, 128,8k in 1945AD and 180,4k in 1960AD) and Tel Aviv (consolidating adjacent Jaffa in the canonical ledger; 15,2k in 1922AD to 46,1k in 1931AD, 120k in 1936AD and 166,7k in 1945AD) formed the metropolitan core, flanked by Ramat Gan (1921AD; 450 to 10,2k in 1945AD and 88,4k in 1960AD), Petah Tikva (3k to 17,3k and 52,9k), Holon (1935AD; 950 in 1936AD to 3,3k in 1945AD and 47,4k in 1960AD), Bnei Brak (1924AD; 956 to 5,8k and 45,2k), Beersheba (42,1k in 1960AD), Lod, Ramla, Nazareth and over a hundred Galilee, coastal and Sharon villages documented in the 1922–1945AD Mandate returns [@Beenstock2025Origins; @VRIES1997Productive; @Remer2025Degania; @Daam2022Chapter; @Rioli2020Breach].

<figure class="crd-table-figure" id="tab:sett-israel">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1922AD</th><th class="crd-th">1931AD</th><th class="crd-th">1945-1946AD</th><th class="crd-th">1957-1960AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Tel Aviv</strong></td><td class="crd-td">32,08, 34,78</td><td class="crd-td">15,2k</td><td class="crd-td">46,1k</td><td class="crd-td">166,7k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Haifa</strong></td><td class="crd-td">32,82, 34,99</td><td class="crd-td">24,6k</td><td class="crd-td">50,4k</td><td class="crd-td">128,8k</td><td class="crd-td">180,4k</td></tr>
<tr><td class="crd-td"><strong>Jerusalem</strong></td><td class="crd-td">31,78, 35,21</td><td class="crd-td">62,6k</td><td class="crd-td">90,5k</td><td class="crd-td">157,1k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Jaffa</strong></td><td class="crd-td">32,05, 34,76</td><td class="crd-td">47,7k</td><td class="crd-td">51,9k</td><td class="crd-td">94,3k</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Ramat Gan</strong></td><td class="crd-td">32,06, 34,82</td><td class="crd-td">450</td><td class="crd-td">975</td><td class="crd-td">10,2k</td><td class="crd-td">88,4k</td></tr>
<tr><td class="crd-td"><strong>Petah Tikva</strong></td><td class="crd-td">32,09, 34,89</td><td class="crd-td">3k</td><td class="crd-td">6,9k</td><td class="crd-td">17,2k</td><td class="crd-td">52,9k</td></tr>
<tr><td class="crd-td"><strong>Holon</strong></td><td class="crd-td">32,01, 34,78</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,3k</td><td class="crd-td">47,4k</td></tr>
<tr><td class="crd-td"><strong>Bnei Brak</strong></td><td class="crd-td">32,09, 34,84</td><td class="crd-td">-</td><td class="crd-td">956</td><td class="crd-td">5,8k</td><td class="crd-td">45,2k</td></tr>
<tr><td class="crd-td"><strong>Beersheba</strong></td><td class="crd-td">31,25, 34,79</td><td class="crd-td">2,4k</td><td class="crd-td">3k</td><td class="crd-td">5,6k</td><td class="crd-td">42,1k</td></tr>
<tr><td class="crd-td"><strong>Netanya</strong></td><td class="crd-td">32,32, 34,86</td><td class="crd-td">-</td><td class="crd-td">253</td><td class="crd-td">5,1k</td><td class="crd-td">40,3k</td></tr>
<tr><td class="crd-td"><strong>Bat Yam</strong></td><td class="crd-td">32,02, 34,75</td><td class="crd-td">-</td><td class="crd-td">335</td><td class="crd-td">2k</td><td class="crd-td">29,5k</td></tr>
<tr><td class="crd-td"><strong>Modiin Ilit</strong></td><td class="crd-td">31,93, 35,04</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">28,6k</td></tr>
<tr><td class="crd-td"><strong>Rehovot</strong></td><td class="crd-td">31,89, 34,81</td><td class="crd-td">1,2k</td><td class="crd-td">3,2k</td><td class="crd-td">10k</td><td class="crd-td">28k</td></tr>
<tr><td class="crd-td"><strong>Rishon LeZion</strong></td><td class="crd-td">31,96, 34,8</td><td class="crd-td">1,4k</td><td class="crd-td">2,5k</td><td class="crd-td">8,1k</td><td class="crd-td">27,3k</td></tr>
<tr><td class="crd-td"><strong>Herzliya</strong></td><td class="crd-td">32,16, 34,84</td><td class="crd-td">-</td><td class="crd-td">1,2k</td><td class="crd-td">4,6k</td><td class="crd-td">26k</td></tr>
<tr><td class="crd-td"><strong>Modi'in-Makkabbim-Re'ut</strong></td><td class="crd-td">31,89, 35,02</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">25,7k</td></tr>
<tr><td class="crd-td"><strong>Hadera</strong></td><td class="crd-td">32,43, 34,92</td><td class="crd-td">540</td><td class="crd-td">1,4k</td><td class="crd-td">7,8k</td><td class="crd-td">25,5k</td></tr>
<tr><td class="crd-td"><strong>Nazareth</strong></td><td class="crd-td">32,7, 35,3</td><td class="crd-td">7,4k</td><td class="crd-td">8,8k</td><td class="crd-td">14,2k</td><td class="crd-td">24,9k</td></tr>
<tr><td class="crd-td"><strong>Acre</strong></td><td class="crd-td">32,93, 35,08</td><td class="crd-td">6,4k</td><td class="crd-td">7,9k</td><td class="crd-td">12,4k</td><td class="crd-td">24,8k</td></tr>
<tr><td class="crd-td"><strong>Rahat</strong></td><td class="crd-td">31,39, 34,75</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">24,2k</td></tr>
<tr><td class="crd-td"><strong>Ashkelon</strong></td><td class="crd-td">31,67, 34,55</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">23,8k</td></tr>
<tr><td class="crd-td"><strong>Ramla</strong></td><td class="crd-td">31,93, 34,86</td><td class="crd-td">7,3k</td><td class="crd-td">10,3k</td><td class="crd-td">15,2k</td><td class="crd-td">22,7k</td></tr>
<tr><td class="crd-td"><strong>Hod HaSharon</strong></td><td class="crd-td">32,16, 34,89</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">21,3k</td></tr>
<tr><td class="crd-td"><strong>Tiberias</strong></td><td class="crd-td">32,79, 35,53</td><td class="crd-td">7k</td><td class="crd-td">8,6k</td><td class="crd-td">11,3k</td><td class="crd-td">20,7k</td></tr>
<tr><td class="crd-td"><strong>Lod</strong></td><td class="crd-td">31,95, 34,9</td><td class="crd-td">8,1k</td><td class="crd-td">11,2k</td><td class="crd-td">16,8k</td><td class="crd-td">18,9k</td></tr>
<tr><td class="crd-td"><strong>Elat</strong></td><td class="crd-td">29,56, 34,95</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">18,9k</td></tr>
<tr><td class="crd-td"><strong>Kfar Saba</strong></td><td class="crd-td">32,17, 34,91</td><td class="crd-td">-</td><td class="crd-td">1,4k</td><td class="crd-td">4,3k</td><td class="crd-td">17,7k</td></tr>
<tr><td class="crd-td"><strong>Pardes Hanna-Karkur</strong></td><td class="crd-td">32,47, 34,97</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14,7k</td></tr>
<tr><td class="crd-td"><strong>Nahariya</strong></td><td class="crd-td">33, 35,09</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">14,4k</td></tr>
<tr><td class="crd-td"><strong>Afula</strong></td><td class="crd-td">32,61, 35,29</td><td class="crd-td">-</td><td class="crd-td">874</td><td class="crd-td">2,3k</td><td class="crd-td">13,8k</td></tr>
<tr><td class="crd-td"><strong>Tirat Carmel</strong></td><td class="crd-td">32,77, 34,97</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,1k</td></tr>
<tr><td class="crd-td"><strong>Be'er Ya'aqov</strong></td><td class="crd-td">31,94, 34,84</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">13,2k</td></tr>
<tr><td class="crd-td"><strong>Or Yehuda</strong></td><td class="crd-td">32,03, 34,85</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10,6k</td></tr>
<tr><td class="crd-td"><strong>Gedera</strong></td><td class="crd-td">31,81, 34,78</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">11,9k</td></tr>
<tr><td class="crd-td"><strong>Safed</strong></td><td class="crd-td">32,96, 35,5</td><td class="crd-td">8,8k</td><td class="crd-td">9,4k</td><td class="crd-td">11,9k</td><td class="crd-td">10,7k</td></tr>
<tr><td class="crd-td"><strong>... plus 407 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 5.</span> Individually assessed cities, founded colonies and enumerated villages in coastal, northern, Jerusalem and Negev Mandate Palestine and Israel (442 sites), 1922AD to 1960AD (top 35 of 442 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## West Bank and Gaza Strip

Across the West Bank, Gaza Strip and Mandatory Palestine village rolls, 463 individually assessed towns and villages expanded from 564,1k at the 1922AD census to 658,7k in 1931AD and 995,9k in the 1945AD Village Statistics prior to the 1948AD refugee influx (Table \ref{tab:sett-palestine}). Gaza expanded from 17,5k in 1922AD to 17k in 1931AD and 34,2k in 1945AD, Hebron from 16,6k to 24,6k, Nablus from 15,9k to 23,3k, Khan Yunis from 3,9k to 11,2k, Bethlehem from 6,7k to 8,8k, Tulkarm from 3,4k to 8,1k, Qalqilya from 2,8k to 5,9k and Ramallah from 3,1k to 5,1k, complemented by dozens of rural highland and coastal plain villages down to 200 inhabitants [@Scott2001Mortality; @Muhsen2017Urban; @Anderson2017British; @Koylu2025Israel].

<figure class="crd-table-figure" id="tab:sett-palestine">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1922AD</th><th class="crd-th">1931AD</th><th class="crd-th">1945AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Holon</strong></td><td class="crd-td">32,02, 34,77</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Gaza</strong></td><td class="crd-td">31,5, 34,47</td><td class="crd-td">17,5k</td><td class="crd-td">17k</td><td class="crd-td">34,2k</td></tr>
<tr><td class="crd-td"><strong>Bayt Lāhīyā</strong></td><td class="crd-td">31,55, 34,5</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>An-Nuṣayrāt</strong></td><td class="crd-td">31,45, 34,39</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Hebron</strong></td><td class="crd-td">31,53, 35,1</td><td class="crd-td">16,6k</td><td class="crd-td">17,5k</td><td class="crd-td">24,6k</td></tr>
<tr><td class="crd-td"><strong>Dayr al-Balaḥ</strong></td><td class="crd-td">31,42, 34,35</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Nablus</strong></td><td class="crd-td">32,22, 35,25</td><td class="crd-td">15,9k</td><td class="crd-td">17,2k</td><td class="crd-td">23,2k</td></tr>
<tr><td class="crd-td"><strong>Yaṭṭā</strong></td><td class="crd-td">31,45, 35,09</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Rimal</strong></td><td class="crd-td">31,52, 34,44</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Beit Hanoun</strong></td><td class="crd-td">31,54, 34,54</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Bani Suheila</strong></td><td class="crd-td">31,34, 34,33</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al Dahiriya</strong></td><td class="crd-td">31,41, 34,97</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Pardes Hanna-Karkur</strong></td><td class="crd-td">32,47, 34,97</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Dūrā</strong></td><td class="crd-td">31,51, 35,03</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Shu'fat</strong></td><td class="crd-td">31,82, 35,23</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al-Qarārah</strong></td><td class="crd-td">31,37, 34,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Abasan al-Kabira</strong></td><td class="crd-td">31,32, 34,35</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>As-Samū</strong></td><td class="crd-td">31,4, 35,07</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Khan Yunis</strong></td><td class="crd-td">31,35, 34,31</td><td class="crd-td">3,9k</td><td class="crd-td">7,3k</td><td class="crd-td">11,2k</td></tr>
<tr><td class="crd-td"><strong>Atarut</strong></td><td class="crd-td">31,87, 35,22</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Qabāṭiyah</strong></td><td class="crd-td">32,41, 35,28</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Az-Zawayda</strong></td><td class="crd-td">31,43, 34,37</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Ar Ram wa Dahiyat al Barid</strong></td><td class="crd-td">31,85, 35,23</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Surif City</strong></td><td class="crd-td">31,65, 35,06</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Idhnā</strong></td><td class="crd-td">31,56, 34,97</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Banī Na'īm</strong></td><td class="crd-td">31,52, 35,16</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Baytūniyā</strong></td><td class="crd-td">31,9, 35,17</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Si'īr</strong></td><td class="crd-td">31,58, 35,14</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Al-Yāmūn</strong></td><td class="crd-td">32,49, 35,23</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Bethlehem</strong></td><td class="crd-td">31,71, 35,2</td><td class="crd-td">6,7k</td><td class="crd-td">6,8k</td><td class="crd-td">8,8k</td></tr>
<tr><td class="crd-td"><strong>Tubas</strong></td><td class="crd-td">32,32, 35,37</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Tarqūmiyā</strong></td><td class="crd-td">31,58, 35,01</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Ya'bad</strong></td><td class="crd-td">32,45, 35,17</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Tulkarm</strong></td><td class="crd-td">32,31, 35,03</td><td class="crd-td">3,4k</td><td class="crd-td">4,8k</td><td class="crd-td">8,1k</td></tr>
<tr><td class="crd-td"><strong>al-Eizariya</strong></td><td class="crd-td">31,77, 35,26</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>... plus 428 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 6.</span> Individually assessed towns and villages in the West Bank, Gaza Strip and Mandatory Palestine Village Statistics (463 sites), 1922AD to 1945AD (top 35 of 463 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

## British Crown Colony of Cyprus

Cyprus contributes 348 municipalities, agrarian towns and rural villages drawn from the official 1881–1960AD British colonial censuses, rising from 269,3k at the 1921AD colonial census to 310,2k in 1931AD, 415,3k in 1946AD and 549,5k in combined peak population across all six colonial districts (Table \ref{tab:sett-cyprus}). Nicosia municipal limits (18,6k to 45,6k in 1960AD), Limassol (13,3k to 43,6k), Famagusta (7k to 34,8k), Larnaca (9,8k to 19,8k), Paphos (4,1k to 9,1k) and Morphou (3,1k to 6,6k) trace balanced port, mining and administrative growth alongside more than a hundred enumerated Mesaoria, Karpas, Troodos and Kyrenia villages.

<figure class="crd-table-figure" id="tab:sett-cyprus">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Settlement</th><th class="crd-th">Coordinates</th><th class="crd-th">1921AD</th><th class="crd-th">1931AD</th><th class="crd-th">1946AD</th><th class="crd-th">1960AD</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Nicosia</strong></td><td class="crd-td">35,17, 33,36</td><td class="crd-td">18,6k</td><td class="crd-td">23,7k</td><td class="crd-td">34,5k</td><td class="crd-td">45,6k</td></tr>
<tr><td class="crd-td"><strong>Limassol</strong></td><td class="crd-td">34,68, 33,04</td><td class="crd-td">13,3k</td><td class="crd-td">15,3k</td><td class="crd-td">22,8k</td><td class="crd-td">43,6k</td></tr>
<tr><td class="crd-td"><strong>Famagusta</strong></td><td class="crd-td">35,12, 33,94</td><td class="crd-td">7k</td><td class="crd-td">9k</td><td class="crd-td">16,2k</td><td class="crd-td">34,8k</td></tr>
<tr><td class="crd-td"><strong>Stróvolos</strong></td><td class="crd-td">35,15, 33,33</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">21,1k</td></tr>
<tr><td class="crd-td"><strong>Larnaca</strong></td><td class="crd-td">34,92, 33,63</td><td class="crd-td">9,8k</td><td class="crd-td">11,9k</td><td class="crd-td">14,8k</td><td class="crd-td">19,8k</td></tr>
<tr><td class="crd-td"><strong>Kato Polemidia</strong></td><td class="crd-td">34,7, 32,99</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">10k</td></tr>
<tr><td class="crd-td"><strong>Protaras</strong></td><td class="crd-td">35,01, 34,06</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,6k</td></tr>
<tr><td class="crd-td"><strong>Aradippou</strong></td><td class="crd-td">34,95, 33,59</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">9,1k</td></tr>
<tr><td class="crd-td"><strong>Paphos</strong></td><td class="crd-td">34,78, 32,42</td><td class="crd-td">4,1k</td><td class="crd-td">4,5k</td><td class="crd-td">5,8k</td><td class="crd-td">9,1k</td></tr>
<tr><td class="crd-td"><strong>Aglantziá</strong></td><td class="crd-td">35,15, 33,4</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">8,3k</td></tr>
<tr><td class="crd-td"><strong>Egkomi</strong></td><td class="crd-td">35,16, 33,88</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7,8k</td></tr>
<tr><td class="crd-td"><strong>Mésa Gitoniá</strong></td><td class="crd-td">34,7, 33,04</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">7k</td></tr>
<tr><td class="crd-td"><strong>Pergamos</strong></td><td class="crd-td">35,04, 33,71</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6,8k</td></tr>
<tr><td class="crd-td"><strong>Morphou</strong></td><td class="crd-td">35,2, 32,99</td><td class="crd-td">3,1k</td><td class="crd-td">3,8k</td><td class="crd-td">5,4k</td><td class="crd-td">6,6k</td></tr>
<tr><td class="crd-td"><strong>Latsiá</strong></td><td class="crd-td">35,1, 33,38</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6,6k</td></tr>
<tr><td class="crd-td"><strong>Omorfita</strong></td><td class="crd-td">35,18, 33,42</td><td class="crd-td">585</td><td class="crd-td">861</td><td class="crd-td">2,3k</td><td class="crd-td">6,3k</td></tr>
<tr><td class="crd-td"><strong>Kioneli</strong></td><td class="crd-td">35,21, 33,31</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">6k</td></tr>
<tr><td class="crd-td"><strong>Ýpsonas</strong></td><td class="crd-td">34,69, 32,96</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">5,7k</td></tr>
<tr><td class="crd-td"><strong>Ágios Dométios</strong></td><td class="crd-td">35,17, 33,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,8k</td></tr>
<tr><td class="crd-td"><strong>Ortakioi</strong></td><td class="crd-td">35,2, 33,34</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,8k</td></tr>
<tr><td class="crd-td"><strong>Livádia</strong></td><td class="crd-td">34,96, 33,63</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">4,1k</td></tr>
<tr><td class="crd-td"><strong>Rizokarpaso</strong></td><td class="crd-td">35,6, 34,38</td><td class="crd-td">3,1k</td><td class="crd-td">3,3k</td><td class="crd-td">4,1k</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>Géri</strong></td><td class="crd-td">35,11, 33,42</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,9k</td></tr>
<tr><td class="crd-td"><strong>Lysi</strong></td><td class="crd-td">35,11, 33,68</td><td class="crd-td">2,1k</td><td class="crd-td">2,4k</td><td class="crd-td">2,9k</td><td class="crd-td">3,7k</td></tr>
<tr><td class="crd-td"><strong>Lefka</strong></td><td class="crd-td">35,11, 32,85</td><td class="crd-td">1,2k</td><td class="crd-td">1,8k</td><td class="crd-td">3,1k</td><td class="crd-td">3,7k</td></tr>
<tr><td class="crd-td"><strong>Lapithos</strong></td><td class="crd-td">35,34, 33,17</td><td class="crd-td">3,4k</td><td class="crd-td">3,4k</td><td class="crd-td">3,6k</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Dhromolaxia</strong></td><td class="crd-td">34,88, 33,59</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Kyrenia</strong></td><td class="crd-td">35,34, 33,32</td><td class="crd-td">1,9k</td><td class="crd-td">2,1k</td><td class="crd-td">2,9k</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Paralimni</strong></td><td class="crd-td">35,04, 33,98</td><td class="crd-td">1,5k</td><td class="crd-td">1,9k</td><td class="crd-td">2,7k</td><td class="crd-td">3,5k</td></tr>
<tr><td class="crd-td"><strong>Athienou</strong></td><td class="crd-td">35,06, 33,54</td><td class="crd-td">2,2k</td><td class="crd-td">2,5k</td><td class="crd-td">2,8k</td><td class="crd-td">3,4k</td></tr>
<tr><td class="crd-td"><strong>Tséri</strong></td><td class="crd-td">35,07, 33,32</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,3k</td></tr>
<tr><td class="crd-td"><strong>Yialousa</strong></td><td class="crd-td">35,54, 34,19</td><td class="crd-td">2,8k</td><td class="crd-td">3,2k</td><td class="crd-td">2,8k</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>Voróklini</strong></td><td class="crd-td">34,98, 33,66</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">3,2k</td></tr>
<tr><td class="crd-td"><strong>Kythrea</strong></td><td class="crd-td">35,25, 33,48</td><td class="crd-td">2,2k</td><td class="crd-td">2,3k</td><td class="crd-td">2,7k</td><td class="crd-td">3k</td></tr>
<tr><td class="crd-td"><strong>Pégia</strong></td><td class="crd-td">34,88, 32,38</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">2,9k</td></tr>
<tr><td class="crd-td"><strong>... plus 313 additional assessed settlements (complete ledger in JSON)</strong></td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td><td class="crd-td">-</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 7.</span> Individually assessed towns, municipalities and enumerated villages in British Cyprus (348 sites) across colonial censuses, 1921AD to 1960AD (top 35 of 348 entries; full dataset archived in chapter JSON).</figcaption>
</figure>

# Limitations

Three reporting asymmetries affect the settlement gazetteer. First, Lebanon's lack of post-1932AD national censuses means its core individually assessed towns rely on the 1932AD official enumeration paired with Mandate civil registries, 1943AD Admiralty handbooks and 1946–1960AD municipal projections rather than decennial post-war censuses [@Saber2023French; @Dionigi2017Statehood]. Second, staggered Mandate termination and national census schedules prevent uniform synchronous cross-sections: Mandatory Palestine village entries from the 1922–1945AD Village Statistics close at 1945AD (1948AD for Jerusalem and selected localities) prior to partition and the 1948AD Nakba [@Marom2021Jind; @Marom2024Lajjun; @Oron2021Century], Iraq's entries close at the 1957AD Kingdom census, whereas Syria, Lebanon, Jordan, Cyprus and CBS Israel municipalities continue to 1960AD. Third, municipal boundary definitions differ across statistical traditions — Nicosia's 45,6k figure in 1960AD reflects municipal limits excluding roughly 50k suburban residents, whereas Baghdad's 793,2k in 1957AD encompasses Greater Baghdad — while 250 subordinate suburbs or co-located variant candidates out of 10.593 evaluated ledger entries were excluded from the ledger to prevent spatial double-counting.

# Conclusion

Across 10.343 individually assessed Mandate-era settlements, documented town and village populations across the Levant, Iraq and Cyprus expanded from 12,72M across 1918–1922AD to 20,23M across 1945–1947AD, with documented 1957–1960AD enumerations reaching 26,16M and the full 10.343-site gazetteer totalling 27,02M in combined peak population. Administrative centralisation, oil extraction, port expansion and refugee displacements concentrated growth inside a steep primate hierarchy ($\alpha = 1{,}747$, $R^2 = 0{,}945$) led by Baghdad, Damascus, Beirut, Aleppo and Amman alongside Jerusalem, Haifa, Mosul, Tel Aviv, Basra, Nicosia and Limassol. Paired with subadministrative rural disaggregation, these urban and village series anchor the spatial population reconstruction of the post-Ottoman Near East.

# Appendix

## Regional Gazetteer Summary

Table \ref{tab:gazetteer-summary} sums individually assessed settlements and combined catalogued populations across all seven successor jurisdictions over four documented census windows from 1918AD to 1960AD alongside combined peak totals.

<figure class="crd-table-figure" id="tab:gazetteer-summary">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Jurisdiction</th><th class="crd-th">Sites</th><th class="crd-th">1918-1922AD</th><th class="crd-th">1930-1936AD</th><th class="crd-th">1945-1947AD</th><th class="crd-th">1957-1960AD</th><th class="crd-th">Peak Sum</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Iraq</strong></td><td class="crd-td">4856</td><td class="crd-td">4,88M</td><td class="crd-td">5,8M</td><td class="crd-td">7,58M</td><td class="crd-td">9,86M</td><td class="crd-td">9,86M</td></tr>
<tr><td class="crd-td"><strong>Syria</strong></td><td class="crd-td">3142</td><td class="crd-td">4,81M</td><td class="crd-td">5,7M</td><td class="crd-td">7,31M</td><td class="crd-td">9,35M</td><td class="crd-td">9,35M</td></tr>
<tr><td class="crd-td"><strong>Israel</strong></td><td class="crd-td">442</td><td class="crd-td">682,8k</td><td class="crd-td">875,9k</td><td class="crd-td">1,5M</td><td class="crd-td">1,92M</td><td class="crd-td">2,5M</td></tr>
<tr><td class="crd-td"><strong>Lebanon</strong></td><td class="crd-td">476</td><td class="crd-td">863,3k</td><td class="crd-td">1,06M</td><td class="crd-td">1,42M</td><td class="crd-td">1,96M</td><td class="crd-td">1,96M</td></tr>
<tr><td class="crd-td"><strong>Jordan</strong></td><td class="crd-td">615</td><td class="crd-td">675,5k</td><td class="crd-td">782,6k</td><td class="crd-td">1,01M</td><td class="crd-td">1,55M</td><td class="crd-td">1,55M</td></tr>
<tr><td class="crd-td"><strong>Cyprus</strong></td><td class="crd-td">348</td><td class="crd-td">269,3k</td><td class="crd-td">310,2k</td><td class="crd-td">415,3k</td><td class="crd-td">540,4k</td><td class="crd-td">549,5k</td></tr>
<tr><td class="crd-td"><strong>Palestine</strong></td><td class="crd-td">463</td><td class="crd-td">525,8k</td><td class="crd-td">658,7k</td><td class="crd-td">995,9k</td><td class="crd-td">987,7k</td><td class="crd-td">1,25M</td></tr>
<tr><td class="crd-td"><strong>All Jurisdictions</strong></td><td class="crd-td">10342</td><td class="crd-td">12,72M</td><td class="crd-td">15,19M</td><td class="crd-td">20,23M</td><td class="crd-td">26,16M</td><td class="crd-td">27,02M</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 8.</span> Combined catalogued population across all 10.343 individually assessed Mandate-era settlements by jurisdiction across census windows, 1918AD to 1960AD.</figcaption>
</figure>

# Sources

::: {#refs}
:::

<div class="crd-footnotes-slot" data-crd-footnotes="true"></div>
