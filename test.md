- Key definitions
  -
oo&quot;Communities: &quot;—Tthroughout the
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T11:47:00&#39;DD
NOTE: &#39;I see both CCB and CBD in this doc; I forget if you meant to do this or if you&#39;re still settling on one or the other. If it&#39;s the latter, I like CBD (CA burden of disease), just like GBD (global burden of disease). Tried to find and correct CCB everywhere below under that assumption.&#39;]
CCBD, communities are defined by &quot;Medical Service Study Areas (MSSAs)&quot;, a unique California geographic designation, based on aggregation of census tracts, constructed by the California Office of Statewide Health Planning and Development (OSHPD) with each decennial census [CHHS/OSHPD/MSSA](https://oshpd.maps.arcgis.com/home/item.html?id=a20100c4bf374bd081bb49b82cbaaac3#overview). MSSAs provide the CBDCB with a good surrogate for &quot;communities&quot; because:

    -
(1) there are 542 MSSAs for the 2010 census, providing much more geographic granularity than the 58 California counties,and
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-19T14:57:00&#39;DD
NOTE: &#39;Notwithstanding the Orwellian Newspeak of CDPH, in which we are to avoid &quot;but!&quot;&#39;]
butmuch greater numerical/statistical stability than the 8000+ California 2010 census tracts, and
    -
 (2),
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-19T15:08:00&#39;DD
NOTE: &#39;?&#39;]
as much as possible, they are aligned with &quot;communities&quot; in the important sense of geographic, cultural, and sociodemographic similarities (although —this is generally more true for urban then rural MSSAs, because of the larger size of MSSAs in rural areas), and
    - (3) the names associated   with each MSSA haves some resonance in many cases with local ideas of &quot;community.&quot; as noted above.

Although not yet    implemented
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH&#39;
ON &#39;2018-09-19T14:59:00&#39;DD
NOTE: &#39;CCB?&#39;]
in the CBD in a fully automated fashion, users canwork with the CCB project team to provider their own list ofcreate their own customized communities—based on designated census tracts---and these can easily be brought into a local, or even statewide implementation of the CBDCB.

-
  - Social Determinants of Health: [need short prose here]

- Data and other key inputs:
  - Death data
    - Provided by California Department of Health (CDPH), Center for Health Statistics and Informatics (CHSI) [CDPH/CHSI/Death Files](https://www.cdph.ca.gov/Programs/CHSI/Pages/Data-Applications.aspx) (with key information and differences about these files [here)](https://www.cdph.ca.gov/Programs/CHSI/CDPH%20Document%20Library/HIRS-Comparison%20of%20CA%20Death%20Data%20Sources.pdf).
      - &quot;Death Static Master Files&quot;&quot;DSMF&quot; files for 2000 to 2004 and &quot;California Comprehensive Death Files&quot;&quot;CCDF&quot; files for 2005-2015. Information on files [here](https://www.cdph.ca.gov/Programs/CHSI/CDPH%20Document%20Library/HIRS-Comparison%20of%20CA%20Death%20Data%20Sources.pdf).
      - We attempted to examine causes of death for California residents only. A death record was considered to be of a California residentInclusion was based on field &quot;71, RESIDENCE STATE/PROVINCE&quot; for 2005-2015 data and on field &quot;46 STATE OF RESIDENCE&quot; for 2001-2004 data. A tiny fraction of these records geocoded to locations outside of California, and others had anomalies suggesting the possibility that the residence was not in  Efforts are ongoing to address these issues. However, the number of such anomalies is so relatively minuscule, such that they are extraordinarily unlikely to have any impact on observed patterns and trends.
      -
County was based on field &quot;62,
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T11:41:00&#39;DD
NOTE: &#39;Not &quot;Decedent&#39;s Final…?&#39;]
Final Decedent&#39;s County of Residence Based on City/State (NCHS Code)&quot; for 2011-2015 data and on field &quot;35, Place of Decedent&#39;s Residence&quot; for 2001-2004 data; except as wherewhen modified as noted in &quot;Census Tract Data Issues&quot; below.
      - Prior to CCB project receipt of these death data, CHSI staff geocodeding the data using ….. For the years where the CBDCB uses these data for census tract and (and therefore community) geographies (, 2011-2015), a high percentage of records geocoded to a valid census tract (9X.X% to 9X.X%)—the remaining records contained invalid addresses and/or other anomalies.
      - Other data coding and cleaning issues:

-
  - Social Determinants of Health (SDOH)
    - The CBDCB currently contains a small, exploratory set of SDOH variables extracted from the [California Healthy Places Index (HPI)](https://healthyplacesindex.org/) (publically available files at [HPI](https://healthyplacesindex.org/data-reports/)). The CBD Our short term road-map includes a plan to extract SDOH data directly from US Census / American Community Survey API (URL) using the [R tidycensus package](https://walkerke.github.io/tidycensus/). Of note, related publicly available data for all census tracts in the United States can be downloaded from the CDC/ASTDR Social Vulnerability Index (SVI) project at [CDC/ASTDR/SVI](https://svi.cdc.gov/SVIDataToolsDownload.html).

-
  - Population data
    - For census tracts (and therefore communities) population denominator data are based on the American Community Survey ([https://www.census.gov/programs-surveys/acs/guidance.html](https://www.census.gov/programs-surveys/acs/guidance.html)) 5-year extracts (tables B01001\_001E, B01001\_002E, and B01001\_026E) using the 5-year period corresponding to the 5-year tract/community data being analyzed in the CBD (i.e. currently 2011-2015 death data, therefore using the 2015 ACS data, which covers 2011-2015).  Community population data are generated by aggregating these census data up to the community level.
    - ACS data are extracted directly from the Census/ACS API (Application Program Interface) using the [R tidycensus package](https://walkerke.github.io/tidycensus/).
    - For counties, population denominator data are based on [estimates from the California Department of Finances (DOF)](http://www.dof.ca.gov/Forecasting/Demographics/Estimates/), and are downloaded directly via API from the [gov Open Data Portal](https://data.ca.gov/) here [CHHS/DOF/Open Data](https://data.ca.gov/dataset/california-population-projection-county-age-gender-and-ethnicity).

- GIS
  - Boundary (or &quot;shape&quot;) files for the CBD were generated (as &quot;simple features&quot; objects, using the R sf package) using the tracts() function of the [R tigris package](https://github.com/walkerke/tigris), modified to be smaller using the ms\_simplify() function of R rmapshaper package, and with removal of physical islands of the west coast of some counties using a custom xxx function.
  - Maps are projected based on the xxx projection (although this can be easily changed as needed).
-
- ICD-10 Mapping
  -
ooIn the current version of the CBD project, only the single underlying cause of death ICD-10 code is used to classify the cause of death. Efforts are underway to incorporate &#39;multiple cause of death&quot; codes for some conditions in a future release of the CBD
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T11:55:00&#39;DD
NOTE: &#39;Awkward sentence?&#39;]
, and based on user interest/support.
  - We used a variante of the World Health Organization (WHO) global burden of diseaseWHO/GBD condition list hierarchical outline to create our own hierarchical utline disease and injury categorization with three levels.  The first level includes &quot;Infectious Diseases&quot;, &quot;Coronary Heart Disease&quot;, &quot;Cancer/Malignant Neoplasms&quot;, &quot;Other Chronic Conditions&quot;, and &quot;Injury&quot; as well as all causes combined. For data displayed at the census tract level, only this level of the hierarchy is included (because of sample size and statistical reliabilitylimiations). The next,level, our &quot;Public Health&quot;Llevel,&quot;breaks splits each f each f these top levelsdown into 51 subcategories displayed at the community level?????????a total grouping of 51conditions; tThe final detailed level breaks a few of these PH level conditions down further, for a total of 66 conditionscategories, which is displayed at the county level.
  -
ooCategorization of deaths was extracted from death certificates based on the International Classification of Diseases version 10 (ICD-10). The primary basis for the ICD-10–to-condition mapping is the WHO/GBD Annex Table A from &quot;[WHO methods and data sources for global burden of disease estimates 2000-2015, January 2017](http://www.who.int/healthinfo/global_burden_disease/GlobalDALYmethods_2000_2015.pdf)&quot;.   For the primary mapping, we were not able toWe did not use a
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T12:22:00&#39;DD
NOTE: &#39;???? possibly better? More recent?&#39;]
similar system developed by the Institute for Health Metrics and Evaluation (IHME) at the University of Washingtonthe IHME/GBD mapping system as described in the Supplemental Appendices to their recent publications (e.g. [The State of US Health, 1990-2016 Burden of Diseases, Injuries, and Risk Factors Among US States, JAMA 2018](https://jamanetwork.com/journals/jama/fullarticle/2678018) and [US County-Level Trends in Mortality Rates for Major Causes of Death, 1980-2014, JAMA 2016](https://jamanetwork.com/journals/jama/fullarticle/2592499)) in this version of the CBD because that system resulteds in approximately XX721,783 (19.2%) of (California) deaths from 2000 to 2015 being mapped to &quot;garbage codes&quot;, for which more sophisticated methods would need to be employed,,
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T10:35:00&#39;DD
NOTE: &#39;At some point we should probably elaborate on this.&#39;]
which may not be and possibly not appropriate for our system. The possibility of redistributing these &quot;garbage codes&quot; to valid categories at the census tract level and otherwise using the IHME system is being explored and may be implemented in future versions of the CBD, methods would need to be employed.  However, to enhance or use of the WHO/GBD system wWe did compared the mapping of 3,758,856XX,XXX,XXX California deaths based on the two WHO and IHME systems and .  As a result of these comparisons we did findchanged the WHO mapping of ICD codes for several categories wherein the IHME classification was considered more appropriate (e.g., specific cancer sites rather than &quot;other malignant neoplasms.&quot;) a number of instances where the two systems deviated meaningfully in their mappings, and for which we believed we could improve the WHO/GBD &quot;mapping&quot; by using the IHME/GBD mapping. All of these modifications are carefully described in a key resources tool for the CBD, available HEREXXX on our GitHub site.

In addition, because of our focus was on the &quot;Public health&quot; list of conditions, we remapped a number of ICD-10 codes from the GBD WHOmapping to our own CBD system. These include alcohol… All of these modifications are alsocarefully described at the site abovein a &quot;key resources&quot; tab for the CBD available HERE XXXXXXXXXXXXXXXX.

- Census Tract Data Issues
  -
oo
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T11:19:00&#39;DD
NOTE: &#39;Hopefully you get the same result, this was from my earlier merge in SAS. Let me know if you want me to check out the one in R etc.&#39;]
Nineteenxxx census tracts included in some designations of California 2010 census tractsthe 2010 census?????? were excluded fromor all project calculations and maps for communities or census tracts because they are listed as containing 0 population.
  - Another xxx tracts with population less than xxx were also excluded because of the limited utility of any data from these tracts.
  - Census tracts (and communities) where greater than X percent of the population live in congregant living quarters ARE/WILL BE noted with an &quot;\*&quot; on relevant maps and charts.  For some comparisons (e.g. of rates) these tracts could be removed from the larger geographies in which they are contained, based on user request.
  - Based onDuring a detailed review of multiple data sources, we observed a number of instances where stated county of residence was not consistent with the census tract to which that death was geocode In—in these instances we &quot;recoded&quot; the county based on the addressed and subsequent geocode.

- Formulas and measures
  - Years of Life Lost (YLL)
    -
Following the methods of the Global Burden of Disease Study, the YLL for each death is based on the age at death, and the additional number of years a person living in an optimal setting could be expected to live (page 30, [here](http://www.who.int/healthinfo/global_burden_disease/GlobalDALYmethods_2000_2015.pdf)). For example, someone dying at birth would be associated with 91.94 YLL, someone dying at 25 associated with 67.08 years, and someone dying at 98 with 3.70 years.
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T11:14:00&#39;DD
NOTE: &#39;Sounds good. I never could find anything more about this, but of course someone at IHME/WHO must know.&#39;]
Beyond the published data, we associated 1.0 YLL for anyone dying above age 105.
    - Our mapping of age at death to YLL can be found on our GitHub site [here](https://github.com/mcSamuelDataSci/CACommunityBurden/blob/master/myCBD/myInfo/le.Map.xlsx).
  - Crude rates
    - All rates are expressed as per 100,000 population people based on the following calculations:

100,000\*(number of events (e.g. deaths, potential years of life lost) / midyear population)

-
  -
    - Confidence intervals for crude rates are based on the pois.approx() function of the [R epitools package](https://github.com/cran/epitools).
  - Age adjusted rates
    - Age-adjusted rates are based on the &quot;direct&quot; method, using the standards definitions and procedures. Great descriptions and the motivations for these methods can found [here](https://www26.state.nj.us/doh-shad/sharedstatic/AgeAdjustedDeathRate.pdf), from the New Jersey Department of Health.
    - Ten age-grouping were used for these calculations.
    - The US 2000 Standard Population from [NCI](https://seer.cancer.gov/stdpopulations/) and [CDC/NCHS](https://www.cdc.gov/nchs/data/statnt/statnt20.pdf) was used.
    - The age group mapping at this standard population data can be found here URL.
    - The age-adjusted calculation, and generation of confidence intervals was conducted using the &quot;Direct()&quot; function of the [R epitools package](https://github.com/cran/epitools).
    -
Because a very small number of census tracts with otherwise useful data, had zero people0 population in one or more age strata (often the youngest or oldest strata, often for just one sex), the above-mentioned function was modified such that rates in such strata were assigned to
#
[ANNOTATION:

BY &#39;Dauphine, David@CDPH [2]&#39;
ON &#39;2018-09-20T11:32:00&#39;DD
NOTE: &#39;I&#39;d have to learn more about this and the code and calc&#39;s, but of course it seems better to have an NA for that CT/stratum if it didn&#39;t exclude other CT/strata.&#39;]
(reasonably enough) be 0 (rather than undefined/infinity), allowing an adjusted rate to be calculated.
  - Life expectancy
- Other R tools and packages