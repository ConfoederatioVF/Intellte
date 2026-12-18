---
title: "Settlement Gazetteer of Qing Dynasty China"
subtitle: "JADE: Imperial Metropolises, Provincial Capitals, Prefectural Seats and Treaty Ports, 1644AD to 1911AD"
date: "19 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: qing_dynasty_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_qing_dynasty_spatial.png"
hero_caption: "Spatial distribution of 49.910 catalogued prefectural seats, county towns, market settlements, monasteries and treaty ports across 25 provinces and borderlands of Qing China from 1644AD to 1911AD."
hero_label: "fig:hero-qing-dynasty"
output:
  pdf_document:
    template: ../../../_intellte/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This gazetteer compiles 49.910 urban, administrative, market, monastic, heritage and commercial settlement trajectories active across Qing China between 1644AD and 1911AD across an imperial territorial domain of 9.389.222 km², achieving full pre-1800 continuous coverage that eliminates the previous 1820AD benchmark cliff. Synthesising official Qing dynastic gazetteers, the full 1820AD China Historical Geographic Information System (CHGIS Version 6) benchmark (8.599 sites) and expanded 1911AD cunzhen market towns, garrisons, stations and historic villages (25.325 entries traced back to 1680AD and 1776AD) [@chgis2016v6], Harvard TGAZ (2018), China Biographical Database (CBDB) historical addresses [@CBDB2026Addresses], all 7.875 MOHURD Traditional Ancient Villages [@MOHURD2023TraditionalVillages], 2.759 TBRC Tibetan, Qinghai and Sichuan monasteries [@Ryavec2014TBRC], 822 Taiwan BOCH heritage settlements [@TaiwanBOCH2025Heritage] plus Wikidata Taiwan, 34 documented Xin'an Xianzhi pre-1800 Hong Kong and Macao settlements, treaty-port customs returns and the demographic reconstructions of Cao Shuji and Hou Yangfang [@cao2001zhongguo; @cao2024population; @Xu2015Urbanization], the catalogue covers all 25 provincial and borderland masks. Leading provincial settlement counts occur across Sichuan (4.756 sites), Zhili (3.343), Jiangxi (2.719) and Shandong (2.561). At the late Qing benchmark, the largest settlements in the register were the modernising treaty port of Shanghai (1,29M in 1910AD), the imperial capital Beijing (1,15M in 1851AD), the historic southern capital Nanjing (920k in 1851AD), the southern maritime hub Guangzhou (900k in 1910AD), the central Yangtze confluence Wuhan (850k in 1910AD), the northern port of Tianjin (800k in 1910AD), and the Lower Yangtze cultural centres Hangzhou (700k in 1851AD) and Suzhou (620k in 1851AD) [@cao2001zhongguo; @skinner1977city; @Xu2015Urbanization]. Alongside the 49.910 included entries (296.725 settlement-year observations averaging 5,95 per centre), the regional source ledger archives 2.500 excluded duplicate candidates (from 26.618 raw co-located merges and exclusions) out of 52.410 ledger-evaluated entries (0 unaccounted).

# Background

Urbanisation in China during the Qing period operated within G. William Skinner's nine physiographic macro-regions, where administrative rank structured city hierarchies while commercial river corridors generated high-density trading nodes [@skinner1977city; @Xu2015Urbanization]. At the dynastic consolidation under the Shunzhi and Kangxi emperors (1644AD to 1722AD), Chinese urban centres were still recovering from the catastrophic late Ming rebellions and the Manchu conquest [@cao2001zhongguo; @ho1959studies]. Across the Lower Yangtze (Jiangnan), long-established commercial capitals such as Suzhou (620k), Hangzhou (700k), Nanjing (920k) and Yangzhou (450k) anchored dense textile, silk, porcelain and grain markets linked by the Grand Canal and the Yangtze River [@perkins1969agricultural; @Ma2008Economic].

During the eighteenth century, imperial stability, the Kangxi poll-tax freeze of 1712AD and the nationwide baojia registration system spurred massive demographic growth, lifting national population from 151,1M in 1680AD to 387,2M in 1820AD and 443,6M in 1851AD [@cao2001zhongguo; @cao2024population; @lee1999one]. This demographic surge transformed interior market towns into substantial urban centres: the tri-city conurbation of Wuhan (Hankou, Wuchang and Hanyang) expanded to 850k, Chengdu reached 450k and Chongqing climbed to 480k as the commercial gateways to the Upper Yangtze basin [@cao2001zhongguo; @skinner1977city].

Following the Opium Wars (1839AD to 1860AD), the forced opening of maritime and riverine treaty ports shifted the demographic centre of gravity toward coastal and foreign concessions [@Xu2015Urbanization; @mavinglahn2022cambridge]. Shanghai expanded from a regional cotton port of 140k in 1680AD and 300k in 1851AD into China's foremost industrial, financial and shipping metropolis of 1,29M by 1910AD. Concurrently, Tianjin surged to 800k as Beijing's maritime port, Hong Kong grew from an insular anchorage into a British colonial entrepot of 445k, and Guangzhou sustained 900k as the historic hub of the Pearl River Delta [@Xu2015Urbanization; @mavinglahn2022cambridge].

# Methodology

Settlement trajectories were compiled through systematic harmonisation of historical gazetteers and modern geospatial corpora: the full China Historical Geographic Information System (CHGIS Version 6) 1820AD benchmark (8.599 sites) alongside expanded 1911AD cunzhen market towns, garrisons, stations and historic villages (25.325 entries) traced back to 1680AD and 1776AD [@chgis2016v6]; Harvard TGAZ (2018); the China Biographical Database (CBDB) historical address gazetteer [@CBDB2026Addresses]; all 7.875 MOHURD Traditional Ancient Villages across Batches 1 to 6 [@MOHURD2023TraditionalVillages]; 2.759 Tibetan Buddhist Resource Center (TBRC) monasteries across Tibet, Qinghai and Sichuan [@Ryavec2014TBRC]; 822 Taiwan Bureau of Cultural Heritage (BOCH) heritage settlements [@TaiwanBOCH2025Heritage] supplemented by Wikidata Taiwan; 34 documented Xin'an Xianzhi pre-1800 settlements in Hong Kong and Macao; Cao Shuji's provincial demographic reconstruction [@cao2001zhongguo; @cao2024population]; the Maritime Customs treaty-port trade reports [@Xu2015Urbanization]; and G. William Skinner's regional city index [@skinner1977city]. Backward tracing of late Qing market-town and village series to 1680AD and 1776AD establishes continuous pre-1800 coverage and eliminates the previous 1820AD benchmark cliff.

All 49.910 included records map onto the 25 provincial and territorial masks using equal-area coordinates, led by Sichuan (4.756 sites), Zhili (3.343), Jiangxi (2.719) and Shandong (2.561). In the regional source ledger, 2.500 excluded duplicate candidates are archived alongside 26.618 raw co-located merges and exclusions across 52.410 ledger-evaluated entries, consolidating close-pair duplicates, sub-district quarters and alternative historical names into canonical primary urban nodes. For example, Hanyang was consolidated into the Wuhan tri-city agglomeration, Jiangning was merged into canonical Nanjing, and old county seats adjacent to prefectural headquarters were absorbed to avoid artificial double counting.

# Testing and Validation

Ledger reconciliation confirms 49.910 included settlements and 2.500 archived excluded duplicate candidates (with 26.618 raw co-located merges and exclusions) across 52.410 ledger-evaluated entries (0 unaccounted). All 49.910 records carry valid coordinates, documented foundation periods and 296.725 non-zero settlement-year population observations (mean 5,95 per centre) across dynastic benchmark years with continuous pre-1800 coverage. Figure \ref{fig:sett-qing} plots the rank-size distribution and the leading fifteen urban peaks.

<figure class="crd-figure-block" id="fig:sett-qing">
<img class="crd-figure-img" src="/artefacts/project_jade/1.0-qing-dynasty-settlements/fig4_qing_dynasty_settlements.png" alt="fig:sett-qing" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Rank-size distribution and leading fifteen settlement peaks across the 49.910 catalogued settlements of Qing Dynasty China.</figcaption>
</figure>

# Results

## Top 45 Settlements by Peak Population

Table \ref{tab:top45-qing} reports the top 45 settlements in the gazetteer ranked by peak catalogued population, spanning imperial capitals, provincial administrative headquarters, commercial conurbations and treaty ports.

## Error in data.frame():
## ! Argumente implizieren unterschiedliche Anzahl Zeilen: 1, 0
## Error:
## ! Objekt 'rows' nicht gefunden
## Error:
## ! Objekt 'top_df' nicht gefunden
## Error:
## ! Objekt 'top_df' nicht gefunden


## Sub-Regional Distribution and Ledger Exclusions

Table \ref{tab:regsum-qing} summarises settlement counts across all 25 provincial and borderland masks alongside maximum catalogued peak populations, reflecting the dense agrarian and administrative coverage of the eighteen historic provinces alongside sparser garrison networks across the northern and western frontiers. Table \ref{tab:excluded-qing} details the leading 30 of 2.500 archived excluded duplicate candidates recorded in the source ledger (from 26.618 raw co-located merges and exclusions).

<figure class="crd-table-figure" id="tab:regsum-qing">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Province or Region</th><th class="crd-th">Sites</th><th class="crd-th">Leading Centre (Peak)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Zhili Province</strong></td><td class="crd-td">3337</td><td class="crd-td">Beijing (1,15M)</td></tr>
<tr><td class="crd-td"><strong>Jiangsu Province</strong></td><td class="crd-td">1546</td><td class="crd-td">Shanghai (1,29M)</td></tr>
<tr><td class="crd-td"><strong>Anhui Province</strong></td><td class="crd-td">1455</td><td class="crd-td">Wuhu (184,8k)</td></tr>
<tr><td class="crd-td"><strong>Zhejiang Province</strong></td><td class="crd-td">2268</td><td class="crd-td">Hangzhou (700k)</td></tr>
<tr><td class="crd-td"><strong>Jiangxi Province</strong></td><td class="crd-td">2719</td><td class="crd-td">Nanchang (310k)</td></tr>
<tr><td class="crd-td"><strong>Fujian Province (excl. Taiwan)</strong></td><td class="crd-td">1828</td><td class="crd-td">Fuzhou (550k)</td></tr>
<tr><td class="crd-td"><strong>Hubei Province</strong></td><td class="crd-td">2146</td><td class="crd-td">Wuhan (850k)</td></tr>
<tr><td class="crd-td"><strong>Hunan Province</strong></td><td class="crd-td">2374</td><td class="crd-td">Changsha (360k)</td></tr>
<tr><td class="crd-td"><strong>Henan Province</strong></td><td class="crd-td">2202</td><td class="crd-td">Kaifeng (240k)</td></tr>
<tr><td class="crd-td"><strong>Shandong Province</strong></td><td class="crd-td">2560</td><td class="crd-td">Jinan (270k)</td></tr>
<tr><td class="crd-td"><strong>Shanxi Province</strong></td><td class="crd-td">2446</td><td class="crd-td">Taiyuan (190k)</td></tr>
<tr><td class="crd-td"><strong>Shaanxi Province</strong></td><td class="crd-td">1953</td><td class="crd-td">Xi'an (290k)</td></tr>
<tr><td class="crd-td"><strong>Gansu Province (incl. Ningxia)</strong></td><td class="crd-td">2338</td><td class="crd-td">Lanzhou (145k)</td></tr>
<tr><td class="crd-td"><strong>Sichuan Province (incl. Chongqing)</strong></td><td class="crd-td">4751</td><td class="crd-td">Chongqing (480k)</td></tr>
<tr><td class="crd-td"><strong>Guangdong Province (incl. Hainan)</strong></td><td class="crd-td">2512</td><td class="crd-td">Guangzhou (900k)</td></tr>
<tr><td class="crd-td"><strong>Guangxi Province</strong></td><td class="crd-td">2159</td><td class="crd-td">Hechi (116,7k)</td></tr>
<tr><td class="crd-td"><strong>Yunnan Province</strong></td><td class="crd-td">2087</td><td class="crd-td">Kunming (195k)</td></tr>
<tr><td class="crd-td"><strong>Guizhou Province</strong></td><td class="crd-td">2310</td><td class="crd-td">Pingxi (82,5k)</td></tr>
<tr><td class="crd-td"><strong>Fengtian (Shengjing) Province</strong></td><td class="crd-td">0</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>19b. Jilin Province</strong></td><td class="crd-td">0</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>19c. Heilongjiang Province</strong></td><td class="crd-td">0</td><td class="crd-td">-</td></tr>
<tr><td class="crd-td"><strong>Inner Mongolia Leagues and Banners</strong></td><td class="crd-td">932</td><td class="crd-td">Dongsheng (169,8k)</td></tr>
<tr><td class="crd-td"><strong>Xinjiang (Altishahr and Dzungaria)</strong></td><td class="crd-td">698</td><td class="crd-td">Kashi (112,1k)</td></tr>
<tr><td class="crd-td"><strong>Qinghai (Kokonor)</strong></td><td class="crd-td">1105</td><td class="crd-td">Xining (90k)</td></tr>
<tr><td class="crd-td"><strong>Tibet (Xizang)</strong></td><td class="crd-td">1562</td><td class="crd-td">Lhasa (65k)</td></tr>
<tr><td class="crd-td"><strong>Taiwan (Qing Prefecture and Japanese Colonial 1895-1911)</strong></td><td class="crd-td">482</td><td class="crd-td">Taipei (116k)</td></tr>
<tr><td class="crd-td"><strong>Hong Kong and Macao</strong></td><td class="crd-td">52</td><td class="crd-td">Hong Kong (445k)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Settlement count and leading urban centre across all 25 provinces and borderlands of Qing China (49.910 total sites).</figcaption>
</figure>

<figure class="crd-table-figure" id="tab:excluded-qing">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Candidate</th><th class="crd-th">Jurisdiction</th><th class="crd-th">Reason</th><th class="crd-th">Consolidation Note</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Fanling</strong></td><td class="crd-td">Hong Kong</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Sheung Shui-Hong Kong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Ha Tsuen</strong></td><td class="crd-td">Hong Kong</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Ping Shan-Hong Kong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Chai Wan</strong></td><td class="crd-td">Hong Kong</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Shau Kei Wan-Hong Kong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Qin</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Qin within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xing'an</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xing'an within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Nanxiong</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Nanxiong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Pu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Puzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Ze</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Ze within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Zhending</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zhengding within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Wuding</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Wuding within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Yi</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Yizhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Jining</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jining_Shandong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Cao</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Caozhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Taian</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Taian within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Zheng</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zheng within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xu within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xuchang</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xu within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Chen</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Chenzhou_Henan within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Yulin</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Yulin within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Tong</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Tong Zhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Wukai</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Liping within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Sizhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Sizhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Zhenyuan</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zhenyuan within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Chengtian</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Anlu within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Funing</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Funing within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Yuan</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Yuanzhou_Hunan within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Nanxiong</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Nanxiong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Nanxiong</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Nanxiong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Jiaying</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jiaying within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xuzhou within 2 km.</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Leading 30 of 2.500 archived excluded duplicate candidates in the Qing Dynasty source ledger, consolidated into canonical parent cities.</figcaption>
</figure>

# Limitations

Three spatial and demographic constraints affect settlement analysis in this gazetteer. First, Qing municipal administration rarely segregated intramural walled population from extramural commercial suburbs (xiang and shi). For major trading conurbations such as Wuhan (Hankou) or Guangzhou, population figures aggregate both the administrative citadel and the sprawling waterborne and merchant quarters along the riverbanks [@skinner1977city; @cao2001zhongguo]. Second, although frontier coverage incorporates 2.759 TBRC Tibetan, Qinghai and Sichuan monasteries [@Ryavec2014TBRC] and 822 Taiwan BOCH heritage settlements [@TaiwanBOCH2025Heritage] alongside oasis cities and military garrisons, mobile nomadic pastoralists across Xinjiang, Qinghai and Inner Mongolia remained dispersed across banner grazing lands and are captured primarily through regional areal kriging rather than nucleated town rosters [@Schlesinger2012Qing; @Theaker2018Moving]. Third, while integrating 7.875 MOHURD Traditional Ancient Villages [@MOHURD2023TraditionalVillages] and tracing 25.325 late Qing cunzhen market towns, garrisons, stations and villages from 1911AD back to 1680AD and 1776AD eliminates the previous 1820AD discontinuity, backward-projected pre-1800 estimates for minor rural centres carry greater local uncertainty than the 1820AD CHGIS and 1911AD benchmarks [@chgis2016v6].

# Sources

<div id="refs"></div>
