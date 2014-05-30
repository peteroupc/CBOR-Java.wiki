# com.upokecenter.cbor.CBORDataUtilities

    public final class CBORDataUtilities extends Object

Contains methods useful for reading and writing data, with a focus
 on CBOR.
## Methods

* `static CBORObject ParseJSONNumber(String str)`<br>
  Parses a number whose format follows the JSON specification.
* `static CBORObject ParseJSONNumber(String str,
               boolean integersOnly,
               boolean positiveOnly)`<br>
  Parses a number whose format follows the JSON specification (RFC
 7159).
* `static CBORObject ParseJSONNumber(String str,
               boolean integersOnly,
               boolean positiveOnly,
               boolean failOnExponentOverflow)`<br>
  Deprecated. 
Use the three-argument version instead; the 'failOnExponentOverflow' parameter now has no effect.
 Use the three-argument version instead; the 'failOnExponentOverflow' parameter now has no effect.

## Method Details

### ParseJSONNumber
    public static CBORObject ParseJSONNumber(String str)
Parses a number whose format follows the JSON specification. See
 #ParseJSONNumber(string, integersOnly, parseOnly) for more information.

**Parameters:**

* <code>str</code> - A string to parse.


**Returns:**

* A CBOR object that represents the parsed number. Returns
 null if the parsing fails.

### ParseJSONNumber
    public static CBORObject ParseJSONNumber(String str,
                         boolean integersOnly,
                         boolean positiveOnly)
Parses a number whose format follows the JSON specification (RFC
 7159). Roughly speaking, a valid number consists of an optional minus
 sign, one or more digits (starting with 1 to 9 unless the only digit
 is 0), an optional decimal point with one or more digits, and an optional
 letter E or e with one or more digits (the exponent).

**Parameters:**

* <code>str</code> - A string to parse.

* <code>integersOnly</code> - If true, no decimal points or exponents are allowed
 in the string.

* <code>positiveOnly</code> - If true, only positive numbers are allowed (the
 leading minus is disallowed).


**Returns:**

* A CBOR object that represents the parsed number. Returns
 null if the parsing fails.

### ParseJSONNumber
    @Deprecated
public static CBORObject ParseJSONNumber(String str,
                                    boolean integersOnly,
                                    boolean positiveOnly,
                                    boolean failOnExponentOverflow)
<span class="strong">Deprecated.</span>&nbsp;<i>Use the three-argument version instead; the 'failOnExponentOverflow' parameter now has no effect.</i>

**Parameters:**

* <code>str</code> - A string to parse.

* <code>integersOnly</code> - If true, no decimal points or exponents are allowed
 in the string.

* <code>positiveOnly</code> - If true, only positive numbers are allowed (the
 leading minus is disallowed).

* <code>failOnExponentOverflow</code> - Has no effect.


**Returns:**

* A CBOR object that represents the parsed number.

