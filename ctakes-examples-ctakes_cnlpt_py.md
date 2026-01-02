# ctakes-examples-ctakes_cnlpt_py

[Piper Files](#Piper-Files)


---
## Piper Files

### Cnlpt Negation
<details>
<summary>This is an example piper file that will spin up a complete pbj pipeline.</summary>

[Cnlpt Negation](https://github.com/apache/ctakes/blob/main/ctakes-examples-ctakes_cnlpt_py/src/user/main/org/apache/ctakes/examples/ctakes_cnlpt_py/pipeline/CnlptNegation.piper)  

> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This is an example piper file that will spin up a complete pbj pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will start the Apache Artemis broker pointed to by the -a parameter on the command line. }}$<br>
> $\textcolor{gray}{\textsf{\\#  It will pause for 5 seconds to allow Artemis to fully launch. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch another instance of Apache cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{\\#  That instance of cTAKES will run the third and final bit of the entire PBJ pipeline. }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  This piper will then launch a python PBJ pipeline that runs the negation model from the external project }}$<br>
> $\textcolor{gray}{\textsf{\\#  Clinical NLP Transformers (cnlp\\_transformers), which can be found at }}$<br>
> $\textcolor{gray}{\textsf{\\#  (http)s://github.com/Machine-Learning-for-Medical-Language/cnlp\\_transformers }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> <br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  To run this pipeline from the command line, use the parameters: }}$<br>
> $\textcolor{gray}{\textsf{\\#  -p CnlptNegation }}$<br>
> $\textcolor{gray}{\textsf{\\#  -v \\{python environment Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -a \\{Artemis Broker Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -i \\{Input Document Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  -o \\{Output Directory\\} }}$<br>
> $\textcolor{gray}{\textsf{\\#  --key \\{UMLS Key\\} }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> $\textcolor{gray}{\textsf{\\#  A standard command-line option is the specification of whether or not to pip the ctakes-pbj package. }}$<br>
> $\textcolor{gray}{\textsf{\\#  By default ctakes-pbj will be pip ed at the beginning of a run.  You can turn this off with: }}$<br>
> $\textcolor{gray}{\textsf{\\#  --pipPbj no }}$<br>
> $\textcolor{gray}{\textsf{\\# }}$<br>
> <br>
> $\textcolor{gray}{\textsf{//  Sets up required parameters, starts your Artemis Broker, pips the PBJ project. }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [PbjStarter](ctakes-pbj#Pbj-Starter)<br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start another instance of cTAKES, running the pipeline in StartAllExample\\_end.piper }}$<br>
> $\textcolor{gray}{\textsf{// \\$OutputDirectory will substitute the value of this cTAKES pipeline's value for OutputDirectory. }}$<br>
> $\textcolor{gray}{\textsf{// \\$ArtemisBroker will substitute the value of this cTAKES pipeline's value for ArtemisBroker. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{green}{\textsf{add}}$ [CtakesRunner](ctakes-core#CtakesRunner) $\textcolor{purple}{\textsf{Pipeline}}$= $\textcolor{violet}{\textsf{"-p}}$ PbjThirdStep -o $OutputDirectory -a $ArtemisBroker"<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// Start the python bit of the full pipeline. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// pip the cnlp\\_transformers project and its dependencies. }}$<br>
> $\textcolor{gray}{\textsf{//add PythonRunner Command="-m pip install resources/org/apache/ctakes/examples/ctakes\\_cnlpt\\_py/" Wait=yes }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonPipper](ctakes-core#PythonPipper) $\textcolor{purple}{\textsf{PipPackage}}$= $\textcolor{violet}{\textsf{"resources/org/apache/ctakes/examples/ctakes_cnlpt_py/"}}$ $\textcolor{purple}{\textsf{Wait}}$= $\textcolor{violet}{\textsf{yes}}$<br>
> <br>
> $\textcolor{gray}{\textsf{// There is a fixed order to queue specification in python pipelines. }}$<br>
> $\textcolor{gray}{\textsf{// The incoming (receiver) queue is named first, the outgoing (sender) queue is named second. }}$<br>
> $\textcolor{gray}{\textsf{// TODO: Right now cnlpt isn't using --output\\_dir.  Need to figure out why. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PythonRunner](ctakes-core#PythonRunner) $\textcolor{purple}{\textsf{Command}}$= $\textcolor{violet}{\textsf{"-m}}$ ctakes_cnlpt.negation_pipeline --receive_queue JavaToPy --send_queue PyToJava --output_dir $OutputDirectory" $\textcolor{purple}{\textsf{LogFile}}$= $\textcolor{violet}{\textsf{negation_pipeline.log}}$<br>
> <br>
> <br>
> $\textcolor{gray}{\textsf{// }}$<br>
> $\textcolor{gray}{\textsf{// The pipeline run by this instance of cTAKES. }}$<br>
> $\textcolor{gray}{\textsf{// }}$<br>
> <br>
> $\textcolor{gray}{\textsf{// Load a simple token processing pipeline from another pipeline file }}$<br>
> $\textcolor{magenta}{\textsf{load}}$ [DefaultTokenizerPipeline](ctakes-core#Default-Tokenizer-Pipeline)<br>
> $\textcolor{magenta}{\textsf{load}}$ [DictionarySubPipe](ctakes-dictionary-lookup-fast#Dictionary-Sub-Pipe)<br>
> <br>
> $\textcolor{gray}{\textsf{// Send CAS to Artemis at the specified queue.  Send stop signal when processing has finished. }}$<br>
> $\textcolor{green}{\textsf{add}}$ [PbjJmsSender](ctakes-pbj#PbjJmsSender) $\textcolor{purple}{\textsf{SendQueue}}$= $\textcolor{violet}{\textsf{JavaToPy}}$ $\textcolor{purple}{\textsf{SendStop}}$= $\textcolor{violet}{\textsf{yes}}$<br>
</details>


