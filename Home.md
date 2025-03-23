# Apache cTAKES™

## Introduction

The Apache™ clinical Text Analysis and Knowledge Extraction System (cTAKES™) focuses on extracting knowledge
from clinical text through Natural Language Processing (NLP) techniques.

cTAKES is engineered in a modular fashion and employs leading-edge rule-based and machine learning methods.

cTAKES has standard features for biomedical text processing software,
including the ability to extract concepts such as symptoms, procedures, diagnoses, medications and anatomy
with attributes and standard codes.

More powerful components can perform tasks as complex as identifying temporal events,
dates and times – resulting in placement of events in a patient timeline.

Components are trained on gold standards from the biomedical as well as the general domain.
This affords usability across different types of clinical narrative (e.g. radiology reports,
clinical notes, discharge summaries) in various institution formats as well as other types of
health-related narrative (e.g. twitter feeds), using multiple data standards (e.g. Health Level 7 (HL7),
Clinical Document Architecture (CDA), Fast Healthcare Interoperability Resources (FHIR), SNOMED-CT, RxNORM).

cTAKES is the NLP platform for many initiatives across the world covering a variety of research purposes
and large datasets.
Contributors include professionals at medical and commercial institutions, NLP and Machine Learning researchers,
Medical Doctors, and students of many disciplines and levels.
We encourage people from all backgrounds to get involved! (link)


<br>

## Supported Environments
1. **Java 17** is required to run cTAKES 6 and higher.  **Java 8 or Java 11** is required to run cTAKES 5.  Run this command to check your Java version:
```
java -version
```
3. A license for the National Library of Medicine's [Unified Medical Language System (UMLS)](https://www.nlm.nih.gov/research/umls/index.html)
   is required to use the named entity recognition module (dictionary lookup) with the default dictionary.
4. **Python 3** is required to use cTAKES [Python Bridge to Java (PBJ)](ctakes-pbj).
   Run this to command to check your Python version:
```
python -V
```

<br/>
-> Maven is only required to build ctakes.  It is not required to run the binary.  This distinction needs to be made.


2. Apache **Maven 3** is required to build cTAKES. Run this to command to check your Maven version:
```
mvn -version
```



<br/>


## Getting Started

### New Users (Non-Developers)

For access to all cTAKES capabilities, download a pre-built copy of ctakes from the release area.  
The names of pre-built installations follow the format [apache-ctakes-#.#.#-bin.zip]() <- link to latest release page.
file containing a fully-built installation of the most recent cTAKES release.
Then, after obtaining a UMLS license, use the [UMLS Package Fetcher](cTAKES+UMLS+Package+Fetcher) GUI to install a copy of the
default dictionary for Named Entity Recognition (NER) using cTAKES Fast Dictionary Lookup.
You can then use the [Piper File Submitter](Piper+File+Submitter) GUI to submit jobs or submit them from the command line.


### New Developers

All source code for cTAKES versions 5+ is available from the [cTAKES GitHub repository](https://github.com/apache/ctakes).
1. Clone the cTAKES code repository
```
git clone https://github.com/apache/ctakes.git
```
2. Open your local copy of the repository in an IDE of your choice.
3. Find a maven Tab on your IDE.
4. Expand the Apache cTAKES option and then expand the Lifecycle folder.
5. Run the Maven `Compile` option. <br/>
<br/><br/><br/>
TODO -> The above process (2-5) is to build java classes that can be run in the IDE (or java command line).
The following steps ( package, 6-7) are to build an installation that can be distributed, run from scripts, etc.  
They are not necessary to run ctakes.<br/>
Optional: If you want a bundled zip with all libraries run the command `package`.
6. After the maven process is complete there should be a tar and zip file for ```apache-ctakes-6.0.0-SNAPSHOT-bin``` and ``` apache-ctakes-6.0.0-SNAPSHOT-src```.
7. With the ```apache-ctakes-6.0.0-SNAPSHOT-bin``` you can unzip it into a new file and start running cTAKES Programs in ```bin``` of ```apache-ctakes-6.0.0-SNAPSHOT-bin```


## More information

You can also write to the cTAKES user and developer mailing lists: user at ctakes.apache.org and dev at apache.ctakes.org
and find answers to previously asked questions by searching the [user](https://lists.apache.org/list.html?user@ctakes.apache.org)
and [developer](https://lists.apache.org/list.html?dev@ctakes.apache.org) mail archives.