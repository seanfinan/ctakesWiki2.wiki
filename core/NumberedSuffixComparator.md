## `public class NumberedSuffixComparator implements Comparator<String>`

Compares to strings that may contain numbers, such that: "abc_10" > "abc_2" "abc_010" > "abc_10";

* **Author:** SPF , chip-nlp
* **Version:** %I%
* **Since:** 8/25/2017
<BR><BR>

### `@Override public int compare( final String text1, final String text2 )`

`{@inheritDoc}`
<BR><BR>

### `static private int compareNumText( final String numText1, final String numText2 )`

* **Parameters:**
    * `numText1`  filled with digits
    * `numText2`  filled with digits
* **Returns:** -1, 0, 1 if first number less than, equal to, greater than second number