### DeepPhe Input Files

DeepPhe can only process plain text files.  It does not handle files with embedded note text, markup tags or binary formats (word, pdf).

### DeepPhe Input File Directories

DeepPhe associates notes with patients based upon directory structure.  Create a single directory to contain a collection of patients.  Within that directory create a directory per patient.  Place all notes associated with a patient in that patient's directory.

#### Example

<img width="471" alt="dir_structure" src="https://user-images.githubusercontent.com/11561825/154339009-39c6863e-2f25-4edb-84b4-63c0584bfd40.png">

DeepPheDocs/input/<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1/<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc2_SP.txt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc4_NOTE.txt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fake_patient2/<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fake_patient2_doc3_RAD.txt<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; fake_patient2_doc4_SP.txt<br>



### DeepPhe Input File Names

Follow these naming conventions to produce better results.  DeepPhe places importance on different sections based on the type of report/note.  Use the following filename suffixes preceded by the underscore ``_`` character:

Clinical Notes:
* NOTE
* PGN
* DS

Pathology Reports:
* SP
* PATH

Radiology Reports:
* RAD

## Examples

<img src="images/Preparing_input_files/example_file_names.png"/>

&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc1_RAD.txt\
&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc2_SP.txt\
&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc3_NOTE.txt\
&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc4_DS.txt\
&nbsp;&nbsp;&nbsp;&nbsp; fake_patient1_doc9_PATH.txt 

### Explanation of the origin of the abbreviations used
- PGN - Progress Note
- DS - Discharge Summary
- NOTE - Clinical Note
- SP - Surgical Pathology
- PATH - Pathology Report
- RAD - Radiology Report


