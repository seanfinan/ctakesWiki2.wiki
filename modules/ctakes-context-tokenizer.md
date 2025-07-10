
This annotator creates annotations from one or more tokens, using surrounding tokens as clues.
- DateAnnotation
- FractionAnnotation
- MeasurementAnnotation
- PersonTitleAnnotation
- RangeAnnotation
- RomanNumeralAnnotation
- TimeAnnotation
An example of an annotation created from multiple tokens is a range that includes 2 numbers and a dash (e.g. 2-3).

> 
[Annotation Engines](#Annotation-Engines)  


---
## Annotation Engines

### Context Dependent Annotator
<details>
<summary>Finds tokens based upon context.  Time, Date, Roman numeral, Fraction, Range, Measurement, Person title.</summary>

**Source class:** [```ContextDependentTokenizerAnnotator```](https://github.com/apache/ctakes/blob/main/ctakes-context-tokenizer/src/main/java/org/apache/ctakes/context/tokenizer/ae/ContextDependentTokenizerAnnotator.java)  
**Source package:** ```org.apache.ctakes.context.tokenizer.ae```  
**Parent class:** ```org.apache.uima.fit.component.JCasAnnotator_ImplBase```  
**Dependencies:** Sentence, Base Token  

No available configuration parameters.  

</details>


