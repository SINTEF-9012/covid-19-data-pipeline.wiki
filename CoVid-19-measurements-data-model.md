# CoVid-19 measurements data model

This page describes the data model used to structure and integrate the data transformed by the pipelines in the repository. The data model describes statistical measurements about CoVid-19. The data model has been defined following the semantics of several [RDF](https://www.w3.org/RDF/) vocabularies. Used namespace prefixes:
* sw - http://sws.geonames.org/
* gn - https://www.geonames.org/
* owl-time - http://www.w3.org/2006/time#
* rdfs - http://www.w3.org/2000/01/rdf-schema#
* rdf - http://www.w3.org/1999/02/22-rdf-syntax-ns#

The RDF version of the data model uses the following base prefix: [http://covid19spread.sintef.cloud#](http://covid19spread.sintef.cloud#). The following figure shows the relationships between the entities of the data model following the [Ecore class diagram notation](https://www.eclipse.org/ecoretools/):

![CoVid-19 measurements data model diagram](https://covid-19-data.sintef.cloud/data/data_model/covid19spread_hr.png)

## Data model classes

The following describes the semantics of the different top-level classes and properties of the data model.

### Statistical information about CoVid-19 epidemic (_VirusMeasurement_ class)

VirusMeasurement is the top-level measurement (abstract) class of this data model. It represents any supported type of measurement related to the CoVid-19 epidemic on a specific date (associated with the property _owl-time:hasTime_) that can provide the following information:

* number of cases of CoVid-19 (_numberOfCases_ attribute), 
* number of deaths related to CoVid-19 (_numberOfDeaths_ attribute)
* number of recovered from the virus (_numberOfRecovered_ attribute)
* number of CoVid-19 tests performed (_numberOfTests_ attribute)
* number of hospitalized patients due to CoVid-19 complications (_numberOfHospitalized_ attribute)
* number of patients that were admitted to an Intensive Care Unit at a hospital due to CoVid-19 complications (_numberOfAdmittedIcu_ attribute)
* number of CoVid-19 tests that came back positive (_numberOfPosTests_ attribute)
* number of CoVid-19 tests that came back negative (_numberOfNegTests_ attribute)
* accumulated total number of cases on the date (_totalNumberOfCases_ attribute)

Each object with a (super)type VirusMeasurement is associated with a country through the inCountry property and countries are identified by their unique [GeoNames](https://www.geonames.org/) identifier (e.g., Norway is identified by the identifier https://www.geonames.org/3144096). Furthermore, each VirusMeasurement is associated with the continent where it has been taken in through the base:inContintent property and continents are identified by the unique continent [GeoNames](https://www.geonames.org/) identifier (e.g., Europe is identified by the identifier https://www.geonames.org/6255148).

### Demographic statistics about CoVid-19 infection (_DemographicsMeasurement_ class)
Demographic measurements are associated with a specific age range specified by a lower bound (_lowerBoundAge_ property; compulsory) and upper bound (_upperBoundAge_ property; optional). Demographic measurements also support a further level of granularity (_granularity_ property).

### Country-level measurement of CoVid-19 infection (_CountryMeasurement_ class)

Country-level measurements provide CoVid-19 statistics for an entire sovereign country. All measured attributes are inherited from the top-level _VirusMeasurement_ class.

### Administrative divisions level measurements (_ADM1Measurement_, _ADM2Measurement_, _ADM3Measurement_, _ADM4Measurement_)

The data model supports defining measurements at several levels of administrative division. Administrative divisions are country-specific (see [link](https://en.wikipedia.org/wiki/List_of_administrative_divisions_by_country)) and represent subnational entities that constitute a portion of the country (or other region) that have been specified for the purpose of administration. The data model supports the following types of measurements associated with administrative divisions:
* _ADM1Measurement_ - measurement at the first-order administrative division as defined by [the GeoNames ontology](https://www.geonames.org/ontology/ontology_v3.2.rdf) - e.g., in Norway, the first-order administrative division is a county
* _ADM2Measurement_ - measurement at the second-order administrative division as defined by [the GeoNames ontology](https://www.geonames.org/ontology/ontology_v3.2.rdf) - e.g., in Norway, the second-order administrative division is a municipality
* _ADM3Measurement_ measurement at the third-order administrative division as defined by [the GeoNames ontology](https://www.geonames.org/ontology/ontology_v3.2.rdf) - e.g., townships in some countries
* _ADM4Measurement_ - measurement at the fourth-order administrative division as defined by [the GeoNames ontology](https://www.geonames.org/ontology/ontology_v3.2.rdf) - e.g., towns or villages in some countries

