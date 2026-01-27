### `public interface TextSpan`

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 7/6/2015
<BR><BR>

### `int getBegin()`

* **Returns:** begin offset
<BR><BR>

### `int getEnd()`

* **Returns:** end offset
<BR><BR>

### `int getWidth()`

* **Returns:** width of the text span
<BR><BR>

### `boolean overlaps( TextSpan textSpan )`

* **Parameters:**
    * `textSpan`  another text span
* **Returns:** true if the text spans overlap
<BR><BR>

### `boolean contains( TextSpan textSpan )`

* **Parameters:**
    * `textSpan`  another text span
* **Returns:** true if this text span contains the other