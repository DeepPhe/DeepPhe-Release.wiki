Before beginning this tutorial, please install DeepPhe using the [DeepPhe Installer](Windows-Installation-Instructions).

# Overview

This tutorial will take you through the following steps:
1. Starting the DeepPhe Database
2. Starting the DeepPhe GUI
3. Configuring the DeepPhe GUI to process the provided example fictitious patient reports
4. Processing the fictitious patient reports and saving the results to the DeepPhe Database, and to various output files
5. Viewing the results in the DeepPhe Visualizer

## Starting the DeepPhe Database

The first thing we will need to do is start the DeepPhe database so the DeepPhe GUI has a place to store results, and those results can be viewed in the DeepPhe Visualizer.

DeepPhe uses a Neo4j Database to store results.  To start the DeepPhe database, go to your DeepPhe installation directory ("DeepPhe" in your Applications folder by default), and click the start-neo4j.command.  



<img width="572" alt="neo4j-folder" src="https://user-images.githubusercontent.com/11561825/150010455-79e9be39-ed95-4a03-87c3-fa10b01158d9.png">

Once the DeepPhe Database is running you will see a terminal that looks as follows.

<img width="572" alt="run-neo4j" src="https://user-images.githubusercontent.com/11561825/150010463-6839cfa4-7834-4f69-b56c-ff27001106c7.png">

Those familiar with databases can monitor this window for debug messages written by DeepPhe.  Most users can happily ignore this window, but it *must* remain open while using DeepPhe or the DeepPhe-Visualizer.

## Starting the DeepPhe GUI

Now that the database is running, we are ready to start the DeepPhe GUI.  

Open your Start Menu and click on the DeepPheGUI shortcut. 

<img width="572" alt="deepphe-folder" src="https://user-images.githubusercontent.com/11561825/150010867-422a78d6-526e-4c59-a408-6c1103091024.png">

## Configuring the DeepPhe GUI 

Welcome to the DeepPhe GUI

<img width="572" alt="gui-blank" src="https://user-images.githubusercontent.com/11561825/149585474-5be9f1de-46f1-49c4-91b7-366433f76b37.png">

Before we run, we first need to configure the GUI to process the example patient reports.  Set the parameters as follows:

* InputDirectory: /Users/yourHomeDirectory/DeepPheDocs
* OutputDirectory: /Users/yourHomeDirectory/DeepPheDocsOutput (directory must exist on filesystem)
* CancerEvalFile (v4.0.2) or RunName (later versions): DeepPheTutorial
* StartNeo4j: (leave blank)
* StopNeo4j: (leave blank)
* Neo4jUri: bolt://127.0.0.1:7687
* Neo4jUser: neo4j
* Neo4jPass: neo4jpass

On my system, the parameters are set as follows:

<img width="572" alt="params" src="https://user-images.githubusercontent.com/11561825/149579824-08630c0b-b568-4399-8007-45eda5518ccf.png">

## Process Patient Reports

We are all set and ready to run.  To run DeepPhe, click the green button at the top of the screen that looks like a person on a run.

DeepPhe will run and display a "COMPLETE" message when it's finished.

![deepphe-run-complete](https://user-images.githubusercontent.com/11561825/149580580-c381ca7e-375c-49ba-b732-8cd8b9d91d44.png)

Depending on the version of DeepPhe you are running, DeepPhe will either close automatically or ask you to press a button to close DeepPhe.  If the DeepPhe software didn't close automatically, you can close it now.

## View Results in the DeepPhe Visualizer

With the patient reports processed by DeepPhe, we can now view the results written to the database in the DeepPhe Visualizer.


Open your start menu and then click the Start Visualizer shortcut:

<img width="572" alt="viz-click" src="https://user-images.githubusercontent.com/11561825/150013119-df8fb1f0-5fa8-4f3a-b2e8-a58e3afb84cc.png">

This script will start Node.js, install some required packages...

<img width="571" alt="viz-start-term" src="https://user-images.githubusercontent.com/11561825/150013122-78901b06-97fe-4540-b7a9-8efb76ee113d.png">

The DeepPhe Visualizer will automatically open in a browser window.

![viz](https://user-images.githubusercontent.com/11561825/150013121-9fb09862-da3d-4597-b43f-d289686919c0.png)

## View Text File Output

Coming soon.
