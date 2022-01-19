Before beginning this tutorial, please install DeepPhe using the [DeepPhe Installer](Mac-Installation-Instructions).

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

*Note: Wherever you put your DeepPhe folder, "java" will ask to access those files. Press "OK" to allow this to continue with the tutorial. 

<img width="572" alt="neo4j-folder" src="https://user-images.githubusercontent.com/11561825/149572900-59f240d7-4154-4c32-92f1-c76616737269.png">

Once the DeepPhe Database is running you will see a terminal that looks as follows.

<img width="572" alt="run-neo4j" src="https://user-images.githubusercontent.com/11561825/149585008-1ded76f5-2cf2-4605-9bc9-9910a8d842fb.png">

Those familiar with databases can monitor this window for debug messages written by DeepPhe.  Most users can happily ignore this window, but it *must* remain open while using DeepPhe or the DeepPhe-Visualizer.

## Starting the DeepPhe GUI

Now that the database is running, we are ready to start the DeepPhe GUI.  We start the DeepPhe GUI by clicking on the DeepPhe GUI icon in the DeepPhe directory inside the DeepPhe installation folder.

Open your Applications folder and click on the DeepPhe Folder, and click on the DeepPhe subdirectory:

<img width="572" alt="deepphe-folder" src="https://user-images.githubusercontent.com/11561825/149573817-c89a337e-43be-4a00-b095-6c369e760a1e.png">

Then click the DeepPheGUI executable:

<img width="572" alt="deepphe-gui" src="https://user-images.githubusercontent.com/11561825/149573823-10cf02a7-8bda-4d21-8c19-9c8adcf4f595.png">

## Configuring the DeepPhe GUI 

Welcome to the DeepPhe GUI

<img width="572" alt="gui-blank" src="https://user-images.githubusercontent.com/11561825/149585474-5be9f1de-46f1-49c4-91b7-366433f76b37.png">

Before we run, we first need to configure the GUI to process the example patient reports.  Set the parameters as follows:

* <code>InputDirectory:</code> /Users/yourHomeDirectory/DeepPheDocs
* <code>OutputDirectory:</code> /Users/yourHomeDirectory/DeepPheDocsOutput (directory must exist on filesystem)
* <code>StartNeo4j:</code> (leave blank)
* <code>StopNeo4j:</code> (leave blank)
* <code>Neo4jUri:</code> bolt://127.0.0.1:7687
* <code>Neo4jUser:</code> neo4j
* <code>Neo4jPass:</code> neo4jpass

On my system, the parameters are set as follows:

<img width="572" alt="params" src="https://user-images.githubusercontent.com/11561825/149579824-08630c0b-b568-4399-8007-45eda5518ccf.png">

## Process Patient Reports

We are all set and ready to run.  To run DeepPhe, click the green button at the top of the screen that looks like a person on a run.

DeepPhe will run and display a "COMPLETE" message when it's finished.

![deepphe-run-complete](https://user-images.githubusercontent.com/11561825/149580580-c381ca7e-375c-49ba-b732-8cd8b9d91d44.png)

Depending on the version of DeepPhe you are running, DeepPhe will either close automatically or ask you to press a button to close DeepPhe.  If the DeepPhe software didn't close automatically, you can close it now.

## View Results in the DeepPhe Visualizer

With the patient reports processed by DeepPhe, we can now view the results written to the database in the DeepPhe Visualizer.

Open your Applications folder and click on the DeepPhe Folder, and click on the DeepPhe-Viz subdirectory:

<img width="572" alt="viz-folder" src="https://user-images.githubusercontent.com/11561825/149582467-50c54b1e-2011-42ca-a820-c5fae07f3792.png">

Then click the start-viz.command script:

<img width="572" alt="viz-click" src="https://user-images.githubusercontent.com/11561825/149582466-2312e37c-b14b-454e-a5fb-8380f449608f.png">

This script will start Node.js, install some required packages...

<img width="571" alt="viz-start-term" src="https://user-images.githubusercontent.com/11561825/149602766-89d31b0b-2415-4eeb-a590-b897317ecf0f.png">

The DeepPhe Visualizer will automatically open in a browser window.

![viz](https://user-images.githubusercontent.com/11561825/149582464-a409a003-b318-4845-a7bc-8e1edb30bfde.png)

## View Text File Output

Coming soon.

