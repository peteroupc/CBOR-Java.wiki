# com.upokecenter.util.DecimalFraction

    public class DecimalFraction extends Object implements Comparable<DecimalFraction>

Represents an arbitrary-precision decimal floating-point number.
## Methods

* `DecimalFraction(BigInteger mantissa)`<br>
* `DecimalFraction(BigInteger exponent,
               BigInteger mantissa)`<br>
* `DecimalFraction(long mantissaLong)`<br>
* `DecimalFraction(long exponentLong,
               BigInteger mantissa)`<br>
* `DecimalFraction Add(DecimalFraction decfrac)`<br>
* `int compareTo(DecimalFraction decfrac)`<br>
* `boolean equals(Object obj)`<br>
* `static DecimalFraction FromDouble(double dbl)`<br>
* `static DecimalFraction FromSingle(float flt)`<br>
* `BigInteger getExponent()`<br>
* `BigInteger getMantissa()`<br>
* `int hashCode()`<br>
* `boolean isZero()`<br>
* `DecimalFraction Multiply(DecimalFraction decfrac)`<br>
* `BigInteger RescaleByExponentDiff(BigInteger mantissa,
                     BigInteger e1,
                     BigInteger e2)`<br>
* `int signum()`<br>
* `DecimalFraction Subtract(DecimalFraction decfrac)`<br>
* `String ToEngineeringString()`<br>
* `String ToPlainString()`<br>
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
    public boolean equals(Object obj)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

### RescaleByExponentDiff
    public BigInteger RescaleByExponentDiff(BigInteger mantissa,
                               BigInteger e1,
                               BigInteger e2)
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

### FromSingle
    public static DecimalFraction FromSingle(float flt)
### FromDouble
    public static DecimalFraction FromDouble(double dbl)
### toString
    public String toString()

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

### ToEngineeringString
    public String ToEngineeringString()
### ToPlainString
    public String ToPlainString()
