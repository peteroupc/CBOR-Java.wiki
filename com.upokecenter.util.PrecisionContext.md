# com.upokecenter.util.PrecisionContext

    public class PrecisionContext extends Object

Contains parameters for controlling the precision, rounding, and exponent
 range of arbitrary-precision numbers.

## Fields

* `static PrecisionContext Basic`<br>
 Basic precision context, 9 digits precision, rounding mode half-up,
 unlimited exponent range.
* `static PrecisionContext BigDecimalJava`<br>
 Precision context for Java's BigDecimal format.
* `static PrecisionContext Binary128`<br>
 Precision context for the IEEE-754-2008 binary128 format, 113 bits
 precision.
* `static PrecisionContext Binary16`<br>
 Precision context for the IEEE-754-2008 binary16 format, 11 bits precision.
* `static PrecisionContext Binary32`<br>
 Precision context for the IEEE-754-2008 binary32 format, 24 bits precision.
* `static PrecisionContext Binary64`<br>
 Precision context for the IEEE-754-2008 binary64 format, 53 bits precision.
* `static PrecisionContext CliDecimal`<br>
 Precision context for the Common Language Infrastructure (.NET Framework)
 decimal format, 96 bits precision, and a valid exponent range of -28
 to 0.
* `static PrecisionContext Decimal128`<br>
 Precision context for the IEEE-754-2008 decimal128 format.
* `static PrecisionContext Decimal32`<br>
 Precision context for the IEEE-754-2008 decimal32 format.
* `static PrecisionContext Decimal64`<br>
 Precision context for the IEEE-754-2008 decimal64 format.
* `static int FlagClamped`<br>
 Signals that the exponent was adjusted to fit the exponent range.
* `static int FlagDivideByZero`<br>
 Signals a division of a nonzero number by zero.
* `static int FlagInexact`<br>
 Signals that the result was rounded to a different mathematical value, but
 as close as possible to the original.
* `static int FlagInvalid`<br>
 Signals an invalid operation.
* `static int FlagLostDigits`<br>
 Signals that an operand was rounded to a different mathematical value before
 an operation.
* `static int FlagOverflow`<br>
 Signals that the result is non-zero and the exponent is higher than the
 highest exponent allowed.
* `static int FlagRounded`<br>
 Signals that the result was rounded to fit the precision; either the value
 or the exponent may have changed from the original.
* `static int FlagSubnormal`<br>
 Signals that the result's exponent, before rounding, is lower than the
 lowest exponent allowed.
* `static int FlagUnderflow`<br>
 Signals that the result's exponent, before rounding, is lower than the
 lowest exponent allowed, and the result was rounded to a different
 mathematical value, but as close as possible to the original.
* `static PrecisionContext JavaBigDecimal`<br>
 Deprecated.
This context had the wrong settings in previous versions. Use BigDecimalJava
 instead.
 This context had the wrong settings in previous versions. Use BigDecimalJava
 instead.
* `static PrecisionContext Unlimited`<br>
 No specific limit on precision.

## Constructors

* `PrecisionContext(int precision,
                Rounding rounding,
                int exponentMinSmall,
                int exponentMaxSmall,
                boolean clampNormalExponents)`<br>
 Initializes a new instance of the
 class.

## Methods

* `PrecisionContext Copy()`<br>
 Initializes a new PrecisionContext that is a copy of another
 PrecisionContext.
* `boolean ExponentWithinRange(BigInteger exponent)`<br>
 Determines whether a number can have the given Exponent property under this
 precision context.
* `static PrecisionContext ForPrecision(int precision)`<br>
 Creates a new precision context using the given maximum number of digits, an
 unlimited exponent range, and the HalfUp rounding mode.
* `static PrecisionContext ForPrecisionAndRounding(int precision,
                       Rounding rounding)`<br>
 Creates a new PrecisionContext object initialized with an unlimited exponent
 range, and the given rounding mode and maximum precision.
* `static PrecisionContext ForRounding(Rounding rounding)`<br>
 Creates a new PrecisionContext object initialized with an unlimited
 precision, an unlimited exponent range, and the given rounding mode.
* `boolean getAdjustExponent()`<br>
 Gets a value indicating whether the EMax and EMin properties refer to the
 number's Exponent property adjusted to the number's precision, or
 just the number's Exponent property.
* `boolean getClampNormalExponents()`<br>
 Gets a value indicating whether a converted number's Exponent property
 will not be higher than EMax + 1 - Precision.
* `BigInteger getEMax()`<br>
 Gets the highest exponent possible when a converted number is expressed in
 scientific notation with one digit before the decimal point.
* `BigInteger getEMin()`<br>
 Gets the lowest exponent possible when a converted number is expressed in
 scientific notation with one digit before the decimal point.
* `int getFlags()`<br>
 Gets the flags that are set from converting numbers according to this
 precision context.
* `boolean getHasExponentRange()`<br>
 Gets a value indicating whether this context defines a minimum and maximum
 exponent.
* `boolean getHasFlags()`<br>
 Gets a value indicating whether this context has a mutable Flags field.
* `boolean getHasMaxPrecision()`<br>
 Gets a value indicating whether this context defines a maximum precision.
* `BigInteger getPrecision()`<br>
 Gets the maximum length of a converted number in digits, ignoring the
 decimal point and exponent.
* `Rounding getRounding()`<br>
 Gets the desired rounding mode when converting numbers that can't be
 represented in the given precision and exponent range.
* `int getTraps()`<br>
 Gets the traps that are set for each flag in the context.
* `boolean isPrecisionInBits()`<br>
 Gets a value indicating whether this context's Precision property is in
 bits, rather than digits.
* `boolean isSimplified()`<br>
 Gets a value indicating whether to use a "simplified" arithmetic.
* `void setFlags(int value)`<br>
* `String toString()`<br>
 Gets a string representation of this object.
* `PrecisionContext WithAdjustExponent(boolean adjustExponent)`<br>
 Copies this PrecisionContext and sets the copy's "AdjustExponent" property
 to the given value.
* `PrecisionContext WithBigExponentRange(BigInteger exponentMin,
                    BigInteger exponentMax)`<br>
 Copies this precision context and sets the copy's exponent range.
* `PrecisionContext WithBigPrecision(BigInteger bigintPrecision)`<br>
 Copies this PrecisionContext and gives it a particular precision value.
* `PrecisionContext WithBlankFlags()`<br>
 Copies this PrecisionContext with HasFlags set to true and a Flags value of
 0.
* `PrecisionContext WithExponentClamp(boolean clamp)`<br>
 Copies this precision context and sets the copy's
 "ClampNormalExponents" flag to the given value.
* `PrecisionContext WithExponentRange(int exponentMinSmall,
                 int exponentMaxSmall)`<br>
 Copies this precision context and sets the copy's exponent range.
* `PrecisionContext WithNoFlags()`<br>
 Copies this PrecisionContext with HasFlags set to false and a Flags value of
 0.
* `PrecisionContext WithPrecision(int precision)`<br>
 Copies this PrecisionContext and gives it a particular precision value.
* `PrecisionContext WithPrecisionInBits(boolean isPrecisionBits)`<br>
 Copies this PrecisionContext and sets the copy's "IsPrecisionInBits"
 property to the given value.
* `PrecisionContext WithRounding(Rounding rounding)`<br>
 Copies this PrecisionContext with the specified rounding mode.
* `PrecisionContext WithSimplified(boolean simplified)`<br>
 Copies this PrecisionContext and sets the copy's "IsSimplified" property to
 the given value.
* `PrecisionContext WithTraps(int traps)`<br>
 Copies this PrecisionContext with Traps set to the given value.
* `PrecisionContext WithUnlimitedExponents()`<br>
 Copies this PrecisionContext with an unlimited exponent range.

## Field Details

### FlagClamped
    public static final int FlagClamped
Signals that the exponent was adjusted to fit the exponent range.
### FlagDivideByZero
    public static final int FlagDivideByZero
Signals a division of a nonzero number by zero.
### FlagInexact
    public static final int FlagInexact
Signals that the result was rounded to a different mathematical value, but
 as close as possible to the original.
### FlagInvalid
    public static final int FlagInvalid
Signals an invalid operation.
### FlagLostDigits
    public static final int FlagLostDigits
Signals that an operand was rounded to a different mathematical value before
 an operation.
### FlagOverflow
    public static final int FlagOverflow
Signals that the result is non-zero and the exponent is higher than the
 highest exponent allowed.
### FlagRounded
    public static final int FlagRounded
Signals that the result was rounded to fit the precision; either the value
 or the exponent may have changed from the original.
### FlagSubnormal
    public static final int FlagSubnormal
Signals that the result&#x27;s exponent, before rounding, is lower than the
 lowest exponent allowed.
### FlagUnderflow
    public static final int FlagUnderflow
Signals that the result&#x27;s exponent, before rounding, is lower than the
 lowest exponent allowed, and the result was rounded to a different
 mathematical value, but as close as possible to the original.
### Basic
    public static final PrecisionContext Basic
Basic precision context, 9 digits precision, rounding mode half-up,
 unlimited exponent range. The default rounding mode is HalfUp.
### BigDecimalJava
    public static final PrecisionContext BigDecimalJava
Precision context for Java's BigDecimal format. The default rounding mode is
 HalfUp.
### Binary128
    public static final PrecisionContext Binary128
Precision context for the IEEE-754-2008 binary128 format, 113 bits
 precision. The default rounding mode is HalfEven.
### Binary16
    public static final PrecisionContext Binary16
Precision context for the IEEE-754-2008 binary16 format, 11 bits precision.
 The default rounding mode is HalfEven.
### Binary32
    public static final PrecisionContext Binary32
Precision context for the IEEE-754-2008 binary32 format, 24 bits precision.
 The default rounding mode is HalfEven.
### Binary64
    public static final PrecisionContext Binary64
Precision context for the IEEE-754-2008 binary64 format, 53 bits precision.
 The default rounding mode is HalfEven.
### CliDecimal
    public static final PrecisionContext CliDecimal
Precision context for the Common Language Infrastructure (.NET Framework)
 decimal format, 96 bits precision, and a valid exponent range of -28
 to 0. The default rounding mode is HalfEven.
### Decimal128
    public static final PrecisionContext Decimal128
Precision context for the IEEE-754-2008 decimal128 format. The default
 rounding mode is HalfEven.
### Decimal32
    public static final PrecisionContext Decimal32
Precision context for the IEEE-754-2008 decimal32 format. The default
 rounding mode is HalfEven.
### Decimal64
    public static final PrecisionContext Decimal64
Precision context for the IEEE-754-2008 decimal64 format. The default
 rounding mode is HalfEven.
### JavaBigDecimal
    @Deprecated public static final PrecisionContext JavaBigDecimal
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>This context had the wrong settings in previous versions. Use BigDecimalJava
 instead.</span>
### Unlimited
    public static final PrecisionContext Unlimited
No specific limit on precision. Rounding mode HalfUp.
## Method Details

### getAdjustExponent
    public final boolean getAdjustExponent()
Gets a value indicating whether the EMax and EMin properties refer to the
 number's Exponent property adjusted to the number's precision, or
 just the number's Exponent property. The default value is true,
 meaning that EMax and EMin refer to the adjusted exponent. Setting
 this value to false (using WithAdjustExponent) is useful for modeling
 floating point representations with an integer mantissa and an
 integer exponent, such as Java's BigDecimal.

**Returns:**

* True if the EMax and EMin properties refer to the number's Exponent
 property adjusted to the number's precision, or false if they refer
 to just the number's Exponent property.

### getClampNormalExponents
    public final boolean getClampNormalExponents()
Gets a value indicating whether a converted number&#x27;s Exponent property
 will not be higher than EMax + 1 - Precision. If a number&#x27;s
 exponent is higher than that value, but not high enough to cause
 overflow, the exponent is clamped to that value and enough zeros are
 added to the number&#x27;s mantissa to account for the adjustment. If
 HasExponentRange is false, this value is always false.

**Returns:**

* If true, a converted number's Exponent property will not be higher
 than EMax + 1 - Precision.

### getEMax
    public final BigInteger getEMax()
Gets the highest exponent possible when a converted number is expressed in
 scientific notation with one digit before the decimal point. For
 example, with a precision of 3 and an EMax of 100, the maximum value
 possible is 9.99E + 100. (This is not the same as the highest
 possible Exponent property.) If HasExponentRange is false, this value
 will be 0.

**Returns:**

* The highest exponent possible when a converted number is expressed
 in scientific notation with one digit before the decimal point. For
 example, with a precision of 3 and an EMax of 100, the maximum value
 possible is 9.99E + 100. (This is not the same as the highest
 possible Exponent property.) If HasExponentRange is false, this value
 will be 0.

### getEMin
    public final BigInteger getEMin()
Gets the lowest exponent possible when a converted number is expressed in
 scientific notation with one digit before the decimal point. For
 example, with a precision of 3 and an EMin of -100, the next value
 that comes after 0 is 0.001E-100. (If AdjustExponent is false, this
 property specifies the lowest possible Exponent property instead.) If
 HasExponentRange is false, this value will be 0.

**Returns:**

* The lowest exponent possible when a converted number is expressed in
 scientific notation with one digit before the decimal point.

### getFlags
    public final int getFlags()
Gets the flags that are set from converting numbers according to this
 precision context. If HasFlags is false, this value will be 0. This
 value is a combination of bit fields. To retrieve a particular flag,
 use the AND operation on the return value of this method. For
 example: <code>(this.getFlags() &amp; PrecisionContext.FlagInexact) != 0</code>
 returns TRUE if the Inexact flag is set.

**Returns:**

* The flags that are set from converting numbers according to this
 precision context. If HasFlags is false, this value will be 0.

### setFlags
    public final void setFlags(int value)
### getHasExponentRange
    public final boolean getHasExponentRange()
Gets a value indicating whether this context defines a minimum and maximum
 exponent. If false, converted exponents can have any exponent and
 operations can't cause overflow or underflow.

**Returns:**

* True if this context defines a minimum and maximum exponent;
 otherwise, false.

### getHasFlags
    public final boolean getHasFlags()
Gets a value indicating whether this context has a mutable Flags field.

**Returns:**

* True if this context has a mutable Flags field; otherwise, false.

### getHasMaxPrecision
    public final boolean getHasMaxPrecision()
Gets a value indicating whether this context defines a maximum precision.

**Returns:**

* True if this context defines a maximum precision; otherwise, false.

### isPrecisionInBits
    public final boolean isPrecisionInBits()
Gets a value indicating whether this context's Precision property is in
 bits, rather than digits. The default is false.

**Returns:**

* True if this context's Precision property is in bits, rather than
 digits; otherwise, false. The default is false.

### isSimplified
    public final boolean isSimplified()
Gets a value indicating whether to use a "simplified" arithmetic. In the
 simplified arithmetic, infinity, not-a-number, and subnormal numbers
 are not allowed, and negative zero is treated the same as positive
 zero. For further details, see
 <code>http://speleotrove.com/decimal/dax3274.html</code>

**Returns:**

* True if a "simplified" arithmetic will be used; otherwise, false.

### getPrecision
    public final BigInteger getPrecision()
Gets the maximum length of a converted number in digits, ignoring the
 decimal point and exponent. For example, if precision is 3, a
 converted number&#x27;s mantissa can range from 0 to 999 (up to three
 digits long). If 0, converted numbers can have any precision.

**Returns:**

* The maximum length of a converted number in digits, ignoring the
 decimal point and exponent.

### getRounding
    public final Rounding getRounding()
Gets the desired rounding mode when converting numbers that can&#x27;t be
 represented in the given precision and exponent range.

**Returns:**

* The desired rounding mode when converting numbers that can't be
 represented in the given precision and exponent range.

### getTraps
    public final int getTraps()
Gets the traps that are set for each flag in the context. Whenever a flag is
 signaled, even if HasFlags is false, and the flag's trap is enabled,
 the operation will throw a TrapException. <p>For example, if Traps
 equals FlagInexact and FlagSubnormal, a TrapException will be thrown
 if an operation's return value is not the same as the exact result
 (FlagInexact) or if the return value's exponent is lower than the
 lowest allowed (FlagSubnormal).</p>

**Returns:**

* The traps that are set for each flag in the context.

### ForPrecision
    public static PrecisionContext ForPrecision(int precision)
Creates a new precision context using the given maximum number of digits, an
 unlimited exponent range, and the HalfUp rounding mode.

**Parameters:**

* <code>precision</code> - Maximum number of digits (precision).

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### ForPrecisionAndRounding
    public static PrecisionContext ForPrecisionAndRounding(int precision, Rounding rounding)
Creates a new PrecisionContext object initialized with an unlimited exponent
 range, and the given rounding mode and maximum precision.

**Parameters:**

* <code>precision</code> - Maximum number of digits (precision).

* <code>rounding</code> - An ERounding object.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### ForRounding
    public static PrecisionContext ForRounding(Rounding rounding)
Creates a new PrecisionContext object initialized with an unlimited
 precision, an unlimited exponent range, and the given rounding mode.

**Parameters:**

* <code>rounding</code> - The rounding mode for the new precision context.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### Copy
    public PrecisionContext Copy()
Initializes a new PrecisionContext that is a copy of another
 PrecisionContext.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### ExponentWithinRange
    public boolean ExponentWithinRange(BigInteger exponent)
Determines whether a number can have the given Exponent property under this
 precision context.

**Parameters:**

* <code>exponent</code> - An arbitrary-precision integer indicating the desired
 exponent.

**Returns:**

* True if a number can have the given Exponent property under this
 precision context; otherwise, false. If this context allows unlimited
 precision, returns true for the exponent EMax and any exponent less
 than EMax.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### toString
    public String toString()
Gets a string representation of this object. Note that the format is not
 intended to be parsed and may change at any time.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object.

### WithAdjustExponent
    public PrecisionContext WithAdjustExponent(boolean adjustExponent)
Copies this PrecisionContext and sets the copy's "AdjustExponent" property
 to the given value.

**Parameters:**

* <code>adjustExponent</code> - The parameter <code>adjustExponent</code> is not documented
 yet.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithBigExponentRange
    public PrecisionContext WithBigExponentRange(BigInteger exponentMin, BigInteger exponentMax)
Copies this precision context and sets the copy's exponent range.

**Parameters:**

* <code>exponentMin</code> - Desired minimum exponent (EMin).

* <code>exponentMax</code> - Desired maximum exponent (EMax).

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponentMin</code> is
 null.

* <code>NullPointerException</code> - The parameter <code>exponentMax</code> is
 null.

### WithBigPrecision
    public PrecisionContext WithBigPrecision(BigInteger bigintPrecision)
Copies this PrecisionContext and gives it a particular precision value.

**Parameters:**

* <code>bigintPrecision</code> - The parameter <code>bigintPrecision</code> is not
 documented yet.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintPrecision</code>
 is null.

### WithBlankFlags
    public PrecisionContext WithBlankFlags()
Copies this PrecisionContext with HasFlags set to true and a Flags value of
 0.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithExponentClamp
    public PrecisionContext WithExponentClamp(boolean clamp)
Copies this precision context and sets the copy&#x27;s
 &#x22;ClampNormalExponents&#x22; flag to the given value.

**Parameters:**

* <code>clamp</code> - The parameter <code>clamp</code> is not documented yet.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithExponentRange
    public PrecisionContext WithExponentRange(int exponentMinSmall, int exponentMaxSmall)
Copies this precision context and sets the copy&#x27;s exponent range.

**Parameters:**

* <code>exponentMinSmall</code> - Desired minimum exponent (EMin).

* <code>exponentMaxSmall</code> - Desired maximum exponent (EMax).

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithNoFlags
    public PrecisionContext WithNoFlags()
Copies this PrecisionContext with HasFlags set to false and a Flags value of
 0.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithPrecision
    public PrecisionContext WithPrecision(int precision)
Copies this PrecisionContext and gives it a particular precision value.

**Parameters:**

* <code>precision</code> - Desired precision. 0 means unlimited precision.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithPrecisionInBits
    public PrecisionContext WithPrecisionInBits(boolean isPrecisionBits)
Copies this PrecisionContext and sets the copy's "IsPrecisionInBits"
 property to the given value.

**Parameters:**

* <code>isPrecisionBits</code> - The parameter <code>isPrecisionBits</code> is not
 documented yet.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithRounding
    public PrecisionContext WithRounding(Rounding rounding)
Copies this PrecisionContext with the specified rounding mode.

**Parameters:**

* <code>rounding</code> - The parameter <code>rounding</code> is not documented yet.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithSimplified
    public PrecisionContext WithSimplified(boolean simplified)
Copies this PrecisionContext and sets the copy's "IsSimplified" property to
 the given value.

**Parameters:**

* <code>simplified</code> - The parameter <code>simplified</code> is not documented yet.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithTraps
    public PrecisionContext WithTraps(int traps)
Copies this PrecisionContext with Traps set to the given value.

**Parameters:**

* <code>traps</code> - Flags representing the traps to enable. See the property
 "Traps".

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithUnlimitedExponents
    public PrecisionContext WithUnlimitedExponents()
Copies this PrecisionContext with an unlimited exponent range.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.
