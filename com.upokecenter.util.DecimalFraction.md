# com.upokecenter.util.DecimalFraction

    public final class DecimalFraction extends Object implements Comparable<DecimalFraction>

Represents an arbitrary-precision decimal floating-point number.
 Consists of a integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 10^exponent.
## Methods

* `DecimalFraction(BigInteger mantissa)`<br>
* `DecimalFraction(BigInteger exponent,
               BigInteger mantissa)`<br>
* `DecimalFraction(long mantissaLong)`<br>
* `DecimalFraction(long exponentLong,
               BigInteger mantissa)`<br>
* `DecimalFraction Add(DecimalFraction decfrac)`<br>
* `int compareTo(DecimalFraction decfrac)`<br>
* `boolean equals(DecimalFraction obj)`<br>
* `boolean equals(Object obj)`<br>
* `static DecimalFraction FromBigFloat(BigFloat bigfloat)`<br>
* `static DecimalFraction FromDouble(double dbl)`<br>
* `static DecimalFraction FromSingle(float flt)`<br>
* `BigInteger getExponent()`<br>
* `BigInteger getMantissa()`<br>
* `int hashCode()`<br>
* `boolean isZero()`<br>
* `DecimalFraction Multiply(DecimalFraction decfrac)`<br>
* `int signum()`<br>
* `DecimalFraction Subtract(DecimalFraction decfrac)`<br>
* `BigInteger ToBigInteger()`<br>
* `double ToDouble()`<br>
* `String ToEngineeringString()`<br>
* `String ToPlainString()`<br>
* `float ToSingle()`<br>
* `String toString()`<br>

## Constructors

* `DecimalFraction(BigInteger mantissa)`<br>
* `DecimalFraction(BigInteger exponent,
               BigInteger mantissa)`<br>
* `DecimalFraction(long mantissaLong)`<br>
* `DecimalFraction(long exponentLong,
               BigInteger mantissa)`<br>

## Method Details

### getExponent
    public BigInteger getExponent()
### getMantissa
    public BigInteger getMantissa()
### equals
    public boolean equals(DecimalFraction obj)
### equals
    public boolean equals(Object obj)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

### Add
    public DecimalFraction Add(DecimalFraction decfrac)
### Subtract
    public DecimalFraction Subtract(DecimalFraction decfrac)
### Multiply
    public DecimalFraction Multiply(DecimalFraction decfrac)
### signum
    public int signum()
### isZero
    public boolean isZero()
### compareTo
    public int compareTo(DecimalFraction decfrac)

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;DecimalFraction&gt;</code>

### ToBigInteger
    public BigInteger ToBigInteger()
### ToSingle
    public float ToSingle()
### ToDouble
    public double ToDouble()
### FromSingle
    public static DecimalFraction FromSingle(float flt)
### FromDouble
    public static DecimalFraction FromDouble(double dbl)
### FromBigFloat
    public static DecimalFraction FromBigFloat(BigFloat bigfloat)
### toString
    public String toString()

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

### ToEngineeringString
    public String ToEngineeringString()
### ToPlainString
    public String ToPlainString()
