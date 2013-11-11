# com.upokecenter.util.BigFloat

    public final class BigFloat extends Object implements Comparable<BigFloat>

Represents an arbitrary-precision binary floating-point number.
 Consists of a integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 2^exponent. <p> Note:
 This class doesn't yet implement certain operations, notably division,
 that require results to be rounded. That's because I haven't decided
 yet how to incorporate rounding into the API, since the results of
 some divisions can't be represented exactly in a bigfloat (for example,
 1/10). Should I include precision and rounding mode, as is done in
 Java's Big Decimal class, or should I also include minimum and maximum
 exponent in the rounding parameters, for better support when converting
 to other decimal number formats? Or is there a better approach to supporting
 rounding? </p>
## Methods

* `BigFloat(BigInteger mantissa)`<br>
  Creates a bigfloat with the given mantissa and an exponent of 0.
* `BigFloat(BigInteger mantissa,
        BigInteger exponent)`<br>
  Creates a bigfloat with the value exponent*2^mantissa.
* `BigFloat(BigInteger mantissa,
        long exponentLong)`<br>
  Creates a bigfloat with the value exponentLong*2^mantissa.
* `BigFloat(long mantissaLong)`<br>
  Creates a bigfloat with the given mantissa and an exponent of 0.
* `BigFloat Abs()`<br>
  Gets the absolute value of this object.
* `BigFloat Add(BigFloat decfrac)`<br>
  Finds the sum of this object and another bigfloat.
* `int compareTo(BigFloat other)`<br>
  Compares the mathematical values of two bigfloats.
* `boolean equals(BigFloat obj)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object.
* `boolean equals(Object obj)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object and that object is a Bigfloat.
* `static BigFloat FromDecimalFraction(DecimalFraction decfrac)`<br>
  Creates a bigfloat from an arbitrary-precision decimal fraction.
* `static BigFloat FromDouble(double dbl)`<br>
  Creates a bigfloat from a 64-bit floating-point number.
* `static BigFloat FromSingle(float flt)`<br>
  Creates a bigfloat from a 32-bit floating-point number.
* `BigInteger getExponent()`<br>
  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Gets this object's unscaled value.
* `int hashCode()`<br>
  Calculates this object's hash code.
* `boolean isZero()`<br>
  Gets whether this object's value equals 0.
* `BigFloat Max(BigFloat a,
   BigFloat b)`<br>
  Gets the greater value between two BigFloat values.
* `BigFloat Min(BigFloat a,
   BigFloat b)`<br>
  Gets the lesser value between two BigFloat values.
* `BigFloat Multiply(BigFloat decfrac)`<br>
  Multiplies two bigfloats.
* `BigFloat Negate()`<br>
  Gets an object with the same ((value instanceof this one) ? (this one)value
 : null), but with the sign reversed.
* `int signum()`<br>
  Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `BigFloat Subtract(BigFloat decfrac)`<br>
  Finds the difference between this object and another bigfloat.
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

* `BigFloat(BigInteger mantissa)`<br>
  Creates a bigfloat with the given mantissa and an exponent of 0.
* `BigFloat(BigInteger mantissa,
        BigInteger exponent)`<br>
  Creates a bigfloat with the value exponent*2^mantissa.
* `BigFloat(BigInteger mantissa,
        long exponentLong)`<br>
  Creates a bigfloat with the value exponentLong*2^mantissa.
* `BigFloat(long mantissaLong)`<br>
  Creates a bigfloat with the given mantissa and an exponent of 0.

## Method Details

### getExponent
    public BigInteger getExponent()
Gets this object's exponent. This object's value will be an integer
 if the exponent is positive or zero.
### getMantissa
    public BigInteger getMantissa()
Gets this object's unscaled value.
### equals
    public boolean equals(BigFloat obj)
Determines whether this object's mantissa and exponent are equal
 to those of another object.
### equals
    public boolean equals(Object obj)
Determines whether this object's mantissa and exponent are equal
 to those of another object and that object is a Bigfloat.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### hashCode
    public int hashCode()
Calculates this object's hash code.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* This object's hash code.

### Negate
    public BigFloat Negate()
Gets an object with the same ((value instanceof this one) ? (this one)value
 : null), but with the sign reversed.
### Abs
    public BigFloat Abs()
Gets the absolute value of this object.
### Max
    public BigFloat Max(BigFloat a,
           BigFloat b)
Gets the greater value between two BigFloat values.
### Min
    public BigFloat Min(BigFloat a,
           BigFloat b)
Gets the lesser value between two BigFloat values.
### Add
    public BigFloat Add(BigFloat decfrac)
Finds the sum of this object and another bigfloat. The result's exponent
 is set to the lower of the exponents of the two operands.
### Subtract
    public BigFloat Subtract(BigFloat decfrac)
Finds the difference between this object and another bigfloat. The
 result's exponent is set to the lower of the exponents of the two operands.
### Multiply
    public BigFloat Multiply(BigFloat decfrac)
Multiplies two bigfloats. The resulting scale will be the sum of the
 scales of the two bigfloats.

**Parameters:**

* <code>decfrac</code> - Another bigfloat.


**Returns:**

* The product of the two bigfloats.

### signum
    public int signum()
Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
### isZero
    public boolean isZero()
Gets whether this object's value equals 0.
### compareTo
    public int compareTo(BigFloat other)
Compares the mathematical values of two bigfloats. <p>This method
 is not consistent with the Equals method because two different bigfloats
 with the same mathematical value, but different exponents, will
 compare as equal.</p>

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;BigFloat&gt;</code>


**Parameters:**

* <code>other</code> - Another bigfloat.


**Returns:**

* Less than 0 if this value is less than the other value, or greater
 than 0 if this value is greater than the other value or if "other" is
 null, or 0 if both values are equal.

### FromDecimalFraction
    public static BigFloat FromDecimalFraction(DecimalFraction decfrac)
Creates a bigfloat from an arbitrary-precision decimal fraction.
 Note that if the decimal fraction contains a negative exponent, the
 resulting value might not be exact.
### FromSingle
    public static BigFloat FromSingle(float flt)
Creates a bigfloat from a 32-bit floating-point number.

**Parameters:**

* <code>dbl</code> - A 32-bit floating-point number.


**Returns:**

* A bigfloat with the same value as "flt".


**Throws:**

* <code>ArithmeticException</code> - "flt" is infinity or not-a-number.

### FromDouble
    public static BigFloat FromDouble(double dbl)
Creates a bigfloat from a 64-bit floating-point number.

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.


**Returns:**

* A bigfloat with the same value as "dbl"


**Throws:**

* <code>ArithmeticException</code> - "dbl" is infinity or not-a-number.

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
 The return value can be positive infinity or negative infinity if
 this value exceeds the range of a 32-bit floating point number.

### ToDouble
    public double ToDouble()
Converts this value to a 64-bit floating-point number. The half-up
 rounding mode is used.

**Returns:**

* The closest 64-bit floating-point number to this value.
 The return value can be positive infinity or negative infinity if
 this value exceeds the range of a 64-bit floating point number.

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
