# com.upokecenter.numbers.FastInteger

    public final class FastInteger extends Object implements Comparable<FastInteger>

## Methods

* `int compareTo(FastInteger val)`<br>
* `static FastInteger Copy(FastInteger value)`<br>
* `static FastInteger FromBig(EInteger bigintVal)`<br>
* `static int[] GetLastWords(EInteger bigint,
            int numWords32Bit)`<br>
* `boolean isEvenNumber()`<br>
 Gets a value indicating whether this object's value is even.
* `boolean isValueZero()`<br>
 Gets a value indicating whether this value is zero.
* `int signum()`<br>
 Gets the sign of this object's value.
* `String toString()`<br>
 Converts this object to a text string.
* `static EInteger WordsToBigInteger(int[] words)`<br>

## Method Details

### Copy
    public static FastInteger Copy(FastInteger value)
### FromBig
    public static FastInteger FromBig(EInteger bigintVal)
### compareTo
    public int compareTo(FastInteger val)

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;FastInteger&gt;</code>

### WordsToBigInteger
    public static EInteger WordsToBigInteger(int[] words)
### GetLastWords
    public static int[] GetLastWords(EInteger bigint, int numWords32Bit)
### isEvenNumber
    public final boolean isEvenNumber()
Gets a value indicating whether this object&#x27;s value is even.

**Returns:**

* True if this object's value is even; otherwise, false.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object.

### signum
    public final int signum()
Gets the sign of this object&#x27;s value.

**Returns:**

* 1 if positive, -1 if negative, 0 if zero.

### isValueZero
    public final boolean isValueZero()
Gets a value indicating whether this value is zero.

**Returns:**

* True if this value is zero; otherwise, false.
