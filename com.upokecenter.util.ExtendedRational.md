# com.upokecenter.util.ExtendedRational

    public final class ExtendedRational extends Object implements Comparable<ExtendedRational>

Arbitrary-precision rational number. This class cannot be inherited; this is
 a change in version 2.0 from previous versions, where the class was
 inadvertently left inheritable. <p><b>Thread safety:</b>Instances of
 this class are immutable, so they are inherently safe for use by
 multiple threads. Multiple instances of this object with the same
 properties are interchangeable, so they should not be compared using
 the "==" operator (which only checks if each side of the operator is
 the same instance).</p>

## Fields

* `static ExtendedRational NaN`<br>
 A not-a-number value.
* `static ExtendedRational NegativeInfinity`<br>
 Negative infinity, less than any other number.
* `static ExtendedRational NegativeZero`<br>
 A rational number for negative zero.
* `static ExtendedRational One`<br>
 The rational number one.
* `static ExtendedRational PositiveInfinity`<br>
 Positive infinity, greater than any other number.
* `static ExtendedRational SignalingNaN`<br>
 A signaling not-a-number value.
* `static ExtendedRational Ten`<br>
 The rational number ten.
* `static ExtendedRational Zero`<br>
 A rational number for zero.

## Constructors

* `ExtendedRational(BigInteger numerator,
                BigInteger denominator)`<br>
 Initializes a new instance of the  class.

## Methods

* `ExtendedRational Abs()`<br>
 Finds the absolute value of this rational number.
* `ExtendedRational Add(ExtendedRational otherValue)`<br>
 Adds two rational numbers.
* `int compareTo(ExtendedRational other)`<br>
 Compares an arbitrary-precision rational number with this instance.
* `int CompareToBinary(ExtendedFloat other)`<br>
 Compares an arbitrary-precision binary float with this instance.
* `int CompareToDecimal(ExtendedDecimal other)`<br>
 Compares an arbitrary-precision decimal number with this instance.
* `static ExtendedRational Create(BigInteger numerator,
      BigInteger denominator)`<br>
 Creates a rational number with the given numerator and denominator.
* `static ExtendedRational Create(int numeratorSmall,
      int denominatorSmall)`<br>
 Creates a rational number with the given numerator and denominator.
* `static ExtendedRational CreateNaN(BigInteger diag)`<br>
 Creates a not-a-number arbitrary-precision rational number.
* `static ExtendedRational CreateNaN(BigInteger diag,
         boolean signaling,
         boolean negative)`<br>
 Creates a not-a-number arbitrary-precision rational number.
* `ExtendedRational Divide(ExtendedRational otherValue)`<br>
 Divides this instance by the value of an arbitrary-precision rational number
 object.
* `boolean equals(ExtendedRational other)`<br>
 Not documented yet.
* `boolean equals(Object obj)`<br>
 Determines whether this object and another object are equal.
* `static ExtendedRational FromBigInteger(BigInteger bigint)`<br>
 Converts a big integer to a rational number.
* `static ExtendedRational FromDouble(double flt)`<br>
 Converts a 64-bit floating-point number to a rational number.
* `static ExtendedRational FromExtendedDecimal(ExtendedDecimal ef)`<br>
 Converts an arbitrary-precision decimal number to a rational number.
* `static ExtendedRational FromExtendedFloat(ExtendedFloat ef)`<br>
 Not documented yet.
* `static ExtendedRational FromInt32(int smallint)`<br>
 Not documented yet.
* `static ExtendedRational FromInt64(long longInt)`<br>
 Not documented yet.
* `static ExtendedRational FromSingle(float flt)`<br>
 Converts a 32-bit floating-point number to a rational number.
* `BigInteger getDenominator()`<br>
 Gets this object's denominator.
* `BigInteger getNumerator()`<br>
 Gets this object's numerator.
* `BigInteger getUnsignedNumerator()`<br>
 Gets this object's numerator with the sign removed.
* `int hashCode()`<br>
 Returns the hash code for this instance.
* `boolean isFinite()`<br>
 Gets a value indicating whether this object is finite (not infinity or NaN).
* `boolean IsInfinity()`<br>
 Gets a value indicating whether this object's value is infinity.
* `boolean IsNaN()`<br>
 Returns whether this object is a not-a-number value.
* `boolean isNegative()`<br>
 Gets a value indicating whether this object's value is negative (including
 negative zero).
* `boolean IsNegativeInfinity()`<br>
 Returns whether this object is negative infinity.
* `boolean IsPositiveInfinity()`<br>
 Returns whether this object is positive infinity.
* `boolean IsQuietNaN()`<br>
 Returns whether this object is a quiet not-a-number value.
* `boolean IsSignalingNaN()`<br>
 Returns whether this object is a signaling not-a-number value (which causes
 an error if the value is passed to any arithmetic operation in this
 class).
* `boolean isZero()`<br>
 Gets a value indicating whether this object's value equals 0.
* `ExtendedRational Multiply(ExtendedRational otherValue)`<br>
 Multiplies this instance by the value of an arbitrary-precision rational
 number.
* `ExtendedRational Negate()`<br>
 Finds a rational number with the same value as this object but with the sign
 reversed.
* `ExtendedRational Remainder(ExtendedRational otherValue)`<br>
 Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision rational number.
* `int signum()`<br>
 Gets the sign of this rational number.
* `ExtendedRational Subtract(ExtendedRational otherValue)`<br>
 Subtracts an arbitrary-precision rational number from this instance.
* `BigInteger ToBigInteger()`<br>
 Converts this value to an arbitrary-precision integer.
* `BigInteger ToBigIntegerExact()`<br>
 Converts this value to an arbitrary-precision integer, checking whether the
 value is an exact integer.
* `double ToDouble()`<br>
 Converts this value to a 64-bit floating-point number.
* `ExtendedDecimal ToExtendedDecimal()`<br>
 Converts this rational number to a decimal number.
* `ExtendedDecimal ToExtendedDecimal(PrecisionContext ctx)`<br>
 Converts this rational number to a decimal number and rounds the result to
 the given precision.
* `ExtendedDecimal ToExtendedDecimalExactIfPossible(PrecisionContext ctx)`<br>
 Converts this rational number to a decimal number, but if the result would
 have a nonterminating decimal expansion, rounds that result to the
 given precision.
* `ExtendedFloat ToExtendedFloat()`<br>
 Converts this rational number to a binary number.
* `ExtendedFloat ToExtendedFloat(PrecisionContext ctx)`<br>
 Converts this rational number to a binary number and rounds the result to
 the given precision.
* `ExtendedFloat ToExtendedFloatExactIfPossible(PrecisionContext ctx)`<br>
 Converts this rational number to a binary number, but if the result would
 have a nonterminating binary expansion, rounds that result to the
 given precision.
* `float ToSingle()`<br>
 Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
 Converts this object to a text string.

## Field Details

### NaN
    public static final ExtendedRational NaN
A not-a-number value.
### SignalingNaN
    public static final ExtendedRational SignalingNaN
A signaling not-a-number value.
### PositiveInfinity
    public static final ExtendedRational PositiveInfinity
Positive infinity, greater than any other number.
### NegativeInfinity
    public static final ExtendedRational NegativeInfinity
Negative infinity, less than any other number.
### Zero
    public static final ExtendedRational Zero
A rational number for zero.
### NegativeZero
    public static final ExtendedRational NegativeZero
A rational number for negative zero.
### One
    public static final ExtendedRational One
The rational number one.
### Ten
    public static final ExtendedRational Ten
The rational number ten.
## Method Details

### getNumerator
    public final BigInteger getNumerator()
Gets this object's numerator.

**Returns:**

* This object's numerator. If this object is a not-a-number value,
 returns the diagnostic information (which will be negative if this
 object is negative).

### getUnsignedNumerator
    public final BigInteger getUnsignedNumerator()
Gets this object's numerator with the sign removed.

**Returns:**

* This object's numerator. If this object is a not-a-number value,
 returns the diagnostic information.

### getDenominator
    public final BigInteger getDenominator()
Gets this object's denominator.

**Returns:**

* This object's denominator.

### equals
    public boolean equals(Object obj)
Determines whether this object and another object are equal.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

**Parameters:**

* <code>obj</code> - An arbitrary object.

**Returns:**

* True if the objects are equal; otherwise, false.

### hashCode
    public int hashCode()
Returns the hash code for this instance.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A 32-bit hash code.

### Create
    public static ExtendedRational Create(int numeratorSmall, int denominatorSmall)
Creates a rational number with the given numerator and denominator.

**Parameters:**

* <code>numeratorSmall</code> - A 32-bit signed integer.

* <code>denominatorSmall</code> - A 32-bit signed integer. (2).

**Returns:**

* An arbitrary-precision rational number.

### Create
    public static ExtendedRational Create(BigInteger numerator, BigInteger denominator)
Creates a rational number with the given numerator and denominator.

**Parameters:**

* <code>numerator</code> - An arbitrary-precision integer.

* <code>denominator</code> - Another arbitrary-precision integer.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>numerator</code> or
 <code>denominator</code> is null.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object. The result can be Infinity,
 NaN, or sNaN (with a minus sign before it for negative values), or a
 number of the following form: [-]numerator/denominator.

### FromBigInteger
    public static ExtendedRational FromBigInteger(BigInteger bigint)
Converts a big integer to a rational number.

**Parameters:**

* <code>bigint</code> - An arbitrary-precision integer.

**Returns:**

* The exact value of the integer as a rational number.

### ToExtendedDecimal
    public ExtendedDecimal ToExtendedDecimal()
Converts this rational number to a decimal number.

**Returns:**

* The exact value of the rational number, or not-a-number (NaN) if the
 result can't be exact because it has a nonterminating decimal
 expansion.

### FromSingle
    public static ExtendedRational FromSingle(float flt)
Converts a 32-bit floating-point number to a rational number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the number to a
 string.

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.

**Returns:**

* A rational number with the same value as <code>flt</code>.

### FromDouble
    public static ExtendedRational FromDouble(double flt)
Converts a 64-bit floating-point number to a rational number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the number to a
 string.

**Parameters:**

* <code>flt</code> - A 64-bit floating-point number.

**Returns:**

* A rational number with the same value as <code>flt</code>.

### CreateNaN
    public static ExtendedRational CreateNaN(BigInteger diag)
Creates a not-a-number arbitrary-precision rational number.

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>diag</code> is less than 0.

### CreateNaN
    public static ExtendedRational CreateNaN(BigInteger diag, boolean signaling, boolean negative)
Creates a not-a-number arbitrary-precision rational number.

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

* <code>signaling</code> - Whether the return value will be signaling (true) or quiet
 (false).

* <code>negative</code> - Whether the return value is negative.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>diag</code> is less than 0.

### FromExtendedFloat
    public static ExtendedRational FromExtendedFloat(ExtendedFloat ef)
Not documented yet.

**Parameters:**

* <code>ef</code> - An arbitrary-precision binary float.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>ef</code> is null.

### FromExtendedDecimal
    public static ExtendedRational FromExtendedDecimal(ExtendedDecimal ef)
Converts an arbitrary-precision decimal number to a rational number.

**Parameters:**

* <code>ef</code> - An arbitrary-precision decimal number.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>ef</code> is null.

### ToExtendedDecimal
    public ExtendedDecimal ToExtendedDecimal(PrecisionContext ctx)
Converts this rational number to a decimal number and rounds the result to
 the given precision.

**Parameters:**

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision decimal.

### ToExtendedDecimalExactIfPossible
    public ExtendedDecimal ToExtendedDecimalExactIfPossible(PrecisionContext ctx)
Converts this rational number to a decimal number, but if the result would
 have a nonterminating decimal expansion, rounds that result to the
 given precision.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision. The rounding
 and exponent range settings of this context are ignored. This context
 will be used only if the exact result would have a nonterminating
 decimal expansion. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null, in which case this
 method is the same as ToExtendedDecimal.

**Returns:**

* An arbitrary-precision decimal.

### ToExtendedFloat
    public ExtendedFloat ToExtendedFloat()
Converts this rational number to a binary number.

**Returns:**

* The exact value of the rational number, or not-a-number (NaN) if the
 result can't be exact because it has a nonterminating binary
 expansion.

### ToExtendedFloat
    public ExtendedFloat ToExtendedFloat(PrecisionContext ctx)
Converts this rational number to a binary number and rounds the result to
 the given precision.

**Parameters:**

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision binary float.

### ToExtendedFloatExactIfPossible
    public ExtendedFloat ToExtendedFloatExactIfPossible(PrecisionContext ctx)
Converts this rational number to a binary number, but if the result would
 have a nonterminating binary expansion, rounds that result to the
 given precision.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision. The rounding
 and exponent range settings of this context are ignored. This context
 will be used only if the exact result would have a nonterminating
 binary expansion. If HasFlags of the context is true, will also store
 the flags resulting from the operation (the flags are in addition to
 the pre-existing flags). Can be null, in which case this method is
 the same as ToExtendedFloat.

**Returns:**

* An arbitrary-precision binary float.

### isFinite
    public final boolean isFinite()
Gets a value indicating whether this object is finite (not infinity or NaN).

**Returns:**

* True if this object is finite (not infinity or NaN); otherwise,
 false.

### ToBigInteger
    public BigInteger ToBigInteger()
Converts this value to an arbitrary-precision integer. Any fractional part
 in this value will be discarded when converting to a big integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

### ToBigIntegerExact
    public BigInteger ToBigIntegerExact()
Converts this value to an arbitrary-precision integer, checking whether the
 value is an exact integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

* <code>ArithmeticException</code> - This object's value is not an exact integer.

### FromInt32
    public static ExtendedRational FromInt32(int smallint)
Not documented yet.

**Parameters:**

* <code>smallint</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision rational number.

### FromInt64
    public static ExtendedRational FromInt64(long longInt)
Not documented yet.

**Parameters:**

* <code>longInt</code> - A 64-bit signed integer.

**Returns:**

* An arbitrary-precision rational number.

### ToDouble
    public double ToDouble()
Converts this value to a 64-bit floating-point number. The half-even
 rounding mode is used.

**Returns:**

* The closest 64-bit floating-point number to this value. The return
 value can be positive infinity or negative infinity if this value
 exceeds the range of a 64-bit floating point number.

### ToSingle
    public float ToSingle()
Converts this value to a 32-bit floating-point number. The half-even
 rounding mode is used.

**Returns:**

* The closest 32-bit floating-point number to this value. The return
 value can be positive infinity or negative infinity if this value
 exceeds the range of a 32-bit floating point number.

### Abs
    public ExtendedRational Abs()
Finds the absolute value of this rational number.

**Returns:**

* An arbitrary-precision rational number.

### Negate
    public ExtendedRational Negate()
Finds a rational number with the same value as this object but with the sign
 reversed.

**Returns:**

* The negated form of this rational number.

### isZero
    public final boolean isZero()
Gets a value indicating whether this object's value equals 0.

**Returns:**

* True if this object's value equals 0; otherwise, false.

### signum
    public final int signum()
Gets the sign of this rational number.

**Returns:**

* Zero if this value is zero or negative zero; -1 if this value is
 less than 0; and 1 if this value is greater than 0.

### compareTo
    public int compareTo(ExtendedRational other)
Compares an arbitrary-precision rational number with this instance.

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;ExtendedRational&gt;</code>

**Parameters:**

* <code>other</code> - An arbitrary-precision rational number.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### CompareToBinary
    public int CompareToBinary(ExtendedFloat other)
Compares an arbitrary-precision binary float with this instance.

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### CompareToDecimal
    public int CompareToDecimal(ExtendedDecimal other)
Compares an arbitrary-precision decimal number with this instance.

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### equals
    public boolean equals(ExtendedRational other)
Not documented yet.

**Parameters:**

* <code>other</code> - An arbitrary-precision rational number.

**Returns:**

* A Boolean object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### IsNegativeInfinity
    public boolean IsNegativeInfinity()
Returns whether this object is negative infinity.

**Returns:**

* True if this object is negative infinity; otherwise, false.

### IsPositiveInfinity
    public boolean IsPositiveInfinity()
Returns whether this object is positive infinity.

**Returns:**

* True if this object is positive infinity; otherwise, false.

### IsNaN
    public boolean IsNaN()
Returns whether this object is a not-a-number value.

**Returns:**

* True if this object is a not-a-number value; otherwise, false.

### isNegative
    public final boolean isNegative()
Gets a value indicating whether this object's value is negative (including
 negative zero).

**Returns:**

* True if this object's value is negative; otherwise, false.

### IsInfinity
    public boolean IsInfinity()
Gets a value indicating whether this object's value is infinity.

**Returns:**

* True if this object's value is infinity; otherwise, false.

### IsQuietNaN
    public boolean IsQuietNaN()
Returns whether this object is a quiet not-a-number value.

**Returns:**

* True if this object is a quiet not-a-number value; otherwise, false.

### IsSignalingNaN
    public boolean IsSignalingNaN()
Returns whether this object is a signaling not-a-number value (which causes
 an error if the value is passed to any arithmetic operation in this
 class).

**Returns:**

* True if this object is a signaling not-a-number value (which causes
 an error if the value is passed to any arithmetic operation in this
 class); otherwise, false.

### Add
    public ExtendedRational Add(ExtendedRational otherValue)
Adds two rational numbers.

**Parameters:**

* <code>otherValue</code> - Another arbitrary-precision rational number.

**Returns:**

* The sum of the two numbers. Returns not-a-number (NaN) if either
 operand is NaN.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Subtract
    public ExtendedRational Subtract(ExtendedRational otherValue)
Subtracts an arbitrary-precision rational number from this instance.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Multiply
    public ExtendedRational Multiply(ExtendedRational otherValue)
Multiplies this instance by the value of an arbitrary-precision rational
 number.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The product of the two numbers.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Divide
    public ExtendedRational Divide(ExtendedRational otherValue)
Divides this instance by the value of an arbitrary-precision rational number
 object.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The quotient of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Remainder
    public ExtendedRational Remainder(ExtendedRational otherValue)
Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision rational number.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The remainder of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.
