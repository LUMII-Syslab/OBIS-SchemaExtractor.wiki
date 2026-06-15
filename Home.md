## Introduction

OBIS Schema Extractor (v2) is a Java-based web application for data schema extraction from SPARQL endpoints.

OBIS Schema Extractor artifact is a packaged executable JAR file and needs [Java 17](https://www.java.com/en/) to run.

For running OBIS Schema Extractor locally:
1. install Java
2. copy [build/schema-extractor-exec.jar](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor/blob/master/build/schema-extractor-exec.jar), together with the entire build folder contents, to any folder
3. run executable JAR file java -jar schema-extractor-exec.jar
4. navigate to http://server:port/swagger-ui.html (default URL - http://localhost:8080/swagger-ui.html)
5. configure the parameters, as described on the browser page, or use create the configuration file (a sample configuration file is available in the build folder)

## Extractor Parameters

The parameters available in Swagger-based extractor execution are most conveniently accessible from the browser page for running the extractor.

The specifications of all parameters, including the ones currently hidden (`@ApiParam(hidden = true)`) from the browser UI (but available for use from the configuration file), are available in the [parameter description code](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor/blob/master/src/main/java/lv/lumii/obis/rest/app/SchemaExtractorRequestNew.java).

An [example configuration file](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor/blob/master/build/example-config.yml) is provided along with the extractor, as well (when extracting all classes and/or properties from an endpoint, set the `includedClasses `and/or `includedProperties` parameters to `[]`).

The Extractor extracts the schema from a SPARQL Endpoint by means of (possibly long) series of SPARQL SELECT queries issued against it. The query templates are provided in a separate [Source File](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor/blob/master/src/main/java/lv/lumii/obis/schema/services/extractor/v2/SchemaExtractorQueries.java). 

## Example Execution

We provide a resulting [Schema file](https://github.com/user-attachments/files/28957819/NobelPrizes.json), a 
[Configuration file](https://github.com/user-attachments/files/28957845/NobelPrizes-config.yml) and the [Execution log](https://github.com/user-attachments/files/28958258/NobelPrizes-extractor.log) for extracting the schema from [Nobel Prizes SPARQL API endpoint](https://data.nobelprize.org/store/sparql) (overall schema extraction time is below 3 minutes).

Further possible use of the schema is to upload it into [Data Shape Server](https://github.com/LUMII-Syslab/data-shape-server) that can be set up either independently, or as a part of [ViziQuer Tools](https://github.com/LUMII-Syslab/viziquer-tools) container system. The schema upload is done by [DSS Schema import utility](https://github.com/LUMII-Syslab/data-shape-server/tree/main/import-generic).