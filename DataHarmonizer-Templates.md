_This documentation is for DataHarmonizer version 1.0.0 and later.  For version 0.15.5 and earlier, see the [DataHarmonizer Templates - OLD](https://github.com/cidgoh/DataHarmonizer/wiki/DataHarmonizer-Templates-OLD-data.js-version)._

## DataHarmonizer LinkML Template file structure

DataHarmonizer provides spreadsheet data entry and validation templates as defined by [LinkML schemas](https://linkml.io/).  It doesn't implement all of LinkML's functionality but it covers parts pertinent to tabular data management.  DataHarmonizer's **/templates/** folder contains individual folders, each dedicated to serving up the templates specified in its **schema.js** file, which is a browser-loadable javascript version of the native LinkML **schema.yaml** file in the same folder. The schema.js file provides DataHarmonizer with all the textual, datatype and other information used to compose each section and column of a user-editable spreadsheet.

Before getting into the details, we should note LinkML's basic names for data schema parts:

* A LinkML **schema** contains classes, slots, enums, types, and settings as described below. 
* A LinkML **class** is used to hold a spreadsheet template specification. It can define its own slots (fields), or draw from a common pool of slots that the schema provides for any template to use.
* A LinkML **slot** holds a field specification, so it controls the data entry and validation for a spreadsheet column's cells.
* A LinkML **enum** holds a flat or hierarchic list of categorical picklist values that can be used by one or more slots.
* A LinkML **type** often corresponds to a database field datatype, and is referenced in a slot's **range** of acceptable values.

## Building schema.js

The command line [/script/linkml.py](https://github.com/cidgoh/DataHarmonizer/blob/master/script/linkml.py) python script is required to generate a **schema.js** file from a source **schema.yaml** file.  (DataHarmonizer can't read a LinkML in its native YAML format and still run as a webserver-less browser app, hence this build step).  With a terminal window open on a particular template directory,

`> python3 ../../script/linkml.py -i schema.yaml`

will generate a **schema.js** file in the same directory (the -i input parameter allows selection of source LinkML schema files having different names but the output is always schema.js).  This script uses LinkML runtime calls to augment classes and add generic LinkML datatypes to schema.js .  Also, this script adds the template(s) in schema.js to the DataHarmonizer templates menu.  It creates the **/template/menu.js** script if needed, and then augments or updates the list of templates it contains with the schema template(s) being generated.

_Note that DataHarmonizer <=0.15.5 only allowed one template per template folder (in data.js), while the LinkML specification brings the ability to have multiple templates in a single schema.yaml specification, with the sharing of fields and picklists._

Note, if you want to validate a hand-edited schema.yaml from LinkML's perspective, you can use the gen_yaml program that is provided with LinkML runtime:

`> gen-yaml schema.yaml`

This will indicate whether schema.yaml is in good shape by outputting a textual display of the schema. It tests a few things that the linkml.py script itself doesn't check. However, it may have cryptic error reporting (e.g. no line number for problem encountered).

## Template folder file overview

Each templates/ subfolder typically includes:

| file | description |
| --- | --- |
| **schema.js** | A file containing the **schema.yaml** content, with some adjustments, in json format which DataHarmonizer loads directly in main.html. |
| **schema.yaml** | A YAML formatted file containing a LinkML specification for one or more spreadsheet templates, each represented as a LinkML class (which defines all columns and sections of columns for the spreadsheet), along with any necessary supporting LinkML "enums", "types", and "slots". |
| **SOP.pdf** | Statement of Procedure document. Note, if this isn't included, a broken link will occur in Help menu's SOP link. |
| **export.js** | Contains permitted export data formats, and any custom transformation case code that DataHarmonizer's generic field export options can't handle. |
| **exampleInput/** | A folder containing spreadsheet data that tests validation success or failure cases. |
| **schema_core.yaml** | Optional. A manually managed main LinkML schema file that schema_slots.yaml and schema_enums.yaml are merged with.  It contains custom data types, namespace prefixes, and settings. |
| **schema_slots.tsv** | Optional. A list of all classes (templates) and their slot definition parts (fields). |
| **schema_enums.tsv** | Optional. A list of all categorical selection lists used by the schema's slots. |

For all the .tsv and .yaml files, although UTF8 characters are generally acceptable, it helps to normalize any quotes or dashes in column header or field text to basic - and " quotes.

## Building schema.yaml via field and picklist tables

A LinkML **schema.yaml** file can be maintained directly with a text editor or some other editing tool, but we have also allowed it to be generated as a function of a few other tabular files, making it easier to maintain via team editable Google Sheets for example. To do this, three files are required:

- **schema_core.yaml** for specifying the necessary parts of a LinkML schema as a whole
- **schema_slots.tsv**, a tab delimited text file for specifying templates and their fields (LinkML classes and their slots).
- **schema_enums.tsv**, a tab delimited text file for specifying categorical pick lists that a field might require.

The schema_slots.tsv and schema_enums.tsv files' first row contains LinkML slot names or DataHarmonizer friendly variants as described below.  Ensure that the field content of these files does not have extra carriage returns or line feeds (or spaces instead of tabs) as these likely will cause errors as they are read and compiled into schema.yaml.  Erroneous line feeds can be detected when viewing either .tsv file by seeing if text from one row appears on next row even when "word wrap" feature is turned off in a text editor - an indication that a carriage return was copied over from in content of a spreadsheet cell text value.

Examples of the Google Sheets sources for schema_slots.tsv and schema_enums.tsv files are in tabs of this table of [viral pathogen data collection standards](https://docs.google.com/spreadsheets/d/1jPQAIJcL_xa3oBVFEsYRGLGf7ESTOwzsTSjKZ-0CTYE#gid=831092500).  For example, the CanCOGeN-slots and CanCOGeN-enums tabs are copied in their entirety into the tab delimited /template/canada_covid19/ folder's [schema_slots.tsv](https://github.com/cidgoh/DataHarmonizer/blob/master/template/canada_covid19/schema_slots.tsv) and [schema_enums.tsv](https://github.com/cidgoh/DataHarmonizer/blob/master/template/canada_covid19/schema_enums.tsv) files, which are then processed along with [schema_core.yaml](https://github.com/cidgoh/DataHarmonizer/blob/master/template/canada_covid19/schema_core.yaml) to create [schema.yaml](https://github.com/cidgoh/DataHarmonizer/blob/master/template/canada_covid19/schema.yaml)

To generate or refresh **schema.yaml** from the above, run this in the template's directory:

`> python3 ../../script/tabular_to_schema.py`

## schema.yaml and schema_core.yaml structure

The **schema.yaml** contains a list of all possible templates for that folder, and supporting information.  For those who are building schema.yaml from the 3 tables above, the **schema_core.yaml** file populates schema.yaml's top level entities.  Generally schema.yaml and schema_core.yaml contain:

* A generic resolvable URI for the schema, in this case a toy "example.com" one.
* A name and description for the schema.
* An imports section that indicates below to include the LinkML built-in data types such as decimal and date.
* A list of prefixes that may occur in ontology or other term IRI references.
* Objects containing dictionaries of classes (templates), slots (fields), enumerations (pick lists), types (datatypes), and settings (search & replace key / values). 

From the example schema_core.yaml below, the "CanCOGeN Covid-19" schema will be built, with one "CanCOGeN Covid-19" class (template) which DataHarmonizer will show in its menu system.  

```
id: https://example.com/CanCOGeN_Covid-19
    name: CanCOGeN_Covid-19
    description: ""
    imports:
      - "linkml:types"
    prefixes:
      linkml: "https://w3id.org/linkml/"
      GENEPIO: "http://purl.obolibrary.org/obo/GENEPIO_"
    classes:
      dh_interface:
        name: dh_interface
        description: "A DataHarmonizer interface"
        from_schema: https://example.com/CanCOGeN_Covid-19
      "CanCOGeN Covid-19":
        name: "CanCOGeN Covid-19"
        description: Canadian specification for Covid-19 clinical virus biosample data gathering
        is_a: dh_interface
    slots: {}
    enums: {}
    types:
      WhitespaceMinimizedString:
        name: "WhitespaceMinimizedString"
        typeof: string
        description: "A string that has all whitespace trimmed off of beginning and end, and all internal whitespace segments reduced to single spaces. Whitespace includes #x9 (tab), #xA (linefeed), and #xD (carriage return)."
        base: str
        uri: xsd:token
      Provenance:
        name: "Provenance"
        typeof: string
        description: "A field containing a DataHarmonizer versioning marker. It is issued by DataHarmonizer when validation is applied to a given row of data."
        base: str
        uri: xsd:token
    settings:
      Title_Case: "(((?<=\\b)[^a-z\\W]\\w*?|[\\W])+)"
      UPPER_CASE: "[A-Z\\W\\d_]*"
      lower_case: "[a-z\\W\\d_]*"
```

As described later, the "slots: {}" and "enums: {}" dictionaries get filled in by the tabular_to_schema.py script which processes schema_slots.tsv and schema_enums.tsv content. 

**IMPORTANT**: DataHarmonizer will add each schema class as a template to its menu system if it finds that the class has an "**is_a**" relationship to the special "**dh_interface**" class. 

## Data Types

The data types available for a slot to reference and which control user interface functionality are listed in the schema.js **types** dictionary.  It reflects custom types specified in the schema.yaml types dictionary as well as the generic linkml:types which should be set in the imports section.  The schema_core.yaml file contributes to both these type sources.

The **types** object should include the **WhitespaceMinimizedString** shown above (it translates to the XML xsd:token data type). This enables slots that hold strings to use it as their range especially in the case where a string field is stored in a tab or comma separated tabular dataset field.

The **Provenance** type is a special data type which, on validation, inserts or overwrites a "DataHarmonizer provenance: vX.Y.Z" string as content for each row to indicate which version of DataHarmonizer has done the validation. (In the future this may also take on the version of the template, and other information).
 
Additional types, imported via linkml.py, include:

| type | description | XML equivalent | OLD DataHarmonizer type |
| --- | --- | --- | --- |
| string | A character string | xsd:string | xs:token |
| integer | An integer | xsd:integer | xs:nonNegativeInteger |
| boolean | A binary (true or false) value | xsd:boolean | - |
| float | A real number that conforms to the xsd:float specification | xsd:float | - |
| double | A real number that conforms to the xsd:double specification | xsd:double | - |
| decimal | A real number with arbitrary precision that conforms to the xsd:decimal specification | xsd:decimal | xs:decimal |
| time | A time object represents a (local) time of day, independent of any particular day | xsd:dateTime | - |
| date | a date (year, month and day) in an idealized calendar | xsd:date | xs:date |
| datetime | The combination of a date and time | xsd:dateTime | - |
| uriorcurie | a URI or a CURIE | xsd:anyURI | - |
| uri | a complete URI | xsd:anyURI | - |
| ncname | Prefix part of CURIE | xsd:string | - |
| objectidentifier | A URI or CURIE that represents an object in the model. Used for inheritence and type checking | shex:iri | - |
| nodeidentifier | A URI, CURIE or BNODE that represents a node in a model. | shex:nonLiteral | - |

_The old DataHarmonizer <= 0.15.5 had some data types that are now handled as properties of slots:_

* _**select**: This is now replaced by a range containing the name of the enumeration to use as a menu_
* _**multiple**: In addition to supplying a range as with select above, a slot property called "**multivalued**" is set to TRUE_
* _**xs:unique**: Replaced by a slot property called **identifier** with a TRUE value._
* _**xs:token**: Usually replaced by type **WhitespaceMinimizedString**_
* _**xs:date**: Replaced by type **date**_
* _**provenance**: Replaced by the DataHarmonizer 1.0.0 custom **Provenance** type_


## A LinkML slot's key properties

Detailed information about these parameters from a LinkML perspective is [here](https://linkml.io/linkml/developers/tool-developer-guide.html).

| property | description |
| -- | -- |
| **title** | A user-friendly label that gets displayed in the first row of spreadsheet column |
| **name** | optional but may supply the database field name, if different from the title. |
| **slot_group** | the section header of the template this field should be displayed under.  Note that output .tsv and .csv tabular data will show section header names in the first row, and the second row for field/column names. |
| **description** | Helpful description of what field is about. Available in column help info. |
| **comments** | Data entry guidance for a field.  Available in column help info. |
| **examples** | An array of values which are displayed as a bulleted list in column help info. |
| **slot_uri** | an ontology id or URI that provides a unique semantic web identifier for this slot. (_Was Ontology ID in DH <= v0.15.5_) |
| **range** | A data type that a slot value validates to. |
| **any_of** | A list of ranges that indicate the kind of data this slot validates to. |
| **identifier** | If true means this field value should be unique within the column (of tabular data). |
| **multivalued** | If true then more than one value is allowed for this field.  Multiple values are usually delimited by semi-colons. |
| **required** | If true means this field requires a data value. |
| **recommended** | If true means this field is suggested for data entry but this is not required. |
| **minimum_value** | Contains a minimum numeric number that a decimal or integer value can take on. |
| **maximum_value** | Contains a maximum numeric number that a decimal or integer value can take on. |
| **todos** | Currently DataHarmonizer uses this special field to list a set of minimum and maximum conditions that a date can match to, e.g. "<={today}" will cause a date entry to be validated against today; if it is in the future, validation will fail.  This functionality may be moved over to LinkML "rules" as that is finalized. |
| pattern | A regular expression to validate a field's textual content by.  Include ^ and $ start and end of line qualifiers for full string match.  Example simple email validation: ^\S+@\S+\.\S+$ |
| **structured_pattern** | A LinkML system for specifying strings containing regular expression pattern names which are compiled into a pattern.  Takes advantage of search and replace operations of names stored in a schema's **settings** dictionary.
| **exact_mappings** | A list of external database fields this slot's content could be exported to. |

Description, comments, and examples properties and a few other properties get echoed in column display information when double-clicking on column header, and are also echoed in the Help menu "Reference Guide". 

_DataHarmonizer <=0.15.5 used to have a "capitalize" field that would control capitalization of a given field with options [ lower | UPPER | Title ], but this functionality is now achieved by specifying 
{lower_case} or {UPPER_CASE} or {Title_Case} in the **structured_pattern** field._

The **specimen collector sample ID** slot below shows a typical template field specification.  

```
  specimen collector sample ID:
    name: specimen collector sample ID
    title: specimen collector sample ID
    description: The user-defined name for the sample.
    comments: Every Sample ID from a single submitter must be unique. It can have
      any format, but we suggest that you make it concise, unique and consistent within
      your lab, and as informative as possible.
    examples:
    - value: prov_rona_99
    slot_uri: GENEPIO:0001123
    range: WhitespaceMinimizedString
    required: true
    exact_mappings:
    - GISAID:Sample ID given by the sample provider
    - GISAID:Sample ID given by the submitting laboratory
    - NCBI_BIOSAMPLE:sample_name
    - NCBI_SRA:sample_name
    - NCBI_Genbank:sample_name
    - NCBI_Genbank_source_modifiers:Sequence_ID
```

### Slot range and any_of properties

In the LinkML schema, slots can describe elemental data entry fields, including those that capture numbers, dates, strings, or categorical values.  Alternately, a slot might contain more complex data structures such as value + unit combinations.  Each slot can have one or more ranges specified that supply a field type or complex structure reference.  If a slot has only one range data type, such as "decimal", that will be found in its "**range**" property.  

If a slot has multiple range possibilities, each range will be listed in an "**any_of**" property list. For example the "sample collected by" slot below has an "any_of" list of ranges containing "WhitespaceMinimizedString" and a "null value menu", thus allowing a free text entry, but also a menu of metadata values like "Missing", "Not Collected", "Restricted Access", etcetera :

```
  sample collected by:
    ...
    any_of:
    - range: WhitespaceMinimizedString
    - range: null value menu
```
## Augmenting generic slot definitions with class specific properties

A class may include a **slot_usage** dictionary, which allows the listing of generic slots to include in the class, along with other properties to augment them with for the given class.  In this way:

* a slot's ordering is controlled by way of a **rank** property. 
* a **slot_group** property controls which section the slot occurs within. 

Other properties such as required or recommended can be added here too.

## Enumerations

Field picklist menus are stored in a schema's **enums** dictionary with picklist menu name as a key, and the resulting object containing a **permissable_values** array of picklist items. Each item can have a **meaning** ontology identifier for mapping purposes.  As shown there is a mechanism to make them hierarchical rather than just flat, using the "is_a" property.  Here 'Ageusia (complete loss of taste):' is_a 'Abnormality of taste sensation', so user interfaces have the information to position Ageusia under its parent in the menu system, as DataHarmonizer does.  Finally, there is a mechanism for each picklist item to be mapped to another database's field content by way of the **exact_mappings** parameter which holds a database namespace reference, a field name to map to, and optionally, a value to map to, all separated by colons.

```
  signs and symptoms menu:
    name: signs and symptoms menu
    permissible_values:
      Abnormal lung auscultation:
        text: Abnormal lung auscultation
        meaning: HP:0030829
      Abnormality of taste sensation:
        text: Abnormality of taste sensation
        meaning: HP:0000223
      Ageusia (complete loss of taste):
        text: Ageusia (complete loss of taste)
        meaning: HP:0041051
        is_a: Abnormality of taste sensation
```
The text property isn't necessary if spelled out as the object's key label too.

### Date Precision

Often the date or date and time of an event such as sample collection is recorded to some degree of precision.  However database date and datetime types usually don't have any formal way of incorporating that precision information.  We have provided one way of enabling precision to be specified which also causes entered dates to be normalized to some extent on loading of a dataset.  The mechanism is fairly simple: if a specification supplies an ISO 8601 date field, like "**sample collection date**" then if one also includes the same field with a " unit" suffix, i.e. "**sample collection date unit**", then DH will take this as a signal to apply the following normalization mechanism:

The image below shows that date formatting is being normalized row-by-row to the YYYY-01-01 or YYYY-MM-01 or YYYY-MM-DD degree of precision based on other field's " precision" setting. This approach supports dates destined for database date fields, that need date comparison for order at least, and in a sense matching granularity, e.g. year entries will match perfectly, month ones will too, etc.

Here is the spreadsheet data before it gets opened in DataHarmonizer: 

![Raw data](https://raw.githubusercontent.com/cidgoh/DataHarmonizer/master/images/widgets/date_precision_example_data.jpg)

When it is opened in DH, the dates get adjusted to match granularity:

![Validated data](https://raw.githubusercontent.com/cidgoh/DataHarmonizer/master/images/widgets/date_precision_normalized_data.jpg)

As well if some dates can't be matched to granularity (say month is missing but that's the granularity set) then DH will currently put an "\_\_" underscore value in appropriate position in date so that validation trips and user is drawn to specify the desired granularity. For example if "month" is granularity unit, but given date is just year "2020", then entry will be converted to "2020-\_\_-01", thus triggering validation error.

If one simply name the "date ... unit" field to have a different suffix, like "... precision", then the whole automatic normalization (to first day of month, or first month) process is skipped:

![Unchanged data](https://raw.githubusercontent.com/cidgoh/DataHarmonizer/master/images/widgets/date_precision_unchanged_data.png)

Code portions of this solution involve the setDateChange() function. This doesn't currently handle time precision however.

### Numeric Bins

Often there is a need to specify a number specifically, such as an age at time of sample collection, but at the same time offer a range of bin entries for the same datum, for data normalization between databases or for preserving privacy through aggregation.  DataHarmonizer has a mechanism for simplifying the data entry involved in such work by allowing a numeric field, such as "age", to be followed by an optional "unit" (such as a pulldown menu including "month" and "year"), followed by a select menu of numeric ranges, each of which is a string of text containing leading and tailing integers that can be parsed into the ranges that the single numeric field can be validated within. **On dataset load, and on data entry, the bin will be updated in accordance with the numeric field and unit field entries automatically**.

![Advanced bin functionality](https://raw.githubusercontent.com/cidgoh/DataHarmonizer/master/images/widgets/numeric_unit_bin.jpg)

The key to activating this functionality is in the field names.  Given a field name "X", having special field names "X unit", and "X bin" will trigger this function. The unit field is optional, and is a bit of a hack.  If one includes "month" in it, then the numeric field entry will be multiplied by 12 (months) in order to find the right bin to fit it in.  In the future a better way of providing semantics and field connectivity will be offered.


### Template field (slot) specification:

Previously the content of schema.yaml was described.  To fashion schema.yaml from lists of slots and enumerations we need to detail the structure of schema_slots.tsv and schema_enums.tsv .

#### schema_slots.tsv

| property | description |
| -- | -- |
| **class_name** | a semi-colon delimited list of classes (templates) that the current row applies to. (It will be reused row-by-row until it is set by a different value on a subsequent row). |
| **slot_group** | A user-friendly section label that this slot will be listed under in the two row header DataHarmonizer user interface. |
| **slot_uri** | an ontology id or URI that provides a unique semantic web identifier for this slot. (_Was Ontology ID in DH <= v0.15.5_) |
| **title** | A user-friendly label that gets displayed in the second row of spreadsheet column |
| **name** | optional but may supply the database field name, if different from the title. (In the template code title will be copied into empty name entries.) |
| **range** | A data type that a slot value validates to, which can be a date, decimal, a picklist menu name of categorical choices, etc. |
| **range_2** | An additional data type that a slot value validates to, which can include a semi-colon delimited list of other picklist menus. This and the range field are converted into the "any_of" structure of range specifications.  This enables a menu of metadata values like "Missing", "Not Collected" etc. |
| **identifier** | If true means this field value should be unique within the column (of tabular data). |
| **multivalued** | If true then more than one value is allowed for this field.  Multiple values are usually delimited by semi-colons. |
| **required** | If true means this field requires a data value. |
| **recommended** | If true means this field is suggested for data entry but this is not required. |
| **minimum_value** | Contains a minimum numeric number that a decimal or integer value can take on. Can also include dates to test against, including the special value "{today}"  See **todos** reference above. |
| **maximum_value** | Contains a maximum numeric number that a decimal or integer value can take on. . Can also include dates to test against, including the special value "{today}". See **todos** reference above. |
| pattern | A regular expression to validate a field's textual content by.  Include ^ and $ start and end of line qualifiers for full string match.  Example simple email validation: ^\S+@\S+\.\S+$ |
| **structured_pattern** | A LinkML system for specifying strings containing regular expression pattern names which are compiled into a pattern.  Takes advantage of search and replace operations of names stored in a schema's **settings** dictionary.
| **description** | Helpful description of what field is about. Available in column help info. |
| **comments** | Data entry guidance for a field.  Available in column help info. |
| **examples** | An array of values which are displayed as a bulleted list in column help info. |
| **EXPORT_...** | A list of 0 or more export target columns that provide instructions for mapping to external database fields. Each becomesan export template option. |


The class_name field's ability to list several classes allows:

* Two classes in the same row to have an identical slot specification, which will be provided in the schema's "slots" dictionary.
* A slot (field) and its specification can be listed for one class on one row, and on the next row mention the same slot for a different class. The tabular_to_schema.py script will tease out what is common in the two slots and will store that in the generic slot definition, and meanwhile place the properties unique to each class in the class's respective slot_usage entry for that slot.

#### schema_enums.tsv:

<google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

title | meaning | menu_1 | menu_2 | menu_3 | menu_4 | menu_5 | description | EXPORT_GISAID | EXPORT_CNPHI | EXPORT_NML_LIMS | EXPORT_BIOSAMPLE | EXPORT_VirusSeq_Portal | ontology label | definition | definition source | exact synonym | broad synonym | narrow synonym | Parental Term | Parental Term URL | Issues / Status | Other |   |   |  

| property | description |
| title | Title of enumeration (menu) of categorical choices. |
| -- | -- |
| -- | -- |
| -- | -- |
| -- | -- |
| -- | -- |
| -- | -- |
| -- | -- |

### EXPORT_ fields

Template specification columns that are named **EXPORT_[export format keyword]** (e.g. EXPORT_GSAID) get translated into a simple export format data structure associated with each applicable template column field in data.js.  

If the export format keyword is listed in main.js at top in the TEMPLATES dictionary, its dictionary key becomes a menu option under the DataHarmonizer "Export To ..." menu list.

* For DataHarmonizer template column field specifications, a value in an EXPORT_[export format keyword] column field is treated as an export format column name to export the template spreadsheet's column field data to.
* Similarly, for template select and multiple select values, a value in an EXPORT_[export format keyword] will cause a source field to be transformed into given target export field.

Two additional features enable many common transform tasks:
* A semicolon ";" symbol existing in an EXPORT_ field value will cause the source template's field value to be channeled to the multiple export fields separated by the semicolon. If an export field target is mentioned on multiple field specification rows of the template, then the values of the source fields, if any, will be concatenated into the export target field, in order (with delimiters as placeholders for any empty component values).
* In addition, if a targeted export field is specified as a key:value pair, i.e. "[export field name]:[string]" format, then the input field value will be transformed to the given export string value. This allows conversion of values from source to export, and is pertinent to selection lists choices that vary across systems but which are semantically equivalent.

There are inevitably export data transformation cases that the above functionality can't handle.  For this custom coding in an **export.js** file is required. Documentation on this coming soon!


## Testing and using templates

A number of templates are hard-coded into the DataHarmonizer menu system (see templates/menu.js), but one can load a template that is not in the menu by using the following URL pattern with "template" parameter:

    //[path to DataHarmonizer app folder]/DataHarmonizer/main.html?template=[template folder name]/[template name]

For example, local file reference

    file:///Users/[path to DataHarmonizer app folder]/DataHarmonizer/main.html?template=gisaid/GISAID

or web URL

    http://genepio.org/DataHarmonizer/main.html?template=gisaid/GISAID

can be used to access the GISAID template in the DataHarmonizer /template/gisaid/ folder. 

This enables development and use of customized or new templates. _Note: DataHarmonizer <=0.15.5 only needed the template folder name, but as we can now store multiple templates in a template folder, the template name must be specified too._
