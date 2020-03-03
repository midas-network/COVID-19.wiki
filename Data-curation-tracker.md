
# Curation status

The curation tracking table keeps track of the data available or in the process of being published in the repository by country and by source. The table also contains information on the different formats available for each data set and the extraction status allows you to know if the data are currently extracted from the original file format (often PDF) into CSV (or other formats if necessary). A dictionary of the different curation and extraction status is available under the table. 

We encourage everybody who wants to contribute to the repository to send resources not yet listed or not yet extracted so we can add it to our workflow to avoid duplication.
Contributions can be made by submitting an Issue, a Pull-request or by sending an email to the MIDAS Coordination Center; please find more information [here](https://github.com/midas-network/COVID-19/wiki/Information-for-Contributors).

## Curation tracking table

### Dictionary:

#### Curation status

|Status Name|Definition|
|---|--------------|
|not started|No data collected yet |
|data review|Data reviewed to check information|
|data processing|Data extracted and transformed into another format if necessary|
|metadata entry|Create metadata and request missing information if necessary|
|published|Integrated into the repository|
|daily update|Integrated into the repository, data, and metadata are updated everyday|
|not updated|Integrated into the repository but has not been updated|
|notes|details on the extraction progress or curation status|

#### Extraction status

Extraction of the information in another format (preferential format will be CSV)

|Status Name|Definition|
|---|--------------|
|not started|Information is available and published in another format but has not been yet extracted in CSV format|
|in process|Information is available and published in another format and are in the process of being extracted in a CSV format|

### Tracking table

|Country|Collection|Source_url|Format|Curation_status|Extraction_status|Notes|
|--|--|---------|--|---|---|---|
|Australia|moh_situation_updates|[Australia Ministry of Health](https://www.health.gov.au/news/health-alerts/novel-coronavirus-2019-ncov-health-alert)|PDF|data processing|not started||
|Australia|queensland_gov_situation_updates|[Queensland Government of Health](https://www.health.qld.gov.au/news-events/health-alerts/novel-coronavirus)|PDF|not started|not started||
|Austria|moh_situation_updates|[Austria Ministry of Health](https://www.sozialministerium.at/Themen/Gesundheit/Uebertragbare-Krankheiten/Infektionskrankheiten-A-Z/Neuartiges-Coronavirus.html)|NA|not started|not started|NA||
|Belgium|moh_situation_updates|[Belgium Ministry of Health](https://www.info-coronavirus.be/)|PDF|not started|NA||
|Brazil|moh_press_release|[Brazil Ministry of Health](https://www.saude.gov.br/component/tags/tag/coronavirus)|PDF|not started|not started||
|Cambodia|moh_situation_updates|[Cambodia Ministry of Heath CDC department](http://www.cdcmoh.gov.kh/448-1-2019-ncov)|PDF and TXT|not updated|NA||
|Canada|ontario_situation_updates|[Ontario Minitry of Heath](https://www.ontario.ca/page/2019-novel-coronavirus-2019-ncov#section-0)|PDF and CSV|daily update|in process||
|Canada|moh_situation_updates|[Canada Minitry of Heath](https://www.canada.ca/en/public-health/services/diseases/2019-novel-coronavirus-infection.html)|PDF and CSV|not started|not started||
|Canada|bc_situation_updates|[British Columbia Gov. News](https://news.gov.bc.ca/Search?q=coronavirus)|PDF|not started|NA||
|China|cumulative_cases_DXY|[DXY.cn](https://ncov.dxy.cn/ncovh5/view/pneumonia)|CSV|daily update|NA||
|China|daily_cases_chinacdc_EN|[China CDC](http://2019ncov.chinacdc.cn/2019-nCoV/)|CSV|daily update|NA||
|China|daily_cases_chinacdc_ZH|[China CDC](http://2019ncov.chinacdc.cn/2019-nCoV/)|CSV|daily update|NA||
|China|death_count_imperial_college|[Imperial College London](https://www.imperial.ac.uk/mrc-global-infectious-disease-analysis/news--wuhan-coronavirus/)|CSV|published|NA||
|China|daily_cases_tencent_en|[Tencent](https://news.qq.com/zt2020/page/feiyan.htm)|CSV|metadata entry|NA||
|China|daily_cases_ceid|[UGA Center for the Ecology of Infectious Diseases](https://2019-coronavirus-tracker.com/data.html)|CSV|data review|NA||
|China|china_intervention_ceid|[UGA Center for the Ecology of Infectious Diseases](https://2019-coronavirus-tracker.com/data.html)|CSV|data review|NA||
|China|travel_advise_ceid|[UGA Center for the Ecology of Infectious Diseases](https://2019-coronavirus-tracker.com/data.html)|CSV|data review|NA||
|China|daily_cases_nihfogarty_province|[NIH Fogarty line list](https://docs.google.com/spreadsheets/d/1jS24DjSPVWa4iuxuD4OAXrE3QeI8c9BC1hSlqr-NMiU/edit#gid=0)|CSV|data processing|NA||
|China|daily_cases_nihfogarty_prefecture|[NIH Fogarty Spatial Case Distribution](https://docs.google.com/spreadsheets/d/1fefflHro7ZKu7P9JWETq20WPgLDjH-D8J8zk7J4J9Tg/edit?usp=sharing_eip&ts=5e323f8b)|CSV|data processing|NA||
|China|linelist_shaanxi_nihfogarty|[NIH Fogarty line list](https://docs.google.com/spreadsheets/d/1fefflHro7ZKu7P9JWETq20WPgLDjH-D8J8zk7J4J9Tg/edit?ts=5e323f8b#gid=2105141221)|CSV|data processing|NA||
|China|linelist_beijin_nihfogarty|[NIH Fogarty line list](https://docs.google.com/spreadsheets/d/1fefflHro7ZKu7P9JWETq20WPgLDjH-D8J8zk7J4J9Tg/edit?ts=5e323f8b#gid=2105141221)|CSV|data processing|NA||
|China|linelist_tianjin_nihfogarty|[NIH Fogarty line list](https://docs.google.com/spreadsheets/d/1fefflHro7ZKu7P9JWETq20WPgLDjH-D8J8zk7J4J9Tg/edit?ts=5e323f8b#gid=2105141221)|CSV|data processing|NA||
|China|dataset_luo-et-al_202002|[The role of absolute humidity on transmission rates of the COVID-19 outbreak](https://doi.org/10.1101/2020.02.12.20022467)|CSV|published|NA||
|Croatia|public_health_institute|[Croatia Public Health Institute](https://www.hzjz.hr/medunarodna-istrazivanja/koronavirus-najnoviji-podatci/)|NA|not started|not started|NA||
|Europeean Union|ecdc_situation_update|[European CDC](https://www.ecdc.europa.eu/en/cases-2019-ncov-eueea)|CSV|published|NA||
|Egypt|NA|NA|NA|not started|NA||
|Finland|healthinstitute_situation_updates|[Finland Institute of Health and Welfare](https://thl.fi/en/web/infectious-diseases/what-s-new/coronavirus-covid-19-latest-updates)|NA|not started|NA||
|Finland|healthinstitute_press|[Finland Institute of Health and Welfare Press](https://thl.fi/fi/web/infektiotaudit-ja-rokotukset/ajankohtaista/infektio-ja-rokotusuutiset/uutisia-aiheesta-koronavirus-covid-19)|NA|not started|NA||
|France|moh_press_release|[France Ministry of Heath](https://solidarites-sante.gouv.fr/actualites/presse/communiques-de-presse/?annee=2020&max_articles=20)|PDF|data processing|not started||
|France|moh_situation_update|[France National Public Health Agency](https://www.santepubliquefrance.fr/maladies-et-traumatismes/maladies-et-infections-respiratoires/infection-a-coronavirus/articles/covid-19-situation-epidemiologique-en-france)|PDF|data processing|not started||
|France|moh_press_release|[France National Public Health Agency Press](https://www.santepubliquefrance.fr/maladies-et-traumatismes/maladies-et-infections-respiratoires/infection-a-coronavirus/articles/infection-au-nouveau-coronavirus-sars-cov-2-covid-19-france-et-monde)|PDF|not started|NA||
|Germany|moh_press_release|[Bayern Ministry of Health Press Release ](https://www.stmgp.bayern.de/ministerium/presse/pressemitteilungen/)|PDF|not started|NA||
|Germany|rki_situstion_update|[Robert Koch Institut](https://www.rki.de/DE/Content/InfAZ/N/Neuartiges_Coronavirus/Fallzahlen.html)|PDF or CSV|not started|not started||
|Global|line_listings_imperial_college|NA|CSV|integrated|NA||
|Global|line_listings_nihfogarty|[NIH Fogarty line list](https://docs.google.com/spreadsheets/d/1jS24DjSPVWa4iuxuD4OAXrE3QeI8c9BC1hSlqr-NMiU/edit#gid=0)|CSV|daily update|NA|Published only if the data are updated|
|Global|line_listings_oxford|[Oxford line list](https://docs.google.com/spreadsheets/d/1itaohdPiAeniCXNlntNztZ_oRvjh0HsGuJXUJWET008/edit#gid=0)|CSV|published|NA||
|Global|line_listings_oxford_github|[Oxford line list github](https://github.com/beoutbreakprepared/nCoV2019)|link to GitHub|published|NA||
|Global|case_count_timeline_jhucsse_github|[JHU Center for Systems Science and Engineering](https://github.com/CSSEGISandData/2019-nCoV)|link to GitHub|metadata entry|NA||
|Global|timeline_ceid|[UGA Center for the Ecology of Infectious Diseases](https://2019-coronavirus-tracker.com/data.html)|CSV|data review|NA||
|Global|line_listings_hopkins|[Hopking line list](https://docs.google.com/spreadsheets/d/1lA1Q73U6PhWMmnuZlTfooYjKKQsYUn7x5NrL1Oxi8vw/edit#gid=0)|CSV|metadata entry|NA||
|Greece|moh_press-release|[Greece Ministry of Health Press](https://www.moh.gov.gr/articles/ministry/grafeio-typoy/press-releases?page=1)|NA|not started|not started|NA||
|Hong Kong|doh_situation_updated|[Hong Kong Department of Health](https://www.chp.gov.hk/files/pdf/enhanced_sur_pneumonia_wuhan_eng.pdf)|PDF|daily update|in process||
|India|moh_press_release|[India Ministry of Heath](https://pib.gov.in/newsite/pmreleases.aspx?mincode=31)|PDF|not started|NA||
|Italy|moh_situation_update|[Italy Ministry of Health](http://www.salute.gov.it/portale/nuovocoronavirus/dettaglioContenutiNuovoCoronavirus.jsp?lingua=italiano&id=5351&area=nuovoCoronavirus&menu=vuoto)|PDF|data processing|not started||
|Italy|moh_press_release|[Italy Ministry of Health Press](http://www.salute.gov.it/portale/nuovocoronavirus/archivioNotizieNuovoCoronavirus.jsp)|PDF|data processing|not started||
|Italy|piemonte_situation_update|[Italy Piemonte Region](https://www.regione.piemonte.it/web/pinforma/notizie/coronavirus-gli-aggiornamenti-dalla-regione-piemonte)|PDF|data processing|not started||
|Italy|lombardia_situation_update|[Italy Lombardia Region](https://www.lombardianotizie.online/coronavirus-casi-lombardia/)|PDF|data processing|not started||
|Iran|NA|NA|NA|not started|NA||
|Israel|moh_press_release|[Israel Ministry of Health Press](https://www.health.gov.il/NewsAndEvents/SpokemanMesseges/Pages/Messeges.aspx)|NA|not started|not started|NA||
|Japan|moh_situation_update|[Japan Ministry of Health](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/newpage_00032.html)|PDF or CSV|data processing|not started|NA||
|Malaysia|moh_situation_update|[Malaysia Ministry of Health](http://www.moh.gov.my/index.php/pages/view/2019-ncov-wuhan)|PDF or CSV|not started|not started||
|Malaysia|moh_press_release|[Malaysia Ministry of Health Press](http://www.moh.gov.my/index.php/pages/view/2019-ncov-wuhan-kenyataan-akhbar)|PDF|not started|not started||
|Nepal|moh_situation_reports|[Nepal Ministry of Health](https://heoc.mohp.gov.np/update-on-novel-corona-virus-2019_ncov/)|PDF|not started|not started||
|Netherland|moh_press_release|[Netherland Ministry of Health Press](https://www.government.nl/topics/coronavirus-covid-19/news)|PDF|not started|NA|NA||
|Norway|public_health_institute|[Norway Public Health Institute](https://www.fhi.no/en/id/infectious-diseases/coronavirus/)|NA|not started|not started|NA||
|Philippines|moh_situation_updates|[Philippines Ministry of Health](https://www.doh.gov.ph/2019-nCov/situational-report)|JPG|not started|not started||
|Russian Federation|NA|NA|NA|not started|NA||
|Singapore|moh_situation_update|[Singapore Ministry of Health](https://www.moh.gov.sg/2019-ncov-wuhan)|PDF|data processing|not started||
|Singapore|moh_press_release|[Singapore Ministry of Health Press](https://www.moh.gov.sg/news-highlights/)|PDF|data processing|not started||
|South Korea|confirmed_cases_movement|[South Korea CDC](http://ncov.mohw.go.kr/bdBoardList.do?brdId=1&brdGubun=12)|PDF|daily update|not started||
|South Korea|kcdc_press_releases_en|[South Korea CDC](https://www.cdc.go.kr/board/board.es?mid=a30402000000&bid=0030)|PDF|not updated|not started||
|South Korea|line_listings_park_github|[GitHub repository](https://github.com/parksw3/COVID19-Korea)|link to GitHub|published|not started||
|Spain|moh_situation_update|[Spain Minsitry of Health](https://www.mscbs.gob.es/profesionales/saludPublica/ccayes/alertasActual/nCov-China/situacionActual.htm)|PDF|not started|not started|only available in Spanish|
|Sri Lanka|moh_press-release|[Sri Lanka Ministry of Health](http://www.health.gov.lk/moh_final/sinhala/news_read_more.php?id=812)|NA|not started|not started|NA||
|Sweden|moh_situation_update|[Sweden Ministry of Health](https://www.folkhalsomyndigheten.se/smittskydd-beredskap/utbrott/aktuella-utbrott/covid-19/aktuellt-epidemiologiskt-lage/)|NA|not started|not started|NA||
|Sweden|moh_press_release|[Sweden Ministry of Health Press](https://www.folkhalsomyndigheten.se/nyheter-och-press/nyhetsarkiv/2020/)|NA|not started|not started|NA||
|Switzerland|moh_situation_update|[Switzerland Ministry of health](https://www.bag.admin.ch/bag/en/home/krankheiten/ausbrueche-epidemien-pandemien/aktuelle-ausbrueche-epidemien/novel-cov.html#1001132033)|NA|not started|not started|NA||
|Taiwan|tcdc_situation_updates|[Taiwan CDC](https://www.cdc.gov.tw/En/Bulletin/List/)|PDF|not started|NA||
|Thailand|moh_situation_updates|[Thailand Ministry of Health](https://ddc.moph.go.th/viralpneumonia/eng/situation.php)|PDF|daily update|not started||
|Thailand|moh_situation_updates_TH|[Thailand Ministry of Health](https://ddc.moph.go.th/viralpneumonia/situation.php)|PDF|daily update|not started||
|United Arab Emirates|NA|NA|NA|not started|NA||
|United Kingdom|moh_press_release|[UK Ministry of Health](https://www.gov.uk/search/all?parent=department-of-health-and-social-care&keywords=covid-19&organisations%5B%5D=department-of-health-and-social-care&order=relevance)|PDF|not started|NA||
|United States|cdc_persons_under_investigation|[US CDC](https://www.cdc.gov/coronavirus/2019-ncov/cases-in-us.html)|CSV|metadata entry|in process||
|Vietnam|moh_situation_update|[Vietnam Ministry of Health](https://ncov.moh.gov.vn/)|PDF|not started|not started||
|Vietnam|moh_timeline|[Vietnam Ministry of Health Timeline](https://ncov.moh.gov.vn/web/guest/dong-thoi-gian?p_p_id=101_INSTANCE_iEPhEhL1XSde&p_p_lifecycle=0&p_p_state=normal&p_p_mode=view&p_p_col_id=_118_INSTANCE_IrnCPpeHzQ4m__column-1&p_p_col_count=1&_101_INSTANCE_iEPhEhL1XSde_delta=30&_101_INSTANCE_iEPhEhL1XSde_keywords=&_101_INSTANCE_iEPhEhL1XSde_advancedSearch=false&_101_INSTANCE_iEPhEhL1XSde_andOperator=true&p_r_p_564233524_resetCur=false&_101_INSTANCE_iEPhEhL1XSde_cur=1)|PDF|not started|not started||
|WHO|disease_outbreak_new|[WHO outbreaks news](https://www.who.int/csr/don/archive/disease/novel_coronavirus/en/)|PDF|not updated|not started||
|WHO|novel_coronavirus_situation_reports|[WHO situation reports](https://www.who.int/emergencies/diseases/novel-coronavirus-2019/situation-reports)|PDF|daily update|in process|Done until 1st of February|
|WHO|case_count|[WHO dashboard](http://who.maps.arcgis.com/apps/opsdashboard/index.html#/c88e37cfc43b4ed3baf977d77e4a0667 )|CSV|metadata entry|NA||
