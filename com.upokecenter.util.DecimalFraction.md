# com.upokecenter.util.DecimalFraction

    public final class DecimalFraction extends Object implements Comparable<DecimalFraction>

Represents an arbitrary-precision decimal floating-point number.
 Consists of a integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 10^exponent. <p> Note:
 This class doesn't yet implement certain operations, notably division,
 that require results to be rounded. That's because I haven't decided
 yet how to incorporate rounding into the API, since the results of
 some divisions can't be represented exactly in a decimal fraction
 (for example, 1/3). Should I include precision and rounding mode,
 as is done in Java's Big Decimal class, or should I also include minimum
 and maximum exponent in the rounding parameters, for better support
 when converting to other decimal number formats? Or is there a better
 approach to supporting rounding? </p>
## Methods

* `DecimalFraction(BigInteger mantissa)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(BigInteger mantissa,
               BigInteger exponent)`<br>
  Creates a decimal fraction with the value exponent*10^mantissa.
* `DecimalFraction(BigInteger mantissa,
               long exponentLong)`<br>
  Creates a decimal fraction with the value exponentLong*10^mantissa.
* `DecimalFraction(long mantissaLong)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(long mantissaLong,
               long exponentLong)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction Abs()`<br>
  Gets the absolute value of this object.
* `DecimalFraction Add(DecimalFraction decfrac)`<br>
  Finds the sum of this object and another decimal fraction.
* `int compareTo(DecimalFraction decfrac)`<br>
  Compares the mathematical values of two decimal fractions.
* `boolean equals(DecimalFraction obj)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object.
* `boolean equals(Object obj)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object and that other object is a decimal fraction.
* `static DecimalFraction FromBigFloat(BigFloat bigfloat)`<br>
  Creates a decimal fraction from an arbitrary-precision binary floating-point
 number.
* `static DecimalFraction FromDouble(double dbl)`<br>
  Creates a decimal fraction from a 64-bit floating-point number.
* `static DecimalFraction FromSingle(float flt)`<br>
  Creates a decimal fraction from a 32-bit floating-point number.
* `static DecimalFraction FromString(String s)`<br>
  Creates a decimal fraction from a string that represents a number.
* `BigInteger getExponent()`<br>
  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Gets this object's unscaled value.
* `int hashCode()`<br>
  Calculates this object's hash code.
* `boolean isZero()`<br>
  Gets whether this object's value equals 0.
* `static DecimalFraction Max(DecimalFraction a,
   DecimalFraction b)`<br>
  Gets the greater value between two DecimalFraction values.
* `static DecimalFraction Min(DecimalFraction a,
   DecimalFraction b)`<br>
  Gets the lesser value between two DecimalFraction values.
* `DecimalFraction Multiply(DecimalFraction decfrac)`<br>
  Multiplies two decimal fractions.
* `DecimalFraction Negate()`<br>
  Gets an object with the same value as this one, but with the sign reversed.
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
* `DecimalFraction(BigInteger mantissa,
               BigInteger exponent)`<br>
  Creates a decimal fraction with the value exponent*10^mantissa.
* `DecimalFraction(BigInteger mantissa,
               long exponentLong)`<br>
  Creates a decimal fraction with the value exponentLong*10^mantissa.
* `DecimalFraction(long mantissaLong)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.
* `DecimalFraction(long mantissaLong,
               long exponentLong)`<br>
  Creates a decimal fraction with the given mantissa and an exponent
 of 0.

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
Determines whether this object's mantissa and exponent are equal
 to those of another object.
### equals
    public boolean equals(Object obj)
Determines whether this object's mantissa and exponent are equal
 to those of another object and that other object is a decimal fraction.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()
Calculates this object's hash code.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* This object's hash code.

### FromString
    public static DecimalFraction FromString(String s)
Creates a decimal fraction from a string that represents a number.
 <p> The format of the string generally consists of:</p><ul> <li> An optional
 '-' or '+' character (if '-', the value is negative.)</li> <li> One
 or more digits, with a single optional decimal point after the first
 digit and before the last digit.</li> <li> Optionally, E+ (positive
 exponent) or E- (negative exponent) plus one or more digits specifying
 the exponent.</li> </ul> <p></p> <p>The format generally follows the
 definition in java.math.BigDecimal(), except that the digits must
 be ASCII digits ('0' through '9').</p>

**Parameters:**

* <code>s</code> - A string that represents a number.

### Negate
    public DecimalFraction Negate()
Gets an object with the same value as this one, but with the sign reversed.
### Abs
    public DecimalFraction Abs()
Gets the absolute value of this object.
### Max
    public static DecimalFraction Max(DecimalFraction a,
                  DecimalFraction b)
Gets the greater value between two DecimalFraction values.
### Min
    public static DecimalFraction Min(DecimalFraction a,
                  DecimalFraction b)
Gets the lesser value between two DecimalFraction values.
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
Compares the mathematical values of two decimal fractions. <p>This
 method is not consistent with the Equals method because two different
 decimal fractions with the same mathematical value, but different
 exponents, will compare as equal.</p>

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;DecimalFraction&gt;</code>


**Parameters:**

* <code>other</code> - Another decimal fraction.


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
Converts this value to a 32-bit floating-point number. The half-even
 rounding mode is used.

**Returns:**

* The closest 32-bit floating-point number to this value.
 The return value can be positive infinity or negative infinity if
 this value exceeds the range of a 32-bit floating point number.

### ToDouble
    public double ToDouble()
Converts this value to a 64-bit floating-point number. The half-even
 rounding mode is used.

**Returns:**

* The closest 64-bit floating-point number to this value.
 The return value can be positive infinity or negative infinity if
 this value exceeds the range of a 64-bit floating point number.

### FromSingle
    public static DecimalFraction FromSingle(float flt)
Creates a decimal fraction from a 32-bit floating-point number.
 This method computes the exact value of the floating point number,
 not an approximation, as is often the case by converting the number
 to a string.

**Parameters:**

* <code>dbl</code> - A 32-bit floating-point number.


**Returns:**

* A decimal fraction with the same value as "flt".


**Throws:**

* <code>ArithmeticException</code> - "flt" is infinity or not-a-number.

### FromDouble
    public static DecimalFraction FromDouble(double dbl)
Creates a decimal fraction from a 64-bit floating-point number.
 This method computes the exact value of the floating point number,
 not an approximation, as is often the case by converting the number
 to a string.

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.


**Returns:**

* A decimal fraction with the same value as "dbl"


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
