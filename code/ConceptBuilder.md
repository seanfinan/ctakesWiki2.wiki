## `final public class ConceptBuilder`

* **Author:** SPF , chip-nlp
* **Since:** {1/4/2022}

### `public ConceptBuilder schema( final String schema )`

* **Parameters:**
    * `schema` — name of an encoding schema.  e.g. SNOMEDCT_US
* **Returns:** this builder

### `public ConceptBuilder code( final String code )`

* **Parameters:**
    * `code` — code for this annotation in that schema
* **Returns:** this builder

### `public ConceptBuilder score( final double score )`

* **Parameters:**
    * `score` — score for something like confidence
* **Returns:** this builder

### `public ConceptBuilder disambiguated()`

set disambiguated = true

* **Returns:** this builder

### `public ConceptBuilder disambiguated( final boolean disambiguated )`

* **Parameters:**
    * `disambiguated` — true if this concept has been disambiguated
* **Returns:** this builder

### `public ConceptBuilder type( final SemanticTui semanticType )`

* **Parameters:**
    * `semanticType` — for the annotation
* **Returns:** this builder

### `public ConceptBuilder type( final String semanticType )`

* **Parameters:**
    * `semanticType` — name for the annotation
* **Returns:** this builder

### `public ConceptBuilder tui( final int tui )`

* **Parameters:**
    * `tui` — representing the primary semantic type.
* **Returns:** this builder

### `public ConceptBuilder tui( final String tui )`

* **Parameters:**
    * `tui` — representing the primary semantic type.
* **Returns:** this builder

### `public ConceptBuilder cui( final String cui )`

* **Parameters:**
    * `cui` — concept unique identifier
* **Returns:** this builder

### `public ConceptBuilder preferredText( final String text )`

* **Parameters:**
    * `text` — preferred
* **Returns:** this builder

### `public OntologyConcept build( final JCas jcas )`

* **Parameters:**
    * `jcas` — ye olde ...
* **Returns:** a UmlsConcept