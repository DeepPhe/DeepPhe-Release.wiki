## Overwriting
NOTE: Subsequent runs of the system will overwrite the output of a previous run unless you change the Output Directory.

## Formats
By default, the system outputs data in two formats
* a neo4j graph database
* bar-delimited files

The subdirectory names can be changed by modifying the piper file used to run the system.

### Neo4j graph database
Found by default under the EMR_EVAL subdirectory
The neo4j database is used by [DeepPhe-Viz](https://github.com/DeepPhe/DeepPhe-Viz)

Browsing the neo4j database is described in [Quick Start](https://github.com/DeepPhe/DeepPhe/wiki/Quick-Start#output-data-in-neo4j)

### Bar-delimited files
Found by default under the EMR_EVAL subdirectory

One file for each type 
* Cancer
* Tumor

Files have .bsv extension

First line contains column names

You can use your favorite tool for comparing text files to compare differences between runs of the system

These files can be used as input to the system evaluation tool [PhenotypeEval](Evaluating-System-Results) in order to compare two runs of the system or to compare system output to files you create containing your expected results.
