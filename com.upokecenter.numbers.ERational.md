# com.upokecenter.numbers.ERational

    public final class ERational extends Object implements Comparable<ERational>

Arbitrary-precision rational number. This class cannot be inherited.
 <p><b>Thread safety:</b>Instances of this class are immutable, so
 they are inherently safe for use by multiple threads. Multiple
 instances of this object with the same properties are
 interchangeable, so they should not be compared using the "=="
 operator (which only checks if each side of the operator is the same
 instance).</p>

## Fields

* `static ERational NaN`<br>
 A not-a-number value.
* `static ERational NegativeInfinity`<br>
 Negative infinity, less than any other number.
* `static ERational NegativeZero`<br>
 A rational number for negative zero.
* `static ERational One`<br>
 The rational number one.
* `static ERational PositiveInfinity`<br>
 Positive infinity, greater than any other number.
* `static ERational SignalingNaN`<br>
 A signaling not-a-number value.
* `static ERational Ten`<br>
 The rational number ten.
* `static ERational Zero`<br>
 A rational number for zero.

## Constructors

* `ERational(EInteger numerator,
         EInteger denominator)`<br>
 Initializes a new instance of the
 class.

## Methods

* `ERational Abs()`<br>
 Not documented yet.
* `ERational Add(ERational otherValue)`<br>
 Adds two rational numbers.
* `int compareTo(ERational other)`<br>
 Compares an arbitrary-precision rational number with this instance.
* `int CompareToBinary(EFloat other)`<br>
 Compares an arbitrary-precision binary float with this instance.
* `int CompareToDecimal(EDecimal other)`<br>
 Compares an arbitrary-precision decimal number with this instance.
* `static ERational Create(EInteger numerator,
      EInteger denominator)`<br>
 Creates a rational number with the given numerator and denominator.
* `static ERational Create(int numeratorSmall,
      int denominatorSmall)`<br>
 Creates a rational number with the given numerator and denominator.
* `static ERational CreateNaN(EInteger diag)`<br>
 Creates a not-a-number arbitrary-precision rational number.
* `static ERational CreateNaN(EInteger diag,
         boolean signaling,
         boolean negative)`<br>
 Creates a not-a-number arbitrary-precision rational number.
* `ERational Divide(ERational otherValue)`<br>
 Divides this instance by the value of an arbitrary-precision rational number
 object.
* `boolean equals(ERational other)`<br>
 Not documented yet.
* `boolean equals(Object obj)`<br>
 Determines whether this object and another object are equal.
* `static ERational FromDouble(double flt)`<br>
 Converts a 64-bit floating-point number to a rational number.
* `static ERational FromEInteger(EInteger bigint)`<br>
 Converts an arbitrary-precision integer to a rational number.
* `static ERational FromExtendedDecimal(EDecimal ef)`<br>
 Converts an arbitrary-precision decimal number to a rational number.
* `static ERational FromExtendedFloat(EFloat ef)`<br>
 Not documented yet.
* `static ERational FromInt32(int smallint)`<br>
 Not documented yet.
* `static ERational FromInt64(long longInt)`<br>
 Not documented yet.
* `static ERational FromSingle(float flt)`<br>
 Converts a 32-bit floating-point number to a rational number.
* `EInteger getDenominator()`<br>
 Gets this object's denominator.
* `EInteger getNumerator()`<br>
 Gets this object's numerator.
* `EInteger getUnsignedNumerator()`<br>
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
* `ERational Multiply(ERational otherValue)`<br>
 Multiplies this instance by the value of an arbitrary-precision rational
 number.
* `ERational Negate()`<br>
 Not documented yet.
* `ERational Remainder(ERational otherValue)`<br>
 Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision rational number.
* `int signum()`<br>
 Gets the sign of this rational number.
* `ERational Subtract(ERational otherValue)`<br>
 Subtracts an arbitrary-precision rational number from this instance.
* `double ToDouble()`<br>
 Converts this value to a 64-bit floating-point number.
* `EInteger ToEInteger()`<br>
 Converts this value to an arbitrary-precision integer.
* `EInteger ToEIntegerExact()`<br>
 Converts this value to an arbitrary-precision integer, checking whether the
 value is an exact integer.
* `EDecimal ToExtendedDecimal()`<br>
 Converts this rational number to a decimal number.
* `EDecimal ToExtendedDecimal(EContext ctx)`<br>
 Converts this rational number to a decimal number and rounds the result to
 the given precision.
* `EDecimal ToExtendedDecimalExactIfPossible(EContext ctx)`<br>
 Converts this rational number to a decimal number, but if the result would
 have a nonterminating decimal expansion, rounds that result to the
 given precision.
* `EFloat ToExtendedFloat()`<br>
 Converts this rational number to a binary number.
* `EFloat ToExtendedFloat(EContext ctx)`<br>
 Converts this rational number to a binary number and rounds the result to
 the given precision.
* `EFloat ToExtendedFloatExactIfPossible(EContext ctx)`<br>
 Converts this rational number to a binary number, but if the result would
 have a nonterminating binary expansion, rounds that result to the
 given precision.
* `float ToSingle()`<br>
 Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
 Converts this object to a text string.

## Field Details

### NaN
    public static final ERational NaN
A not-a-number value.
### SignalingNaN
    public static final ERational SignalingNaN
A signaling not-a-number value.
### PositiveInfinity
    public static final ERational PositiveInfinity
Positive infinity, greater than any other number.
### NegativeInfinity
    public static final ERational NegativeInfinity
Negative infinity, less than any other number.
### Zero
    public static final ERational Zero
A rational number for zero.
### NegativeZero
    public static final ERational NegativeZero
A rational number for negative zero.
### One
    public static final ERational One
The rational number one.
### Ten
    public static final ERational Ten
The rational number ten.
## Method Details

### getNumerator
    public final EInteger getNumerator()
Gets this object's numerator.

**Returns:**

* This object's numerator. If this object is a not-a-number value,
 returns the diagnostic information (which will be negative if this
 object is negative).

### getUnsignedNumerator
    public final EInteger getUnsignedNumerator()
Gets this object's numerator with the sign removed.

**Returns:**

* This object's numerator. If this object is a not-a-number value,
 returns the diagnostic information.

### getDenominator
    public final EInteger getDenominator()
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
    public static ERational Create(int numeratorSmall, int denominatorSmall)
Creates a rational number with the given numerator and denominator.

**Parameters:**

* <code>numeratorSmall</code> - A 32-bit signed integer.

* <code>denominatorSmall</code> - A 32-bit signed integer. (2).

**Returns:**

* An arbitrary-precision rational number.

### Create
    public static ERational Create(EInteger numerator, EInteger denominator)
Creates a rational number with the given numerator and denominator.

**Parameters:**

* <code>numerator</code> - An arbitrary-precision integer.

* <code>denominator</code> - Another arbitrary-precision integer.

**Returns:**

* An arbitrary-precision rational number.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object. The result can be Infinity,
 NaN, or sNaN (with a minus sign before it for negative values), or a
 number of the following form: [-]numerator/denominator.

### FromEInteger
    public static ERational FromEInteger(EInteger bigint)
Converts an arbitrary-precision integer to a rational number.

**Parameters:**

* <code>bigint</code> - An arbitrary-precision integer.

**Returns:**

* The exact value of the integer as a rational number.

### ToExtendedDecimal
    public EDecimal ToExtendedDecimal()
Converts this rational number to a decimal number.

**Returns:**

* The exact value of the rational number, or not-a-number (NaN) if the
 result can't be exact because it has a nonterminating decimal
 expansion.

### FromSingle
    public static ERational FromSingle(float flt)
Converts a 32-bit floating-point number to a rational number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the number to a
 string.

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.

**Returns:**

* A rational number with the same value as <code>flt</code>.

### FromDouble
    public static ERational FromDouble(double flt)
Converts a 64-bit floating-point number to a rational number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the number to a
 string.

**Parameters:**

* <code>flt</code> - A 64-bit floating-point number.

**Returns:**

* A rational number with the same value as <code>flt</code>.

### CreateNaN
    public static ERational CreateNaN(EInteger diag)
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
    public static ERational CreateNaN(EInteger diag, boolean signaling, boolean negative)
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
    public static ERational FromExtendedFloat(EFloat ef)
Not documented yet.

**Parameters:**

* <code>ef</code> - An arbitrary-precision binary float.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>ef</code> is null.

### FromExtendedDecimal
    public static ERational FromExtendedDecimal(EDecimal ef)
Converts an arbitrary-precision decimal number to a rational number.

**Parameters:**

* <code>ef</code> - An arbitrary-precision decimal number.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>ef</code> is null.

### ToExtendedDecimal
    public EDecimal ToExtendedDecimal(EContext ctx)
Converts this rational number to a decimal number and rounds the result to
 the given precision.

**Parameters:**

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision decimal.

### ToExtendedDecimalExactIfPossible
    public EDecimal ToExtendedDecimalExactIfPossible(EContext ctx)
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
    public EFloat ToExtendedFloat()
Converts this rational number to a binary number.

**Returns:**

* The exact value of the rational number, or not-a-number (NaN) if the
 result can't be exact because it has a nonterminating binary
 expansion.

### ToExtendedFloat
    public EFloat ToExtendedFloat(EContext ctx)
Converts this rational number to a binary number and rounds the result to
 the given precision.

**Parameters:**

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision binary float.

### ToExtendedFloatExactIfPossible
    public EFloat ToExtendedFloatExactIfPossible(EContext ctx)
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

### ToEInteger
    public EInteger ToEInteger()
Converts this value to an arbitrary-precision integer. Any fractional part
 in this value will be discarded when converting to an
 arbitrary-precision integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

### ToEIntegerExact
    public EInteger ToEIntegerExact()
Converts this value to an arbitrary-precision integer, checking whether the
 value is an exact integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

* <code>ArithmeticException</code> - This object's value is not an exact integer.

### FromInt32
    public static ERational FromInt32(int smallint)
Not documented yet.

**Parameters:**

* <code>smallint</code> - The parameter <code>smallint</code> is not documented yet.

**Returns:**

* An ERational object.

### FromInt64
    public static ERational FromInt64(long longInt)
Not documented yet.

**Parameters:**

* <code>longInt</code> - The parameter <code>longInt</code> is not documented yet.

**Returns:**

* An ERational object.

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
    public ERational Abs()
Not documented yet.

**Returns:**

* An ERational object.

### Negate
    public ERational Negate()
Not documented yet.

**Returns:**

* An ERational object.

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
    public int compareTo(ERational other)
Compares an arbitrary-precision rational number with this instance.

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;ERational&gt;</code>

**Parameters:**

* <code>other</code> - An arbitrary-precision rational number.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

### CompareToBinary
    public int CompareToBinary(EFloat other)
Compares an arbitrary-precision binary float with this instance.

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

### CompareToDecimal
    public int CompareToDecimal(EDecimal other)
Compares an arbitrary-precision decimal number with this instance.

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

### equals
    public boolean equals(ERational other)
Not documented yet.

**Parameters:**

* <code>other</code> - The parameter <code>other</code> is not documented yet.

**Returns:**

* A Boolean object.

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
    public ERational Add(ERational otherValue)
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
    public ERational Subtract(ERational otherValue)
Subtracts an arbitrary-precision rational number from this instance.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Multiply
    public ERational Multiply(ERational otherValue)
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
    public ERational Divide(ERational otherValue)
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
    public ERational Remainder(ERational otherValue)
Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision rational number.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The remainder of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.
