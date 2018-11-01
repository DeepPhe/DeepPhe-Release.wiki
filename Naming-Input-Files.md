
### Naming the files you will input to DeepPhe

Following these naming conventions may produce better results, because DeepPhe places importance on different sections based on the type of report/note.

DeepPhe will be able to distinguish between radiology reports, pathology reports, and clinical notes if you use the following as part of the filename.

For Clinical Notes, use one of these
* NOTE
* PGN
* DS

For Pathology Reports, use one of these
* SP
* PATH

For Radiology Reports, use one of these
* RAD

#### Grouping your files by patient

For each patient, create a subdirectory.
For each subdirectory, put all reports and notes that are to be processed for that patient into the same subdirectory.

#### Example
For example, you might names your files like this

&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.11.30_0001_rev.03_NOTE.txt  
&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.11.30_0002_rev.01_NOTE.txt  
&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.12.01_0001_rev.01_PATH.txt  
&nbsp;&nbsp;&nbsp;&nbsp; patient123456_2019.12.03_0001_rev.01_DS.txt  
  
&nbsp;&nbsp;&nbsp;&nbsp; patient001234.2019.12.01_0001_rev.01.NOTE.txt  

If the directory you plan to use for input to DeepPhe for those files is `/tmp/data`, you would need to create two subdirectories; you might name them as follows
  
&nbsp;&nbsp;&nbsp;&nbsp; /tmp/data/PT123456/  
&nbsp;&nbsp;&nbsp;&nbsp; /tmp/data/PT001234/

The first would contain the 4 files for patient123456

The second would contain the single file for patient001234

### Explanation of the origin of the abbreviations used
- PGN - Progress Note
- DS - Discharge Summary
- NOTE - Clinical Note
- SP - Surgical Pathology
- PATH - Pathology Report
- RAD - Radiology Report

## Next Step

See the sidebar for the typical next step.