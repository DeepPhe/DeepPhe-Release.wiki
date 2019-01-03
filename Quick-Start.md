
# Quick Start for Cancer DeepPhe project, v0.2
## Prerequisites

You must have the following tools installed to build this project:

- [Oracle Java SE Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
- [Maven 3.x](https://maven.apache.org/download.cgi)
- [Neo4j 3.2.x Server](https://neo4j.com/download-center/#releases) to view graph database output

The following tools are recommended
- [IntelliJ](https://www.jetbrains.com/idea/) IDE is suggested to run the pipeline
- [Eclipse](https://eclipse.org/ide/) is another IDE that can be used to run the pipeline

#### Note: You cannot run the DeepPhe pipeline and the Neo4j server at the same time.  
To run a pipeline you must make sure that you **stop** the neo4j server.

## Obtaining the code

Please let us know if you download the code, even for a look, by posting to the [DeepPhe group]( https://groups.google.com/forum/#!forum/deepphe). Metrics on downloads and usage could help us with funding future enhancements.

There are several methods that can be used to obtain the DeepPhe code from GitHub.
The three most common are:
1. Download a Zip file from GitHub using a browser 
    1. [Download the Zip File](https://github.com/DeepPhe/DeepPhe-Release/archive/master.zip)
    2. Unzip the file

2. Clone using [Git](https://git-scm.com/)
    ````
    git clone https://github.com/DeepPhe/DeepPhe-Release.git
    ````

3. Checkout using [Subversion](https://subversion.apache.org/)
    ````
    svn co https://github.com/DeepPhe/DeepPhe-Release.git
    ````

_Please drop us a note if you obtain the code, by posting to the [DeepPhe group]( https://groups.google.com/forum/#!forum/deepphe)_.  Metrics on downloads and usage could help us with funding future enhancements.

## DeepPhe file structure

The DeepPhe root directory contains these Maven modules:
1. deepphe-ctakes-cancer
    - Code and resources to extend [Apache cTAKES&#8482;](ctakes.apache.org)
1. deepphe-data
    - A tool (PhenotypeEval) for evaluating system output
1. deepphe-distribution
    - Code and resources to create a binary installation of the DeepPhe system
1. deepphe-fhir
    - Code for Document and Phenotype summary internal representation
1. deepphe-neo4j
    - Code for [Neo4j 3.2.x](https://neo4j.com/) database input and output
1. deepphe-uima
    - Code and resources to perform Document and Phenotype summarization
1. deepphe-viz-neo4j
    - Code to create a plugin for [DeepPhe Viz](https://github.com/DeepPhe/DeepPhe-Viz)

There is also a ``data/`` directory with subdirectories containing:
1. ``data/sample/reports/patientX/``
    - three example notes for a fictional patientX
1. ``data/pipeline/``
    - configuration files to run the pipelines
1. ``data/output/patientX/``
    - sample output for the fictional patientX
1. ``data/sample/eval/``
    - sample gold standard annotations for the fictional patientX

## Running the DeepPhe software with Maven

### Graphical User Interface (GUI)

The system can be run by using a GUI from Apache cTAKES&#8482;, which is downloaded when you compile DeepPhe or start DeepPhe as described here.

The GUI can be launched using a [Maven Profile](http://maven.apache.org/guides/introduction/introduction-to-profiles.html).

The profile is named 'startGui' and will start with default settings to run notes for [patientX](#deepphe-file-structure) with the breast cancer ontology.
These settings include:
- Input Directory (with one subdirectory per patient, each subdirectory contains the patient's Notes/Reports) *
- Output Directory (for Summary files) *
- Domain Name (valid values: Breast, Melanoma, Ovarian)

Unless you are using a custom ontology, you only need to change the [Input and Output directories](Input-and-Output-Directories).

The GUI will allow you to load different pipelines, load and save custom pipeline parameters, and run pipelines.
See [Piper File Submitter GUI](https://cwiki.apache.org/confluence/display/CTAKES/Piper+File+Submitter+GUI) for more information.

#### Starting the Gui
The startGui Profile be run from the command line
````
mvn compile -PstartGui
````
or using an IDE with Maven integration such as [IntelliJ](https://www.jetbrains.com/help/idea/maven.html#use_profiles_maven).  

To run the Profile within IntelliJ
1. show the [Maven Projects](https://www.jetbrains.com/help/idea/maven-projects-tool-window.html) tool window if it is hidden
1. import the maven projects if IntelliJ did not automatically import them  
(you can use Reimport Maven Projects 
<img src="https://www.jetbrains.com/help/img/idea/2018.2/icons.actions.refresh.svg@2x.png" width="16" alt="Reimport Maven Projects icon"> within the [Maven Projects](https://www.jetbrains.com/help/idea/maven-projects-tool-window.html) tool window)
1. still within the Maven Projects tool window, open the list of Profiles
1. make sure runJcasGen is selected
1. make sure startGui is selected
1. under deepphe (root), open Lifecycle, and start "compile" (e.g. by double clicking)

## Running the DeepPhe software using a command line

### Building the binary installation

To more easily distribute the application to other machines that do not have the necessary developer environment, you can build a binary installation.

1.  Build the a binary Installation
     ````
     mvn clean package -Dmaven.test.skip=true
     ````
     This will create a file named `deepphe-0.2.0-bin.zip` in the directory `deepphe-distribution/target`.
     This will also create a file named `deepphe-viz-0.2.0-plugin.zip` in the directory `deepphe-viz-neo4j/target`, a file that is not necessary for the core the DeepPhe system but is necessary to [view data with DeepPhe Viz](#view-data-with-deepphe-viz).

2.  Copy the `deepphe-0.2.0-bin.zip` zip file to any directory and unzip it. Unzipping the file may take several minutes.
 
    After unzipping, you will have a directory named `deepphe-0.2.0-bin` and within that directory another named
`deepphe-0.2.0`.  On some system configurations the parent directory `deepphe-0.2.0-bin` will not exist, only the directory `deepphe-0.2.0`.

### Running the binary installation

1.  Open a command line.  
2.  Change directory to the `bin` directory within `deepphe-0.2.0`
3.  To run the Gui, execute:
     ````
     sh startNlpGui.sh
     ````
#### Note: The DeepPhe GUI can only run the pipeline once.  To run the DeepPhe pipeline a second time you must restart the GUI.
     
## View data with [DeepPhe Viz](https://github.com/DeepPhe/DeepPhe-Viz)

After [building the binary installation](#building-the-binary-installation) you have a file named `deepphe-viz-0.2.0-plugin.zip` in the directory `deepphe-viz-neo4j/target`.  This compressed file contains a directory named `plugins`.  The contents of the `plugins` directory must be copied to your Neo4j 3.2.x plugins directory.   Neo4j 3.2.x uses these libraries in `NEO4J_HOME/plugins` to interact with the customized DeepPhe system database.

After running the pipeline you have a `deepphe.db` folder generated in a folder named `output_graph`.

For information on installing and running the DeepPhe Viz tool, please visit [DeepPhe Viz](https://github.com/DeepPhe/DeepPhe-Viz).

#### Note: Existing files in the output_graph directory are overwritten when DeepPhe is run with the same Output Directory.
Be sure to make a copy of an existing graph if you wish to keep it.
#### Note: You cannot run the DeepPhe pipeline and the Neo4j server at the same time.  
To run a pipeline you must make sure that you **stop** the neo4j server.
#### Note: Because of Neo4j version differences, you must use a version of Neo4j in the 3.2.x family.  Any version of Neo4j outside the 3.2.x range will not work with DeepPhe version 0.2.0.

## More Documentation
* Visit the [Introductory page / README](https://github.com/DeepPhe/DeepPhe-Release/blob/master/README.md)
* Visit other pages on this Wiki using the links on the sidebar
