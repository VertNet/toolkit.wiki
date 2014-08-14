### Introduction
Data Migrators are customized Microsoft Access databases that link to or import source data, process it into a Darwin Core CSV file and an optional Media Extension CSV file, add new vocabulary to a Vocabulary Manager, resolve vetted vocabularies to standard values from the Vocabulary Manager, remove problematic non-printing characters, track changes made to the source data, and create reports of potential data problems to be returned to the source data managers.

### Getting Source Data
The preferred method of data exchange between data managers and VertNet is Dropbox. For each organization, we create a shared Dropbox folder into which the data publisher places source data in whatever format is most convenient, whether text file exports, Access databases, Excel spreadsheets or something else. 

### Migrator Template
This Github repository contains the latest version of the Migrator template. The version of the template can be determined by the date of the most recent entry in the ChangeLog.txt file. Each change to the template is logged in this file, making it relatively easy to upgrade older versions of migrators by looking at changes that have occurred in the template since the older version of the migrator was created. The template consists of a Access databases, scripts, and folders used to process source a data into files ready for upload to a resource on an instance of the GBIF Integrated Publishing Toolkit (IPT). The template is used as the basis of a customized migrator for each distinct resource on the IPT. The migrator can be join together multiple source data sets into an aggregated data set for a single resource on the IPT.

### Migrator Customization
Almost every data source is unique and requires some customized treatment to transform it into Simple Darwin Core (plus an optional Media extension) ready for upload into an IPT resource. The majority of the customization occurs in queries and macros in two Access databases in the templates folder. 

The first database, with a name of the form DWC2ExtractTemplate-Aves.mdb (for a bird data source) is used to link to the original data source and do the preliminary steps to get those original data into Darwin Core fields. At a certain point in the process (within the macro "Do DwC2 Migration") the steps act on a table representing the Simple Darwin Core and this part is the same for all data sets.

The description of the steps to take to customize a migrator for a new data set are given in the file "README - MigratorPrepSteps.txt" (https://raw.githubusercontent.com/VertNet/toolkit/develop/README%20-%20MigratorPrepSteps.txt).

### Vocabularies

### Data Quality Reports

### Migration Schedules and Upgrades

### Migration Result Publication on IPT

### Migrator Archive



