### Introduction
Data Migrators are customized Microsoft Access databases that link to or import source data, process it into a Darwin Core CSV file and an optional Media Extension CSV file, add new vocabulary to a Vocabulary Manager, resolve vetted vocabularies to standard values from the Vocabulary Manager, remove problematic non-printing characters, track changes made to the source data, and create reports of potential data problems to be returned to the source data managers.

### Getting Source Data
The preferred method of data exchange between data managers and VertNet is Dropbox. For each organization, we create a shared Dropbox folder into which the data publisher places source data in whatever format is most convenient, whether text file exports, Access databases, Excel spreadsheets or something else. 

### Migrator Template
This Github repository contains the latest version of the Migrator template. The version of the template can be determined by the date of the most recent entry in the ChangeLog.txt file (https://raw.githubusercontent.com/VertNet/toolkit/develop/ChangeLog.txt). Each change to the template is logged in this file, making it relatively easy to upgrade older versions of migrators by looking at changes that have occurred in the template since the older version of the migrator was created. The template consists of a Access databases, scripts, and folders used to process source a data into files ready for upload to a resource on an instance of the GBIF Integrated Publishing Toolkit (IPT). The template is used as the basis of a customized migrator for each distinct resource on the IPT. The migrator can be join together multiple source data sets into an aggregated data set for a single resource on the IPT.

### Migrator Customization
Almost every data source is unique and requires some customized treatment to transform it into Simple Darwin Core (plus an optional Media extension) ready for upload into an IPT resource. The majority of the customization occurs in queries and macros in two Access databases in the templates folder. 

The first database, with a name of the form DWC2ExtractTemplate-Aves.mdb (for a bird data source) is used to link to the original data source and do the preliminary steps to get those original data into Darwin Core fields. At a certain point in the process (within the macro "Do DwC2 Migration") the steps act on a table representing the Simple Darwin Core and this part is the same for all data sets.

The description of the steps to take to customize a migrator for a new data set are given in the file "README - MigratorPrepSteps.txt" (https://raw.githubusercontent.com/VertNet/toolkit/develop/README%20-%20MigratorPrepSteps.txt).

The second database, AggregatorTemplate.mdb, contains queries and a macro ("Aggregate and Export") to join together distinct migrated data sources and create an aggregate Simple Darwin Core Occurrence CSV file ready for upload to a resource on IPT. The Aggregator must be invoked to create the Darwin Core CSV file even if there is only one data source. The macro must be modified to include the relevant migrated data sources (any combination of Aves, Eggs, Fish, Herps, Mammals, Fossils, and Verts.

### Vocabularies
The Migrator links to a Vocabulary database (VertNetVocabularies.mdb), which must be located in the source folder of the migrator before a migrator is run. The Vocabulary database contains tables of lookups for various Darwin Core terms or combinations of terms, providing standardized values for verbatim values of terms found in source data. The Vocabulary lookup tables are populated whenever a migrator is run, placing values never before encountered in the vocabulary lookup tables. These new values must be vetted by someone with management authority over the vocabularies, with standard values provided for each new term.

The Vocabularies are consulted in the course of the migrator process to replace non-standard values of terms with their standard equivalents. In order to make sure that the standard values are included, the migrator has to be run once to populate the Vocabulary database with hitherto unknown values, then again after those values have been resolved to make the substitutions.

To resolve vocabularies, there is a separate Access database, VertNetVocabulariesManager.mdb. This database links to the tables in VertNetVocabularies.mdb and has a number of queries and macros to facilitate the management of the vocabularies.

CSV file exports of the latest contents of the Vocabulary lookup tables are kept in the DWCVocabs Github repository at https://github.com/tucotuco/DwCVocabs/tree/master/vocabs. These are pushed to Github following any new vocabulary resolution, usually following the creation of a migrator for a new data source.

### Review
The Simple Darwin Core CSV file (and optional Media Extension CSV file) are shared for review with the data publisher by putting the output of the migration process into the shared Dropbox folder before being uploaded to the IPT and made public. This allows the data publisher to get an idea of how the data will appear before authorizing their release.

During data processing in the migrator, a number of reports are also generated for each data source and placed in the reports folder. These reports show where potential problems with data quality, formatting, or standardization have been found. These reports are shared with the data publisher prior to the first publication of the data set to the IPT so that the data publisher can determine if they would like to make changes at the source based on these reports before publishing the data. The data are published once the original data are deemed suitable for publication, perhaps after multiple cycles of running the migrator and review.

Among the reports shared with the data publishers are those for duplicate or missing catalog numbers, years, months, and days out of range, for non-standard geographic regions names and indeterminate geography, for non-standard taxonomic names at ranks from genus and higher, for changes made in the published data versus the verbatim original, and for non-printing characters in the data content that compromise data integrity when formatted for sharing as CSV files.

### Publication on IPT
The results of the migrator are CSV files suitable for upload as Occurrence Core data sources on an instance of an Integrated Publishing Toolkit (IPT), with optional extensions. VertNet supports a Media extension to link occurrence records to related media. VertNet does not process or host the media files, only the metadata associated with them.

VertNet facilitates data publishing by hosting an instance of the IPT (http://ipt.vertnet.org/), where organizations can manage the data set and associated metadata. Some organizations participating in VertNet opt to host their own instance of an IPT. VertNet as a portal only harvests (https://github.com/VertNet/gulo/wiki/Harvest-Workflow) and indexes (https://github.com/VertNet/dwc-indexer/wiki/Index-Workflow) Darwin Core archives from IPT instances.

### Migrator Maintenance
VertNet maintains an archive of customized migrators for all of the data sources from organizations who opt to avail themselves of this service. New innovations are developed with each new migrator customization. These innovations are captured in the template (and in this Github repository) and are logged in the ChangeLog.txt file (https://raw.githubusercontent.com/VertNet/toolkit/develop/ChangeLog.txt). Recently, the version of the migrator (based on the date of the last change in the change log), has been incorporated in the naming of the migrator archive. Old migrators are upgraded to the capabilities of the most recent version when a new data migration needs to be done as a result of newly available data. Otherwise, migrators need only be modified if the underlying data source has a change in its data structure, or if the contributing data publisher requires a change in data processing rules.

### The migrators graphically:
![](https://drive.google.com/uc?export=download&id=0B4sIKK7qrRVINkdzRjlTWlJ4OGs)