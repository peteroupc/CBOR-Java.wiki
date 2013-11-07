# com.upokecenter.util.DecimalFraction

    public final class DecimalFraction extends Object implements Comparable<DecimalFraction>

Represents an arbitrary-precision decimal floating-point number.
 Consists of a integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 10^exponent.
## Methods

* `DecimalFraction(BigInteger mantissa)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(BigInteger exponent,
               BigInteger mantissa)`<br>
  Creates a decimal fraction with the value exponent*10^mantissa.
* `DecimalFraction(long mantissaLong)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(long exponentLong,
               BigInteger mantissa)`<br>
  Creates a decimal fraction with the value exponentLong*10^mantissa.
* `DecimalFraction Add(DecimalFraction decfrac)`<br>
  Finds the sum of this object and another decimal fraction.
* `int compareTo(DecimalFraction decfrac)`<br>
  Compares two decimal fractions.
* `boolean equals(DecimalFraction obj)`<br>
  Determines whether this object is equal to another object.
* `boolean equals(Object obj)`<br>
  Determines whether this object is equal to another object.
* `static DecimalFraction FromBigFloat(BigFloat bigfloat)`<br>
  Creates a decimal fraction from an arbitrary-precision binary floating-point
 number.
* `static DecimalFraction FromDouble(double dbl)`<br>
  Creates a bigfloat from a 64-bit floating-point number.
* `static DecimalFraction FromSingle(float flt)`<br>
  Creates a bigfloat from a 32-bit floating-point number.
* `BigInteger getExponent()`<br>
  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Gets this object's unscaled value.
* `int hashCode()`<br>
  Calculates this object's hash code.
* `boolean isZero()`<br>
  Gets whether this object's value equals 0.
* `DecimalFraction Multiply(DecimalFraction decfrac)`<br>
  Multiplies two decimal fractions.
* `int signum()`<br>
  Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `DecimalFraction Subtract(DecimalFraction decfrac)`<br>
  Finds the difference between this object and another decimal fraction.
* `BigInteger ToBigInteger()`<br>
  Converts this value to an arbitrary-precision integer.
* `double ToDouble()`<br>
  Converts this value to a 64-bit floating-point number.
* `String ToEngineeringString()`<br>
  Same as toString(), except that when an exponent is used it will be
 a multiple of 3.
* `String ToPlainString()`<br>
  Converts this value to a string, but without an exponent part.
* `float ToSingle()`<br>
  Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
  Converts this value to a string.

## Constructors

* `DecimalFraction(BigInteger mantissa)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(BigInteger exponent,
               BigInteger mantissa)`<br>
  Creates a decimal fraction with the value exponent*10^mantissa.
* `DecimalFraction(long mantissaLong)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(long exponentLong,
               BigInteger mantissa)`<br>
  Creates a decimal fraction with the value exponentLong*10^mantissa.

## Method Details

### getExponent
    public BigInteger getExponent()
Gets this object's exponent. This object's value will be an integer
 if the exponent is positive or zero.
### getMantissa
    public BigInteger getMantissa()
Gets this object's unscaled value.
### equals
    public boolean equals(DecimalFraction obj)
Determines whether this object is equal to another object.
### equals
    public boolean equals(Object obj)
Determines whether this object is equal to another object.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()
Calculates this object's hash code.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* This object's hash code.

### Add
    public DecimalFraction Add(DecimalFraction decfrac)
Finds the sum of this object and another decimal fraction. The result's
 exponent is set to the lower of the exponents of the two operands.
### Subtract
    public DecimalFraction Subtract(DecimalFraction decfrac)
Finds the difference between this object and another decimal fraction.
 The result's exponent is set to the lower of the exponents of the two
 operands.
### Multiply
    public DecimalFraction Multiply(DecimalFraction decfrac)
Multiplies two decimal fractions. The resulting scale will be the
 sum of the scales of the two decimal fractions.

**Parameters:**

* <code>decfrac</code> - Another decimal fraction.


**Returns:**

* The product of the two decimal fractions.

### signum
    public int signum()
Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
### isZero
    public boolean isZero()
Gets whether this object's value equals 0.
### compareTo
    public int compareTo(DecimalFraction decfrac)
Compares two decimal fractions.

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;DecimalFraction&gt;</code>


**Parameters:**

* <code>other</code> - Another decimal fractions.


**Returns:**

* Less than 0 if this value is less than the other value, or greater
 than 0 if this value is greater than the other value or if "other" is
 null, or 0 if both values are equal.

### ToBigInteger
    public BigInteger ToBigInteger()
Converts this value to an arbitrary-precision integer. Any fractional
 part in this value will be discarded when converting to a big integer.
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

### FromSingle
    public static DecimalFraction FromSingle(float flt)
Creates a bigfloat from a 32-bit floating-point number.

**Parameters:**

* <code>dbl</code> - A 32-bit floating-point number.


**Returns:**

* A bigfloat with the same value as "flt".


**Throws:**

* <code>ArithmeticException</code> - "flt" is infinity or not-a-number.

### FromDouble
    public static DecimalFraction FromDouble(double dbl)
Creates a bigfloat from a 64-bit floating-point number.

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.


**Returns:**

* A bigfloat with the same value as "dbl"


**Throws:**

* <code>ArithmeticException</code> - "dbl" is infinity or not-a-number.

### FromBigFloat
    public static DecimalFraction FromBigFloat(BigFloat bigfloat)
Creates a decimal fraction from an arbitrary-precision binary floating-point
 number.

**Parameters:**

* <code>bigfloat</code> - A bigfloat.

### toString
    public String toString()
Converts this value to a string. The format of the return value is exactly
 the same as that of the java.math.BigDecimal.toString() method.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

### ToEngineeringString
    public String ToEngineeringString()
Same as toString(), except that when an exponent is used it will be
 a multiple of 3. The format of the return value follows the format of
 the java.math.BigDecimal.toEngineeringString() method.
### ToPlainString
    public String ToPlainString()
Converts this value to a string, but without an exponent part. The
 format of the return value follows the format of the java.math.BigDecimal.toPlainString()
 method.
