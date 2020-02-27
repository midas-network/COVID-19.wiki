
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
|Australia|moh_situation_updates|[Australia Ministry of Health](https://www.health.gov.au/news/health-alerts/novel-coronavirus-2019-ncov-health-alert)|PDF|not started|not started||
|Belgium|moh_situation_updates|[Belgium Ministry of Health](https://www.info-coronavirus.be/)|NA|not started|NA||
|Cambodia|moh_situation_updates|[Cambodia Ministry of Heath CDC department](http://www.cdcmoh.gov.kh/448-1-2019-ncov)|PDF and TXT|not updated|not started||
|Canada|ontario_situation_updates|[Ontario Minitry of Heath](https://www.ontario.ca/page/2019-novel-coronavirus-2019-ncov#section-0)|PDF and CSV|daily update|in process||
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
|Europeean Union|ecdc_situation_update|[European CDC](https://www.ecdc.europa.eu/en/cases-2019-ncov-eueea)|PDF and CSV|data processing|in process||
|Egypt|NA|NA|NA|not started|NA||
|Finland|healthinstitute_situation_updates|[Finland Institute of Health and Welfare](https://thl.fi/en/web/infectious-diseases/what-s-new/coronavirus-covid-19-latest-updates)|NA|not started|NA||
|France|moh_pressrelease|[France Ministry of Heath](https://solidarites-sante.gouv.fr/actualites/presse/communiques-de-presse/?annee=2020&max_articles=20)|PDF|data processing|not started||
|France|moh_situation_update|[France National Public Health Agency](https://www.santepubliquefrance.fr/maladies-et-traumatismes/maladies-et-infections-respiratoires/infection-a-coronavirus/articles/covid-19-situation-epidemiologique-en-france)|PDF|data processing|not started||
|Germany|moh_press_release|[Bayern Ministry of Health Press Release ](https://www.stmgp.bayern.de/ministerium/presse/pressemitteilungen/)|NA|not started|NA||
|Global|line_listings_imperial_college|NA|CSV|integrated|NA||
|Global|line_listings_nihfogarty|[NIH Fogarty line list](https://docs.google.com/spreadsheets/d/1jS24DjSPVWa4iuxuD4OAXrE3QeI8c9BC1hSlqr-NMiU/edit#gid=0)|CSV|daily update|NA|Published only if the data are updated|
|Global|line_listings_oxford|[Oxford line list](https://docs.google.com/spreadsheets/d/1itaohdPiAeniCXNlntNztZ_oRvjh0HsGuJXUJWET008/edit#gid=0)|CSV|published|NA||
|Global|line_listings_oxford_github|[Oxford line list github](https://github.com/beoutbreakprepared/nCoV2019)|link to GitHub|published|NA||
|Global|case_count_timeline_jhucsse_github|[JHU Center for Systems Science and Engineering](https://github.com/CSSEGISandData/2019-nCoV)|link to GitHub|metadata entry|NA||
|Global|timeline_ceid|[UGA Center for the Ecology of Infectious Diseases](https://2019-coronavirus-tracker.com/data.html)|CSV|data review|NA||
|Global|line_listings_hopkins|[Hopking line list](https://docs.google.com/spreadsheets/d/1lA1Q73U6PhWMmnuZlTfooYjKKQsYUn7x5NrL1Oxi8vw/edit#gid=0)|CSV|metadata entry|NA||
|Hong Kong|doh_situation_updated|[Hong Kong Department of Health](https://www.chp.gov.hk/files/pdf/enhanced_sur_pneumonia_wuhan_eng.pdf)|PDF|daily update|in process||
|India|NA|NA|NA|not started|NA||
|Italy|NA|NA|NA|not started|NA||
|Iran|NA|NA|NA|not started|NA||
|Japan|NA|NA|NA|not started|NA||
|Malaysia|NA|NA|NA|not started|NA||
|Nepal|NA|NA|NA|not started|NA||
|Philippines|NA|NA|NA|not started|NA||
|Russian Federation|NA|NA|NA|not started|NA||
|Singapore|moh_situation_update|[Singapore Ministry of Health](https://www.moh.gov.sg/2019-ncov-wuhan)|PDF|data processing|not started||
|South Korea|confirmed_cases_movement|[South Korea CDC](http://ncov.mohw.go.kr/bdBoardList.do?brdId=1&brdGubun=12)|PDF|daily update|not started||
|South Korea|kcdc_press_releases_en|[South Korea CDC](https://www.cdc.go.kr/board/board.es?mid=a30402000000&bid=0030)|PDF|not updated|not started||
|South Korea|line_listings_park_github|[GitHub repository](https://github.com/parksw3/COVID19-Korea)|link to GitHub|published|not started||
|Spain|NA|NA|NA|not started|NA||
|Sri Lanka|NA|NA|NA|not started|NA||
|Sweden|NA|NA|NA|not started|NA||
|Taiwan|tcdc_situation_updates|[Taiwan CDC](https://www.cdc.gov.tw/En/Bulletin/List/)|PDF|not started|NA||
|Thailand|moh_situation_updates|[Thailand Ministry of Health](https://ddc.moph.go.th/viralpneumonia/eng/situation.php)|PDF|daily update|not started||
|Thailand|moh_situation_updates_TH|[Thailand Ministry of Health](https://ddc.moph.go.th/viralpneumonia/situation.php)|PDF|daily update|not started||
|United Arab Emirates|NA|NA|NA|not started|NA||
|United Kingdom|NA|NA|NA|not started|NA||
|United States|cdc_persons_under_investigation|[US CDC](https://www.cdc.gov/coronavirus/2019-ncov/cases-in-us.html)|CSV|metadata entry|in process||
|Vietnam|NA|NA|NA|not started|NA||
|WHO|disease_outbreak_new|[WHO outbreaks news](https://www.who.int/csr/don/archive/disease/novel_coronavirus/en/)|PDF|not updated|not started||
|WHO|novel_coronavirus_situation_reports|[WHO situation reports](https://www.who.int/emergencies/diseases/novel-coronavirus-2019/situation-reports)|PDF|daily update|in process|Done until 1st of February|
|WHO|case_count|[WHO dashboard](http://who.maps.arcgis.com/apps/opsdashboard/index.html#/c88e37cfc43b4ed3baf977d77e4a0667 )|CSV|metadata entry|NA||
