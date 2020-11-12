## Metadata file

[Purpose of the metadata file](Metadata-File#Purpose)  
* [Making metadata accessible for Advanced Search](Metadata-File#Metadata-powered-Advanced-Search)  

[SCP Conventional File Format (recommended)](Metadata-File#scp-conventional-file-format) 
* [Anatomy of an SCP Conventional Metadata File](Metadata-File#Conventional-metadata-file-anatomy)   
* [Required Conventional Metadata](Metadata-File#Required-Conventional-Metadata)  
* [Metadata Validation Rules](Metadata-File#Metadata-Validation-Rules)  
* [Example Conventional Metadata File](Metadata-File#Example-Conventional-Metadata-File)  
* [Metadata Validation](Metadata-File#Metadata-Validation)  

[Legacy Metadata File Format](Metadata-File#Legacy-Metadata-File-Format)  
[](Metadata-File#)  

## Purpose
A metadata file provides metadata describing cells in the study. The metadata provided in this file are interpreted as either "group" (categorical/factor) or "numeric" (continuous) data. These metadata are available throughout the visualization portal.  

Metadata will be available to paint cell plots. Categorical metadata will paint the cells with discrete color panels (as discrete groups, each with their own color). Continuous metadata will paint cells as a gradient of color. These metadata not only determine color on plots of cells, but also are used when viewing genes across cells.  

If categorical metadata is currently being viewed and a gene is searched, the gene will be viewed as boxplots, each boxplot of cells a group in the metadata. If continuous metadata is currently being viewed, the gene will be plotted against the metadata as a scatter plot.  

There is no restriction on the number of metadata to make available. These metadata will be globally available to all plots (for metadata with more than one and up to two hundred unique values); if you would like metadata to be restricted to a specific plot of cells, include it in the cluster file used to make that specific plot. To make metadata available for advanced search, submit metadata in [SCP Conventional File Format](Metadata-File#scp-conventional-file-format).

**Note:** Required for study visualization. 

### Metadata-powered Advanced Search

Single Cell Portal offers search across all studies with SCP Conventional Metadata using a faceted search interface:  
<img src="https://user-images.githubusercontent.com/6005195/97318297-17bb6f80-1842-11eb-870f-16b45cb8299f.png" width=60% />  
To make study data available as part of advanced search, submitted metadata files need to use SCP Conventional header names for common search metadata (Species, Organ, Disease etc) and supply values from designated ontologies or controlled lists as described below. Study owners are welcome to include non-Conventional metadata which will not be part of advanced search but is available for painting cells in plots.

## SCP Conventional File Format
The Single Cell Portal Metadata Convention defines a set of metadata terms that are intended to be used in a consistent manner across participating studies within the Portal. Where possible, the Metadata Convention uses established biomedical ontologies for the communication of complex domain information in a clear and concise manner. For simpler concepts, controlled lists of terms are used to ensure the data is uniform across participating studies.  

While usage of the SCP Metadata Convention is optional, using the SCP Metadata Convention will enable your data to be discovered through our advanced search interface. When metadata files for an SCP study are validated against the SCP Metadata Convention, extra steps are applied to ensure submitted metadata conforms to the requirements of the metadata convention. Note that non-Conventional metadata is not stored for advanced search. 

### Conventional metadata file anatomy  
<img src="https://raw.githubusercontent.com/broadinstitute/single_cell_portal/jlc_mc_example_image/site_figures/metadata_file/mc_compliant_metadata_image_crop.jpg" />  
<p>

[Click to view full size Conventional metadata file anatomy image](https://github.com/broadinstitute/single_cell_portal/blob/58a6db3e505e6eba84983c5ba96f46a0a178e7ae/site_figures/metadata_file/mc_compliant_metadata_image_full.jpg)

Conventional metadata files must: 
* have NAME and TYPE rows (as described in [Legacy Metadata File Format](Metadata-File#Legacy-Metadata-File-Format))  
* provide cell names in column 1 of the expression file, ensuring cell names exactly match cell names in other study files 
* include all [Required Conventional Metadata](Metadata-File#Required-Conventional-Metadata)  
* follow [Metadata Validation Rules](Metadata-File#Metadata-Validation-Rules) 
* be uploaded to the Portal with [Metadata Validation](Metadata-File#Metadata-Validation)  

### Required Conventional Metadata  
Studies uploaded using the SCP Metadata convention must include the following required metadata:

Metadata Name | Content | Description
---- |:----:| :----
Name | string | unique identifier for each cell in the study, must be first column in metadata file
biosample_id | string | unique identifier for each sample in the study
donor_id | string | unique identifier for each biosample donor in the study
species | ontology | ontology identifier from [NCBItaxon](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon)
species__ontology_label | ontology_label | ontology label from [NCBItaxon](https://www.ebi.ac.uk/ols/ontologies/ncbitaxon)
disease | ontology* | ontology identifier from [MONDO](https://www.ebi.ac.uk/ols/ontologies/mondo) or [PATO](https://www.ebi.ac.uk/ols/ontologies/pato) (if no disease, use ontology ID "PATO_0000461")
disease__ontology_label | ontology_label* | ontology label from [MONDO](https://www.ebi.ac.uk/ols/ontologies/mondo) or [PATO](https://www.ebi.ac.uk/ols/ontologies/pato) (if no disease, use ontology label "normal")
organ | ontology | ontology identifier from [Uberon](https://www.ebi.ac.uk/ols/ontologies/uberon)
organ__ontology_label | ontology_label | ontology label from [Uberon](https://www.ebi.ac.uk/ols/ontologies/uberon)
library_preparation_protocol | ontology | ontology identifier from [Experimental Factor ontology:library preparation](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0000711)
library_preparation_protocol__ontology_label | ontology_label | ontology label from [Experimental Factor ontology:library preparation](https://www.ebi.ac.uk/ols/ontologies/efo/terms?iri=http%3A%2F%2Fpurl.obolibrary.org%2Fobo%2FOBI_0000711)
sex | controlled list (enum) | one of ["male", "female", "mixed", "unknown"]

*multiple values allowed - see [Array valued metadata](https://alexandria-scrna-data-library.readthedocs.io/en/latest/metadata.html#array-valued-metadata)

biosample_id and donor_id are identifiers assigned by the study owner to associate cells in a study to their biosample and/or donor, respectively.  

Inclusion of ontology_label metadata allows validation of required metadata to ensure the submitted ontology ID is the intended ontology term.  


 
### Recommended Conventional Metadata 
Metadata Name | Type | Description
---- |:----:| :----
cell_type | ontology | ontology identifier from [Cell Ontology](https://www.ebi.ac.uk/ols/ontologies/cl)
cell_type__ontology_label | ontology_label | ontology label from [Cell Ontology](https://www.ebi.ac.uk/ols/ontologies/cl)

Additional optional convention metadata are listed in the SCP [Metadata convention](https://github.com/broadinstitute/scp-ingest-pipeline/blob/development/schema/alexandria_convention/alexandria_convention_schema.tsv) with documentation on [convention components](https://alexandria-scrna-data-library.readthedocs.io/en/latest/metadata.html#metadata-categories) and [additional guidance on usage](https://alexandria-scrna-data-library.readthedocs.io/en/latest/metadata.html#metadata-with-complex-dependencies). 

### Metadata Validation Rules  
Metadata files uploaded using the SCP Metadata convention are validated for the following properties:
* Metadata names 
  * must **exactly match** Metadata Name in metadata convention for metadata to be added to the query database
  * non-metadata convention names may only have alphanumeric characters or underscore
* Ontology terms must
  * be correctly formatted ("&lt;ontology name&gt;_&lt;numeric ID&gt;" or "&lt;ontology name&gt;:&lt;numeric ID&gt;") 
    * example: MONDO_0000001 or MONDO:0000001
  * exist in the expected metadata ontology, validated through [EBI OLS](https://www.ebi.ac.uk/ols/index).
  * supply the human-readable label ontology label for the provided ontology ID, if the metadata is Required (&lt;metadata attribute&gt;__ontology_label &lt;- note the usage of double underscore) 
* Ontology labels must **exactly match** the label in [EBI OLS](https://www.ebi.ac.uk/ols/index)
* Metadata with controlled lists (type = enum) must **exactly match** one of the enumerated values.
* Metadata values provided must match their type and class declarations in the [metadata convention](https://github.com/broadinstitute/scp-ingest-pipeline/blob/development/schema/alexandria_convention/alexandria_convention_schema.tsv).

### Example Conventional Metadata File 
View an [example Conventional Metadata File](https://github.com/broadinstitute/single_cell_portal/blob/master/demo_data/mc_compliant_metadata_example.tsv) 

The example conventional metadata file demonstrates a study with 5 samples from 3 donors. The "mouse1" donor contributes two samples "mm1_lymph" and "mm1_blood". The sample collection had both normal (PATO_0000461) samples and disease samples. Non-conventional metadata "average intensity" is included and can be used to paint cells in plots. The cells in this metadata file were annotated with the convention-optional "cell_type" metadata, so that cells from this study are findable through the Cell Type facet of advanced search if the metadata file is validated against the metadata convention.

Download the [example Conventional Metadata File](https://raw.githubusercontent.com/broadinstitute/single_cell_portal/master/demo_data/mc_compliant_metadata_example.tsv) 

### Metadata Validation  
#### How to upload your metadata file with the metadata convention (File upload wizard interface):
To validate your metadata file against the metadata convention, select the "yes" option.
![](https://github.com/broadinstitute/single_cell_portal/blob/master/site_figures/metadata_convention/upload_with_metadata_convention.png)  

## Legacy Metadata File Format

The legacy SCP metadata file format is a tab delimited file with one required column and two required rows.

_Columns:_ The first column is required and contains cell names; one should include all cells given in the expression file. Additional columns are different metadata to be viewed. **Please note, cell names should match other cell names in other study files**

_Rows:_ The first of the two rows starts with the entry "NAME", after this the name of the metadata contained in each column is given. This is the name users will see and select in the portal. The second row starts with "TYPE" and then contains the value "group" or "numeric" describing the column of metadata. Additional rows describe a cell, given first a cell name and then metadata entries. The cell names should match cell names in other files. For non-convention metadata please try to use descriptive metadata, naming groups in ways others will understand as they view them. Please use only alphanumeric characters and underscore.

[Example Legacy Metadata File](https://raw.githubusercontent.com/broadinstitute/single_cell_portal/master/demo_data/metadata_example.txt)