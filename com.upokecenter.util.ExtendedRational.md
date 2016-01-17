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
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational NegativeInfinity`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational NegativeZero`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational One`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational PositiveInfinity`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational SignalingNaN`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational Ten`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational Zero`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.

## Constructors

* `ExtendedRational(BigInteger numerator,
                BigInteger denominator)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.

## Methods

* `ExtendedRational Abs()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedRational Add(ExtendedRational otherValue)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `int compareTo(ExtendedRational other)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `int CompareToBinary(ExtendedFloat other)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `int CompareToDecimal(ExtendedDecimal other)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational Create(BigInteger numerator,
      BigInteger denominator)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational Create(int numeratorSmall,
      int denominatorSmall)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational CreateNaN(BigInteger diag)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational CreateNaN(BigInteger diag,
         boolean signaling,
         boolean negative)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedRational Divide(ExtendedRational otherValue)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean equals(ExtendedRational other)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean equals(Object obj)`<br>
 Determines whether this object and another object are equal.
* `static ExtendedRational FromBigInteger(BigInteger bigint)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational FromDouble(double flt)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational FromExtendedDecimal(ExtendedDecimal ef)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational FromExtendedFloat(ExtendedFloat ef)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational FromInt32(int smallint)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational FromInt64(long longInt)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `static ExtendedRational FromSingle(float flt)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger getDenominator()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger getNumerator()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger getUnsignedNumerator()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `int hashCode()`<br>
 Returns the hash code for this instance.
* `boolean isFinite()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean IsInfinity()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean IsNaN()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean isNegative()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean IsNegativeInfinity()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean IsPositiveInfinity()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean IsQuietNaN()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean IsSignalingNaN()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `boolean isZero()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedRational Multiply(ExtendedRational otherValue)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedRational Negate()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedRational Remainder(ExtendedRational otherValue)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `int signum()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedRational Subtract(ExtendedRational otherValue)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger ToBigInteger()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger ToBigIntegerExact()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `double ToDouble()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedDecimal ToExtendedDecimal()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedDecimal ToExtendedDecimal(PrecisionContext ctx)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedDecimal ToExtendedDecimalExactIfPossible(PrecisionContext ctx)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedFloat ToExtendedFloat()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedFloat ToExtendedFloat(PrecisionContext ctx)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `ExtendedFloat ToExtendedFloatExactIfPossible(PrecisionContext ctx)`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `float ToSingle()`<br>
 Deprecated.
Use ERational from PeterO.Numbers/com.upokecenter.numbers.
 Use ERational from PeterO.Numbers/com.upokecenter.numbers.
* `String toString()`<br>
 Converts this object to a text string.

## Field Details

### NaN
    @Deprecated public static final ExtendedRational NaN
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### SignalingNaN
    @Deprecated public static final ExtendedRational SignalingNaN
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### PositiveInfinity
    @Deprecated public static final ExtendedRational PositiveInfinity
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### NegativeInfinity
    @Deprecated public static final ExtendedRational NegativeInfinity
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### Zero
    @Deprecated public static final ExtendedRational Zero
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### NegativeZero
    @Deprecated public static final ExtendedRational NegativeZero
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### One
    @Deprecated public static final ExtendedRational One
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
### Ten
    @Deprecated public static final ExtendedRational Ten
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>
## Method Details

### getNumerator
    @Deprecated public final BigInteger getNumerator()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* This object's numerator. If this object is a not-a-number value,
 returns the diagnostic information (which will be negative if this
 object is negative).

### getUnsignedNumerator
    @Deprecated public final BigInteger getUnsignedNumerator()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* This object's numerator. If this object is a not-a-number value,
 returns the diagnostic information.

### getDenominator
    @Deprecated public final BigInteger getDenominator()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public static ExtendedRational Create(int numeratorSmall, int denominatorSmall)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>numeratorSmall</code> - A 32-bit signed integer.

* <code>denominatorSmall</code> - A 32-bit signed integer. (2).

**Returns:**

* An arbitrary-precision rational number.

### Create
    @Deprecated public static ExtendedRational Create(BigInteger numerator, BigInteger denominator)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public static ExtendedRational FromBigInteger(BigInteger bigint)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>bigint</code> - An arbitrary-precision integer.

**Returns:**

* The exact value of the integer as a rational number.

### ToExtendedDecimal
    @Deprecated public ExtendedDecimal ToExtendedDecimal()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The exact value of the rational number, or not-a-number (NaN) if the
 result can't be exact because it has a nonterminating decimal
 expansion.

### FromSingle
    @Deprecated public static ExtendedRational FromSingle(float flt)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.

**Returns:**

* A rational number with the same value as <code>flt</code>.

### FromDouble
    @Deprecated public static ExtendedRational FromDouble(double flt)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>flt</code> - A 64-bit floating-point number.

**Returns:**

* A rational number with the same value as <code>flt</code>.

### CreateNaN
    @Deprecated public static ExtendedRational CreateNaN(BigInteger diag)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>diag</code> is less than 0.

### CreateNaN
    @Deprecated public static ExtendedRational CreateNaN(BigInteger diag, boolean signaling, boolean negative)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public static ExtendedRational FromExtendedFloat(ExtendedFloat ef)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>ef</code> - An arbitrary-precision binary float.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>ef</code> is null.

### FromExtendedDecimal
    @Deprecated public static ExtendedRational FromExtendedDecimal(ExtendedDecimal ef)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>ef</code> - An arbitrary-precision decimal number.

**Returns:**

* An arbitrary-precision rational number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>ef</code> is null.

### ToExtendedDecimal
    @Deprecated public ExtendedDecimal ToExtendedDecimal(PrecisionContext ctx)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision decimal.

### ToExtendedDecimalExactIfPossible
    @Deprecated public ExtendedDecimal ToExtendedDecimalExactIfPossible(PrecisionContext ctx)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public ExtendedFloat ToExtendedFloat()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The exact value of the rational number, or not-a-number (NaN) if the
 result can't be exact because it has a nonterminating binary
 expansion.

### ToExtendedFloat
    @Deprecated public ExtendedFloat ToExtendedFloat(PrecisionContext ctx)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision binary float.

### ToExtendedFloatExactIfPossible
    @Deprecated public ExtendedFloat ToExtendedFloatExactIfPossible(PrecisionContext ctx)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public final boolean isFinite()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object is finite (not infinity or NaN); otherwise,
 false.

### ToBigInteger
    @Deprecated public BigInteger ToBigInteger()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

### ToBigIntegerExact
    @Deprecated public BigInteger ToBigIntegerExact()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

* <code>ArithmeticException</code> - This object's value is not an exact integer.

### FromInt32
    @Deprecated public static ExtendedRational FromInt32(int smallint)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>smallint</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision rational number.

### FromInt64
    @Deprecated public static ExtendedRational FromInt64(long longInt)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>longInt</code> - A 64-bit signed integer.

**Returns:**

* An arbitrary-precision rational number.

### ToDouble
    @Deprecated public double ToDouble()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The closest 64-bit floating-point number to this value. The return
 value can be positive infinity or negative infinity if this value
 exceeds the range of a 64-bit floating point number.

### ToSingle
    @Deprecated public float ToSingle()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The closest 32-bit floating-point number to this value. The return
 value can be positive infinity or negative infinity if this value
 exceeds the range of a 32-bit floating point number.

### Abs
    @Deprecated public ExtendedRational Abs()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* An arbitrary-precision rational number.

### Negate
    @Deprecated public ExtendedRational Negate()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The negated form of this rational number.

### isZero
    @Deprecated public final boolean isZero()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object's value equals 0; otherwise, false.

### signum
    @Deprecated public final int signum()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* Zero if this value is zero or negative zero; -1 if this value is
 less than 0; and 1 if this value is greater than 0.

### compareTo
    @Deprecated public int compareTo(ExtendedRational other)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public int CompareToBinary(ExtendedFloat other)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### CompareToDecimal
    @Deprecated public int CompareToDecimal(ExtendedDecimal other)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### equals
    @Deprecated public boolean equals(ExtendedRational other)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>other</code> - An arbitrary-precision rational number.

**Returns:**

* A Boolean object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### IsNegativeInfinity
    @Deprecated public boolean IsNegativeInfinity()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object is negative infinity; otherwise, false.

### IsPositiveInfinity
    @Deprecated public boolean IsPositiveInfinity()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object is positive infinity; otherwise, false.

### IsNaN
    @Deprecated public boolean IsNaN()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object is a not-a-number value; otherwise, false.

### isNegative
    @Deprecated public final boolean isNegative()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object's value is negative; otherwise, false.

### IsInfinity
    @Deprecated public boolean IsInfinity()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object's value is infinity; otherwise, false.

### IsQuietNaN
    @Deprecated public boolean IsQuietNaN()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object is a quiet not-a-number value; otherwise, false.

### IsSignalingNaN
    @Deprecated public boolean IsSignalingNaN()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* True if this object is a signaling not-a-number value (which causes
 an error if the value is passed to any arithmetic operation in this
 class); otherwise, false.

### Add
    @Deprecated public ExtendedRational Add(ExtendedRational otherValue)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>otherValue</code> - Another arbitrary-precision rational number.

**Returns:**

* The sum of the two numbers. Returns not-a-number (NaN) if either
 operand is NaN.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Subtract
    @Deprecated public ExtendedRational Subtract(ExtendedRational otherValue)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Multiply
    @Deprecated public ExtendedRational Multiply(ExtendedRational otherValue)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The product of the two numbers.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Divide
    @Deprecated public ExtendedRational Divide(ExtendedRational otherValue)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The quotient of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Remainder
    @Deprecated public ExtendedRational Remainder(ExtendedRational otherValue)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use ERational from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision rational number.

**Returns:**

* The remainder of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.
