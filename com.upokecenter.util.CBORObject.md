# com.upokecenter.util.CBORObject

    public final class CBORObject extends java.lang.Object

Represents an Object in Concise Binary Object Representation (CBOR) and contains methods for reading and writing CBOR data.  CBOR is defined in RFC 7049. <p> Thread Safety: CBOR objects that are numbers, "simple values", and text strings are immutable (their values can't be changed), so they are inherently safe for use by multiple threads. CBOR objects that are arrays, maps, and byte strings are mutable, but this class doesn't attempt to synchronize reads and writes to those objects by multiple threads, so those objects are not thread safe without such synchronization. </p>
## Summary

* `static CBORObject False`<br>
  Represents the value false.
* `static CBORObject Null`<br>
  Represents the value null.
* `static CBORObject True`<br>
  Represents the value true.
* `static CBORObject Undefined`<br>
  Represents the value undefined.
* `void Add(CBORObject obj)`<br>
* `void Add(CBORObject key,
   CBORObject value)`<br>
* `java.math.BigInteger AsBigInteger()`<br>
  Converts this Object to an arbitrary-length integer.
* `boolean AsBoolean()`<br>
  Returns false if this Object is False, Null, or Undefined; otherwise, true.
* `byte AsByte()`<br>
  Converts this Object to a byte.
* `double AsDouble()`<br>
  Converts this Object to a 64-bit floating point number.
* `short AsInt16()`<br>
  Converts this Object to a 16-bit signed integer.
* `int AsInt32()`<br>
  Converts this Object to a 32-bit signed integer.
* `long AsInt64()`<br>
  Converts this Object to a 64-bit signed integer.
* `float AsSingle()`<br>
  Converts this Object to a 32-bit floating point number.
* `java.lang.String AsString()`<br>
* `boolean ContainsKey(CBORObject key)`<br>
  Determines whether a value of the given key exists in this Object.
* `boolean equals(java.lang.Object obj)`<br>
* `static CBORObject FromBytes(byte[] data)`<br>
  Generates a CBOR Object from an array of CBOR-encoded bytes.
* `static CBORObject FromJSONString(java.lang.String str)`<br>
  Generates a CBOR Object from a String in JavaScript Object Notation (JSON) format.
* `static CBORObject FromObject(java.math.BigInteger bigintValue)`<br>
  Generates a CBOR Object from an arbitrary-precision integer.
* `static CBORObject FromObject(boolean value)`<br>
  Returns the CBOR true value or false value, depending on "value".
* `static CBORObject FromObject(byte value)`<br>
  Generates a CBOR Object from a byte.
* `static CBORObject FromObject(byte[] value)`<br>
  Generates a CBOR Object from a byte array.
* `static CBORObject FromObject(CBORObject value)`<br>
  Generates a CBOR Object from a CBOR Object.
* `static CBORObject FromObject(CBORObject[] array)`<br>
  Generates a CBOR Object from an array of CBOR objects.
* `static CBORObject FromObject(char value)`<br>
  Generates a CBOR String Object from a Unicode character.
* `static CBORObject FromObject(double value)`<br>
  Generates a CBOR Object from a 64-bit floating-point number.
* `static CBORObject FromObject(float value)`<br>
  Generates a CBOR Object from a 32-bit floating-point number.
* `static CBORObject FromObject(int value)`<br>
  Generates a CBOR Object from a 32-bit signed integer.
* `static <T> CBORObject FromObject(java.util.List<T> value)`<br>
  Generates a CBOR Object from an list of objects.
* `static CBORObject FromObject(long value)`<br>
  Generates a CBOR Object from a 64-bit signed integer.
* `static <TKey,TValue> CBORObject FromObject(java.util.Map<TKey,TValue> dic)`<br>
  Generates a CBOR Object from a map of objects.
* `static CBORObject FromObject(java.lang.Object obj)`<br>
  Generates a CBORObject from an arbitrary Object.
* `static CBORObject FromObject(short value)`<br>
  Generates a CBOR Object from a 16-bit signed integer.
* `static CBORObject FromObject(java.lang.String stringValue)`<br>
  Generates a CBOR Object from a String.
* `static CBORObject FromObjectAndTag(java.lang.Object o,
                java.math.BigInteger bigintTag)`<br>
  Generates a CBOR Object from an arbitrary Object and gives the resulting Object a tag.
* `static CBORObject FromObjectAndTag(java.lang.Object o,
                int intTag)`<br>
  Generates a CBOR Object from an arbitrary Object and gives the resulting Object a tag.
* `CBORObject get(CBORObject key)`<br>
  Gets the value of a CBOR Object in this map.
* `CBORObject get(int index)`<br>
  Gets the value of a CBOR Object by integer index in this array.
* `CBORObject get(java.lang.String key)`<br>
  Gets or sets the value of a CBOR Object in this map, using a String as the key.
* `java.math.BigInteger getInnermostTag()`<br>
  Gets the last defined tag for this CBOR data item, or 0 if the item is untagged.
* `java.util.Collection<CBORObject> getKeys()`<br>
  Gets a collection of the keys of this CBOR Object.
* `int getSimpleValue()`<br>
  Returns the simple value ID of this Object, or -1 if this Object is not a simple value (including if the value is a floating-point number).
* `java.math.BigInteger[] GetTags()`<br>
* `CBORType getType()`<br>
  Gets the general data type of this CBOR Object.
* `int hashCode()`<br>
* `boolean isFalse()`<br>
  Gets whether this value is a CBOR false value.
* `boolean isNull()`<br>
  Gets whether this value is a CBOR null value.
* `boolean isTagged()`<br>
  Gets whether this data item has at least one tag.
* `boolean isTrue()`<br>
  Gets whether this value is a CBOR true value.
* `boolean isUndefined()`<br>
  Gets whether this value is a CBOR undefined value.
* `static CBORObject NewArray()`<br>
  Creates a new empty CBOR array.
* `static CBORObject NewMap()`<br>
  Creates a new empty CBOR map.
* `static CBORObject Read(java.io.InputStream stream)`<br>
  Reads an Object in CBOR format from a data stream.
* `boolean Remove(CBORObject obj)`<br>
  If this Object is an array, removes the first instance of the specified item from the array.
* `void set(CBORObject key,
   CBORObject value)`<br>
* `void set(int index,
   CBORObject value)`<br>
* `void set(java.lang.String key,
   CBORObject value)`<br>
* `int size()`<br>
  Gets the number of keys in this map, or the number of items in this array, or 0 if this item is neither an array nor a map.
* `byte[] ToBytes()`<br>
  Gets the binary representation of this data item.
* `java.lang.String ToJSONString()`<br>
  Converts this Object to a JSON String.
* `java.lang.String toString()`<br>
  Returns this CBOR Object in String form.
* `static void Write(java.math.BigInteger bigint,
     java.io.OutputStream s)`<br>
  Writes a big integer in CBOR format to a data stream.
* `static void Write(boolean value,
     java.io.OutputStream s)`<br>
  Writes a Boolean value in CBOR format to a data stream.
* `static void Write(byte value,
     java.io.OutputStream s)`<br>
  Writes a byte in CBOR format to a data stream.
* `static void Write(char value,
     java.io.OutputStream s)`<br>
  Writes a Unicode character as a String in CBOR format to a data stream.
* `static void Write(double value,
     java.io.OutputStream s)`<br>
  Writes a 64-bit floating-point number in CBOR format to a data stream.
* `static void Write(float value,
     java.io.OutputStream s)`<br>
  Writes a 32-bit floating-point number in CBOR format to a data stream.
* `static void Write(int value,
     java.io.OutputStream s)`<br>
  Writes a 32-bit signed integer in CBOR format to a data stream.
* `static void Write(long value,
     java.io.OutputStream s)`<br>
  Writes a 64-bit unsigned integer in CBOR format to a data stream.
* `static void Write(java.lang.Object o,
     java.io.OutputStream s)`<br>
  Writes an arbitrary Object to a CBOR data stream.
* `static void Write(short value,
     java.io.OutputStream s)`<br>
  Writes a 16-bit signed integer in CBOR format to a data stream.
* `static void Write(java.lang.String str,
     java.io.OutputStream s)`<br>
  Writes a String in CBOR format to a data stream.
* `void WriteTo(java.io.OutputStream s)`<br>
  Writes this CBOR Object to a data stream.

## Methods

* `void Add(CBORObject obj)`<br>
* `void Add(CBORObject key,
   CBORObject value)`<br>
* `java.math.BigInteger AsBigInteger()`<br>
  Converts this Object to an arbitrary-length integer.
* `boolean AsBoolean()`<br>
  Returns false if this Object is False, Null, or Undefined; otherwise, true.
* `byte AsByte()`<br>
  Converts this Object to a byte.
* `double AsDouble()`<br>
  Converts this Object to a 64-bit floating point number.
* `short AsInt16()`<br>
  Converts this Object to a 16-bit signed integer.
* `int AsInt32()`<br>
  Converts this Object to a 32-bit signed integer.
* `long AsInt64()`<br>
  Converts this Object to a 64-bit signed integer.
* `float AsSingle()`<br>
  Converts this Object to a 32-bit floating point number.
* `java.lang.String AsString()`<br>
* `boolean ContainsKey(CBORObject key)`<br>
  Determines whether a value of the given key exists in this Object.
* `boolean equals(java.lang.Object obj)`<br>
* `static CBORObject FromBytes(byte[] data)`<br>
  Generates a CBOR Object from an array of CBOR-encoded bytes.
* `static CBORObject FromJSONString(java.lang.String str)`<br>
  Generates a CBOR Object from a String in JavaScript Object Notation (JSON) format.
* `static CBORObject FromObject(java.math.BigInteger bigintValue)`<br>
  Generates a CBOR Object from an arbitrary-precision integer.
* `static CBORObject FromObject(boolean value)`<br>
  Returns the CBOR true value or false value, depending on "value".
* `static CBORObject FromObject(byte value)`<br>
  Generates a CBOR Object from a byte.
* `static CBORObject FromObject(byte[] value)`<br>
  Generates a CBOR Object from a byte array.
* `static CBORObject FromObject(CBORObject value)`<br>
  Generates a CBOR Object from a CBOR Object.
* `static CBORObject FromObject(CBORObject[] array)`<br>
  Generates a CBOR Object from an array of CBOR objects.
* `static CBORObject FromObject(char value)`<br>
  Generates a CBOR String Object from a Unicode character.
* `static CBORObject FromObject(double value)`<br>
  Generates a CBOR Object from a 64-bit floating-point number.
* `static CBORObject FromObject(float value)`<br>
  Generates a CBOR Object from a 32-bit floating-point number.
* `static CBORObject FromObject(int value)`<br>
  Generates a CBOR Object from a 32-bit signed integer.
* `static <T> CBORObject FromObject(java.util.List<T> value)`<br>
  Generates a CBOR Object from an list of objects.
* `static CBORObject FromObject(long value)`<br>
  Generates a CBOR Object from a 64-bit signed integer.
* `static <TKey,TValue> CBORObject FromObject(java.util.Map<TKey,TValue> dic)`<br>
  Generates a CBOR Object from a map of objects.
* `static CBORObject FromObject(java.lang.Object obj)`<br>
  Generates a CBORObject from an arbitrary Object.
* `static CBORObject FromObject(short value)`<br>
  Generates a CBOR Object from a 16-bit signed integer.
* `static CBORObject FromObject(java.lang.String stringValue)`<br>
  Generates a CBOR Object from a String.
* `static CBORObject FromObjectAndTag(java.lang.Object o,
                java.math.BigInteger bigintTag)`<br>
  Generates a CBOR Object from an arbitrary Object and gives the resulting Object a tag.
* `static CBORObject FromObjectAndTag(java.lang.Object o,
                int intTag)`<br>
  Generates a CBOR Object from an arbitrary Object and gives the resulting Object a tag.
* `CBORObject get(CBORObject key)`<br>
  Gets the value of a CBOR Object in this map.
* `CBORObject get(int index)`<br>
  Gets the value of a CBOR Object by integer index in this array.
* `CBORObject get(java.lang.String key)`<br>
  Gets or sets the value of a CBOR Object in this map, using a String as the key.
* `java.math.BigInteger getInnermostTag()`<br>
  Gets the last defined tag for this CBOR data item, or 0 if the item is untagged.
* `java.util.Collection<CBORObject> getKeys()`<br>
  Gets a collection of the keys of this CBOR Object.
* `int getSimpleValue()`<br>
  Returns the simple value ID of this Object, or -1 if this Object is not a simple value (including if the value is a floating-point number).
* `java.math.BigInteger[] GetTags()`<br>
* `CBORType getType()`<br>
  Gets the general data type of this CBOR Object.
* `int hashCode()`<br>
* `boolean isFalse()`<br>
  Gets whether this value is a CBOR false value.
* `boolean isNull()`<br>
  Gets whether this value is a CBOR null value.
* `boolean isTagged()`<br>
  Gets whether this data item has at least one tag.
* `boolean isTrue()`<br>
  Gets whether this value is a CBOR true value.
* `boolean isUndefined()`<br>
  Gets whether this value is a CBOR undefined value.
* `static CBORObject NewArray()`<br>
  Creates a new empty CBOR array.
* `static CBORObject NewMap()`<br>
  Creates a new empty CBOR map.
* `static CBORObject Read(java.io.InputStream stream)`<br>
  Reads an Object in CBOR format from a data stream.
* `boolean Remove(CBORObject obj)`<br>
  If this Object is an array, removes the first instance of the specified item from the array.
* `void set(CBORObject key,
   CBORObject value)`<br>
* `void set(int index,
   CBORObject value)`<br>
* `void set(java.lang.String key,
   CBORObject value)`<br>
* `int size()`<br>
  Gets the number of keys in this map, or the number of items in this array, or 0 if this item is neither an array nor a map.
* `byte[] ToBytes()`<br>
  Gets the binary representation of this data item.
* `java.lang.String ToJSONString()`<br>
  Converts this Object to a JSON String.
* `java.lang.String toString()`<br>
  Returns this CBOR Object in String form.
* `static void Write(java.math.BigInteger bigint,
     java.io.OutputStream s)`<br>
  Writes a big integer in CBOR format to a data stream.
* `static void Write(boolean value,
     java.io.OutputStream s)`<br>
  Writes a Boolean value in CBOR format to a data stream.
* `static void Write(byte value,
     java.io.OutputStream s)`<br>
  Writes a byte in CBOR format to a data stream.
* `static void Write(char value,
     java.io.OutputStream s)`<br>
  Writes a Unicode character as a String in CBOR format to a data stream.
* `static void Write(double value,
     java.io.OutputStream s)`<br>
  Writes a 64-bit floating-point number in CBOR format to a data stream.
* `static void Write(float value,
     java.io.OutputStream s)`<br>
  Writes a 32-bit floating-point number in CBOR format to a data stream.
* `static void Write(int value,
     java.io.OutputStream s)`<br>
  Writes a 32-bit signed integer in CBOR format to a data stream.
* `static void Write(long value,
     java.io.OutputStream s)`<br>
  Writes a 64-bit unsigned integer in CBOR format to a data stream.
* `static void Write(java.lang.Object o,
     java.io.OutputStream s)`<br>
  Writes an arbitrary Object to a CBOR data stream.
* `static void Write(short value,
     java.io.OutputStream s)`<br>
  Writes a 16-bit signed integer in CBOR format to a data stream.
* `static void Write(java.lang.String str,
     java.io.OutputStream s)`<br>
  Writes a String in CBOR format to a data stream.
* `void WriteTo(java.io.OutputStream s)`<br>
  Writes this CBOR Object to a data stream.

## Field Details

### False
    public static final CBORObject False
Represents the value false.
### True
    public static final CBORObject True
Represents the value true.
### Null
    public static final CBORObject Null
Represents the value null.
### Undefined
    public static final CBORObject Undefined
Represents the value undefined.
## Method Details

### getType
    public CBORType getType()
Gets the general data type of this CBOR Object.
### isTrue
    public boolean isTrue()
Gets whether this value is a CBOR true value.
### isFalse
    public boolean isFalse()
Gets whether this value is a CBOR false value.
### isNull
    public boolean isNull()
Gets whether this value is a CBOR null value.
### isUndefined
    public boolean isUndefined()
Gets whether this value is a CBOR undefined value.
### equals
    public boolean equals(java.lang.Object obj)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

### hashCode
    public int hashCode()

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>

### FromBytes
    public static CBORObject FromBytes(byte[] data)
Generates a CBOR Object from an array of CBOR-encoded bytes.

**Parameters:**

* <code>data</code> - 


**Returns:**

* A CBOR Object corresponding to the data.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - data is null or empty.

* <code>CBORException</code> - There was an error in reading or parsing the data.

### size
    public int size()
Gets the number of keys in this map, or the number of items in this array, or 0 if this item is neither an array nor a map.
### isTagged
    public boolean isTagged()
Gets whether this data item has at least one tag.
### GetTags
    public java.math.BigInteger[] GetTags()
### getInnermostTag
    public java.math.BigInteger getInnermostTag()
Gets the last defined tag for this CBOR data item, or 0 if the item is untagged.
### get
    public CBORObject get(int index)
Gets the value of a CBOR Object by integer index in this array.

**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object is not an array.

### set
    public void set(int index,
       CBORObject value)
### getKeys
    public java.util.Collection<CBORObject> getKeys()
Gets a collection of the keys of this CBOR Object.

**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object is not a map.

### get
    public CBORObject get(CBORObject key)
Gets the value of a CBOR Object in this map.

**Throws:**

* <code>java.lang.NullPointerException</code> - The key is null (as opposed to CBORObject.Null

### set
    public void set(CBORObject key,
       CBORObject value)
### get
    public CBORObject get(java.lang.String key)
Gets or sets the value of a CBOR Object in this map, using a String as the key.

**Throws:**

* <code>java.lang.NullPointerException</code> - The key is null.

### set
    public void set(java.lang.String key,
       CBORObject value)
### getSimpleValue
    public int getSimpleValue()
Returns the simple value ID of this Object, or -1 if this Object is not a simple value (including if the value is a floating-point number).
### Add
    public void Add(CBORObject key,
       CBORObject value)
### ContainsKey
    public boolean ContainsKey(CBORObject key)
Determines whether a value of the given key exists in this Object.

**Parameters:**

* <code>key</code> - An Object that serves as the key.


**Returns:**

* True if the given key is found, or false if the given key is not found or this Object is not a map.

### Add
    public void Add(CBORObject obj)
### Remove
    public boolean Remove(CBORObject obj)
If this Object is an array, removes the first instance of the specified item from the array.  If this Object is a map, removes the item with the given key from the map.

**Parameters:**

* <code>obj</code> - The item or key to remove


**Returns:**

* True if the item was removed; otherwise, false.


**Throws:**

* <code>java.lang.IllegalStateException</code> - The Object is not an array or map.

### AsDouble
    public double AsDouble()
Converts this Object to a 64-bit floating point number.

**Returns:**

* The closest 64-bit floating point number to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

### AsSingle
    public float AsSingle()
Converts this Object to a 32-bit floating point number.

**Returns:**

* The closest 32-bit floating point number to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

### AsBigInteger
    public java.math.BigInteger AsBigInteger()
Converts this Object to an arbitrary-length integer.  Floating point values are truncated to an integer.

**Returns:**

* The closest big integer to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

### AsBoolean
    public boolean AsBoolean()
Returns false if this Object is False, Null, or Undefined; otherwise, true.
### AsInt16
    public short AsInt16()
Converts this Object to a 16-bit signed integer.  Floating point values are truncated to an integer.

**Returns:**

* The closest 16-bit signed integer to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

* <code>java.lang.ArithmeticException</code> - This Object's value exceeds the range of a 16-bit signed integer.

### AsByte
    public byte AsByte()
Converts this Object to a byte. Floating point values are truncated to an integer.

**Returns:**

* The closest byte-sized integer to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

* <code>java.lang.ArithmeticException</code> - This Object's value exceeds the range of a byte (is less than 0 or would be greater than 255 when truncated to an integer).

### AsInt64
    public long AsInt64()
Converts this Object to a 64-bit signed integer.  Floating point values are truncated to an integer.

**Returns:**

* The closest  64-bit signed integer to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

* <code>java.lang.ArithmeticException</code> - This Object's value exceeds the range of a 64-bit signed integer.

### AsInt32
    public int AsInt32()
Converts this Object to a 32-bit signed integer.  Floating point values are truncated to an integer.

**Returns:**

* The closest big integer to this Object.


**Throws:**

* <code>java.lang.IllegalStateException</code> - This Object's type is not a number type.

* <code>java.lang.ArithmeticException</code> - This Object's value exceeds the range of a 32-bit signed integer.

### AsString
    public java.lang.String AsString()
### Read
    public static CBORObject Read(java.io.InputStream stream)
Reads an Object in CBOR format from a data stream.

**Parameters:**

* <code>stream</code> - A readable data stream.


**Returns:**

* a CBOR Object that was read.


**Throws:**

* <code>java.lang.NullPointerException</code> - "stream" is null.

* <code>CBORException</code> - There was an error in reading or parsing the data.

### Write
    public static void Write(java.lang.String str,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a String in CBOR format to a data stream.

**Parameters:**

* <code>str</code> - 

* <code>s</code> - 


**Throws:**

* <code>java.io.IOException</code>

### Write
    public static void Write(java.math.BigInteger bigint,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a big integer in CBOR format to a data stream.

**Parameters:**

* <code>bi</code> - Big integer to write.

* <code>s</code> - Stream to write to.


**Throws:**

* <code>java.io.IOException</code>

### WriteTo
    public void WriteTo(java.io.OutputStream s)
             throws java.io.IOException
Writes this CBOR Object to a data stream.

**Parameters:**

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(long value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a 64-bit unsigned integer in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(int value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a 32-bit signed integer in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(short value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a 16-bit signed integer in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(char value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a Unicode character as a String in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(boolean value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a Boolean value in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(byte value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a byte in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(float value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a 32-bit floating-point number in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### Write
    public static void Write(double value,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes a 64-bit floating-point number in CBOR format to a data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.lang.NullPointerException</code> - s is null.

* <code>System.IOException</code> - An I/O error occurred.

* <code>java.io.IOException</code>

### ToBytes
    public byte[] ToBytes()
Gets the binary representation of this data item.

**Returns:**

* A byte array in CBOR format.

### Write
    public static void Write(java.lang.Object o,
         java.io.OutputStream s)
                  throws java.io.IOException
Writes an arbitrary Object to a CBOR data stream.

**Parameters:**

* <code>value</code> - The value to write

* <code>s</code> - A writable data stream.


**Throws:**

* <code>java.io.IOException</code>

### FromJSONString
    public static CBORObject FromJSONString(java.lang.String str)
Generates a CBOR Object from a String in JavaScript Object Notation (JSON) format.  This function only accepts maps and arrays.

**Parameters:**

* <code>str</code> - 

### ToJSONString
    public java.lang.String ToJSONString()
Converts this Object to a JSON String.  This function works not only with arrays and maps (the only proper JSON objects under RFC 4627), but also integers, strings, byte arrays, and other JSON data types.
### NewArray
    public static CBORObject NewArray()
Creates a new empty CBOR array.

**Returns:**

* A new CBOR array.

### NewMap
    public static CBORObject NewMap()
Creates a new empty CBOR map.

**Returns:**

* A new CBOR map.

### FromObject
    public static CBORObject FromObject(long value)
Generates a CBOR Object from a 64-bit signed integer.
### FromObject
    public static CBORObject FromObject(CBORObject value)
Generates a CBOR Object from a CBOR Object.

**Parameters:**

* <code>A</code> - CBOR Object.


**Returns:**

* Same as "value", or CBORObject.Null if "value" is null.

### FromObject
    public static CBORObject FromObject(java.math.BigInteger bigintValue)
Generates a CBOR Object from an arbitrary-precision integer.

**Parameters:**

* <code>bigintValue</code> - An arbitrary-precision value.


**Returns:**

* A CBOR number Object.

### FromObject
    public static CBORObject FromObject(java.lang.String stringValue)
Generates a CBOR Object from a String.

**Parameters:**

* <code>stringValue</code> - A String value.  Can be null.


**Returns:**

* A CBOR Object representing the String, or CBORObject.Null if stringValue is null.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - The String contains an unpaired surrogate code point.

### FromObject
    public static CBORObject FromObject(int value)
Generates a CBOR Object from a 32-bit signed integer.
### FromObject
    public static CBORObject FromObject(short value)
Generates a CBOR Object from a 16-bit signed integer.
### FromObject
    public static CBORObject FromObject(char value)
Generates a CBOR String Object from a Unicode character.
### FromObject
    public static CBORObject FromObject(boolean value)
Returns the CBOR true value or false value, depending on "value".
### FromObject
    public static CBORObject FromObject(byte value)
Generates a CBOR Object from a byte.
### FromObject
    public static CBORObject FromObject(float value)
Generates a CBOR Object from a 32-bit floating-point number.
### FromObject
    public static CBORObject FromObject(double value)
Generates a CBOR Object from a 64-bit floating-point number.
### FromObject
    public static CBORObject FromObject(byte[] value)
Generates a CBOR Object from a byte array.  The byte array is not copied.

**Parameters:**

* <code>stringValue</code> - A byte array.  Can be null.


**Returns:**

* A CBOR Object that uses the byte array, or CBORObject.Null if stringValue is null.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - The String contains an unpaired surrogate code point.

### FromObject
    public static CBORObject FromObject(CBORObject[] array)
Generates a CBOR Object from an array of CBOR objects.

**Parameters:**

* <code>array</code> - An array of CBOR objects.


**Returns:**

* A CBOR Object where each element of the given array is copied to a new array, or CBORObject.Null if "array" is null.

### FromObject
    public static <T> CBORObject FromObject(java.util.List<T> value)
Generates a CBOR Object from an list of objects.

**Parameters:**

* <code>value</code> - An array of CBOR objects.


**Returns:**

* A CBOR Object where each element of the given array is converted to a CBOR Object and copied to a new array, or CBORObject.Null if "value" is null.

### FromObject
    public static <TKey,TValue> CBORObject FromObject(java.util.Map<TKey,TValue> dic)
Generates a CBOR Object from a map of objects.

**Parameters:**

* <code>dic</code> - A map of CBOR objects.


**Returns:**

* A CBOR Object where each key and value of the given map is converted to a CBOR Object and copied to a new map, or CBORObject.Null if "dic" is null.

### FromObject
    public static CBORObject FromObject(java.lang.Object obj)
Generates a CBORObject from an arbitrary Object.

**Parameters:**

* <code>obj</code> - 


**Returns:**

* A CBOR Object corresponding to the given Object. Returns CBORObject.Null if the Object is null.


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - The Object's type is not supported.

### FromObjectAndTag
    public static CBORObject FromObjectAndTag(java.lang.Object o,
                          java.math.BigInteger bigintTag)
Generates a CBOR Object from an arbitrary Object and gives the resulting Object a tag.

**Parameters:**

* <code>o</code> - An arbitrary Object.

* <code>bigintTag</code> - A big integer that specifies a tag number.


**Returns:**

* a CBOR Object where the Object "o" is converted to a CBOR Object and given the tag "bigintTag".


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - "bigintTag" is less than 0 or greater than 2^64-1, or "o"'s type is unsupported.

### FromObjectAndTag
    public static CBORObject FromObjectAndTag(java.lang.Object o,
                          int intTag)
Generates a CBOR Object from an arbitrary Object and gives the resulting Object a tag.

**Parameters:**

* <code>o</code> - An arbitrary Object.

* <code>bigintTag</code> - A 32-bit integer that specifies a tag number.


**Returns:**

* a CBOR Object where the Object "o" is converted to a CBOR Object and given the tag "bigintTag".


**Throws:**

* <code>java.lang.IllegalArgumentException</code> - "intTag" is less than 0 or "o"'s type is unsupported.

### toString
    public java.lang.String toString()
Returns this CBOR Object in String form. The format is intended to be human-readable, not machine- parsable, and the format may change at any time.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>java.lang.Object</code>


**Returns:**

* A text representation of this Object.


_Generated on 2013-11-01T08:24:41.855Z_