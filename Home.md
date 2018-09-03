# RDF Extension for OpenRefine

This project adds a graphical user interface(GUI) for exporting data of OpenRefine projects as interlinked RDF data. Data can be reconciled against any SPARQL endpoint or RDF dump. The reconciled data can then be exported as RDF based on a template graph. These all are supported by a friendly graphical interface.

## Quick Start

You need to have OpenRefine (version 3.0-rc.1) installed on your machine.

1. If it does not exist, create a folder named extensions/rdf-extension under your user workspace directory for OpenRefine. The latter should be located in the following places depending on your operating system:
    * Linux ~/.local/share/OpenRefine/extensions
    * Windows C:/Documents and Settings/<user>/Application Data/OpenRefine/extensions OR C:/Documents and Settings/<user>/Local Settings/Application Data/OpenRefine/extensions
    * Mac OSX ~/Library/Application Support/OpenRefine/extensions/
2. Download the OpenRefine [RDF Extension](https://github.com/stkenny/grefine-rdf-extension/releases). Unzip the downloaded archive into the extensions folder (step 1).
It is recommended that you have an active internet connection during the first run of the extension, as it will try to download a set of predefined vocabularies (rdf, rdfs and owl). You can download them later also.
3. Restart OpenRefine

Open an existing project or create a new one. You should see an RDF button in the upper right corner as shown below
[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/rdf_button.png|alt=rdf extension button]]

## Feature

* Reconciliation and interlinking
  * Reconcile against any SPARQL endpoint or RDF dump file
  * Search the web for related RDF data using Sindice
* RDF Export
  * Graphical interface for defining the mapping
  * Use of arbitrary vocabularies/ Ontologies
  * Import existing vocabularies/ Ontologies
  * Autocomplete for property and class names
  * RDF/XML and Turtle export
  * Namespace suggestions from prefix.cc

## Example
This is a simple example showing how RDF can be extracted and interlinked to [DBpedia](http://dbpedia.org/) from a sample [CSV](https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/downloads/example/GDPS.csv) file.
The example will use a list of GDP pre country values as of 2009 according to the [World Databank](http://data.worldbank.org/).
The figure below shows a snippet of the data

[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/example/gdps.png|gdps data example]]

The intended RDF we want to export should look like (for one of the lines):

```
@prefix my: <http://example.org/data#> .
<http://dbpedia.org/resource/Bahrain> 
	a my:Country ; 
	rdfs:label "Bahrain"@en ; 
	dc:identifier "BHR";
	my:gdp [
                rdf:value "20594899946"^^xsd:int;
                my:year "2009".
	       ].
```

Notice that we want to use DBpedia URIs for countries instead of coining new ones. 

After creating a project in OpenRefine, we will define a new reconciliation service against DBpedia. From the "RDF" menu select **Add reconciliation service** then **Based on SPARQL endpoint**. Fill in the details as shown below.

[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/example/details.png|alt=Service settings]]

Choose **start reconciling...** from the column drop down menu of the "Country Name" column. Select the "DBpedia" service that we have just added. As shown below, type guessing will suggest a list of types. Select dbo:Country as it best fits our data.

[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/example/reconciliation.png|alt=Reconciliation type guessing]]

Go ahead with the **start reconciling** button. After a while, OpenRefine presents reconciliation results with facets about the reconciliation decision and top candidate score. You might need to spend some time resolving ambiguity when multiple suggestions are provided.

Use **Edit RDF Skeleton...** command available under the "RDF" menu to design the following skeleton for export:

[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/example/schema.png|alt=Export schema]]

* We set the base URI at the top of the dialog to http://example.org/data#
* We added "dc" vocabulary using add prefix
* We created the skeleton by repeatedly using add rdf:type and add property
* We created the new properties gdp and year and the new class Country. These will be defined within the default namespace specified by the base URI
* To use the reconciled URI from DBpedia we have to use the following GREL expression: cell.recon.match.id when defining the country node (see figure below)
* The figure below shows an example of a node dialog (the Constant 2009 node)

[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/example/node_config.png|alt=Node dialog]]

Notice the custom expression used to define the URI. The preview/edit shows sample values of the first 10 rows as shown below

[[https://github.com/stkenny/grefine-rdf-extension/blob/orefine/web%20page/imgs/example/preview_uri.png|alt=Export preview]]

After saving the skeleton, RDF data can be exported in RDF/XML or Turtle from the Export menu (You can download the result RDF data of the example RDF/XML , Turtle).

***
Fadi Maali 

Richard Cyganiak