# com.upokecenter.cbor.CBORTypeFilter

    public final class CBORTypeFilter extends java.lang.Object

Specifies what kinds of CBOR objects a tag can be. This class is used when a
 CBOR object is being read from a data stream. This class cannot be
 inherited; this is a change in version 2.0 from previous versions,
 where the class was inadvertently left inheritable.
## Fields

* `static CBORTypeFilter Any`<br>
  A filter that allows any CBOR object.
* `static CBORTypeFilter ByteString`<br>
  A filter that allows byte strings.
* `static CBORTypeFilter NegativeInteger`<br>
  A filter that allows negative integers.
* `static CBORTypeFilter None`<br>
  A filter that allows no CBOR types.
* `static CBORTypeFilter TextString`<br>
  A filter that allows text strings.
* `static CBORTypeFilter UnsignedInteger`<br>
  A filter that allows unsigned integers.

## Constructors

* `CBORTypeFilter()`<br>

## Methods

* `boolean ArrayIndexAllowed(int index)`<br>
  Determines whether this type filter allows CBOR arrays and the given array
 index is allowed under this type filter.
* `boolean ArrayLengthMatches(BigInteger bigLength)`<br>
  Returns whether an array's length is allowed under a filter.
* `boolean ArrayLengthMatches(int length)`<br>
  Returns whether an array's length is allowed under this filter.
* `boolean ArrayLengthMatches(long length)`<br>
  Returns whether an array's length is allowed under a filter.
* `CBORTypeFilter GetSubFilter(int index)`<br>
  Not documented yet.
* `CBORTypeFilter GetSubFilter(long index)`<br>
  Not documented yet.
* `boolean MajorTypeMatches(int type)`<br>
  Not documented yet.
* `boolean NonFPSimpleValueAllowed()`<br>
  Returns whether this filter allows simple values that are not floating-point
 numbers.
* `boolean TagAllowed(BigInteger bigTag)`<br>
  Gets a value indicating whether CBOR objects can have the given tag number.
* `boolean TagAllowed(int tag)`<br>
  Gets a value indicating whether CBOR objects can have the given tag number.
* `boolean TagAllowed(long tag)`<br>
  Gets a value indicating whether CBOR objects can have the given tag number.
* `CBORTypeFilter WithArrayAnyLength()`<br>
  Copies this filter and includes arrays of any length in the new filter.
* `CBORTypeFilter WithArrayExactLength(int arrayLength,
                    CBORTypeFilter... elements)`<br>
  Copies this filter and includes CBOR arrays with an exact length to the new
 filter.
* `CBORTypeFilter WithArrayMinLength(int arrayLength,
                  CBORTypeFilter... elements)`<br>
  Copies this filter and includes CBOR arrays with at least a given length to
 the new filter.
* `CBORTypeFilter WithByteString()`<br>
  Copies this filter and includes byte strings in the new filter.
* `CBORTypeFilter WithFloatingPoint()`<br>
  Copies this filter and includes floating-point numbers in the new filter.
* `CBORTypeFilter WithMap()`<br>
  Copies this filter and includes maps in the new filter.
* `CBORTypeFilter WithNegativeInteger()`<br>
  Copies this filter and includes negative integers in the new filter.
* `CBORTypeFilter WithTags(BigInteger... tags)`<br>
  Not documented yet.
* `CBORTypeFilter WithTags(int... tags)`<br>
  Not documented yet.
* `CBORTypeFilter WithTextString()`<br>
  Copies this filter and includes text strings in the new filter.
* `CBORTypeFilter WithUnsignedInteger()`<br>
  Copies this filter and includes unsigned integers in the new filter.

## Field Details

### None
    public static final CBORTypeFilter None
A filter that allows no CBOR types.
### UnsignedInteger
    public static final CBORTypeFilter UnsignedInteger
A filter that allows unsigned integers.
### NegativeInteger
    public static final CBORTypeFilter NegativeInteger
A filter that allows negative integers.
### Any
    public static final CBORTypeFilter Any
A filter that allows any CBOR object.
### ByteString
    public static final CBORTypeFilter ByteString
A filter that allows byte strings.
### TextString
    public static final CBORTypeFilter TextString
A filter that allows text strings.
## Method Details

### WithUnsignedInteger
    public CBORTypeFilter WithUnsignedInteger()
Copies this filter and includes unsigned integers in the new filter.

**Returns:**

* A CBORTypeFilter object.

### WithNegativeInteger
    public CBORTypeFilter WithNegativeInteger()
Copies this filter and includes negative integers in the new filter.

**Returns:**

* A CBORTypeFilter object.

### WithByteString
    public CBORTypeFilter WithByteString()
Copies this filter and includes byte strings in the new filter.

**Returns:**

* A CBORTypeFilter object.

### WithMap
    public CBORTypeFilter WithMap()
Copies this filter and includes maps in the new filter.

**Returns:**

* A CBORTypeFilter object.

### WithTextString
    public CBORTypeFilter WithTextString()
Copies this filter and includes text strings in the new filter.

**Returns:**

* A CBORTypeFilter object.

### WithTags
    public CBORTypeFilter WithTags(int... tags)
Not documented yet.

**Parameters:**

* <code>tags</code> - An integer array of tags allowed.


**Returns:**

* A CBORTypeFilter object.

### WithTags
    public CBORTypeFilter WithTags(BigInteger... tags)
Not documented yet.

**Parameters:**

* <code>tags</code> - A BigInteger[] object.


**Returns:**

* A CBORTypeFilter object.


**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter "tags[i]" is null.

### WithArrayExactLength
    public CBORTypeFilter WithArrayExactLength(int arrayLength,
                                  CBORTypeFilter... elements)
Copies this filter and includes CBOR arrays with an exact length to the new
 filter.

**Parameters:**

* <code>arrayLength</code> - The desired maximum length of an array.

* <code>elements</code> - An array containing the allowed types for each element in
 the array. There must be at least as many elements here as given in
 the arrayLength parameter.


**Returns:**

* A CBORTypeFilter object.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - The parameter arrayLength is less than 0.

* <code>java.lang.NullPointerException</code> - The parameter elements is null.

* <code>java.lang.IllegalArgumentException</code> - The parameter elements has fewer elements than
 specified in arrayLength.

### WithArrayMinLength
    public CBORTypeFilter WithArrayMinLength(int arrayLength,
                                CBORTypeFilter... elements)
Copies this filter and includes CBOR arrays with at least a given length to
 the new filter.

**Parameters:**

* <code>arrayLength</code> - The desired minimum length of an array.

* <code>elements</code> - An array containing the allowed types for each element in
 the array. There must be at least as many elements here as given in
 the arrayLength parameter.


**Returns:**

* A CBORTypeFilter object.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - The parameter arrayLength is less than 0.

* <code>java.lang.NullPointerException</code> - The parameter elements is null.

* <code>java.lang.IllegalArgumentException</code> - The parameter elements has fewer elements than
 specified in arrayLength.

### WithArrayAnyLength
    public CBORTypeFilter WithArrayAnyLength()
Copies this filter and includes arrays of any length in the new filter.

**Returns:**

* A CBORTypeFilter object.

### WithFloatingPoint
    public CBORTypeFilter WithFloatingPoint()
Copies this filter and includes floating-point numbers in the new filter.

**Returns:**

* A CBORTypeFilter object.

### MajorTypeMatches
    public boolean MajorTypeMatches(int type)
Not documented yet.

**Parameters:**

* <code>type</code> - A 32-bit signed integer.


**Returns:**

* A Boolean object.

### ArrayLengthMatches
    public boolean ArrayLengthMatches(int length)
Returns whether an array's length is allowed under this filter.

**Parameters:**

* <code>length</code> - The length of a CBOR array.


**Returns:**

* True if this filter allows CBOR arrays and an array's length is
 allowed under this filter; otherwise, false.

### ArrayLengthMatches
    public boolean ArrayLengthMatches(long length)
Returns whether an array's length is allowed under a filter.

**Parameters:**

* <code>length</code> - The length of a CBOR array.


**Returns:**

* True if this filter allows CBOR arrays and an array's length is
 allowed under a filter; otherwise, false.

### ArrayLengthMatches
    public boolean ArrayLengthMatches(BigInteger bigLength)
Returns whether an array's length is allowed under a filter.

**Parameters:**

* <code>bigLength</code> - A BigInteger object.


**Returns:**

* True if this filter allows CBOR arrays and an array's length is
 allowed under a filter; otherwise, false.


**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>bigLength</code> is null.

### TagAllowed
    public boolean TagAllowed(int tag)
Gets a value indicating whether CBOR objects can have the given tag number.

**Parameters:**

* <code>tag</code> - A tag number. Returns false if this is less than 0.


**Returns:**

* True if CBOR objects can have the given tag number; otherwise,
 false.

### TagAllowed
    public boolean TagAllowed(long tag)
Gets a value indicating whether CBOR objects can have the given tag number.

**Parameters:**

* <code>tag</code> - A tag number. Returns false if this is less than 0.


**Returns:**

* True if CBOR objects can have the given tag number; otherwise,
 false.

### TagAllowed
    public boolean TagAllowed(BigInteger bigTag)
Gets a value indicating whether CBOR objects can have the given tag number.

**Parameters:**

* <code>bigTag</code> - A tag number. Returns false if this is less than 0.


**Returns:**

* True if CBOR objects can have the given tag number; otherwise,
 false.


**Throws:**

* <code>java.lang.NullPointerException</code> - The parameter <code>bigTag</code> is null.

### ArrayIndexAllowed
    public boolean ArrayIndexAllowed(int index)
Determines whether this type filter allows CBOR arrays and the given array
 index is allowed under this type filter.

**Parameters:**

* <code>index</code> - An array index, starting from 0.


**Returns:**

* True if this type filter allows CBOR arrays and the given array
 index is allowed under this type filter; otherwise, false.

### GetSubFilter
    public CBORTypeFilter GetSubFilter(int index)
Not documented yet.

**Parameters:**

* <code>index</code> - A 32-bit signed integer.


**Returns:**

* A CBORTypeFilter object.

### GetSubFilter
    public CBORTypeFilter GetSubFilter(long index)
Not documented yet.

**Parameters:**

* <code>index</code> - A 64-bit signed integer.


**Returns:**

* A CBORTypeFilter object.

### NonFPSimpleValueAllowed
    public boolean NonFPSimpleValueAllowed()
Returns whether this filter allows simple values that are not floating-point
 numbers.

**Returns:**

* True if this filter allows simple values that are not floating-point
 numbers; otherwise, false.

