
Performs coreference resolution for several types of coreference, excluding person mentions and some rare pronouns.

Most basically, the output of this module will be several data types added to 
the CAS representing the output of the system.  These types are as follows:

Markable - Subtyped into NEMarkable (Named entities), PronounMarkable (pronouns),
and DemMarkable (certain demonstrative and relative pronouns), these are automatically
discovered and taken as input to the coreference resolution algorithm.  These are types
required above the SHARP types for entities due to some special considerations with
span differences and differing type inheritances.

CoreferenceRelation - A type containing two Markables that are believed to
co-refer.  A CoreferenceRelation has two arguments of type RelationArgument,
with a role field containing a value of either "anaphor" or "antecedent."  There
is also an "argument" field which contains the Markable fulfilling the role.

CollectionTextRelation - A linked list containing chains of Annotations that the classifier
says refer to the same entity.  This is derived from the set of CoreferenceRelation
elements described above.  It contains a list of UIMA type NonEmptyFSList, as well
as a size field.  For singletons there are lists of length 1.  For actual chains
the size will be different, and each node in the list is of type NonEmptyFSList.
That type has a head and tail field.  The head points to the data for the node,
which is a Markable, and the tail points to the next element in the list, or
to a node of type EmptyFSList when the chain is complete.






> 
[Annotation Engines](#Annotation-Engines)  
[Output Writers](#Output-Writers)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Annotation Engines

### AbstractPatientConsumer
<details>
<summary>Abstract Engine to take action on a patient level instead of document level.</summary>

**Source class:** [```PatientMentionClusterCoreferencer```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/PatientMentionClusterCoreferencer.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** [```org.apache.ctakes.core.patient.AbstractPatientConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/patient/AbstractPatientConsumer.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|RemovePatient|The Patient Consumer should remove the patient from the cache when finished.|boolean|Yes|true|
|EngineName|The Name to use for this Patient Consumer.  Must be unique in the pipeline|String|No||

</details>


### AbstractPatientConsumer
<details>
<summary>Abstract Engine to take action on a patient level instead of document level.</summary>

**Source class:** [```PatientScoringWriter```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/PatientScoringWriter.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** [```org.apache.ctakes.core.patient.AbstractPatientConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/patient/AbstractPatientConsumer.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|Config|Descriptive string representing configuration of this run|String|Yes||
|OutputDirectory|Name of chain file in CoNLL format|String|Yes||
|RemovePatient|The Patient Consumer should remove the patient from the cache when finished.|boolean|Yes|true|
|EngineName|The Name to use for this Patient Consumer.  Must be unique in the pipeline|String|No||

</details>


### AbstractPatientConsumer
<details>
<summary>Abstract Engine to take action on a patient level instead of document level.</summary>

**Source class:** [```ThymeAnaforaCrossDocCorefXmlReader```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/ThymeAnaforaCrossDocCorefXmlReader.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** [```org.apache.ctakes.core.patient.AbstractPatientConsumer```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/patient/AbstractPatientConsumer.java)  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|IsTraining|Whether this reader is being called at training or test time, and thus whether gold annotations should be put in document or gold CAS|boolean|Yes||
|RemovePatient|The Patient Consumer should remove the patient from the cache when finished.|boolean|Yes|true|
|XmlDirectory|Directory containing cross-document coreference annotations|String|Yes||
|EngineName|The Name to use for this Patient Consumer.  Must be unique in the pipeline|String|No||

</details>


### Coreference (Cluster Rank)
<details>
<summary>Coreference annotator using mention-synchronous paradigm.</summary>

**Source class:** [```MentionClusterRankingCoreferenceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MentionClusterRankingCoreferenceAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Base Token, Sentence, Section, Paragraph, Identified Annotation, Markable  
**Products:** Coreference Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Coreference (Clusters)
<details>
<summary>Coreference annotator using mention-synchronous paradigm.</summary>

**Source class:** [```MentionClusterCoreferenceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MentionClusterCoreferenceAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Base Token, Sentence, Section, Identified Annotation, Markable  
**Products:** Coreference Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|SingleDocument|Specify that coreferences should be sought for a single document.|boolean|No|true|
|UseExistingEncoders|Whether to use encoders in output directory during data writing; if we are making multiple calls|boolean|No||

</details>


### Event Coreference Annotator
<details>
<summary>Annotates Event Coreferences.</summary>

**Source class:** [```EventCoreferenceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/EventCoreferenceAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Dependency Node, Identified Annotation, Markable  
**Products:** Coreference Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|PararaphSimilarity|Similarity required to pair paragraphs for coreference|double|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|ScoreAllPairs|Whether to score all pairs (as in a feature detector|boolean|No||
|SentenceDistance|Number of sentences allowed between coreferent mentions|int|No||

</details>


### Markable Annotator (Deterministic)
<details>
<summary>Annotates Markables for use by Coreference Annotators.</summary>

**Source class:** [```DeterministicMarkableAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/DeterministicMarkableAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Section, Sentence, Identified Annotation, Dependency Node, Tree Node, Timex  
**Products:** Markable  

No available configuration parameters.  

</details>


### Markable Creator (MiPACQ)
<details>
<summary>Annotates Markables using a word list.</summary>

**Source class:** [```MipacqMarkableCreator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MipacqMarkableCreator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Base Token, Chunk  
**Products:** Markable  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|cogVeds||File|No|org/apache/ctakes/coreference/ cogVeds.txt|
|modalAdj||File|No|org/apache/ctakes/coreference/ modalAdjs.txt|
|otherVerbs||File|No|org/apache/ctakes/coreference/ otherVerbs.txt|

</details>


### Markable Salience Annotator
<details>
<summary>Annotates Markable Salience.</summary>

**Source class:** [```MarkableSalienceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MarkableSalienceAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Paragraph, Sentence, Markable, Dependency Node  
**Usables:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### Person Coreference Annotator
<details>
<summary>Annotates coreferences between person mentions.</summary>

**Source class:** [```PersonChainAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/PersonChainAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Base Token  
**Products:** Markable, Coreference Relation  

No available configuration parameters.  

</details>


### SVM Chain Creator (MiPACQ)
<details>
<summary>Creates Coreferences using a Simple Vector Machine.</summary>

**Source class:** [```MipacqSvmChainCreator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MipacqSvmChainCreator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Document Id, Markable  
**Products:** Coreference Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|FragsFile||File|No|org/apache/ctakes/coreference/models/ frags.txt|
|ModelFile||File|No|org/apache/ctakes/coreference/models/ ne.mayo.rbf.model|
|StopWords||File|No|org/apache/ctakes/coreference/models/ stop.txt|

</details>


### Thread safe Coreference (Clusters)
<details>
<summary>Coreference annotator using mention-synchronous paradigm.</summary>

**Source class:** [```ThreadSafeMentionClusterCoreferencer```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/concurrent/ThreadSafeMentionClusterCoreferencer.java)  
**Source package:** ```org.apache.ctakes.coreference.concurrent```  
**Parent class:** [```org.apache.ctakes.coreference.ae.MentionClusterCoreferenceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MentionClusterCoreferenceAnnotator.java)  
**Dependencies:** Base Token, Sentence, Section, Identified Annotation, Markable  
**Products:** Coreference Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|SingleDocument|Specify that coreferences should be sought for a single document.|boolean|No|true|
|UseExistingEncoders|Whether to use encoders in output directory during data writing; if we are making multiple calls|boolean|No||

</details>


### Thread safe Markable Salience Annotator
<details>
<summary>Annotates Markable Salience.</summary>

**Source class:** [```ThreadSafeMarkableSalienceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/concurrent/ThreadSafeMarkableSalienceAnnotator.java)  
**Source package:** ```org.apache.ctakes.coreference.concurrent```  
**Parent class:** [```org.apache.ctakes.coreference.ae.MarkableSalienceAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MarkableSalienceAnnotator.java)  
**Dependencies:** Paragraph, Sentence, Markable, Dependency Node  
**Usables:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


---
## Output Writers

### ODIE Vector File Writer
<details>
<summary>Write ODIE Vector File.</summary>

**Source class:** [```ODIEVectorFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/cc/ODIEVectorFileWriter.java)  
**Source package:** ```org.apache.ctakes.coreference.cc```  
**Parent class:** ```org.apache.uima.analysis_component.JCasAnnotator_ImplBase```  
**Dependencies:** Document Id, Markable  

No available configuration parameters.  

</details>


---
## Utilities

### Coreference Copier
<details>
<summary>Copy relations from Gold viewCas to current</summary>

**Source class:** [```CopyCoreferenceRelations```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/CopyCoreferenceRelations.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Markable, Coreference Relation, Dependency Node  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|Dropout||boolean|No||
|GoldViewName|View containing gold standard annotations|String|No||

</details>


### Coreference Score Writer
<details>
<summary>Writes scores of system coreference chains compared to chains in a Gold View.</summary>

**Source class:** [```CoreferenceChainScoringOutput```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/CoreferenceChainScoringOutput.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Markable, Coreference Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|Append|Whether output should be appended or newly created|boolean|Yes||
|Config|Descriptive string representing configuration of this run|String|Yes||
|OutputDirectory|Name of chain file in CoNLL format|String|Yes||
|GoldViewName|Name of gold view in jcas|String|No||

</details>


### Markable Expander (MiPACQ)
<details>
<summary>Expands Markable text spans to cover a noun phrase.</summary>

**Source class:** [```MipacqMarkableExpander```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MipacqMarkableExpander.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Markable, Chunk  

No available configuration parameters.  

</details>


### Markable Pair Creator (MiPACQ)
<details>
<summary>Pairs Markables using a stop word list.</summary>

**Source class:** [```MipacqMarkablePairGenerator```](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/main/java/org/apache/ctakes/coreference/ae/MipacqMarkablePairGenerator.java)  
**Source package:** ```org.apache.ctakes.coreference.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Markable, Chunk  
**Usables:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|StopFile||File|No|org/apache/ctakes/coreference/models/ stop.txt|

</details>


---
## Piper Files

### Coref Sub Pipe
<details>
<summary> Commands and parameters to create a default coreference processing sub-pipeline.</summary>

[Coref Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/CorefSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a default coreference processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// A Dependency Parser is necessary, but is usually added for assertion so don't add one here }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Constituency Parser adds Terminal Treebank Nodes, needed to create Markables }}$<br>
> $\textcolor{green}{\textbf{add}}$ [ConstituencyParser](ctakes-constituency-parser#Constituency-Parser)<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ [DeterministicMarkableAnnotator](ctakes-coreference#Markable-Annotator-(Deterministic))<br>
> $\textcolor{green}{\textbf{addDescription}}$ [MarkableSalienceAnnotator](ctakes-coreference#Markable-Salience-Annotator) /org/apache/ctakes/temporal/models/salience/model.jar<br>
> $\textcolor{green}{\textbf{addDescription}}$ [MentionClusterCoreferenceAnnotator](ctakes-coreference#Coreference-(Clusters)) /org/apache/ctakes/coreference/models/mention-cluster/model.jar<br>
</details>


### Default Advanced Pipeline
<details>
<summary> Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences.</summary>

[Default Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultRelationTemporalPipeline](ctakes-temporal#Default-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Default Coref Pipeline
<details>
<summary> Pipeline with  coreference resolution.</summary>

[Default Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with  coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultFastPipeline](ctakes-clinical-pipeline#Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Default Relation Coref Pipeline
<details>
<summary> Pipeline with degree-of and location-of relations and coreference resolution.</summary>

[Default Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultRelationPipeline](ctakes-relation-extractor#Default-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Default Temporal Coref Pipeline
<details>
<summary> Pipeline with events, times, temporal relations, document creation time relations and coreferences.</summary>

[Default Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/DefaultTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Default Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultTemporalPipeline](ctakes-temporal#Default-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Advanced Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection, degree-of and location-of relations ...</summary>

[Sectioned Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection, degree-of and location-of relations ... }}$<br>
> $\textcolor{gray}{\textsf{// events, times, temporal relations, document creation time relations and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Sectioned Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedRelationTemporalPipeline](ctakes-temporal#Sectioned-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Coref Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection and coreference resolution.</summary>

[Sectioned Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedFastPipeline](ctakes-clinical-pipeline#Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Relation Coref Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences.</summary>

[Sectioned Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedRelationPipeline](ctakes-relation-extractor#Sectioned-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Sectioned Temporal Coref Pipeline
<details>
<summary> Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations.</summary>

[Sectioned Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/SectionedTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection and temporal }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedTemporalPipeline](ctakes-temporal#Sectioned-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [CorefSubPipe](ctakes-coreference#Coref-Sub-Pipe)<br>
</details>


### Ts Coref Sub Pipe
<details>
<summary> Commands and parameters to create a thread-safe default coreference processing sub-pipeline.</summary>

[Ts Coref Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsCorefSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread-safe default coreference processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// A Dependency Parser is necessary, but is usually added for assertion so don't add one here }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Constituency Parser adds Terminal Treebank Nodes, needed to create Markables }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeConstituencyParser}}$<br>
> <br>
> $\textcolor{green}{\textbf{add}}$ [DeterministicMarkableAnnotator](ctakes-coreference#Markable-Annotator-(Deterministic))<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeMarkableSalienceAnnotator}}$ /org/apache/ctakes/temporal/models/salience/model.jar<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeMentionClusterCoreferencer}}$ /org/apache/ctakes/coreference/models/mention-cluster/model.jar<br>
</details>


### Ts Default Advanced Pipeline
<details>
<summary> Thread-safe Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences.</summary>

[Ts Default Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with degree-of and location-of relations, events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Default Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultRelationTemporalPipeline](ctakes-temporal#Ts-Default-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Default Coref Pipeline
<details>
<summary> Thread-safe Pipeline with  coreference resolution.</summary>

[Ts Default Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with  coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultFastPipeline](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Default Relation Coref Pipeline
<details>
<summary> Thread-safe Pipeline with degree-of and location-of relations and coreference resolution.</summary>

[Ts Default Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with degree-of and location-of relations and coreference resolution. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultRelationPipeline](ctakes-relation-extractor#Ts-Default-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Default Temporal Coref Pipeline
<details>
<summary> Thread-safe Pipeline with events, times, temporal relations, document creation time relations and coreferences.</summary>

[Ts Default Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsDefaultTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with events, times, temporal relations, document creation time relations and coreferences. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Default Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultTemporalPipeline](ctakes-temporal#Ts-Default-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Advanced Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations ...</summary>

[Ts Sectioned Advanced Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedAdvancedPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations ... }}$<br>
> $\textcolor{gray}{\textsf{// events, times, temporal relations, document creation time relations and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Sectioned Relation and Temporal pipeline }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedRelationTemporalPipeline](ctakes-temporal#Ts-Sectioned-Relation-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Coref Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection and coreference resolution.</summary>

[Ts Sectioned Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection and coreference resolution. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedFastPipeline](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Relation Coref Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences.</summary>

[Ts Sectioned Relation Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedRelationCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection, degree-of and location-of relations and coreferences. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection with degree-of and location-of relations }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedRelationPipeline](ctakes-relation-extractor#Ts-Sectioned-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


### Ts Sectioned Temporal Coref Pipeline
<details>
<summary> Thread-safe Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations.</summary>

[Ts Sectioned Temporal Coref Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-coreference/src/user/resources/org/apache/ctakes/coreference/pipeline/TsSectionedTemporalCorefPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread-safe Pipeline with section, paragraph and list detection, events, times, temporal relations and document creation time relations. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Pipeline with section, paragraph and list detection and temporal }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedTemporalPipeline](ctakes-temporal#Ts-Sectioned-Temporal-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Coreference resolution }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsCorefSubPipe](ctakes-coreference#Ts-Coref-Sub-Pipe)<br>
</details>


