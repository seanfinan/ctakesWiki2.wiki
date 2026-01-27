
A Python Bridge to Java (PBJ) for cTAKES. 
<details>
<summary>Problem Statement</summary>
Solutions start with identifying the problem. 
Our problem is the lack of a standardized path to move information from cTAKES to a python program (and back again).
Having that ability is very important as most modern Machine Learning is done in Python.
</details>

<details>
<summary>Solution</summary>
The information that we want to move is stored in an object called a CAS (Common Analysis System). 
All objects within the CAS are of a Type defined in an extensible Type System. 
For instance a discovered instance of "cancer" is stored in the CAS as an object of Type "DiseaseDisorderMention".  

The next step was for us to choose a method of delivery for our path of information.
We were looking for something that could handle multiple sub-pipelines, allow for parallel sub-pipelines, 
and a method that is fast, reusable, and easy to use.  

[Apache ActiveMQ](https://activemq.apache.org/components/artemis/) Message Broker combined with
[dkpro-cassis](https://github.com/dkpro/dkpro-cassis) became apparent as the ideal solution to our problem, 
allowing what we hoped for above and more.
</details>

<details>
<summary>How it Works</summary>

![](images/step_1.png)

![](images/step_2.png)

![](images/step_3.png)

![](images/step_4.png)
</details>

<details>
<summary>Other Configurations</summary>

PBJ development has focused on simple Python pipeline to cTAKES (Java) pipeline integration.
The most common configuration in the PBJ pipers that come with cTAKES is the first below: Separate before/after cTAKES processes.

![](images/other_configs.png)
</details>

### Introduction pipelines can be found in the ctakes-examples module.

An introductory "single-stream" pipeline such as is displayed in the section **How it Works**, is [PbjWordFinderInOne.piper](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/resources/org/apache/ctakes/examples/pipeline/PbjWordFinderInOne.piper),
which spins up a single cTAKES Java pipeline that tokenizes a document, then sends document information to a Python *sub*-pipeline named
[word_finder_pipeline](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/ctakes_pbj_py/src/ctakes_pbj/examples/word_finder_pipeline.py).
The Python pipeline will search the document for a preset list of words: 'breast', 'hernia', 'pain', 'migraines', 'allergies', 'thyroidectomy', 'exam'.
The Python pipeline will send information back to the main cTAKES pipeline, which will write the information in several different file formats.

There is an example of the same thing, but with three separate communicating pipelines, as the **Separate before/after cTAKES processes** in section **Other Configurations**: cTAKES to Python to CTAKES in [PbjWordFinder.piper](https://github.com/apache/ctakes/blob/main/ctakes-examples/src/user/resources/org/apache/ctakes/examples/pipeline/PbjWordFinder.piper).

> 
[Annotation Engines](#Annotation-Engines)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Annotation Engines

### PbjReceiverAE
<details>
<summary>Annotation Engine wrapper for the PbjReceiver.</summary>

**Source class:** [```PbjReceiverAE```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/PbjReceiverAE.java)  
**Source package:** ```org.apache.ctakes.pbj.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ReceiveQueue|The Artemis Queue from which this pipeline receives information.|String|Yes||
|AcceptStop|Yes to shut down when this pipeline receives a stop signal.|String|No|yes|
|ReceiveHost|The Artemis Host from which this pipeline receives information.|String|No|localhost|
|ReceiveName|Your Artemis Username.|String|No|guest|
|ReceivePass|Your Artemis Password.|String|No|guest|
|ReceivePort|The Artemis Port from which this pipeline receives information.|int|No||

</details>


---
## Utilities

### ArtemisStarter
<details>
<summary>Starts an Apache Artemis broker.</summary>

**Source class:** [```ArtemisStarter```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/ArtemisStarter.java)  
**Source package:** ```org.apache.ctakes.pbj.ae```  
**Parent class:** [```org.apache.ctakes.pbj.util.ArtemisController```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/util/ArtemisController.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ArtemisBroker|Your Artemis broker's root directory.|String|Yes||
|OutputDirectory|Directory for all output files.|File|Yes||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|

</details>


### ArtemisStopper
<details>
<summary>Stops an Apache Artemis broker.</summary>

**Source class:** [```ArtemisStopper```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/ArtemisStopper.java)  
**Source package:** ```org.apache.ctakes.pbj.ae```  
**Parent class:** [```org.apache.ctakes.pbj.util.ArtemisController```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/util/ArtemisController.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ArtemisBroker|Your Artemis broker's root directory.|String|Yes||
|OutputDirectory|Directory for all output files.|File|Yes||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|

</details>


### PbjJmsSender
<details>
<summary>Sends jcas to Artemis Queue using JMS</summary>

**Source class:** [```PbjJmsSender```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/PbjJmsSender.java)  
**Source package:** ```org.apache.ctakes.pbj.ae```  
**Parent class:** [```org.apache.ctakes.pbj.ae.PbjSender```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/PbjSender.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SendQueue|The Artemis Queue to which this pipeline sends information.|String|Yes||
|QueueSize|The size of the message queue.  Default is 5 messages.|int|No||
|SendHost|The Artemis Host to which this pipeline sends information.|String|No|localhost|
|SendName|Your Artemis Username.|String|No|guest|
|SendPass|Your Artemis Password.|String|No|guest|
|SendPort|The Artemis Port to which this pipeline sends information.|int|No||
|SendStop|Yes to send a stop signal to receiving pipelines.|String|No|yes|

</details>


### PbjPipper
<details>
<summary>Will pip PBJ based upon user request.</summary>

**Source class:** [```PbjPipper```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/PbjPipper.java)  
**Source package:** ```org.apache.ctakes.pbj.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.PythonRunner```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/PythonRunner.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|Command|A full command line to be executed. Make sure to quote.|String|No||
|CommandDir|The Command Executable's directory.|String|No||
|Log|A name for the streaming logger.  Default is the Command.|String|No||
|LogFile|File to which cTAKES output should be sent.|String|No||
|Pause|Pause for some seconds.  Default is 0|int|No||
|PerDoc|yes to run the command once per document. Default is no.|String|No|no|
|PipPbj|pip or do not pip PBJ python code.  Default is yes.|String|No|yes|
|VirtualEnv|Path to Python virtual environment.|String|No||
|Wait|Wait for the process to finish.  Default is no.|String|No|no|
|WorkingDir|The Working Directory directory.|String|No||

</details>


### PbjReceiver
<details>
<summary>Populates JCas based upon XMI content read from an Artemis Queue.</summary>

**Source class:** [```PbjReceiver```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/cr/PbjReceiver.java)  
**Source package:** ```org.apache.ctakes.pbj.cr```  
**Parent class:** ```org.apache.uima.fit.component.JCasCollectionReader_ImplBase```  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|ReceiveQueue|The Artemis Queue from which this pipeline receives information.|String|Yes||
|AcceptStop|Yes to shut down when this pipeline receives a stop signal.|String|No|yes|
|ReceiveHost|The Artemis Host from which this pipeline receives information.|String|No|localhost|
|ReceiveName|Your Artemis Username.|String|No|guest|
|ReceivePass|Your Artemis Password.|String|No|guest|
|ReceivePort|The Artemis Port from which this pipeline receives information.|int|No||

</details>


### PbjStompSender
<details>
<summary>Sends jcas to Artemis Queue using Stomp</summary>

**Source class:** [```PbjStompSender```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/PbjStompSender.java)  
**Source package:** ```org.apache.ctakes.pbj.ae```  
**Parent class:** [```org.apache.ctakes.pbj.ae.PbjSender```](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/main/java/org/apache/ctakes/pbj/ae/PbjSender.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|SendQueue|The Artemis Queue to which this pipeline sends information.|String|Yes||
|QueueSize|The size of the message queue.  Default is 5 messages.|int|No||
|SendHost|The Artemis Host to which this pipeline sends information.|String|No|localhost|
|SendName|Your Artemis Username.|String|No|guest|
|SendPass|Your Artemis Password.|String|No|guest|
|SendPort|The Artemis Port to which this pipeline sends information.|int|No||
|SendStop|Yes to send a stop signal to receiving pipelines.|String|No|yes|

</details>


---
## Piper Files

### Pbj Starter
<details>
<summary>  This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline.</summary>

[Pbj Starter](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/pipeline/PbjStarter.piper)  

> $\textcolor{gray}{\textsf{//  This is a piper file that will perform initial steps required for running a ctakes-pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Add "load PbjStarter" to the beginning of your piper file. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{//  It will pause for 5 seconds to allow artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will then pip the python package requirements for ctakes-pbj }}$<br>
> $\textcolor{gray}{\textsf{//  in an environment pointed to by the -v parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  To skip the step of runnning a pip of ctakes-pbj, set --pipPbj to "no" }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Set the command line parameter -a to accept the directory of the Artemis broker. }}$<br>
> $\textcolor{brown}{\textbf{cli}}$ $\textcolor{purple}{\textbf{ArtemisBroker}}$= $\textcolor{violet}{\textsf{a}}$<br>
> $\textcolor{gray}{\textsf{// Set the command line parameter -v to accept the directory of the Python environment. }}$<br>
> $\textcolor{brown}{\textbf{cli}}$ $\textcolor{purple}{\textbf{VirtualEnv}}$= $\textcolor{violet}{\textsf{v}}$<br>
> $\textcolor{gray}{\textsf{// Set the command line parameter --pipPbj to 'no' to avoid a pip of pbj at the beginning of the run. }}$<br>
> $\textcolor{brown}{\textbf{cli}}$ $\textcolor{purple}{\textbf{PipPbj}}$= $\textcolor{violet}{\textsf{pipPbj}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Write nice big banners when ctakes starts and finishes. }}$<br>
> $\textcolor{olive}{\textbf{set}}$ $\textcolor{purple}{\textbf{WriteBanner}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the Artemis broker and pause 5 seconds. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Important: You must create an Artemis Broker before running. }}$<br>
> $\textcolor{gray}{\textsf{// See "Creating a Broker Instance" at (http)s://activemq.apache.org/components/artemis/documentation/1.0.0/running-server.html }}$<br>
> $\textcolor{gray}{\textsf{// The ArtemisBroker must point to the directory of the broker that you create. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ [ArtemisStarter](ctakes-pbj#ArtemisStarter) $\textcolor{purple}{\textbf{Pause}}$= $\textcolor{violet}{\textsf{5}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// pip the dependency packages in case your environment doesn't have them or needs an update. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{green}{\textbf{add}}$ [PbjPipper](ctakes-pbj#PbjPipper)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Finished Logger for some run statistics. }}$<br>
> $\textcolor{green}{\textbf{addLast}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Force a stop, just in case some external process is trying to stay connected. }}$<br>
> $\textcolor{gray}{\textsf{// To disable the forced exit, use "set ForceExit=no" }}$<br>
> $\textcolor{green}{\textbf{addLast}}$ [ExitForcer](../core/ctakes-core.md#ExitForcer) $\textcolor{purple}{\textbf{Pause}}$= $\textcolor{violet}{\textsf{3}}$<br>
</details>


### Pbj Stopper
<details>
<summary>  This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline.</summary>

[Pbj Stopper](https://github.com/apache/ctakes/blob/main/ctakes-pbj/src/user/resources/org/apache/ctakes/pbj/pipeline/PbjStopper.piper)  

> $\textcolor{gray}{\textsf{//  This is a piper file that will perform final steps required for stopping a ctakes-pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Add "load PbjStopper" to the end of your piper file. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{//  This piper will stop the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Set the command line parameter -a to accept the directory of the Artemis installation. }}$<br>
> $\textcolor{brown}{\textbf{cli}}$ $\textcolor{purple}{\textbf{ArtemisBroker}}$= $\textcolor{violet}{\textsf{a}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Stop the Artemis Broker }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ArtemisStopper](ctakes-pbj#ArtemisStopper)<br>
> <br>
> $\textcolor{gray}{\textsf{// Add the Finished Logger for some run statistics. }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{util.log.FinishedLogger}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Force a stop, just in case some external process is trying to stay connected. }}$<br>
> $\textcolor{gray}{\textsf{// To disable the forced exit, use "set ForceExit=no" }}$<br>
> $\textcolor{green}{\textbf{addLast}}$ [ExitForcer](../core/ctakes-core.md#ExitForcer) $\textcolor{purple}{\textbf{Pause}}$= $\textcolor{violet}{\textsf{3}}$<br>
</details>


