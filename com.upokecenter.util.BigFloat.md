# com.upokecenter.util.BigFloat

    public final class BigFloat extends Object implements Comparable<BigFloat>

Represents an arbitrary-precision binary floating-point number.
 Consists of a integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 2^exponent.
## Methods

* `BigFloat(BigInteger mantissa)`<br>
* `BigFloat(BigInteger exponent,
        BigInteger mantissa)`<br>
* `BigFloat(long mantissaLong)`<br>
* `BigFloat(long exponentLong,
        BigInteger mantissa)`<br>
* `BigFloat Add(BigFloat decfrac)`<br>
* `int compareTo(BigFloat decfrac)`<br>
* `boolean equals(BigFloat obj)`<br>
* `boolean equals(Object obj)`<br>
* `static BigFloat FromDecimalFraction(DecimalFraction decfrac)`<br>
* `static BigFloat FromDouble(double dbl)`<br>
* `static BigFloat FromSingle(float flt)`<br>
* `BigInteger getExponent()`<br>
* `BigInteger getMantissa()`<br>
* `int hashCode()`<br>
* `boolean isZero()`<br>
* `BigFloat Multiply(BigFloat decfrac)`<br>
* `int signum()`<br>
* `BigFloat Subtract(BigFloat decfrac)`<br>
* `BigInteger ToBigInteger()`<br>
* `double ToDouble()`<br>
  Converts this value to a 64-bit floating-point number.
* `String ToEngineeringString()`<br>
* `String ToPlainString()`<br>
* `float ToSingle()`<br>
  Converts this value to a 32-bit floating-point number.
* `String toString()`<br>

## Constructors

* `BigFloat(BigInteger mantissa)`<br>
* `BigFloat(BigInteger exponent,
        BigInteger mantissa)`<br>
* `BigFloat(long mantissaLong)`<br>
* `BigFloat(long exponentLong,
        BigInteger mantissa)`<br>

## Method Details

### getExponent
    public BigInteger getExponent()
### getMantissa
    public BigInteger getMantissa()
### equals
    public boolean equals(BigFloat obj)
### equals
    public boolean equals(Object obj)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

### Add
    public BigFloat Add(BigFloat decfrac)
### Subtract
    public BigFloat Subtract(BigFloat decfrac)
### Multiply
    public BigFloat Multiply(BigFloat decfrac)
### signum
    public int signum()
### isZero
    public boolean isZero()
### compareTo
    public int compareTo(BigFloat decfrac)

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;BigFloat&gt;</code>

### FromDecimalFraction
    public static BigFloat FromDecimalFraction(DecimalFraction decfrac)
### FromSingle
    public static BigFloat FromSingle(float flt)
### FromDouble
    public static BigFloat FromDouble(double dbl)
### ToBigInteger
    public BigInteger ToBigInteger()
### ToSingle
    public float ToSingle()
Converts this value to a 32-bit floating-point number. The half-up
 rounding mode is used.

**Returns:**

* The closest 32-bit floating-point number to this value.

### ToDouble
    public double ToDouble()
Converts this value to a 64-bit floating-point number. The half-up
 rounding mode is used.

**Returns:**

* The closest 64-bit floating-point number to this value.

### toString
    public String toString()

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

### ToEngineeringString
    public String ToEngineeringString()
### ToPlainString
    public String ToPlainString()
