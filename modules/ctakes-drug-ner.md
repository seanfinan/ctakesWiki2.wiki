
Can identify attributes of  drug mentions such as Dosage, Frequency, Frequency Unit, Route and Strength 
from either plaintext or CDA documents. 
It also provides the ability to specify which sections of a note contain drugs in a list format versus drug mentions 
within the narrative of the note.
This allows for customized processing done on different sections and generally improves the quality of the annotations.

> 
[Annotation Engines](#Annotation-Engines)  
[Output Writers](#Output-Writers)  
[Utilities](#Utilities)  


---
## Annotation Engines

### Drug Mention Annotator
<details>
<summary>Creates modifier annotations needed to handle the drug mentions.</summary>

**Source class:** [```DrugMentionAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-drug-ner/src/main/java/org/apache/ctakes/drugner/ae/DrugMentionAnnotator.java)  
**Source package:** ```org.apache.ctakes.drugner.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Section, Base Token  
**Products:** Identified Annotation  

No available configuration parameters.  

</details>


---
## Output Writers

### Database File Writer
<details>
<summary>Writes to a file that is compatible with Database import.</summary>

**Source class:** [```ConsumeNamedEntityRecordModel```](https://github.com/apache/ctakes/blob/main/ctakes-drug-ner/src/main/java/org/apache/ctakes/drugner/cc/ConsumeNamedEntityRecordModel.java)  
**Source package:** ```org.apache.ctakes.drugner.cc```  
**Parent class:** ```org.apache.uima.collection.CasConsumer_ImplBase```  
**Dependencies:** Section, Identified Annotation  

No available configuration parameters.  

</details>


---
## Utilities

### Drug Copier
<details>
<summary>Copies data from an existing JCas into a new JCas.</summary>

**Source class:** [```CopyDrugAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-drug-ner/src/main/java/org/apache/ctakes/drugner/ae/CopyDrugAnnotator.java)  
**Source package:** ```org.apache.ctakes.drugner.ae```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Section  

No available configuration parameters.  

</details>


