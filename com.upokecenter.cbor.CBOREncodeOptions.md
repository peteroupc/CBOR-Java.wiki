# com.upokecenter.cbor.CBOREncodeOptions

    public final class CBOREncodeOptions extends Object

Specifies options for encoding CBOR objects to bytes.

## Fields

* `static CBOREncodeOptions NoIndefLengthStrings`<br>
 Always encode strings with a definite-length encoding.
* `static CBOREncodeOptions None`<br>
 No special options for encoding.

## Methods

* `CBOREncodeOptions And(CBOREncodeOptions o)`<br>
 Returns an options object whose flags are shared by this and another options
 object.
* `boolean equals(Object other)`<br>
 Not documented yet.
* `int getValue()`<br>
 Gets this options object's value.
* `int hashCode()`<br>
 Not documented yet.
* `CBOREncodeOptions Or(CBOREncodeOptions o)`<br>
 Combines the flags of this options object with another options object.

## Field Details

### None
    public static final CBOREncodeOptions None
No special options for encoding. Value: 0.
### NoIndefLengthStrings
    public static final CBOREncodeOptions NoIndefLengthStrings
Always encode strings with a definite-length encoding. Value: 1.
## Method Details

### getValue
    public final int getValue()
Gets this options object's value.

**Returns:**

* This options object's value.

### equals
    public boolean equals(Object other)
Not documented yet.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

**Parameters:**

* <code>other</code> - An arbitrary object.

**Returns:**

* A Boolean object.

### hashCode
    public int hashCode()
Not documented yet.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A 32-bit signed integer.

### Or
    public CBOREncodeOptions Or(CBOREncodeOptions o)
Combines the flags of this options object with another options object.

**Parameters:**

* <code>o</code> - Another CBOREncodeOptions object.

**Returns:**

* A CBOREncodeOptions object.

### And
    public CBOREncodeOptions And(CBOREncodeOptions o)
Returns an options object whose flags are shared by this and another options
 object.

**Parameters:**

* <code>o</code> - Another CBOREncodeOptions object.

**Returns:**

* A CBOREncodeOptions object.
