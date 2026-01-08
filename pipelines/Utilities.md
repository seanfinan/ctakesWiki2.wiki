# Utilities

| Name | Description |
|---|---|
|[Anafora XML Reader (DeepPhe)](ctakes-temporal#Anafora-XML-Reader-(DeepPhe))|Reads annotations from DeepPhe schema Anafora XML files in a directory.|
|[Anafora XML Reader (Metastasis)](ctakes-relation-extractor#Anafora-XML-Reader-(Metastasis))|Reads annotations from DeepPhe schema Anafora XML files in a directory.|
|[Annotation Remover](ctakes-core#Annotation-Remover)|Removes annotations of a given type from the JCas.|
|[ArtemisStarter](ctakes-pbj#ArtemisStarter)|Starts an Apache Artemis broker.|
|[ArtemisStopper](ctakes-pbj#ArtemisStopper)|Stops an Apache Artemis broker.|
|[Chunk Adjuster](ctakes-chunker#Chunk-Adjuster)|Annotator that uses a pattern and a rule about that pattern to adjust certain annotations.|
|[ClearNLP Dependency Parser](ctakes-dependency-parser#ClearNLP-Dependency-Parser)|Analyses Sentence Structure, storing information in nodes.|
|[ClearNLP Dependency Parser](ctakes-dependency-parser#ClearNLP-Dependency-Parser)|Analyses Sentence Structure, storing information in nodes.|
|[CommandRunner](ctakes-core#CommandRunner)|Runs an external process.|
|[Coreference Copier](ctakes-coreference#Coreference-Copier)|Copy relations from Gold viewCas to current|
|[Coreference Score Writer](ctakes-coreference#Coreference-Score-Writer)|Writes scores of system coreference chains compared to chains in a Gold View.|
|[CtakesRunner](ctakes-core#CtakesRunner)|Starts a new instance of cTAKES with the given piper parameters.|
|[Deprecated Finished Logger](ctakes-core#Deprecated-Finished-Logger)|use FinishedLogger in (sub) package log.|
|[Document ID Printer](ctakes-core#Document-ID-Printer)|Logs the Document ID to Log4j and Standard Output.|
|[Drug Copier](ctakes-drug-ner#Drug-Copier)|Copies data from an existing JCas into a new JCas.|
|[ExitForcer](ctakes-core#ExitForcer)|Forcibly Exits cTAKES.  Use only at the end of a pipeline.|
|[Finished Logger](ctakes-core#Finished-Logger)|Writes a banner message COMPLETE to the log when all processing is finished.|
|[Gold Annotation Copier](ctakes-relation-extractor#Gold-Annotation-Copier)|Copies an annotation type from the Gold view to the System view.|
|[Gold Stats Calculator](ctakes-relation-extractor#Gold-Stats-Calculator)|Count various stats such as token and relation counts based on the gold standard data.|
|[Gold View Merger](ctakes-assertion#Gold-View-Merger)|Read in gold annotations from XMI and create a view within the current CAS, and copy the gold annotations into the new view within the current CAS.|
|[I2B2 Challenge Reader](ctakes-assertion#I2B2-Challenge-Reader)|Reads entities and their properties from file. |
|[I2B2 XML Reader (THYME)](ctakes-temporal#I2B2-XML-Reader-(THYME))|Reads annotations from THYME schema I2B2 XML files in a directory.|
|[Identified Annotation Expander](ctakes-relation-extractor#Identified-Annotation-Expander)|Enlarges the text span of an identified annotation based upon part of speech.|
|[JCas Copy Annotator](ctakes-core#JCas-Copy-Annotator)|Copies document text and all annotations into a new JCas.|
|[Knowtator XML Reader (Generic)](ctakes-assertion#Knowtator-XML-Reader-(Generic))|Read named entity annotations from knowtator xml files into the CAS.|
|[Knowtator XML Reader (MiPACQ)](ctakes-assertion#Knowtator-XML-Reader-(MiPACQ))|Reads annotations from MiPACQ schema Knowtator XML files in a directory.|
|[Knowtator XML Reader (SHARP)](ctakes-core#Knowtator-XML-Reader-(SHARP))|Reads annotations from SHARP schema Knowtator XML files in a directory.|
|[Knowtator XML Reader (THYME)](ctakes-temporal#Knowtator-XML-Reader-(THYME))|Reads annotations from THYME schema Knowtator XML files in a directory.|
|[Markable Expander (MiPACQ)](ctakes-coreference#Markable-Expander-(MiPACQ))|Expands Markable text spans to cover a noun phrase.|
|[Markable Pair Creator (MiPACQ)](ctakes-coreference#Markable-Pair-Creator-(MiPACQ))|Pairs Markables using a stop word list.|
|[Metamap Annotation xlater](ctakes-ytex#Metamap-Annotation-xlater)|Create MedicationEventMention/EntityMention annotations for each set of CandidateConcept annotations that span the same text.|
|[MrsDrSentenceJoiner](ctakes-core#MrsDrSentenceJoiner)|Joins Sentences with person titles Mr. Mrs. Dr. that have been split by SentenceDetectorBIO.|
|[Null Annotator](ctakes-core#Null-Annotator)|Does absolutely nothing.|
|[Overlap Annotator](ctakes-core#Overlap-Annotator)|Removes or modifies annotations that overlap.|
|[PatientNoteCollector](ctakes-core#PatientNoteCollector)|Caches each Document JCas in a Patient JCas as a View.|
|[PbjJmsSender](ctakes-pbj#PbjJmsSender)|Sends jcas to Artemis Queue using JMS|
|[PbjPipper](ctakes-pbj#PbjPipper)|Will pip PBJ based upon user request.|
|[PbjReceiver](ctakes-pbj#PbjReceiver)|Populates JCas based upon XMI content read from an Artemis Queue.|
|[PbjStompSender](ctakes-pbj#PbjStompSender)|Sends jcas to Artemis Queue using Stomp|
|[PiperFileRunEngine](ctakes-core#PiperFileRunEngine)|Analysis Engine that executes the PiperFileRunner.  Kludge for desc files (CPE).|
|[PythonPipper](ctakes-core#PythonPipper)|Will pip a specified python package.|
|[PythonRunner](ctakes-core#PythonRunner)|Starts a Python process with the given parameters.|
|[Start or Finish Logger](ctakes-core#Start-or-Finish-Logger)|Simple Annotator to place before and after other annotators that do not Log their Start and Finish.|
|[Timex Annotator](ctakes-temporal#Timex-Annotator)|Annotates absolute time / date Temporal expressions into a View.|
