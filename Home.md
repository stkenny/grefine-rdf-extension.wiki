# RDF Extension for OpenRefine

This project adds a graphical user interface(GUI) for exporting data of OpenRefine projects as interlinked RDF data. Data can be reconciled against any SPARQL endpoint or RDF dump. The reconciled data can then be exported as RDF based on a template graph. These all are supported by a friendly graphical interface.

## Quick Start

You need to have OpenRefine (version 3.0-rc.1+) installed on your machine.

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

***
Fadi Maali 

Richard Cyganiak