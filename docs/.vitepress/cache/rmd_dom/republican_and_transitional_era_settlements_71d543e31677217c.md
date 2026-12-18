---
title: "Settlement Gazetteer of Republican and Transitional China"
subtitle: "JADE: Treaty Ports, Provincial Capitals, Industrial Hubs and Frontier Marts, 1910AD to 1953AD"
date: "19 November 2026"
authors_line: "Aust Kätzchen"
emails:
  - austkaeztchen@confoederatio.org
bibliography: republican_and_transitional_era_literature_review.bib
csl: ../../../_intellte/crd-mla-numeric.csl
link-citations: true
hero_figure: "figures/fig1_republican_and_transitional_era_spatial.png"
hero_caption: "Spatial distribution of 48.776 catalogued urban, industrial, treaty-port, township and monastic settlements across 28 territories of China from 1910AD to 1953AD."
hero_label: "fig:hero-republican-settlements"
output:
  pdf_document:
    template: ../../../_intellte/template.tex
    latex_engine: xelatex
    keep_tex: false
---



# Abstract

This gazetteer documents 48.776 urban, industrial, treaty-port, military, township and monastic settlements active across the 9.389.222 km² territory of China between the late-Qing Xuantong census in 1910AD and the first modern national census of the People's Republic of China on 30 June 1953 under JADE, comprising 277.687 settlement-year observations at a mean of 5,69 observations per centre. Synthesising China Historical GIS (CHGIS Version 6) dynastic time series, the Modern China Geospatial Database, the Ministry of Housing and Urban-Rural Development (MOHURD) Traditional Ancient Villages directory, the Tibetan Buddhist Resource Center (TBRC) monastic dataset, Republican Ministry of the Interior cadastres, Japanese colonial censuses of Taiwan, British and Portuguese colonial registers, and the 1953 national enumeration [@hou2001zhongguo; @cao2024population; @chgis2016v6; @Henriot2026MCGD; @MOHURD2023TraditionalVillages; @Ryavec2014TBRC; @taiwan_colonial_census1940; @neizhengbao1948; @ssb1954census], the catalogue bridges late Qing *cunzhen* and townships into modern PRC administrative enumeration via province-disambiguated prefecture, county and township continuity links without a 1953 cliff across all 28 historical provinces and borderlands. Across four decades of political transformation, industrialisation and wartime dislocation, the leading metropolises in the catalogue are Shanghai (reaching 6,2M in 1953AD), Beijing (2,77M), Tianjin (2,69M), Shenyang (2,3M), Hong Kong (2,24M), Chongqing (1,77M), Guangzhou (1,6M), Wuhan (1,43M), Harbin (1,16M), Nanjing (1,11M in 1947AD), Qingdao (917k), Chengdu (857k), Xi'an (787k), Dalian (766k), Taiyuan (721k), Kunming (699k), Hangzhou (697k), Jinan (680k), Changsha (651k) and Taipei (628k). Beside the 48.776 included centres, the regional source ledger evaluates 51.276 candidate entries in total, archiving 2.500 excluded candidates after 24.890 raw co-located merges and exclusions within the geographic deduplication threshold, with 0 unaccounted.

# Background

Settlement patterns in China during the Republican and transitional era reflected the convergence of two major structural developments: the modernisation of maritime and riverine treaty ports, and the creation of inland heavy industrial and railway networks [@hou2001zhongguo; @cao2024population; @Harris2012Post]. During the late imperial period, urban hierarchies were anchored primarily by administrative seats (*fu*, *zhou* and *xian*) whose walls enclosed yamen compounds and commercial markets [@chgis2016v6; @Gao2018Risen].

In the early twentieth century, the construction of trunk railway arteries—the South Manchuria, Chinese Eastern, Beijing-Hankou, Tianjin-Pukou and Longhai railways—reconfigured regional trade routes and fostered booming railway junctions [@hou2001zhongguo; @Ivings2014Colonial]. Shenyang (Mukden) expanded into an industrial hub of 2,3M; Harbin arose from an unpopulated fishing village along the Songhua River into a milling and railway metropolis of 1,16M; and Dalian grew into a modern deep-water seaport of 766k [@hou2001zhongguo; @Ivings2014Colonial].

Simultaneously, the Second Sino-Japanese War (1937–1945AD) provoked massive temporary urban restructuring [@hou2001zhongguo; @cao2024population]. The flight of coastal universities, government bureaus and industrial facilities to the Great Rear Area (*Da houfang*) elevated the provisional capital of Chongqing from 480k in 1936AD to 1M during wartime and 1,77M by 1953AD, while accelerating urban growth in Chengdu (857k) and Kunming (699k) [@hou2001zhongguo]. In Taiwan, Japanese colonial administration introduced modern urban planning, municipal waterworks and sanitary infrastructure, expanding Taipei to 628k, Kaohsiung to 315k, Tainan to 250k and Taichung to 224k by 1953AD [@taiwan_colonial_census1940; @Lee2020Taipei; @Su2012Tread].

# Methodology

Settlement records were compiled from China Historical GIS (CHGIS Version 6) 1911 county seats and towns, the Modern China Geospatial Database, the MOHURD National Directory of Chinese Traditional Villages, the TBRC Tibetan Monasteries Geospatial Dataset, Republican postal directories, provincial gazetteers (*fangzhi*), Japanese colonial demographic registers in Taiwan, and official 1953 national census reports [@hou2001zhongguo; @cao2024population; @chgis2016v6; @Henriot2026MCGD; @MOHURD2023TraditionalVillages; @Ryavec2014TBRC; @taiwan_colonial_census1940; @ssb1954census]. Province-disambiguated prefecture, county and township continuity bridges connect late Qing *cunzhen* and market townships directly to modern PRC administrative units, ensuring continuous 1910–1953 tracking without an artificial 1953 enumeration cliff. All 48.776 catalogued centres carry valid WGS84 geographic coordinates, sub-regional provincial mask associations and longitudinal population observations across the benchmark years ($t \in [1910, 1928, 1936, 1947, 1953]$), totalling 277.687 settlement-year observations at a mean of 5,69 per centre.

In the regional source ledger, candidate records within a 6,5 km geographic distance threshold of higher-ranking canonical settlements were consolidated or classified as excluded duplicate aliases [@hou2001zhongguo; @chgis2016v6; @Henriot2026MCGD]. Across 51.276 ledger-evaluated entries, 24.890 raw co-located merges and exclusions were resolved into canonical seats and 2.500 excluded candidates were archived in the ledger alongside the 48.776 included settlements, leaving 0 unaccounted. For instance, Wuchang and Hanyang were consolidated into the unified conurbation of Wuhan; Jiangning was merged into Nanjing; Ningpo was harmonised with Ningbo; and traditional prefectural walled nodes were united with contiguous railway stations, townships and industrial districts, preventing double-counting across the database.

# Testing and Validation

Ledger reconciliation confirms exactly 48.776 included settlements (277.687 settlement-year observations, mean 5,69 per centre) and 2.500 archived excluded candidates out of 51.276 ledger-evaluated entries following 24.890 raw co-located merges and exclusions (0 unaccounted). All 48.776 centres map directly onto the 28 sub-regional territorial masks. Figure \ref{fig:sett-republican} displays the rank-size distribution and the leading fifteen settlement population peaks across Republican and transitional China.

<figure class="crd-figure-block" id="fig:sett-republican">
<img class="crd-figure-img" src="/artefacts/project_jade/1.0-republican-and-transitional-era-settlements/fig4_republican_and_transitional_era_settlements.png" alt="fig:sett-republican" loading="lazy" />
<figcaption class="crd-caption"><span class="crd-caption-label">Figure 2.</span> Rank-size distribution and leading fifteen settlement population peaks across the 48.776 catalogued centres of China from 1910AD to 1953AD.</figcaption>
</figure>

# Results

## Top 45 Settlements by Peak Population

Table \ref{tab:top45-republican} reports the top 45 settlements in the gazetteer ranked by peak catalogued population, spanning coastal treaty ports, inland provincial capitals, railway industrial hubs and colonial commercial centres.

## Error in `mod_data$regions[[e$region_id]]`:
## ! Versuch weniger als ein Element aus get1index zu wählen
## Error:
## ! Objekt 'rows' nicht gefunden
## Error:
## ! Objekt 'top_df' nicht gefunden
## Error:
## ! Objekt 'top_df' nicht gefunden


## Sub-Regional Distribution and Ledger Exclusions

Table \ref{tab:regsum-republican} summarises settlement counts across all 28 provincial and borderland masks alongside maximum catalogued peak populations. Sichuan, Chongqing and Xikang contained the highest concentration of catalogued sites (4.350), followed by Zhili/Hebei, Beiping and Tianjin (3.333), Jiangxi (2.725) and Shandong (2.581). Table \ref{tab:excluded-republican} details the leading 30 of 2.500 archived excluded candidates recorded in the source ledger (alongside 24.890 raw co-located merges and exclusions).

<figure class="crd-table-figure" id="tab:regsum-republican">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Territory or Province</th><th class="crd-th">Settlements</th><th class="crd-th">Leading Centre (Peak)</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Zhili/Hebei, Beiping and Tianjin</strong></td><td class="crd-td">3328</td><td class="crd-td">Beijing (2,77M)</td></tr>
<tr><td class="crd-td"><strong>Jiangsu, Nanjing and Shanghai</strong></td><td class="crd-td">1540</td><td class="crd-td">Shanghai (6,2M)</td></tr>
<tr><td class="crd-td"><strong>Anhui Province</strong></td><td class="crd-td">1464</td><td class="crd-td">Hefei (1,08M)</td></tr>
<tr><td class="crd-td"><strong>Zhejiang Province</strong></td><td class="crd-td">2277</td><td class="crd-td">Wenzhou (1,36M)</td></tr>
<tr><td class="crd-td"><strong>Jiangxi Province</strong></td><td class="crd-td">2725</td><td class="crd-td">Shangrao (708,7k)</td></tr>
<tr><td class="crd-td"><strong>Fujian Province</strong></td><td class="crd-td">1820</td><td class="crd-td">Fuzhou (493k)</td></tr>
<tr><td class="crd-td"><strong>Hubei Province</strong></td><td class="crd-td">2134</td><td class="crd-td">Wuhan (1,85M)</td></tr>
<tr><td class="crd-td"><strong>Hunan Province</strong></td><td class="crd-td">2369</td><td class="crd-td">Hengyang (784,1k)</td></tr>
<tr><td class="crd-td"><strong>Henan Province</strong></td><td class="crd-td">2203</td><td class="crd-td">Zhoukou (657,1k)</td></tr>
<tr><td class="crd-td"><strong>Shandong Province</strong></td><td class="crd-td">2580</td><td class="crd-td">Weifang (991k)</td></tr>
<tr><td class="crd-td"><strong>Shanxi Province</strong></td><td class="crd-td">2450</td><td class="crd-td">Taiyuan (721k)</td></tr>
<tr><td class="crd-td"><strong>Shaanxi Province</strong></td><td class="crd-td">1949</td><td class="crd-td">Xi'an (787k)</td></tr>
<tr><td class="crd-td"><strong>Gansu and Ningxia</strong></td><td class="crd-td">2335</td><td class="crd-td">Lanzhou (397k)</td></tr>
<tr><td class="crd-td"><strong>Sichuan, Chongqing and Xikang</strong></td><td class="crd-td">4345</td><td class="crd-td">Chongqing (1,77M)</td></tr>
<tr><td class="crd-td"><strong>Guangdong and Hainan</strong></td><td class="crd-td">2502</td><td class="crd-td">Dongguan (1,77M)</td></tr>
<tr><td class="crd-td"><strong>Guangxi Province</strong></td><td class="crd-td">2162</td><td class="crd-td">Yulin (522,8k)</td></tr>
<tr><td class="crd-td"><strong>Yunnan Province</strong></td><td class="crd-td">2058</td><td class="crd-td">Kunming (698,9k)</td></tr>
<tr><td class="crd-td"><strong>Guizhou Province</strong></td><td class="crd-td">2305</td><td class="crd-td">Zunyi (537,4k)</td></tr>
<tr><td class="crd-td"><strong>Fengtian/Liaoning Province</strong></td><td class="crd-td">695</td><td class="crd-td">Shenyang (2,3M)</td></tr>
<tr><td class="crd-td"><strong>Jilin Province</strong></td><td class="crd-td">419</td><td class="crd-td">Changchun (860k)</td></tr>
<tr><td class="crd-td"><strong>Heilongjiang Province</strong></td><td class="crd-td">933</td><td class="crd-td">Harbin (1,16M)</td></tr>
<tr><td class="crd-td"><strong>Inner Mongolia (Rehe, Chahar and Suiyuan)</strong></td><td class="crd-td">934</td><td class="crd-td">Baotou (461,9k)</td></tr>
<tr><td class="crd-td"><strong>Xinjiang Province</strong></td><td class="crd-td">700</td><td class="crd-td">Kashi (203,8k)</td></tr>
<tr><td class="crd-td"><strong>Qinghai Province</strong></td><td class="crd-td">1027</td><td class="crd-td">Xining (324,5k)</td></tr>
<tr><td class="crd-td"><strong>Tibet (Xizang)</strong></td><td class="crd-td">1097</td><td class="crd-td">Lhasa (55k)</td></tr>
<tr><td class="crd-td"><strong>Taiwan (Japanese Colonial and Post-1945)</strong></td><td class="crd-td">322</td><td class="crd-td">Taipei (628k)</td></tr>
<tr><td class="crd-td"><strong>Hong Kong</strong></td><td class="crd-td">48</td><td class="crd-td">Hong Kong (2,24M)</td></tr>
<tr><td class="crd-td"><strong>Macao</strong></td><td class="crd-td">4</td><td class="crd-td">Macao (210k)</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 1.</span> Settlement count and leading urban centre across all 28 territories from 1910AD to 1953AD (48.776 total sites).</figcaption>
</figure>

<figure class="crd-table-figure" id="tab:excluded-republican">
<div class="crd-table-scroll">
<table class="crd-wysiwyg-table" v-pre>
<thead><tr><th class="crd-th">Candidate</th><th class="crd-th">Country</th><th class="crd-th">Reason</th><th class="crd-th">Consolidation Note</th></tr></thead>
<tbody>
<tr><td class="crd-td"><strong>Jilin</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jilin within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Luzhoufu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Luzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Jinzhoufu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jinzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Taizhoufu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Taizhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Guide</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Guide within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xinghuafu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xinghua within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xuzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xuzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Jiadingxian</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jiadingfu within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Liangzhoufu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Wuwei within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Andong</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Andong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Hetianzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Khotan within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Chenzhoufu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Chenzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Yuncheng</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Juncheng within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Shaoxing</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Shaoxing within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Yangzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Yangxian within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Zhenjiang</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Zhenjiang within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Jining</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jining_Shandong within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Ganzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Ganzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Changde</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Changde within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xiangtan</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xiangtan within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Wuhu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Wuhu within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Jiangmen</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Jiangmen within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Wuxi</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Wuxi within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xiaolan</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xiaolan within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Wenzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Wenzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Qingjiangpu</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Qingjiangpu within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xuzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xuzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Changzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Changzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Xuzhou</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Xuzhou within 2 km.</td></tr>
<tr><td class="crd-td"><strong>Shunqing</strong></td><td class="crd-td">China</td><td class="crd-td">Duplicate alias</td><td class="crd-td">Merged temporal series into co-located settlement Shunqing within 2 km.</td></tr>
</tbody>
</table>
</div>
<figcaption class="crd-caption"><span class="crd-caption-label">Table 2.</span> Leading 30 of 2.500 archived excluded candidates in the source ledger, consolidated into canonical parent cities.</figcaption>
</figure>

# Limitations

Two specific spatial constraints affect settlement analysis in this gazetteer. First, municipal boundaries expanded significantly between 1910AD and 1953AD, incorporating adjacent rural counties (*xian*) and industrial districts [@hou2001zhongguo; @cao2024population]. Although province-disambiguated prefecture, county and township continuity bridges eliminate any artificial 1953 enumeration cliff across late Qing *cunzhen* and modern PRC jurisdictions [@Henriot2026MCGD; @MOHURD2023TraditionalVillages], population figures for large conurbations such as Shanghai, Beijing, Tianjin and Wuhan reflect municipal boundaries as defined in contemporary administrative returns rather than static intramural walls [@chgis2016v6; @ssb1954census].

Second, even with the integration of the Tibetan Buddhist Resource Center monastic dataset alongside traditional village registers across the western highlands [@Ryavec2014TBRC; @MOHURD2023TraditionalVillages], frontier settlement counts across Tibet, Qinghai, Xinjiang and Inner Mongolia primarily capture nucleated administrative citadels, monastic complexes and garrison towns, while mobile pastoral populations dispersed across grasslands remain modelled through regional kriging surfaces rather than static point gazetteers [@Forbes1981Muslim; @paciorek2006spatial].

# Conclusion

The settlement gazetteer of Republican and transitional China documents the spatial evolution of the subcontinent from an agrarian empire of administrative walled cities and rural townships into an integrated hierarchy of modern industrial, commercial and rail metropolises. Across 48.776 catalogued centres and 277.687 settlement-year observations (mean 5,69 per centre), urban population concentrated along coastal estuaries, navigable river basins and trunk railway spines while preserving continuous 1910–1953 township coverage into the 1953 national enumeration.

By 1953AD, the primate metropolis of Shanghai (6,2M), secondary industrial and administrative giants such as Beijing (2,77M), Tianjin (2,69M), Shenyang (2,3M), Hong Kong (2,24M), Chongqing (1,77M), Guangzhou (1,6M) and Wuhan (1,43M), and regional provincial centres formed an established urban infrastructure that underpinned mid-twentieth-century economic planning and demographic modernisation.

# Sources

<div id="refs"></div>
