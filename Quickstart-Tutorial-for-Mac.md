Before beginning this tutorial, please install DeepPhe for [Mac](Mac-Installation-Instructions).

# Overview

This tutorial will take you through the following steps:
1. Starting the DeepPhe Database
2. Starting the DeepPhe Pipeline Runner GUI
3. Configuring the DeepPhe Pipeline Runner GUI to process the provided example fictitious patient reports
4. Processing the fictitious patient reports and saving the results to the DeepPhe Database, and to various output files
5. Viewing the results in the DeepPhe Visualizer

## Starting the DeepPhe Launcher Menu

When you run the DeepPhe Launcher you will be met with this window:

<img src="images/Mac_Quickstart/pt1.png" width="500"/>

The DeepPhe database will automatically be started on launch, so the DeepPhe Pipeline Runner GUI has a place to store results, and those results can be viewed in the DeepPhe Visualizer.

DeepPhe uses a Neo4j Database to store results. 

## Starting the DeepPhe Pipeline Runner GUI

Now that the database is running, we are ready to start the DeepPhe Pipeline Runner GUI.  We start the DeepPhe Pipeline Runner GUI by clicking on the leftmost button on the menu screen labled "Patient Phenotype Summarizer".

Another window should pop up that looks like this:

<img src="images/Mac_Quickstart/pt2.png" width="500"/>

## Configuring the DeepPhe Pipeline Runner GUI 

Welcome to the DeepPhe Pipeline Runner GUI

Before we run, we should take note of the configurations of the Pipeline Runner. Once you first launch the application 
the parameters are all set to run an example dataset. If you choose to customize the parameters, please take a look at 
the available parameters you can change below.

#### DEFAULT PARAMETER VALUES
* <code>InputDirectory:</code> /Users/yourHomeDirectory/DeepPheDocs
* <code>OutputDirectory:</code> /Users/yourHomeDirectory/DeepPheDocsOutput (directory must exist on filesystem)
* <code>StartNeo4j:</code> (leave blank)
* <code>StopNeo4j:</code> (leave blank)
* <code>Neo4jUri:</code> bolt://127.0.0.1:7687
* <code>Neo4jUser:</code> neo4j
* <code>Neo4jPass:</code> neo4jpass


## Process Patient Reports

We are all set and ready to run.  To run the DeepPhe phenotype summarization pipeline, click the green button at the top of the screen that looks like a person on a run.

The DeepPhe phenotype summarization pipeline will run and display a "COMPLETE" message when it's finished.

<img src="images/Mac_Quickstart/pt3.png" width="500"/>

The window should also look like this once the summarization is complete:

<img src="images/Mac_Quickstart/pt4.png" width="500"/>




## View Results in the DeepPhe Visualizer

With the patient reports processed by the DeepPhe phenotype summarization pipeline, we can now view the results written to the database in the DeepPhe Visualizer.

All we have to do is go back to the DeepPhe Menu and select the middle button labeled "DeepPhe Visualization Tool"

<img src="images/Mac_Quickstart/pt1.png" width="500"/>

The DeepPhe Visualizer will automatically open in a browser window.

<img src="images/Mac_Quickstart/pt5.png" width="500"/>
<img src="images/Mac_Quickstart/pt6.png" width="500"/>


## View Text File Output

Coming soon.

