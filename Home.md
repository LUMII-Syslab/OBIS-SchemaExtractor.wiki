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

An [example configuration file](https://github.com/LUMII-Syslab/OBIS-SchemaExtractor/blob/master/build/example-config.yml) is provided along with the extractor, as well (when extracting all classes and/or properties from an endpoint, set the `includedClasses `and/or `includedProperties` parameters to []).

## Sample Output Format

