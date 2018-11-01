
## Telling the System which Directories to Use

There are a variety of ways to run the DeepPhe pipeline. Below we describe how to tell the system where to find the input and where to place output.

### Using the included GUI

The Piper File Submitter GUI can be launched from the command line or by using a maven profile.

Note these parameters within the GUI 
* Input Directory - point to a directory that contains one subdirectory per patient, containing all of the notes/reports for that patient
* Output Directory - point to the directory where output files and subdirectories will be created

The GUI will start with default settings to run documents with the breast cancer ontology. This can be changed by selecting a different piper file within the GUI.

### Using PiperFileRunner
If you start DeepPhe by using the [PiperFileRunner](https://cwiki.apache.org/confluence/display/CTAKES/Piper+Files) from cTAKES, the arguments to the **-i** and **-o** parameters are used for Input Directory and Output Directory.

For example, you might use these parameters

    -p  
    data/pipeline/DeepPhe.breast.piper  
    -i  
    data/sample/reports/  
    -o  
    "/Temp/DeepPhe-output/run001"  
    
where <code>data/sample/reports/</code> contains a subdirectory for each patient to be processed.

### Related pages

See [Naming Input Files](Naming-Input-Files).



