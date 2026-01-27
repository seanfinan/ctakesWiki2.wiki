## `final public class TextBySentenceBuilder`

Builds a new cas or populates an existing jcas with sections, their names and sentence text.

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 9/22/2019
<BR><BR>

### `public TextBySentenceBuilder startSection( final String name )`

* **Parameters:**
    * `name`  name of the section.  This will be placed in the text and used to create an id: name_#
* **Returns:** this builder.
<BR><BR>

### `public TextBySentenceBuilder addSentence( final String text )`

Places the given sentence text in the current section.

* **Parameters:**
    * `text`  text content of the sentence.
* **Returns:** this builder.
<BR><BR>

### `public JCas build() throws UIMAException`

* **Returns:** a jcas created from scratch and populated with the sections and sentences added in this builder.
* **Exceptions:**
  * `UIMAException`  is the fresh jcas cannot be created.
<BR><BR>

### `public JCas populate( final JCas jCas )`

* **Parameters:**
    * `jCas`  ye olde ...
* **Returns:** the given jcas populated with the sections and sentences added in this builder.
<BR><BR>

### `static private final class SentenceSection`

internal storage device.