## `public enum DefaultAspanComparator implements Comparator<Annotation>`

Compares Annotation Spans first by begin, then by end if the begins are equal.

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 11/14/2017
<BR><BR>

### `@Override public int compare( final Annotation annotation1, final Annotation annotation2 )`

Compares first by begin, then by end if the begins are equal. `{@inheritDoc}`