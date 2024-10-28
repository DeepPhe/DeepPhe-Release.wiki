Using the .piper configuration file, various output writers can be added to the DeepPhe pipeline.  These various writers can be used to answer questions such as:

1. What are the relevant biomarkers and mutations identified in ONE pathology report for a specific patient?

2. What are the relevant biomarkers and mutations identified in ALL pathology reports for a specific patient?

3. What treatments were identified in the reports?

etc...(more later)

# File Types


JSON

| filename | section | description |
| --- | --- | --- |
| _PatientID_.json | id | The patient ID |
|  | name | The patient's name |
| _PatientID_\_Cancers.json | tumors | A list of tumors (identified by a conceptId) and the tumor's attributes (Location, Topography, Laterality, Behavior, etc.) |
|  | attributes | A list of the Cancer attributes (Grade, Stage, Treatments, Procedures, etc.)|
| _PatientID_\_Concepts.json ||
| _PatientID_NoteID_\_Doc.json ||




