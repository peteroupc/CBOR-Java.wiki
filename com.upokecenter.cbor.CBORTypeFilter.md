# com.upokecenter.cbor.CBORTypeFilter

    public class CBORTypeFilter extends Object

Specifies what kinds of CBOR objects a tag can be.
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
  Not documented yet.
* `boolean ArrayLengthMatches(BigInteger bigLength)`<br>
  Not documented yet.
* `boolean ArrayLengthMatches(int length)`<br>
  Not documented yet.
* `boolean ArrayLengthMatches(long length)`<br>
  Not documented yet.
* `CBORTypeFilter GetSubFilter(int index)`<br>
  Not documented yet.
* `CBORTypeFilter GetSubFilter(long index)`<br>
  Not documented yet.
* `boolean MajorTypeMatches(int type)`<br>
  Not documented yet.
* `boolean NonFPSimpleValueAllowed()`<br>
  Not documented yet.
* `boolean TagAllowed(BigInteger bigTag)`<br>
  Not documented yet.
* `boolean TagAllowed(int tag)`<br>
  Not documented yet.
* `boolean TagAllowed(long tag)`<br>
  Not documented yet.
* `CBORTypeFilter WithArray(int arrayLength,
         CBORTypeFilter... elements)`<br>
  Deprecated. 
Use WithArrayExactLength instead.
 Use WithArrayExactLength instead.
* `CBORTypeFilter WithArrayAnyLength()`<br>
  Not documented yet.
* `CBORTypeFilter WithArrayExactLength(int arrayLength,
                    CBORTypeFilter... elements)`<br>
  Not documented yet.
* `CBORTypeFilter WithArrayMinLength(int arrayLength,
                  CBORTypeFilter... elements)`<br>
  Not documented yet.
* `CBORTypeFilter WithByteString()`<br>
  Copies this filter and includes byte strings in the new filter.
* `CBORTypeFilter WithFloatingPoint()`<br>
  Not documented yet.
* `CBORTypeFilter WithMap()`<br>
  Copies this filter and includes maps in the new filter.
* `CBORTypeFilter WithNegativeInteger()`<br>
  Not documented yet.
* `CBORTypeFilter WithTags(BigInteger... tags)`<br>
  Not documented yet.
* `CBORTypeFilter WithTags(int... tags)`<br>
  Not documented yet.
* `CBORTypeFilter WithTextString()`<br>
  Copies this filter and includes text strings in the new filter.
* `CBORTypeFilter WithUnsignedInteger()`<br>
  Not documented yet.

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
Not documented yet.

**Returns:**

* A CBORTypeFilter object.

### WithNegativeInteger
    public CBORTypeFilter WithNegativeInteger()
Not documented yet.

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

### WithArray
    @Deprecated
public CBORTypeFilter WithArray(int arrayLength,
                                  CBORTypeFilter... elements)
<span class="strong">Deprecated.</span>&nbsp;<i>Use WithArrayExactLength instead.</i>

**Parameters:**

* <code>arrayLength</code> - A 32-bit signed integer.

* <code>elements</code> - An array of CBORTypeFilter.


**Returns:**

* A CBORTypeFilter object.

### WithArrayExactLength
    public CBORTypeFilter WithArrayExactLength(int arrayLength,
                                  CBORTypeFilter... elements)
Not documented yet.

**Parameters:**

* <code>arrayLength</code> - A 32-bit signed integer.

* <code>elements</code> - An array of CBORTypeFilter.


**Returns:**

* A CBORTypeFilter object.

### WithArrayMinLength
    public CBORTypeFilter WithArrayMinLength(int arrayLength,
                                CBORTypeFilter... elements)
Not documented yet.

**Parameters:**

* <code>arrayLength</code> - A 32-bit signed integer.

* <code>elements</code> - An array of CBORTypeFilter.


**Returns:**

* A CBORTypeFilter object.

### WithArrayAnyLength
    public CBORTypeFilter WithArrayAnyLength()
Not documented yet.

**Returns:**

* A CBORTypeFilter object.

### WithFloatingPoint
    public CBORTypeFilter WithFloatingPoint()
Not documented yet.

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
Not documented yet.

**Parameters:**

* <code>length</code> - A 32-bit signed integer.


**Returns:**

* A Boolean object.

### ArrayLengthMatches
    public boolean ArrayLengthMatches(long length)
Not documented yet.

**Parameters:**

* <code>length</code> - A 64-bit signed integer.


**Returns:**

* A Boolean object.

### ArrayLengthMatches
    public boolean ArrayLengthMatches(BigInteger bigLength)
Not documented yet.

**Parameters:**

* <code>bigLength</code> - A BigInteger object.


**Returns:**

* A Boolean object.

### TagAllowed
    public boolean TagAllowed(int tag)
Not documented yet.

**Parameters:**

* <code>tag</code> - A 32-bit signed integer.


**Returns:**

* A Boolean object.

### TagAllowed
    public boolean TagAllowed(long tag)
Not documented yet.

**Parameters:**

* <code>tag</code> - A 64-bit signed integer.


**Returns:**

* A Boolean object.

### TagAllowed
    public boolean TagAllowed(BigInteger bigTag)
Not documented yet.

**Parameters:**

* <code>bigTag</code> - A BigInteger object.


**Returns:**

* A Boolean object.

### ArrayIndexAllowed
    public boolean ArrayIndexAllowed(int index)
Not documented yet.

**Parameters:**

* <code>index</code> - A 32-bit signed integer.


**Returns:**

* A Boolean object.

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
Not documented yet.

**Returns:**

* A Boolean object.

