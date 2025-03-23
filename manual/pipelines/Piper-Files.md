Create custom pipelines to extract more information than is available through the Default Clinical Pipeline.
Special Analysis Engines are in various cTAKES modules.
Analysis Engines can be removed or added to pipelines to obtain desired results.

There are four methods available to create custom pipelines.

1.  [XML Descriptor files](http://uima.apache.org/downloads/releaseDocs/2.2.2-incubating/docs/html/tutorials_and_users_guides/tutorials_and_users_guides.html#ugr.tug.aae.creating_xml_descriptor) are the original method used to create pipelines in [Apache UIMA™](https://uima.apache.org/). Though self-descriptive, they are verbose and error-prone.
2.  [Apache uimaFIT](https://uima.apache.org/uimafit.html)™ enables creation of pipelines through Java code. This greatly simplifies unit testing and experimentation.
3.  The [PipelineBuilder](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PipelineBuilder.java) class in [ctakes-core](ctakes-core) is a simplified facade for uimaFIT™ factories and objects.
4.  Piper files are a modern equivalent of the XML descriptor files. Piper files consist of [basic commands](Piper-Commands) and parameters in an easily readable flat format.

| Command | Parameter 1 | Parameters 2-n | Description |
| --- | --- | --- | --- |
| package | package path |  |Add to known packages. Shortens load and add specifications.|
| load | Piper file path |  | Load external piper file. |
| set | name=value | <name=value ...> | Add global parameter values. |
| cli | name=char | <name=char ...> |Add global parameter values based upon command-line character option values.|
| reader | CR name | <name=value ...> | Set the collection reader for pipeline input data. |
| add | AE or CC name | <name=value ...> | Add AE/CC to pipeline. |
| addDescription | AE or CC name | <value ...> |Add AE/CC to pipeline using its .createAnnotatorDescription method.|
| addLogged | AE or CC name | <name=value ...> | Add AE/CC to pipeline with Start/Finish logging. |
| addLast | AE or CC name | <name=value ...> | Add AE/CC to the end of pipeline. Useful if the pipeline is meant to be extended. |
| writeXmis | output directory |  | Add XMI writer to the pipeline. |
| // # ! | comment text |  | Line Comment. |

Table 1. Standard Piper commands. A complete and runnable pipeline can be created using only **add** commands.

Step-by-step guide
------------------

1.  Create an empty text file. The standard file extension for piper files is `.piper`
2.  Use **reader** to specify a [collection reader](Collection+Readers) for your pipeline. To set values to parameters used by the reader class, simply add one or more `name=value` pairs after the reader name.  
```
reader my.components.MyReader my/input/dir
``` 
3.  **add** [annotation engines](Annotation+Engines) and [output writers](Output+Writers) to your pipeline. To set values to parameters used by a component, simply add one or more `name=value` pairs after the component name.  
```
add my.components.MyFirstAnnotator mySetting1=myValueA myDataDirSetting=my/data/dir
add my.components.MySecondAnnotator mySetting2=myValueB myDataDirSetting=my/data/dir
add my.components.MyThirdAnnotator mySetting3=myValueC myDataDirSetting=my/data/dir
```
4.  **load** other instructions and settings from another piper file. See Table 2 for piper files in cTAKES.
```
load my/pipelines/MySubPipeline
```
5.  **reader**, **load** and the **add**\* commands all take component names or file directories as their first parameter.  
    If the class is not in a standard cTAKES module's _cr_ _ae_ or _cc_ package, or a piper file is not in a standard module's _pipeline_/ directory then the package or path must be specified for that component or file.
6.  Use **package** to simplify adding multiple pipeline components from a package not standard to cTAKES.
```
// Command cTAKES to search the package my.components for pipeline components.
package my.components
reader MyReader my/input/dir
add MyFirstAnnotator mySetting1=myValueA myDataDirSetting=my/data/dir
add MySecondAnnotator mySetting2=myValueB myDataDirSetting=my/data/dir
add MyThirdAnnotator mySetting3=myValueC myDataDirSetting=my/data/dir/XYZ

// Command cTAKES to search the directory my/pipelines for files. 
package my/pipelines
load MySubPipeline
```
7.  Use **set** to assign a value to a parameter used by following components.  
```
// Command cTAKES to search the package my.components for pipeline components.
package my.components
reader MyReader my/input/dir

// Command cTAKES to use a value for a named setting for all following instances not otherwise specified.
set myDataDirSetting=my/data/dir
add MyFirstAnnotator mySetting1=myValueA
add MySecondAnnotator mySetting2=myValueB
add MyThirdAnnotator mySetting3=myValueC myDataDirSetting=my/data/dir/XYZ

// Command cTAKES to search the directory my/pipelines for files. 
package my/pipelines
load MySubPipeline
```  
     
    \*A `name=value` pair on a component line will, for that component, override a **set** parameter value.
8.  **cli** is a special type of **set** that sets a parameter to some value entered by the User on a command line.  
   
    ![Use of cli](https://cwiki.apache.org/confluence/download/attachments/69405901/Use%20of%20cli.png?version=2&modificationDate=1492203602000&api=v2)
   
    **\* cli** can only be used with the [PiperFileRunner](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/pipeline/PiperFileRunner.java) class, the [bin/runPiperFile](https://github.com/apache/ctakes/blob/main/ctakes-distribution/src/main/bin/RunPiperFile.sh) script or the [Piper File Submitter](Piper-File-Submitter) GUI.  
    \* Reserved parameters unavailable for **cli** are listed in Table 3.
   
9.  **addDescription** is a special type of add that utilizes a component's static `addDescription(..)` method.
   
    \* Use with care as not all components have such a method.
   
10.  Use **addLogged** to ensure a component's start and finish time are logged. This is useful for debugging and profiling some components.
   
11.  Use **addLast** to ensure that a component, such as a writer, executes at the end of a pipeline. Multiple components can be added with **addLast**.  
    **\* writeXmis** is a convenience command. "`**writeXmis** my/output`" is equivalent to "`**add** FileTreeXmiWriter OutputDirectory=my/output`".
12.  `name=value` pairs can accept comma-delimited arrays: `ArrayParm=this,is,an,array`  
    \* Texts enclosed in quotes are not arrays: `NotArrayParm="this,is,just,text"`

1.  To run a piper file from the command line, execute the script `bin/runPiperFile -p path/to/piper`
2.  To run a piper from code use the `main(..)` method of `PiperFileRunner` in ctakes-core, or more directly use the `PiperFileReader` class in ctakes-core.`   `
   
3.  There are examples of piper file use in the ctakes-examples module.
   
4.  A piper file can also be loaded and run by the [Simple Pipeline Fabricator](Simple-Pipeline-Fabricator) GUI and the [Piper File Submitter](Piper-File-Submitter) GUI.

This wiki contains a list of [standard piper files distributed with cTAKES](Piper+File+List).

![DefaultFastPipeline.piper](https://cwiki.apache.org/confluence/download/attachments/69405901/DefaultFastPipeline.piper.png?version=3&modificationDate=1492195144000&api=v2)

Diagram 1. Piper files used in the cTAKES default Clinical Pipeline. Upper left is [DefaultFastPipeline.piper](ctakes-clinical#Default+Fast+Pipeline)

| cli    | Equivalent Parameter Name | Description                         |
|--------|---------------------------|-------------------------------------|
| \-p    | Piper                     | Location of a Piper file.           |
| \-i    | InputDirectory            | Directory for all input files.      |
| \-o    | OutputDirectory           | Directory for all output files.     |
| \-s    | SubDirectory              | Subdirectory for files.             |
| \-l    | LookupXml                 | Path to fast dictionary lookup xml. |
| \--key | umlsKey                   | UMLS user key.                      |

Table 3. Standard **cli** characters and their corresponding parameter names.

## Piper Commands
### package
