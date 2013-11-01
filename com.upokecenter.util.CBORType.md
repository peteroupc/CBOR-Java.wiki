# com.upokecenter.util.CBORType

    public enum CBORType extends java.lang.Enum<CBORType>

Represents a type that a CBOR object can have.
## Enum Constants

* `Array`<br>
  An array of CBOR objects.
* `Boolean`<br>
  The simple values true and false.
* `ByteString`<br>
  An array of bytes.
* `Map`<br>
  A map of CBOR objects.
* `Number`<br>
  A number of any kind, including integers, big integers, floating point numbers, and decimal fractions.
* `SimpleValue`<br>
  A "simple value" other than floating point values, true, and false.
* `TextString`<br>
  A text string.

## Methods

* `static CBORType valueOf(java.lang.String name)`<br>
* `static CBORType[] values()`<br>

## Enum Constant Details

### Number
    public static final CBORType Number
A number of any kind, including integers, big integers, floating point numbers, and decimal fractions.  The floating-point value Not-a-Number is also included in the Number type.
### Boolean
    public static final CBORType Boolean
The simple values true and false.
### SimpleValue
    public static final CBORType SimpleValue
A "simple value" other than floating point values, true, and false.
### ByteString
    public static final CBORType ByteString
An array of bytes.
### TextString
    public static final CBORType TextString
A text string.
### Array
    public static final CBORType Array
An array of CBOR objects.
### Map
    public static final CBORType Map
A map of CBOR objects.
## Method Details

### values
    public static CBORType[] values()
### valueOf
    public static CBORType valueOf(java.lang.String name)

_Generated on 2013-11-01T09:12:09.358Z_