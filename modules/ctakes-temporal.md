
This module is dedicated to processing electronic medical records for meaningful events, temporal expressions, and their relations on a timeline.  

Temporal relations are of prime importance in biomedicine as they are intrinsically linked to diseases,
signs and symptoms, and treatments. 
The identification of temporal relations in medical text has drawn growing attention because of its
potential to dramatically increase the understanding of many medical phenomena such as disease progression,
longitudinal effects of medications, and a patient's clinical course, and its many clinical applications 
such as question answering[1, 2], clinical outcomes prediction[3], and the recognition of temporal patterns 
and timelines[4, 5].

<details>
<summary>Key components</summary>

**Event annotator**  
A Begin-Inside-Outside (BIO) style sequence annotator for clinically meaningful events, 
i.e. anything that would show up on a detailed timeline of the patient’s care or life.

**Temporal expression annotators**  
A series of BIO style sequence annotators that employed forward and backward search algorithms 
and multiple learning methods (Support Vector Machine (SVM), Conditional Random Field (CRV) )
for annotating temporal expressions which would provide concrete temporal references throughout 
the document or section, e.g. “today”, “24 hours ago”, “postoperative”.
More details can be found in [6].   

**DocTimeRel annotator**  
For every event, there is an SVM-based annotator that can automatically reason the temporal relation
between the target event and the document creation time (DCT). 
This module provided a basic and stable temporal solution that can position all events into coarse
temporal bins, e.g. “before the DCT”, “after the DCT”, or “overlap the DCT”. 
This annotator has proved helpful in solving real clinical temporal-sensitive tasks for multiple 
institutions [5].

**Temporal relation (TLINK) annotators**  
SVM-based annotators for detecting within-sentence Event-Time relations and Event-Event relations.
For i2b2 datasets there are also cross sentence Event-Time and Event-Event relation annotators.
Multiple techniques have been implemented, including narrative container-based annotation
concept [7], tree kernels [8] for syntactic similarity measurement,
multi-layered temporal modeling [9], event expansion [10], and deep neural network methods [11, 12].
</details>

<details>
<summary>Evaluation</summary>
The SVM-based temporal relation annotators achieve an F-score of 0.589 which outperform the best
system of Clinical TempEval 2016 [13], whose F-score was 0.573. State-of-the-art results for
event-time relations have been achieved with our neural network approaches.
</details>

All the above annotators were trained and tested on colon cancer notes from the THYME data set [14].
<details>
<summary>References</summary>
1.	Das, A.K. and M.A. Musen. A comparison of the temporal expressiveness of three database query methods. in Annual Symposium on Computer Applications in Medical Care. 1995. IEEE COMPUTER SOCIETY PRESS.
2.	Kahn, M.G., L.M. Fagan, and S. Tu, Extensions to the time-oriented database model to support temporal reasoning in medical expert systems. Methods of information in medicine, 1990. 30(1): p. 4-14.
3.	Schmidt, R., S. Ropele, C. Enzinger, et al., White matter lesion progression, brain atrophy, and cognitive decline: the Austrian stroke prevention study. Annals of neurology, 2005. 58(4): p. 610-616.
4.	Zhou, L. and G. Hripcsak, Temporal reasoning with medical data—a review with emphasis on medical natural language processing. Journal of biomedical informatics, 2007. 40(2): p. 183-202.
5.	Lin, C., E.W. Karlson, D. Dligach, et al., Automatic identification of methotrexate-induced liver toxicity in patients with rheumatoid arthritis from the electronic medical record. Journal of the American Medical Informatics Association, 2014: p. amiajnl-2014-002642.
6.	Miller, T.A., S. Bethard, D. Dligach, et al., Extracting Time Expressions from Clinical Text, in Proceedings of BioNLP 15. 2015.
7.	Miller, T.A., S. Bethard, D. Dligach, et al., Discovering narrative containers in clinical text, in ACL 2013. 2013: Sofia, Bulgaria. p. 18.
8.	Lin, C., T. Miller, A. Kho, et al., Descending-Path Convolution Kernel for Syntactic Structures, in Proceedings of the 52nd Annual Meeting of the Association for Computational Linguistics (ACL). 2014: Baltimore, Maryland, USA. p. 81-86.
9.	Lin, C., D. Dligach, T.A. Miller, et al., Multilayered temporal modeling for the clinical domain. J Am Med Inform Assoc, 2016. 23(2): p. 387-95.
10.	Lin, C., T. Miller, D. Dligach, et al., Improving Temporal Relation Extraction with Training Instance Augmentation. BioNLP 2016, 2016: p. 108.
11.	Dligach, D., T. Miller, C. Lin, et al., Neural temporal relation extraction., in European Chapter of the Association for Computational Linguistics (EACL 2017). 2017: Valencia, Spain.
12.	Hartzell, E. and C. Lin. Enhancing Clinical Temporal Relation Discovery with Syntactic Embeddings from GloVe. in International Conference on Intelligent Biology and Medicine (ICIBM 2016). 2016. Houston, Texas, USA.
13.	Bethard, S., G. Savova, W.-T. Chen, et al., Semeval-2016 task 12: Clinical tempeval. Proceedings of SemEval, 2016: p. 1052-1062.
14.	Styler IV, W.F., S. Bethard, S. Finan, et al., Temporal annotation in the clinical domain. Transactions of the Association for Computational Linguistics, 2014. 2: p. 143-154.  
</details>

> 
[Annotation Engines](#Annotation-Engines)  
[Output Writers](#Output-Writers)  
[Utilities](#Utilities)  
[Piper Files](#Piper-Files)


---
## Annotation Engines

### Admission Time Annotator
<details>
<summary>Adds Temporal Relations for Events with respect to the time of Patient Admission.</summary>

**Source class:** [```EventAdmissionTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventAdmissionTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Timex, Identified Annotation  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### Backward Timex Annotator
<details>
<summary>Annotates absolute time / date Temporal expressions.</summary>

**Source class:** [```BackwardsTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/BackwardsTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalEntityAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalEntityAnnotator_ImplBase.java)  
**Dependencies:** Section, Sentence, Base Token  
**Products:** Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TimexView|View to write timexes to (used for ensemble methods)|String|No||

</details>


### ClearTK DocTime Creator
<details>
<summary>Creates an annotation for document creation time.</summary>

**Source class:** [```ClearTKDocumentCreationTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ClearTKDocumentCreationTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  

No available configuration parameters.  

</details>


### ClearTK Event Creator
<details>
<summary>Creates ClearTK Events from cTAKES Events.</summary>

**Source class:** [```EventToClearTKEventAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventToClearTKEventAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Event  

No available configuration parameters.  

</details>


### ClearTK Thyme Linker
<details>
<summary>Maps old THYME project relations to a binary text relation representation.</summary>

**Source class:** [```ClearTKLinkToTHYMELinkAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ClearTKLinkToTHYMELinkAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Temporal Relation  

No available configuration parameters.  

</details>


### Constituency Timex Filter
<details>
<summary>Creates Timex annotations.</summary>

**Source class:** [```ConstituencyBasedTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ConstituencyBasedTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalEntityAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalEntityAnnotator_ImplBase.java)  
**Dependencies:** Section, Base Token, Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TimexView|View to write timexes to (used for ensemble methods)|String|No||

</details>


### Context Modality Annotator
<details>
<summary>Sets Modality based upon context.</summary>

**Source class:** [```ContextualModalityAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ContextualModalityAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### Discharge Time Annotator
<details>
<summary>Adds Temporal Relations for Events with respect to the time of Patient Discharge.</summary>

**Source class:** [```EventDischargeTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventDischargeTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Timex, Identified Annotation  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### DocTimeApproximator
<details>
<summary>Sets the document time based upon the latest normalized date earlier than now.</summary>

**Source class:** [```DocTimeApproximator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/DocTimeApproximator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Usables:** Timex, Identified Annotation  

No available configuration parameters.  

</details>


### DocTimeRel Annotator
<details>
<summary>Annotates event relativity to document creation time.</summary>

**Source class:** [```DocTimeRelAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/DocTimeRelAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Sentence, Identified Annotation, Event  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbView||String|No||

</details>


### DocTimeRel ClearTK Annotator
<details>
<summary>Annotates event relativity to document creation time.</summary>

**Source class:** [```ClearTKDocTimeRelAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ClearTKDocTimeRelAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation, Event  

No available configuration parameters.  

</details>


### E-E BIO TLinker
<details>
<summary>Creates Event - Event TLinks from Begin, Inner, Outer.</summary>

**Source class:** [```EventEventTokenAndBIOBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventEventTokenAndBIOBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-E CNN TLinker
<details>
<summary>Creates Event - Event TLinks with Convolutional Neural Network.</summary>

**Source class:** [```EventEventCNNAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventCNNAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-E CRF TLinker
<details>
<summary>Creates Event - Event TLinks with Conditional Random Field.</summary>

**Source class:** [```EventEventCRFRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventCRFRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalSequenceAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalSequenceAnnotator_ImplBase.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the SequenceClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. SequenceJarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the SequenceDataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultSequenceDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TimexView|View to write timexes to (used for ensemble methods)|String|No||

</details>


### E-E Consecutive Sentence TLinker
<details>
<summary>Creates Event - Event TLinks between consecutive sentences.</summary>

**Source class:** [```ConsecutiveSentencesEventEventRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ConsecutiveSentencesEventEventRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-E Cross- Sentence TLinker
<details>
<summary>Creates Event - Event TLinks across sentences.</summary>

**Source class:** [```CrossSentenceTemporalRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/CrossSentenceTemporalRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Event, Timex  
**Products:** Temporal Relation  

No available configuration parameters.  

</details>


### E-E Gold TLinker
<details>
<summary>Creates Event - Event TLinks from the Gold View.</summary>

**Source class:** [```EventEventRelationGoldContainerAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventRelationGoldContainerAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-E I2B2 TLinker
<details>
<summary>Creates Event - Event TLinks with I2B2 model.</summary>

**Source class:** [```EventEventI2B2RelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventI2B2RelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-E POS TLinker
<details>
<summary>Creates Event - Event TLinks with Parts of Speech.</summary>

**Source class:** [```EventEventPosBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventEventPosBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-E POS and Token TLinker
<details>
<summary>Creates Event - Event TLinks from Part of Speech and Token Type.</summary>

**Source class:** [```EventEventTokenAndPosBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventEventTokenAndPosBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-E Position TLinker
<details>
<summary>Creates Event - Event TLinks with position.</summary>

**Source class:** [```EventEventPositionBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventEventPositionBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-E Seed TLinker
<details>
<summary>Creates Event - Event TLinks from Seeds.</summary>

**Source class:** [```EventEventRelationSeedBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventRelationSeedBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-E TLinker
<details>
<summary>Creates Event - Event TLinks.</summary>

**Source class:** [```EventEventRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalRelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|ProbView||String|No||

</details>


### E-E Token TLinker
<details>
<summary>Creates Event - Event TLinks from Token type.</summary>

**Source class:** [```EventEventTokenBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventEventTokenBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-T BIO TLinker
<details>
<summary>Creates Event - Time TLinks from Begin, Inner, Outer.</summary>

**Source class:** [```EventTimeTokenAndBIOBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventTimeTokenAndBIOBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-T Baseline Scorer
<details>
<summary>Prints Event - Time Scores ...</summary>

**Source class:** [```F1BaselineEventTimeRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/baselines/F1BaselineEventTimeRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Event, Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-T CNN TLinker
<details>
<summary>Creates Event - Time TLinks with Convolutional Neural Network.</summary>

**Source class:** [```EventTimeCNNAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventTimeCNNAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-T Consecutive Sentence TLinker
<details>
<summary>Creates Event - Time TLinks between consecutive sentences.</summary>

**Source class:** [```ConsecutiveSentencesEventTimeRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/ConsecutiveSentencesEventTimeRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-T I2B2 TLinker
<details>
<summary>Creates Event - Time TLinks with I2B2 model.</summary>

**Source class:** [```EventTimeI2B2RelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventTimeI2B2RelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-T Neural TLinker
<details>
<summary>Use Neural Network to link temporal events and times.  Read the named entity regex - concept id map from the db.</summary>

**Source class:** [```NeuralEventTimeSelfRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/NeuralEventTimeSelfRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalRelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|ProbView||String|No||

</details>


### E-T POS TLinker
<details>
<summary>Creates Event - Time TLinks with Parts of Speech.</summary>

**Source class:** [```EventTimePosBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventTimePosBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-T POS and Token TLinker
<details>
<summary>Creates Event - Time TLinks from Part of Speech and Token Type.</summary>

**Source class:** [```EventTimeTokenAndPosBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventTimeTokenAndPosBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-T Position TLinker
<details>
<summary>Creates Event - Event TLinks with position.</summary>

**Source class:** [```EventTimePositionBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventTimePositionBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### E-T Precision TLinker
<details>
<summary>Creates Event - Time relations.</summary>

**Source class:** [```PrecisionBaselineEventTimeRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/baselines/PrecisionBaselineEventTimeRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae.baselines```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-T Self TLinker
<details>
<summary>Creates Event - Time TLinks.</summary>

**Source class:** [```EventTimeSelfRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventTimeSelfRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalRelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalRelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|ProbView||String|No||

</details>


### E-T TLinker
<details>
<summary>Creates Event - Time TLinks.</summary>

**Source class:** [```EventTimeRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventTimeRelationAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.relationextractor.ae.RelationExtractorAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-relation-extractor/src/main/java/org/apache/ctakes/relationextractor/ae/RelationExtractorAnnotator.java)  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### E-T Token TLinker
<details>
<summary>Creates Event - Time TLinks from Token type.</summary>

**Source class:** [```EventTimeTokenBasedAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/nn/ae/EventTimeTokenBasedAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.nn.ae```  
**Parent class:** ```org.cleartk.ml.CleartkAnnotator```  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### Event Annotator
<details>
<summary>Annotates Temporal Events.</summary>

**Source class:** [```EventAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalEntityAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalEntityAnnotator_ImplBase.java)  
**Dependencies:** Section, Sentence, Chunk, Identified Annotation  
**Products:** Event  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|NumOfNeighborForSMOTE|the number of neighbors used for minority instances for SMOTE algorithm|Float|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|Float|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Meta Time Annotator
<details>
<summary>...</summary>

**Source class:** [```MetaTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/MetaTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalSequenceAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalSequenceAnnotator_ImplBase.java)  
**Dependencies:** Section, Sentence, Base Token, Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the SequenceClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. SequenceJarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the SequenceDataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultSequenceDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### NE Predicate Annotator
<details>
<summary>Creates Events from Identified Annotations and Predicates.</summary>

**Source class:** [```NEPredicateEventAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/NEPredicateEventAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalEntityAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalEntityAnnotator_ImplBase.java)  
**Dependencies:** Identified Annotation  
**Products:** Event  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||

</details>


### SimpleMedDatesFinder
<details>
<summary>Finds start and stop dates for medication events.</summary>

**Source class:** [```SimpleMedDatesFinder```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/SimpleMedDatesFinder.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|CuiList|path to a file containing a list of cuis of interest.  If none is specified then all cuis are viable.|String|No||
|LookupWindow|Type of Lookup window to use.  Default is Paragraph.|String|No|org.apache.ctakes.typesystem.type.textspan. Paragraph|
|SectionList|Path to a file containing a list of sections of interest.  If none is specified then all sections are viable.|String|No||

</details>


### Thread safe Backward Timex Annotator
<details>
<summary>Annotates absolute time / date Temporal expressions.</summary>

**Source class:** [```ThreadSafeBackTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/concurrent/ThreadSafeBackTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.concurrent```  
**Parent class:** [```org.apache.ctakes.temporal.ae.BackwardsTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/BackwardsTimeAnnotator.java)  
**Dependencies:** Section, Sentence, Base Token  
**Products:** Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TimexView|View to write timexes to (used for ensemble methods)|String|No||

</details>


### Thread safe DocTimeRel Annotator
<details>
<summary>Annotates event relativity to document creation time.</summary>

**Source class:** [```ThreadSafeDocTimeRelAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/concurrent/ThreadSafeDocTimeRelAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.concurrent```  
**Parent class:** [```org.apache.ctakes.temporal.ae.DocTimeRelAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/DocTimeRelAnnotator.java)  
**Dependencies:** Sentence, Identified Annotation, Event  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbView||String|No||

</details>


### Thread safe E-E TLinker
<details>
<summary>Creates Event - Event TLinks.</summary>

**Source class:** [```ThreadSafeEventEventRelAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/concurrent/ThreadSafeEventEventRelAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.concurrent```  
**Parent class:** [```org.apache.ctakes.temporal.ae.EventEventRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventEventRelationAnnotator.java)  
**Dependencies:** Section, Sentence, Event  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||
|ProbView||String|No||

</details>


### Thread safe E-T TLinker
<details>
<summary>Creates Event - Time TLinks.</summary>

**Source class:** [```ThreadSafeEventTimeRelAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/concurrent/ThreadSafeEventTimeRelAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.concurrent```  
**Parent class:** [```org.apache.ctakes.temporal.ae.EventTimeRelationAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventTimeRelationAnnotator.java)  
**Dependencies:** Section, Sentence, Event, Timex  
**Products:** Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|double|No||

</details>


### Thread safe Event Annotator
<details>
<summary>Annotates Temporal Events.</summary>

**Source class:** [```ThreadSafeEventAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/concurrent/ThreadSafeEventAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.concurrent```  
**Parent class:** [```org.apache.ctakes.temporal.ae.EventAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/EventAnnotator.java)  
**Dependencies:** Section, Sentence, Chunk, Identified Annotation  
**Products:** Event  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|NumOfNeighborForSMOTE|the number of neighbors used for minority instances for SMOTE algorithm|Float|No||
|ProbabilityOfKeepingANegativeExample|probability that a negative example should be retained for training|Float|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


### Time Annotator
<details>
<summary>...</summary>

**Source class:** [```TimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalEntityAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalEntityAnnotator_ImplBase.java)  
**Dependencies:** Section, Sentence, Base Token  
**Products:** Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the ClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. JarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the DataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultDataWriterFactory|
|FeatureSelectionURI|provides a URI where the feature selection data will be written|URI|No||
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|NumOfNeighborForSMOTE|the number of neighbors used for minority instances for SMOTE algorithm|Float|No||
|TimexView|View to write timexes to (used for ensemble methods)|String|No||
|WhetherToDoFeatureSelection|the Chi-squared threshold at which features should be removed|Float|No||

</details>


---
## Output Writers

### Event Time Anafora Writer
<details>
<summary>Writes Temporal Events and Times in Anafora format.</summary>

**Source class:** [```EventTimeAnaforaWriter```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/cc/EventTimeAnaforaWriter.java)  
**Source package:** ```org.apache.ctakes.temporal.cc```  
**Parent class:** [```org.apache.ctakes.core.cc.AbstractJCasFileWriter```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/cc/AbstractJCasFileWriter.java)  
**Usables:** Document Id Prefix, Base Token  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|OutputDirectory|Directory for all output files.|File|Yes||
|FileExtension|The extension for the written files. Default is .EventTime.ctakes.completed.xml|String|No|.EventTime.ctakes.completed.xml|
|OnlyTemporalEvents|Only use temporal events, not those created by dictionary lookup. Default is yes.|String|No|yes|
|SubDirectory|SubDirectory for files.|String|No||

</details>


### SimpleMedDatesPrinter
<details>
<summary>Finds start and stop dates for medication events.</summary>

**Source class:** [```SimpleMedDatesPrinter```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/cc/SimpleMedDatesPrinter.java)  
**Source package:** ```org.apache.ctakes.temporal.cc```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Identified Annotation  

No available configuration parameters.  

</details>


---
## Utilities

### Anafora XML Reader (DeepPhe)
<details>
<summary>Reads annotations from DeepPhe schema Anafora XML files in a directory.</summary>

**Source class:** [```DeepPheAnaforaXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/DeepPheAnaforaXMLReader.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Identified Annotation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|anaforaDirectory|root directory of the Anafora-annotated files, with one subdirectory for each annotated file|File|Yes||
|anaforaSuffixes|list of suffixes that might be added to a file name to identify the Anafora XML annotations file; only the first suffix corresponding to a file will be used|String[]|No||

</details>


### I2B2 XML Reader (THYME)
<details>
<summary>Reads annotations from THYME schema I2B2 XML files in a directory.</summary>

**Source class:** [```I2B2TemporalXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/I2B2TemporalXMLReader.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Products:** Event, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|PARAM_INPUT_DIR|Directory containing i2b2 files to read|File|Yes||
|PARAM_MAP_THYME|Whether to map i2b2 relations/properties/types to THYME types|boolean|No||

</details>


### Knowtator XML Reader (THYME)
<details>
<summary>Reads annotations from THYME schema Knowtator XML files in a directory.</summary>

**Source class:** [```THYMEKnowtatorXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/THYMEKnowtatorXMLReader.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.core.ae.SHARPKnowtatorXMLReader```](https://github.com/apache/ctakes/blob/main/ctakes-core/src/main/java/org/apache/ctakes/core/ae/SHARPKnowtatorXMLReader.java)  
**Products:** Identified Annotation, Event, Timex, Location Relation, Degree Relation, Temporal Relation  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|knowtatorXMLDirectory||File|Yes||
|SetDefaults|whether or not to set default attribute values if no annotation is present|boolean|Yes||
|TextDirectory|directory containing the text files (if DocumentIDs are just filenames); defaults to assuming that DocumentIDs are full file paths|File|No||

</details>


### Timex Annotator
<details>
<summary>Annotates absolute time / date Temporal expressions into a View.</summary>

**Source class:** [```CRFTimeAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/CRFTimeAnnotator.java)  
**Source package:** ```org.apache.ctakes.temporal.ae```  
**Parent class:** [```org.apache.ctakes.temporal.ae.TemporalSequenceAnnotator_ImplBase```](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/main/java/org/apache/ctakes/temporal/ae/TemporalSequenceAnnotator_ImplBase.java)  
**Dependencies:** Section, Sentence, Base Token  
**Products:** Timex  

|Parameter|Description|Class|Required|Default|
|---|---|:---:|:---:|---|
|classifierFactoryClassName|provides the full name of the SequenceClassifierFactory class to be used.|String|No|org.cleartk.ml.jar. SequenceJarClassifierFactory|
|dataWriterFactoryClassName|provides the full name of the SequenceDataWriterFactory class to be used.|String|No|org.cleartk.ml.jar. DefaultSequenceDataWriterFactory|
|isTraining|determines whether this annotator is writing training data or using a classifier to annotate. Normally inferred automatically based on whether or not a DataWriterFactory class has been set.|Boolean|No||
|TimexView|View to write timexes to (used for ensemble methods)|String|No||

</details>


---
## Piper Files

### Default Relation Temporal Pipeline
<details>
<summary> Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations.</summary>

[Default Relation Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/DefaultRelationTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with degree-of, location-of, events, times, temporal and event-doc creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Clinical Pipeline with degree-of and location-of relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultRelationPipeline](ctakes-relation-extractor#Default-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TemporalSubPipe](ctakes-temporal#Temporal-Sub-Pipe)<br>
</details>


### Default Temporal Pipeline
<details>
<summary> Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations.</summary>

[Default Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/DefaultTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Clinical Pipeline. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [DefaultFastPipeline](ctakes-clinical-pipeline#Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TemporalSubPipe](ctakes-temporal#Temporal-Sub-Pipe)<br>
</details>


### Sectioned Relation Temporal Pipeline
<details>
<summary> Clinical Pipeline with sections, paragraphs, lists, degree-of, location-of, events, times, temporal and event-doc creation time relations.</summary>

[Sectioned Relation Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/SectionedRelationTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with sections, paragraphs, lists, degree-of, location-of, events, times, temporal and event-doc creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Clinical Pipeline with section, paragraph and list detection with degree-of and location-of relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedRelationPipeline](ctakes-relation-extractor#Sectioned-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TemporalSubPipe](ctakes-temporal#Temporal-Sub-Pipe)<br>
</details>


### Sectioned Temporal Pipeline
<details>
<summary> Clinical Pipeline with sections, paragraphs, lists, events, times, temporal and event-doc creation time relations.</summary>

[Sectioned Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/SectionedTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Clinical Pipeline with sections, paragraphs, lists, events, times, temporal and event-doc creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Clinical Pipeline with section, paragraph and list detection. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [SectionedFastPipeline](ctakes-clinical-pipeline#Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TemporalSubPipe](ctakes-temporal#Temporal-Sub-Pipe)<br>
</details>


### Temporal Sub Pipe
<details>
<summary> Commands and parameters to create a temporal processing sub-pipeline.</summary>

[Temporal Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TemporalSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a temporal processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// 'Generic' Events.  Use addDescription and let the EventAnnotator set itself up with defaults. }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ [EventAnnotator](ctakes-temporal#Event-Annotator)<br>
> <br>
> $\textcolor{gray}{\textsf{// Times.  Use addLogged to log start and finish of processing.  There aren't default models, so set specifically }}$<br>
> $\textcolor{green}{\textbf{add}}$ [BackwardsTimeAnnotator](ctakes-temporal#Backward-Timex-Annotator) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/timeannotator/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// DocTimeRel: the relation bin for Events to the Document Creation Time. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [DocTimeRelAnnotator](ctakes-temporal#DocTimeRel-Annotator) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/doctimerel/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Event - Time binary relations. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [EventTimeRelationAnnotator](ctakes-temporal#E-T-TLinker) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/eventtime/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Event - Event binary relations. }}$<br>
> $\textcolor{green}{\textbf{add}}$ [EventEventRelationAnnotator](ctakes-temporal#E-E-TLinker) $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/eventevent/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{//  Need to improve.  Generic Events (head words) should be replaced by overlapping subclasses with relations adjusted. }}$<br>
> $\textcolor{gray}{\textsf{//add FullTemporalExtractionPipeline.CopyPropertiesToTemporalEventAnnotator }}$<br>
</details>


### Ts Default Relation Temporal Pipeline
<details>
<summary> Thread Safe Clinical Pipeline with degree-of and location-of relations, events, times, temporal abd event-doc creation time relations.</summary>

[Ts Default Relation Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsDefaultRelationTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread Safe Clinical Pipeline with degree-of and location-of relations, events, times, temporal abd event-doc creation time relations. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Thread safe Clinical Pipeline with degree-of and location-of relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultRelationPipeline](ctakes-relation-extractor#Ts-Default-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Thread safe events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsTemporalSubPipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)<br>
</details>


### Ts Default Temporal Pipeline
<details>
<summary> Thread Safe Default Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations</summary>

[Ts Default Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsDefaultTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread Safe Default Clinical Pipeline with events, times, event-event and event-time relations plus event-document creation time relations }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Thread safe Clinical Pipeline. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsDefaultFastPipeline](ctakes-clinical-pipeline#Ts-Default-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Thread safe events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsTemporalSubPipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)<br>
</details>


### Ts Sectioned Relation Temporal Pipeline
<details>
<summary> Thread safe Clinical Pipeline with sections, paragraphs, lists, degree-of, location-of, events, times, temporal and event-doc creation time relations.</summary>

[Ts Sectioned Relation Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsSectionedRelationTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread safe Clinical Pipeline with sections, paragraphs, lists, degree-of, location-of, events, times, temporal and event-doc creation time relations. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Clinical Pipeline with section, paragraph and list detection with degree-of and location-of relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedRelationPipeline](ctakes-relation-extractor#Ts-Sectioned-Relation-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Thread safe events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsTemporalSubPipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)<br>
</details>


### Ts Sectioned Temporal Pipeline
<details>
<summary> Thread safe Clinical Pipeline with sections, paragraphs, lists, events, times, temporal and event-doc creation time relations.</summary>

[Ts Sectioned Temporal Pipeline](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsSectionedTemporalPipeline.piper)  

> $\textcolor{gray}{\textsf{// Thread safe Clinical Pipeline with sections, paragraphs, lists, events, times, temporal and event-doc creation time relations. }}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// Clinical Pipeline with section, paragraph and list detection. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsSectionedFastPipeline](ctakes-clinical-pipeline#Ts-Sectioned-Fast-Pipeline)<br>
> <br>
> $\textcolor{gray}{\textsf{// Thread safe events, times, event-event, event-time and event-doc creation time relations. }}$<br>
> $\textcolor{magenta}{\textbf{load}}$ [TsTemporalSubPipe](ctakes-temporal#Ts-Temporal-Sub-Pipe)<br>
</details>


### Ts Temporal Sub Pipe
<details>
<summary> Commands and parameters to create a thread safe temporal processing sub-pipeline.</summary>

[Ts Temporal Sub Pipe](https://github.com/apache/ctakes/blob/main/ctakes-temporal/src/user/resources/org/apache/ctakes/temporal/pipeline/TsTemporalSubPipe.piper)  

> $\textcolor{gray}{\textsf{// Commands and parameters to create a thread safe temporal processing sub-pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// This is not a full pipeline. }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// 'Generic' Events.  Use addDescription and let the EventAnnotator set itself up with defaults. }}$<br>
> $\textcolor{green}{\textbf{addDescription}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeEventAnnotator}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Times.  Use addLogged to log start and finish of processing.  There aren't default models, so set specifically }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeBackTimeAnnotator}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/timeannotator/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// DocTimeRel: the relation bin for Events to the Document Creation Time. }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeDocTimeRelAnnotator}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/doctimerel/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Event - Time binary relations. }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeEventTimeRelAnnotator}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/eventtime/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Event - Event binary relations. }}$<br>
> $\textcolor{green}{\textbf{add}}$ $\textcolor{blue}{\textsf{concurrent.ThreadSafeEventEventRelAnnotator}}$ $\textcolor{purple}{\textbf{classifierJarPath}}$= $\textcolor{violet}{\textsf{/org/apache/ctakes/temporal/models/eventevent/model.jar}}$<br>
> <br>
> $\textcolor{gray}{\textsf{//  Need to improve.  Generic Events (head words) should be replaced by overlapping subclasses with relations adjusted. }}$<br>
> $\textcolor{gray}{\textsf{//add FullTemporalExtractionPipeline.CopyPropertiesToTemporalEventAnnotator }}$<br>
</details>


