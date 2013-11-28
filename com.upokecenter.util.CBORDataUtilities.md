# com.upokecenter.util.CBORDataUtilities

    public final class CBORDataUtilities extends Object

Contains methods useful for reading and writing data, with a focus
 on CBOR.
## Methods

* `static int CodePointCompare(String strA,
                String strB)`<br>
  Deprecated. 
Use DataUtilities.CodePointCompare instead.
 Use DataUtilities.CodePointCompare instead.
* `static byte[] GetUtf8Bytes(String str,
            boolean replace)`<br>
  Deprecated. 
Use DataUtilities.GetUtf8Bytes instead.
 Use DataUtilities.GetUtf8Bytes instead.
* `static long GetUtf8Length(String s,
             boolean replace)`<br>
  Deprecated. 
Use DataUtilities.GetUtf8Length instead.
 Use DataUtilities.GetUtf8Length instead.
* `static String GetUtf8String(byte[] bytes,
             boolean replace)`<br>
  Deprecated. 
Use DataUtilities.GetUtf8String instead.
 Use DataUtilities.GetUtf8String instead.
* `static String GetUtf8String(byte[] bytes,
             int offset,
             int byteLength,
             boolean replace)`<br>
  Deprecated. 
Use DataUtilities.GetUtf8String instead.
 Use DataUtilities.GetUtf8String instead.
* `static CBORObject ParseJSONNumber(String str)`<br>
  Parses a number whose format follows the JSON specification.
* `static CBORObject ParseJSONNumber(String str,
               boolean integersOnly,
               boolean positiveOnly,
               boolean failOnExponentOverflow)`<br>
  Parses a number whose format follows the JSON specification (RFC
 4627).
* `static int ReadUtf8(InputStream stream,
        int byteLength,
        StringBuilder builder,
        boolean replace)`<br>
  Deprecated. 
Use DataUtilities.ReadUtf8 instead.
 Use DataUtilities.ReadUtf8 instead.
* `static int ReadUtf8FromBytes(byte[] data,
                 int offset,
                 int byteLength,
                 StringBuilder builder,
                 boolean replace)`<br>
  Deprecated. 
Use DataUtilities.ReadUtf8FromBytes instead.
 Use DataUtilities.ReadUtf8FromBytes instead.
* `static int WriteUtf8(String str,
         int offset,
         int length,
         OutputStream stream,
         boolean replace)`<br>
  Deprecated. 
Use DataUtilities.WriteUtf8 instead.
 Use DataUtilities.WriteUtf8 instead.
* `static int WriteUtf8(String str,
         OutputStream stream,
         boolean replace)`<br>
  Deprecated. 
Use DataUtilities.WriteUtf8 instead.
 Use DataUtilities.WriteUtf8 instead.

## Method Details

### GetUtf8String
    @Deprecated
public static String GetUtf8String(byte[] bytes,
                              boolean replace)
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.GetUtf8String instead.</i>

**Parameters:**

* <code>bytes</code> - A byte array containing text encoded in UTF-8.

* <code>replace</code> - If true, replaces invalid encoding with the replacement
 character (U+FFFD). If false, stops processing when invalid UTF-8
 is seen.


**Returns:**

* A string represented by the UTF-8 byte array.


**Throws:**

* <code>NullPointerException</code> - "bytes" is null.

* <code>IllegalArgumentException</code> - The string is not valid UTF-8
 and "replace" is false

### GetUtf8String
    @Deprecated
public static String GetUtf8String(byte[] bytes,
                              int offset,
                              int byteLength,
                              boolean replace)
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.GetUtf8String instead.</i>

**Parameters:**

* <code>bytes</code> - A byte array containing text encoded in UTF-8.

* <code>offset</code> - Offset into the byte array to start reading

* <code>byteLength</code> - Length, in bytes, of the UTF-8 string

* <code>replace</code> - If true, replaces invalid encoding with the replacement
 character (U+FFFD). If false, stops processing when invalid UTF-8
 is seen.


**Returns:**

* A string represented by the UTF-8 byte array.


**Throws:**

* <code>NullPointerException</code> - "bytes" is null.

* <code>IllegalArgumentException</code> - The portion of the byte array
 is not valid UTF-8 and "replace" is false

### GetUtf8Bytes
    @Deprecated
public static byte[] GetUtf8Bytes(String str,
                             boolean replace)
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.GetUtf8Bytes instead.</i>

**Parameters:**

* <code>str</code> - A text string.

* <code>replace</code> - If true, replaces unpaired surrogate code points
 with the replacement character (U+FFFD). If false, stops processing
 when an unpaired surrogate code point is seen.


**Returns:**

* The string encoded in UTF-8.


**Throws:**

* <code>NullPointerException</code> - "str" is null.

* <code>IllegalArgumentException</code> - The string contains an unpaired
 surrogate code point and "replace" is false, or an internal error
 occurred.

### GetUtf8Length
    @Deprecated
public static long GetUtf8Length(String s,
                            boolean replace)
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.GetUtf8Length instead.</i>

**Parameters:**

* <code>s</code> - A Unicode string.

* <code>replace</code> - If true, treats unpaired surrogate code points as
 replacement characters (U+FFFD) instead, meaning each one takes
 3 UTF-8 bytes. If false, stops processing when an unpaired surrogate
 code point is reached.


**Returns:**

* The number of bytes needed to encode the given string in UTF-8,
 or -1 if the string contains an unpaired surrogate code point and "replace"
 is false.


**Throws:**

* <code>NullPointerException</code> - "s" is null.

### CodePointCompare
    @Deprecated
public static int CodePointCompare(String strA,
                              String strB)
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.CodePointCompare instead.</i>

**Parameters:**

* <code>strA</code> - The first string.

* <code>strB</code> - The second string.


**Returns:**

* A value indicating which string is "less" or "greater". 0:
 Both strings are equal or null. Less than 0: a is null and b isn't; or
 the first code point that's different is less in A than in B; or b starts
 with a and is longer than a. Greater than 0: b is null and a isn't; or the
 first code point that's different is greater in A than in B; or a starts
 with b and is longer than b.

### WriteUtf8
    @Deprecated
public static int WriteUtf8(String str,
                       int offset,
                       int length,
                       OutputStream stream,
                       boolean replace)
                     throws IOException
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.WriteUtf8 instead.</i>

**Parameters:**

* <code>str</code> - A string to write.

* <code>offset</code> - The zero-based index where the string portion to write
 begins.

* <code>length</code> - The length of the string portion to write.

* <code>stream</code> - A writable data stream.

* <code>replace</code> - If true, replaces unpaired surrogate code points
 with the replacement character (U+FFFD). If false, stops processing
 when an unpaired surrogate code point is seen.


**Returns:**

* 0 if the entire string portion was written; or -1 if the string
 portion contains an unpaired surrogate code point and "replace"
 is false.


**Throws:**

* <code>NullPointerException</code> - "str" is null or "stream"
 is null.

* <code>IllegalArgumentException</code> - "offset" is less than 0, "length"
 is less than 0, or "offset" plus "length" is greater than the string's
 length.

* <code>IOException</code> - An I/O error occurred.

### WriteUtf8
    @Deprecated
public static int WriteUtf8(String str,
                       OutputStream stream,
                       boolean replace)
                     throws IOException
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.WriteUtf8 instead.</i>

**Parameters:**

* <code>str</code> - A string to write.

* <code>stream</code> - A writable data stream.

* <code>replace</code> - If true, replaces unpaired surrogate code points
 with the replacement character (U+FFFD). If false, stops processing
 when an unpaired surrogate code point is seen.


**Returns:**

* 0 if the entire string was written; or -1 if the string contains
 an unpaired surrogate code point and "replace" is false.


**Throws:**

* <code>NullPointerException</code> - "str" is null or "stream"
 is null.

* <code>IOException</code> - An I/O error occurred.

### ReadUtf8FromBytes
    @Deprecated
public static int ReadUtf8FromBytes(byte[] data,
                               int offset,
                               int byteLength,
                               StringBuilder builder,
                               boolean replace)
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.ReadUtf8FromBytes instead.</i>

**Parameters:**

* <code>data</code> - A byte array containing a UTF-8 string

* <code>offset</code> - Offset into the byte array to start reading

* <code>byteLength</code> - Length, in bytes, of the UTF-8 string

* <code>builder</code> - A string builder object where the resulting string
 will be stored.

* <code>replace</code> - If true, replaces invalid encoding with the replacement
 character (U+FFFD). If false, stops processing when invalid UTF-8
 is seen.


**Returns:**

* 0 if the entire string was read without errors, or -1 if the
 string is not valid UTF-8 and "replace" is false.


**Throws:**

* <code>NullPointerException</code> - "data" is null or "builder"
 is null.

* <code>IllegalArgumentException</code> - "offset" is less than 0, "byteLength"
 is less than 0, or offset plus byteLength is greater than the length
 of "data".

### ReadUtf8
    @Deprecated
public static int ReadUtf8(InputStream stream,
                      int byteLength,
                      StringBuilder builder,
                      boolean replace)
                    throws IOException
<span class="strong">Deprecated.</span>&nbsp;<i>Use DataUtilities.ReadUtf8 instead.</i>

**Parameters:**

* <code>stream</code> - A readable data stream.

* <code>byteLength</code> - The length, in bytes, of the string. If this is less
 than 0, this function will read until the end of the stream.

* <code>builder</code> - A string builder object where the resulting string
 will be stored.

* <code>replace</code> - If true, replaces invalid encoding with the replacement
 character (U+FFFD). If false, stops processing when an unpaired
 surrogate code point is seen.


**Returns:**

* 0 if the entire string was read without errors, -1 if the string
 is not valid UTF-8 and "replace" is false (even if the end of the stream
 is reached), or -2 if the end of the stream was reached before the entire
 string was read.


**Throws:**

* <code>IOException</code> - An I/O error occurred.

* <code>NullPointerException</code> - "stream" is null or "builder"
 is null.

### ParseJSONNumber
    public static CBORObject ParseJSONNumber(String str)
Parses a number whose format follows the JSON specification. See
 #ParseJSONNumber(str, integersOnly, parseOnly) for more information.

**Parameters:**

* <code>str</code> - A string to parse.


**Returns:**

* A CBOR object that represents the parsed number. This function
 will return a CBOR object representing positive or negative infinity
 if the exponent is greater than 2^64-1 (unless the value is 0), and
 will return zero if the exponent is less than -(2^64).

### ParseJSONNumber
    public static CBORObject ParseJSONNumber(String str,
                         boolean integersOnly,
                         boolean positiveOnly,
                         boolean failOnExponentOverflow)
Parses a number whose format follows the JSON specification (RFC
 4627). Roughly speaking, a valid number consists of an optional minus
 sign, one or more digits (starting with 1 to 9 unless the only digit
 is 0), an optional decimal point with one or more digits, and an optional
 letter E or e with one or more digits (the exponent).

**Parameters:**

* <code>str</code> - A string to parse.

* <code>integersOnly</code> - If true, no decimal points or exponents are allowed
 in the string.

* <code>positiveOnly</code> - If true, only positive numbers are allowed (the
 leading minus is disallowed).

* <code>failOnExponentOverflow</code> - If true, this function will return
 null if the exponent is less than -(2^64) or greater than 2^64-1 (unless
 the value is 0). If false, this function will return a CBOR object representing
 positive or negative infinity if the exponent is greater than 2^64-1
 (unless the value is 0), and will return zero if the exponent is less
 than -(2^64).


**Returns:**

* A CBOR object that represents the parsed number.

