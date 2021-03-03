## Template files
Spreadsheet templates are located under the **/templates/** folder, one subfolder per template.  A template typically includes:

| file | description |
| --- | --- |
| **data.tsv** | A text file containing a specification for a spreadsheet template, which handles all columns and sections of columns for the spreadsheet. This can be a direct copy of a google spreadsheet for example, for easy workgroup management of template content. |
| **data.js** | A file containing the spreadsheet template in json format which DataHarmonizer main.html loads directly.  Run the command-line **/script/make_data.py** program within the template folder to create or update the data.js file. |
| **reference.html** | An HTML page that provides template column documentation in readable report format. The DataHarmonizer template menu system has a link to this. |
| **reference_template.html** | An HTML formatted page template which is used by make_data.py to generate reference.html. Title, descriptive text and styling (via doc.css) can all be customized for this report.  The "{html}" search and replace expressing is all that make_data.py adjusts. There is a generic **/template/reference_template.html** that can be copied into a new template and modified. |
| **doc.css** | An HTML style sheet (css) used to style reference.html |
| **export.js** | There are inevitably export data transformation cases that DataHarmonizer's generic field export options can't handle.  For this custom coding in an **export.js** file is required. |

Other files can be included the template folder as desired. DataHarmonizer software is not involved in the creation of these files, so they must be manually updated as the template evolves.  For example:

| file | description |
| --- | --- |
| **SOP.pdf** | Statement of Procedure document. |
| **exampleInput/** | A folder containing spreadsheet data that tests validation success or failure cases. |

## Template data.tsv specification columns and rows

**data.tsv** template columns provide DataHarmonizer with all the textual, datatype and other information used to compose each column of a user-editable spreadsheet. This file can be a bit delicate in terms of certain character content:

* Ensure that column fields of data.tsv don't have extra carriage returns as these likely will cause errors by make_data.py in converting to data.js json file. These can be detected when viewing data.tsv by seeing if text from one row appears on next row even when "word wrap" feature is turned off in a text editor - an indication that a carriage return is in content of a spreadsheet cell text value.
* As well, although UTF8 characters are generally acceptable, it helps to normalize any quotes or dashes in column header or field text to basic - and " quotes.
* The data.tsv template's first row contains DataHarmonizer column names.
* Optional: the second row contains [**Robot template**](http://robot.obolibrary.org/template) commands that enable the template to be compiled into an ontology .owl format as a possibly useful data product. 
  * No values need to be in this row if no .owl output is needed. 
  * If a .owl file is desired however, then only terms that have an ID column field value will be included in .owl version of template.
* Remaining rows detail spreadsheet template column specifications, or categorical selection list items within those columns.

### Template specification columns:

Note column field help info provided by some fields below is available when user double clicks on column header.

| field | description |
| --- | --- |
| Ontology ID | Optional ontology term identifier, if available, for the column field or select value.  Can be a long purl, or in short form as prefix:ID, which the robot command can handle if it is in this OBO Foundry friendly [list](https://github.com/ontodev/robot/blob/master/robot-core/src/main/resources/obo_context.jsonld).|
| parent class | A textual name which is a section name for a spreadsheet column, or parent term of a select list item |
| label | 1) The name of a section - if the term has no parent class; 2) the name of a column field / header, if the parent class is a section; 3) the label of a select field value.|
| datatype | The acceptable data entry type for this field.  See datatypes below.|
| source | Used to name a select list field that row's select list should be replicated from.  For example, a "citizenship" select field sourced from a "country of birth" select list of countries. |
| data status | A customizable list of additional metadata select options to include with given (select or numeric or text) input field to indicate if a value was missing, not collected, etc. Format: semicolon separated list of options. Options are also displayed in column help info. |
| requirement | Indicates data entry recommended or required status for field, which also controls colour coding and visibility options of column header Options: "required" (header shown in yellow) or "recommended" (header shown in purple). |
| min value | Numeric minimum value to validate field entry by. |
| max value | Numeric maximum value to validate field entry by. |
| capitalize | On data entry or validation, capitalize field content according to setting.  Leaves text unchanged when no value is provided.  Options: lower / UPPER / Title |
| description | Helpful description of what field is about. Available in column help info. |
| guidance | Data entry guidance for a field.  Available in column help info. |
| examples | Data entry examples. Available in column help info. |
| EXPORT_[export format keyword] | Any field that begins with "EXPORT_" prefix supplies information about an [export format keyword] format that DataHarmonizer can export the template's data to. Details below. |
| remaining fields ... | DataHarmonizer does not use any other fields, but template managers may include them for the robot .owl output content or other purposes. |

### Datatype

The datatype column mentioned above accepts the following values:

| datatype | description |
| --- | --- |
| xs:token | an XML string |
| xs:date | an XML date
| select | a field with a pulldown menu of selection options.  Can be indented as a hierarchy. |
| multiple | a field with a popup menu allowing multiple selection/deselection of items in a given hierarchy of terms. | 
| xs:nonNegativeInteger | An integer >= 0 |
| xs:decimal | A decimal number |
| provenance | Marks a field that when Validated, automatically receives a prefix of "DataHarmonizer provenance: vX.Y.Z" in addition to its existing content.|

### EXPORT_ fields

Template specification columns that are named **EXPORT_[export format keyword]** (e.g. EXPORT_GSAID) get translated into a simple export format data structure associated with each applicable template column field in data.js.  

If the export format keyword is listed in main.js at top in the TEMPLATES dictionary, its dictionary key becomes a menu option under the DataHarmonizer "Export To ..." menu list.

* For DataHarmonizer template column field specifications, a value in an EXPORT_[export format keyword] column field is treated as an export format column name to export the template spreadsheet's column field data to.
* Similarly, for template select and multiple select values, a value in an EXPORT_[export format keyword] will cause a source field to be transformed into given target export field.

Two additional features enable many common transform tasks:
* A pipe "|" symbol existing in an EXPORT_ field value will cause the source template's field value to be channeled to the multiple export fields separated by the pipe. If an export field target is mentioned on multiple field specification rows of the template, then the values of the source fields, if any, will be concatenated into a target field, in order (with empty component value placeholders).
* In addition, if a targeted export field has a "[export field name]:[string]" format, then the value will actually be transformed to the given string. This allows conversion of values from source to export, and is pertinent to selection lists choices that vary across systems but which are semantically equivalent.

* **Examples to come ...** *

There are inevitably export data transformation cases that the above functionality can't handle.  For this custom coding in an **export.js** file is required. Documentation on this coming soon!


## Testing and using templates

A number of templates are hard-coded into the DataHarmonizer menu system (at top of main.js), but one can load a template that is not in the menu by using the following URL parameter:

A second way to access templates directly, rather than by the hard-coded menu system, is to specify the DataHarmonizer template subfolder via a "template" URL parameter.  For example, local file reference

    file:///Users/[your user name and document folder]/DataHarmonizer/main.html?template=gisaid 

and web URL

    http://genepio.org/DataHarmonizer/main.html?template=gisaid 

can be used to access the GISAID template (currently in ALPHA version) in the DataHarmonizer /template/gisaid/ folder. 

This enables development and use of customized or new templates.
