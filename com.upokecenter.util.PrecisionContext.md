# com.upokecenter.util.PrecisionContext

    public class PrecisionContext extends Object

<p><b>This class is largely obsolete. It will be replaced by a new version
 of this class in a different namespace/package and library, called
 <code>PeterO.Numbers.EContext</code> in the <code>PeterO.EContext</code> library
 (in .NET), or <code>com.upokecenter.numbers.EFloat</code> in the <code>com.github.peteroupc/numbers</code>
 artifact (in Java).</b></p> Contains parameters for controlling the
 precision, rounding, and exponent range of arbitrary-precision
 numbers.

## Fields

* `static PrecisionContext Basic`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext BigDecimalJava`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Binary128`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Binary16`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Binary32`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Binary64`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext CliDecimal`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Decimal128`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Decimal32`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Decimal64`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagClamped`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagDivideByZero`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagInexact`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagInvalid`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagLostDigits`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagOverflow`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagRounded`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagSubnormal`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static int FlagUnderflow`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext JavaBigDecimal`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext Unlimited`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.

## Constructors

* `PrecisionContext(int precision,
                Rounding rounding,
                int exponentMinSmall,
                int exponentMaxSmall,
                boolean clampNormalExponents)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.

## Methods

* `PrecisionContext Copy()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean ExponentWithinRange(BigInteger exponent)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext ForPrecision(int precision)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext ForPrecisionAndRounding(int precision,
                       Rounding rounding)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `static PrecisionContext ForRounding(Rounding rounding)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean getAdjustExponent()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean getClampNormalExponents()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger getEMax()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger getEMin()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `int getFlags()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean getHasExponentRange()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean getHasFlags()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean getHasMaxPrecision()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `BigInteger getPrecision()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `Rounding getRounding()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `int getTraps()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean isPrecisionInBits()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `boolean isSimplified()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `void setFlags(int value)`<br>
* `String toString()`<br>
 Gets a string representation of this object.
* `PrecisionContext WithAdjustExponent(boolean adjustExponent)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithBigExponentRange(BigInteger exponentMin,
                    BigInteger exponentMax)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithBigPrecision(BigInteger bigintPrecision)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithBlankFlags()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithExponentClamp(boolean clamp)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithExponentRange(int exponentMinSmall,
                 int exponentMaxSmall)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithNoFlags()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithPrecision(int precision)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithPrecisionInBits(boolean isPrecisionBits)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithRounding(Rounding rounding)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithSimplified(boolean simplified)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithTraps(int traps)`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.
* `PrecisionContext WithUnlimitedExponents()`<br>
 Deprecated.
Use EContext from PeterO.Numbers/com.upokecenter.numbers.
 Use EContext from PeterO.Numbers/com.upokecenter.numbers.

## Field Details

### FlagClamped
    @Deprecated public static final int FlagClamped
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagDivideByZero
    @Deprecated public static final int FlagDivideByZero
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagInexact
    @Deprecated public static final int FlagInexact
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagInvalid
    @Deprecated public static final int FlagInvalid
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagLostDigits
    @Deprecated public static final int FlagLostDigits
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagOverflow
    @Deprecated public static final int FlagOverflow
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagRounded
    @Deprecated public static final int FlagRounded
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagSubnormal
    @Deprecated public static final int FlagSubnormal
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### FlagUnderflow
    @Deprecated public static final int FlagUnderflow
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Basic
    @Deprecated public static final PrecisionContext Basic
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### BigDecimalJava
    @Deprecated public static final PrecisionContext BigDecimalJava
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Binary128
    @Deprecated public static final PrecisionContext Binary128
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Binary16
    @Deprecated public static final PrecisionContext Binary16
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Binary32
    @Deprecated public static final PrecisionContext Binary32
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Binary64
    @Deprecated public static final PrecisionContext Binary64
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### CliDecimal
    @Deprecated public static final PrecisionContext CliDecimal
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Decimal128
    @Deprecated public static final PrecisionContext Decimal128
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Decimal32
    @Deprecated public static final PrecisionContext Decimal32
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Decimal64
    @Deprecated public static final PrecisionContext Decimal64
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### JavaBigDecimal
    @Deprecated public static final PrecisionContext JavaBigDecimal
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
### Unlimited
    @Deprecated public static final PrecisionContext Unlimited
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>
## Method Details

### getAdjustExponent
    @Deprecated public final boolean getAdjustExponent()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* <code>true</code> if the EMax and EMin properties refer to the number's
 Exponent property adjusted to the number's precision, or just the
 number's Exponent property; otherwise, <code>false</code>.. The default
 value is true, meaning that EMax and EMin refer to the adjusted
 exponent. Setting this value to false (using WithAdjustExponent) is
 useful for modeling floating point representations with an integer
 mantissa and an integer exponent, such as Java's BigDecimal. true if
 the EMax and EMin properties refer to the number's Exponent property
 adjusted to the number's precision, or false if they refer to just
 the number's Exponent property.

### getClampNormalExponents
    @Deprecated public final boolean getClampNormalExponents()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* If true, a converted number's Exponent property will not be higher
 than EMax + 1 - Precision.

### getEMax
    @Deprecated public final BigInteger getEMax()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The highest exponent possible when a converted number is expressed
 in scientific notation with one digit before the decimal point. For
 example, with a precision of 3 and an EMax of 100, the maximum value
 possible is 9.99E + 100. (This is not the same as the highest
 possible Exponent property.) If HasExponentRange is false, this value
 will be 0.

### getEMin
    @Deprecated public final BigInteger getEMin()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The lowest exponent possible when a converted number is expressed in
 scientific notation with one digit before the decimal point.

### getFlags
    @Deprecated public final int getFlags()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The flags that are set from converting numbers according to this
 precision context. If HasFlags is false, this value will be 0.

### setFlags
    public final void setFlags(int value)
### getHasExponentRange
    @Deprecated public final boolean getHasExponentRange()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* <code>true</code> if this context defines a minimum and maximum exponent;
 otherwise, <code>false</code>.. If false, converted exponents can have any
 exponent and operations can't cause overflow or underflow. .

### getHasFlags
    @Deprecated public final boolean getHasFlags()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* true if this context has a mutable Flags field; otherwise, false .

### getHasMaxPrecision
    @Deprecated public final boolean getHasMaxPrecision()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* <code>true</code> if this context defines a maximum precision; otherwise,
 <code>false</code>. true if this context defines a maximum precision;
 otherwise, false .

### isPrecisionInBits
    @Deprecated public final boolean isPrecisionInBits()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* <code>true</code> if this context's Precision property is in bits, rather
 than digits; otherwise, <code>false</code>.. The default is false. true if
 this context's Precision property is in bits, rather than digits;
 otherwise, false. The default is false.

### isSimplified
    @Deprecated public final boolean isSimplified()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* true if a "simplified" arithmetic will be used; otherwise, false.

### getPrecision
    @Deprecated public final BigInteger getPrecision()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The maximum length of a converted number in digits, ignoring the
 decimal point and exponent.

### getRounding
    @Deprecated public final Rounding getRounding()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The desired rounding mode when converting numbers that can't be
 represented in the given precision and exponent range.

### getTraps
    @Deprecated public final int getTraps()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* The traps that are set for each flag in the context.

### ForPrecision
    @Deprecated public static PrecisionContext ForPrecision(int precision)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>precision</code> - Maximum number of digits (precision).

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### ForPrecisionAndRounding
    @Deprecated public static PrecisionContext ForPrecisionAndRounding(int precision, Rounding rounding)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>precision</code> - Maximum number of digits (precision).

* <code>rounding</code> - An ERounding object.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### ForRounding
    @Deprecated public static PrecisionContext ForRounding(Rounding rounding)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>rounding</code> - The rounding mode for the new precision context.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### Copy
    @Deprecated public PrecisionContext Copy()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### ExponentWithinRange
    @Deprecated public boolean ExponentWithinRange(BigInteger exponent)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>exponent</code> - An arbitrary-precision integer indicating the desired
 exponent.

**Returns:**

* true if a number can have the given Exponent property under this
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
    @Deprecated public PrecisionContext WithAdjustExponent(boolean adjustExponent)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>adjustExponent</code> - The new value of the "AdjustExponent" property for the
 copy.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithBigExponentRange
    @Deprecated public PrecisionContext WithBigExponentRange(BigInteger exponentMin, BigInteger exponentMax)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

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
    @Deprecated public PrecisionContext WithBigPrecision(BigInteger bigintPrecision)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>bigintPrecision</code> - Desired maximum number of digits a number can have.
 If 0, the number of digits is unlimited.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintPrecision</code>
 is null.

### WithBlankFlags
    @Deprecated public PrecisionContext WithBlankFlags()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithExponentClamp
    @Deprecated public PrecisionContext WithExponentClamp(boolean clamp)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>clamp</code> - Desired value for ClampNormalExponents.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithExponentRange
    @Deprecated public PrecisionContext WithExponentRange(int exponentMinSmall, int exponentMaxSmall)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>exponentMinSmall</code> - Desired minimum exponent (EMin).

* <code>exponentMaxSmall</code> - Desired maximum exponent (EMax).

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithNoFlags
    @Deprecated public PrecisionContext WithNoFlags()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithPrecision
    @Deprecated public PrecisionContext WithPrecision(int precision)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>precision</code> - Desired maximum number of digits a number can have. If 0,
 the number of digits is unlimited.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithPrecisionInBits
    @Deprecated public PrecisionContext WithPrecisionInBits(boolean isPrecisionBits)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>isPrecisionBits</code> - The new value of the "IsPrecisionInBits" property for
 the copy.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithRounding
    @Deprecated public PrecisionContext WithRounding(Rounding rounding)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>rounding</code> - Desired value of the Rounding property.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithSimplified
    @Deprecated public PrecisionContext WithSimplified(boolean simplified)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>simplified</code> - The new value of the "IsSimplified" property for the copy.

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithTraps
    @Deprecated public PrecisionContext WithTraps(int traps)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Parameters:**

* <code>traps</code> - Flags representing the traps to enable. See the property
 "Traps".

**Returns:**

* A context object for arbitrary-precision arithmetic settings.

### WithUnlimitedExponents
    @Deprecated public PrecisionContext WithUnlimitedExponents()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Use EContext from PeterO.Numbers/com.upokecenter.numbers.</span>

**Returns:**

* A context object for arbitrary-precision arithmetic settings.
