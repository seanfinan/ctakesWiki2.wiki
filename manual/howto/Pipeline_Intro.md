The Default Clinical Pipeline is a great place for the new user of a binary installation to start.
New developers should look at the `ctakes-examples` project to start.

The Default Clinical Pipeline produces the most commonly desired output from cTAKES. This includes annotations for
Anatomical sites, Signs/Symptoms, Procedures, Diseases/Disorders and Medications.
For each annotation there are normalized [UMLS CUI](https://www.nlm.nih.gov/research/umls/new_users/online_learning/Meta_005.html)s, 
plus values for negation, uncertainty and subject.

# The CT scan
### The patient underwent a CT scan in April which did not reveal lesions in his liver.
![](./images/DefaultClinical1.png)

Figure 1. A sample sentence processed by the Default Clinical Pipeline.

Step-by-step guide
------------------

On the command line run:

`bin/runClinicalPipeline -i inputDirectory --htmlOut outputDirectory --key _umlsPasskey`

There will be html files in your output directory that display the note text with underlines and other indications of discovered entities and their attributes.

If **runClinicalPipeline** fails with "ERROR PipelineBuilder - No Collection Reader specified.", verify that you used \-i _inputDirectory_

The script bin/[runClinicalPipeline](Shell+Scripts#runclinicalpipelinebat) runs the Default Clinical Pipeline [Piper File](../pipelines/Piper-Files.md): [DefaultFastPipeline.piper](ctakes-clinical-pipeline#default-fast-pipeline).

Related articles
----------------

* [Piper Files](Piper+Files)  
* [Piper File Submitter](Piper-File-Submitter)  
* [Simple Pipeline Fabricator](Simple-Pipeline-Fabricator)