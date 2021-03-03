DataHarmonizer comes packaged with a variety of data entry templates, which usually also include one or more export format specifications that users can choose from.  Documentation for developing new or customized spreadsheet templates is provided here.

## Template files
Spreadsheet templates are located under the **/templates/** folder, one subfolder per template.  A template typically includes:

| file | description |
| --- | --- |
| **data.tsv** | A text file containing a specification for a spreadsheet template, which handles all columns and sections of columns for the spreadsheet. This can be a direct copy of a google spreadsheet for example, for easy workgroup management of template content. |
| **data.js** | A file containing the spreadsheet template in json format which DataHarmonizer main.html loads directly.  Run the command-line **/script/make_data.py** program within the template folder to create or update the data.js file. |
| **reference.html** | An HTML page that provides template column documentation in readable report format. The DataHarmonizer template menu system has a link to this. |
| **reference_template.html** | An HTML formatted page template which is used by make_data.py to generate reference.html. Title, descriptive text and styling (via doc.css) can all be customized for this report.  The "{html}" search and replace expressing is all that make_data.py adjusts. There is a generic **/template/reference_template.html** that can be copied into a new template and modified. |
| **doc.css** | An HTML style sheet (css) used to style reference.html |

Other files can be included the template folder as desired. DataHarmonizer software is not involved in the creation of these files, so they must be manually updated as the template evolves.  For example:

| file | description |
| --- | --- |
| **SOP.pdf** | Statement of Procedure document. |
| **exampleInput/** | A folder containing spreadsheet data that tests validation success or failure cases. |

## Template data.tsv rows and columns

## Testing and using templates

A number of templates are hard-coded into the DataHarmonizer menu system (at top of main.js), but one can load a template that is not in the menu by using the following URL parameter:

A second way to access templates directly, rather than by the hard-coded menu system, is to specify the DataHarmonizer template subfolder via a "template" URL parameter.  For example, local file reference

    file:///Users/[your user name and document folder]/DataHarmonizer/main.html?template=gisaid 

and web URL

    http://genepio.org/DataHarmonizer/main.html?template=gisaid 

can be used to access the GISAID template (currently in ALPHA version) in the DataHarmonizer /template/gisaid/ folder. 

This enables development and use of customized or new templates.
