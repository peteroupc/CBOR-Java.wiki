# com.upokecenter.util.ExtendedDecimal

    public final class ExtendedDecimal extends Object implements Comparable<ExtendedDecimal>

Represents an arbitrary-precision decimal floating-point number. <p><b>About
 decimal arithmetic</b></p> <p> Decimal (base-10) arithmetic, such as
 that provided by this class, is appropriate for calculations
 involving such real-world data as prices and other sums of money, tax
 rates, and measurements. These calculations often involve multiplying
 or dividing one decimal with another decimal, or performing other
 operations on decimal numbers. Many of these calculations also rely
 on rounding behavior in which the result after rounding is a decimal
 number (for example, multiplying a price by a premium rate, then
 rounding, should result in a decimal amount of money). </p> <p>On the
 other hand, most implementations of <code>float</code> and <code>double</code>,
 including in C# and Java, store numbers in a binary (base-2)
 floating-point format and use binary floating-point arithmetic. Many
 decimal numbers can't be represented exactly in binary floating-point
 format (regardless of its length). Applying binary arithmetic to
 numbers intended to be decimals can sometimes lead to unintuitive
 results, as is shown in the description for the FromDouble() method
 of this class.</p> <p><b>About ExtendedDecimal instances</b></p> <p>
 Each instance of this class consists of an integer mantissa and an
 integer exponent, both arbitrary-precision. The value of the number
 equals mantissa * 10^exponent.</p> <p>The mantissa is the value of
 the digits that make up a number, ignoring the decimal point and
 exponent. For example, in the number 2356.78, the mantissa is 235678.
 The exponent is where the "floating" decimal point of the number is
 located. A positive exponent means "move it to the right", and a
 negative exponent means "move it to the left." In the example 2,
 356.78, the exponent is -2, since it has 2 decimal places and the
 decimal point is "moved to the left by 2." Therefore, in the
 arbitrary-precision decimal representation, this number would be
 stored as 235678 * 10^-2.</p> <p>The mantissa and exponent format
 preserves trailing zeros in the number's value. This may give rise to
 multiple ways to store the same value. For example, 1.00 and 1 would
 be stored differently, even though they have the same value. In the
 first case, 100 * 10^-2 (100 with decimal point moved left by 2), and
 in the second case, 1 * 10^0 (1 with decimal point moved 0).</p>
 <p>This class also supports values for negative zero, not-a-number
 (NaN) values, and infinity. <b>Negative zero</b> is generally used
 when a negative number is rounded to 0; it has the same mathematical
 value as positive zero. <b>Infinity</b> is generally used when a
 non-zero number is divided by zero, or when a very high number can't
 be represented in a given exponent range. <b>Not-a-number</b> is
 generally used to signal errors.</p> <p>This class implements the
 General Decimal Arithmetic Specification version 1.70 (except part of
 chapter 6): <code>http://speleotrove.com/decimal/decarith.html</code></p>
 <p><b>Errors and Exceptions</b></p> <p>Passing a signaling NaN to any
 arithmetic operation shown here will signal the flag FlagInvalid and
 return a quiet NaN, even if another operand to that operation is a
 quiet NaN, unless noted otherwise.</p> <p>Passing a quiet NaN to any
 arithmetic operation shown here will return a quiet NaN, unless noted
 otherwise. Invalid operations will also return a quiet NaN, as stated
 in the individual methods.</p> <p>Unless noted otherwise, passing a
 null arbitrary-precision decimal argument to any method here will
 throw an exception.</p> <p>When an arithmetic operation signals the
 flag FlagInvalid, FlagOverflow, or FlagDivideByZero, it will not
 throw an exception too, unless the flag's trap is enabled in the
 precision context (see EContext's Traps property).</p> <p>If an
 operation requires creating an intermediate value that might be too
 big to fit in memory (or might require more than 2 gigabytes of
 memory to store -- due to the current use of a 32-bit integer
 internally as a length), the operation may signal an
 invalid-operation flag and return not-a-number (NaN). In certain rare
 cases, the compareTo method may throw OutOfMemoryError (called
 OutOfMemoryError in Java) in the same circumstances.</p>
 <p><b>Serialization</b></p> <p>An arbitrary-precision decimal value
 can be serialized (converted to a stable format) in one of the
 following ways:</p> <ul> <li>By calling the toString() method, which
 will always return distinct strings for distinct arbitrary-precision
 decimal values.</li> <li>By calling the UnsignedMantissa, Exponent,
 and IsNegative properties, and calling the IsInfinity, IsQuietNaN,
 and IsSignalingNaN methods. The return values combined will uniquely
 identify a particular arbitrary-precision decimal value.</li></ul>
 <p><b>Thread safety</b></p> <p>Instances of this class are immutable,
 so they are inherently safe for use by multiple threads. Multiple
 instances of this object with the same properties are
 interchangeable, so they should not be compared using the "=="
 operator (which only checks if each side of the operator is the same
 instance).</p> <p><b>Comparison considerations</b></p> <p>This
 class's natural ordering (under the compareTo method) is not
 consistent with the Equals method. This means that two values that
 compare as equal under the compareTo method might not be equal under
 the Equals method. The compareTo method compares the mathematical
 values of the two instances passed to it (and considers two different
 NaN values as equal), while two instances with the same mathematical
 value, but different exponents, will be considered unequal under the
 Equals method.</p>

## Fields

* `static ExtendedDecimal NaN`<br>
 A not-a-number value.
* `static ExtendedDecimal NegativeInfinity`<br>
 Negative infinity, less than any other number.
* `static ExtendedDecimal NegativeZero`<br>
 Represents the number negative zero.
* `static ExtendedDecimal One`<br>
 Represents the number 1.
* `static ExtendedDecimal PositiveInfinity`<br>
 Positive infinity, greater than any other number.
* `static ExtendedDecimal SignalingNaN`<br>
 A not-a-number value that signals an invalid operation flag when it's
 passed as an argument to any arithmetic operation in
 arbitrary-precision decimal.
* `static ExtendedDecimal Ten`<br>
 Represents the number 10.
* `static ExtendedDecimal Zero`<br>
 Represents the number 0.

## Methods

* `ExtendedDecimal Abs()`<br>
 Gets the absolute value of this object.
* `ExtendedDecimal Abs(PrecisionContext context)`<br>
 Finds the absolute value of this object (if it's negative, it becomes
 positive).
* `ExtendedDecimal Add(ExtendedDecimal otherValue)`<br>
 Adds this object and another decimal number and returns the result.
* `ExtendedDecimal Add(ExtendedDecimal otherValue,
   PrecisionContext ctx)`<br>
 Finds the sum of this object and another object.
* `int compareTo(ExtendedDecimal other)`<br>
 Compares the mathematical values of this object and another object,
 accepting NaN values.
* `int CompareToBinary(ExtendedFloat other)`<br>
 Compares an arbitrary-precision binary float with this instance.
* `ExtendedDecimal CompareToSignal(ExtendedDecimal other,
               PrecisionContext ctx)`<br>
 Compares the mathematical values of this object and another object, treating
 quiet NaN as signaling.
* `ExtendedDecimal CompareToWithContext(ExtendedDecimal other,
                    PrecisionContext ctx)`<br>
 Compares the mathematical values of this object and another object.
* `static ExtendedDecimal Create(BigInteger mantissa,
      BigInteger exponent)`<br>
 Creates a number with the value exponent*10^mantissa.
* `static ExtendedDecimal Create(int mantissaSmall,
      int exponentSmall)`<br>
 Creates a number with the value exponent*10^mantissa.
* `static ExtendedDecimal CreateNaN(BigInteger diag)`<br>
 Creates a not-a-number arbitrary-precision decimal number.
* `static ExtendedDecimal CreateNaN(BigInteger diag,
         boolean signaling,
         boolean negative,
         PrecisionContext ctx)`<br>
 Creates a not-a-number arbitrary-precision decimal number.
* `ExtendedDecimal Divide(ExtendedDecimal divisor)`<br>
 Divides this object by another decimal number and returns the result.
* `ExtendedDecimal Divide(ExtendedDecimal divisor,
      PrecisionContext ctx)`<br>
 Divides this arbitrary-precision decimal number by another
 arbitrary-precision decimal number.
* `ExtendedDecimal[] DivideAndRemainderNaturalScale(ExtendedDecimal divisor)`<br>
 Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.
* `ExtendedDecimal[] DivideAndRemainderNaturalScale(ExtendedDecimal divisor,
                              PrecisionContext ctx)`<br>
 Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.
* `ExtendedDecimal DivideToExponent(ExtendedDecimal divisor,
                BigInteger exponent,
                PrecisionContext ctx)`<br>
 Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.
* `ExtendedDecimal DivideToExponent(ExtendedDecimal divisor,
                BigInteger desiredExponent,
                Rounding rounding)`<br>
 Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.
* `ExtendedDecimal DivideToExponent(ExtendedDecimal divisor,
                long desiredExponentSmall,
                PrecisionContext ctx)`<br>
 Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.
* `ExtendedDecimal DivideToExponent(ExtendedDecimal divisor,
                long desiredExponentSmall,
                Rounding rounding)`<br>
 Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.
* `ExtendedDecimal DivideToIntegerNaturalScale(ExtendedDecimal divisor)`<br>
 Divides two arbitrary-precision decimal numbers, and returns the integer
 part of the result, rounded down, with the preferred exponent set to
 this value's exponent minus the divisor's exponent.
* `ExtendedDecimal DivideToIntegerNaturalScale(ExtendedDecimal divisor,
                           PrecisionContext ctx)`<br>
 Divides this object by another object, and returns the integer part of the
 result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.
* `ExtendedDecimal DivideToIntegerZeroScale(ExtendedDecimal divisor,
                        PrecisionContext ctx)`<br>
 Divides this object by another object, and returns the integer part of the
 result, with the exponent set to 0.
* `ExtendedDecimal DivideToSameExponent(ExtendedDecimal divisor,
                    Rounding rounding)`<br>
 Divides this object by another decimal number and returns a result with the
 same exponent as this object (the dividend).
* `boolean equals(ExtendedDecimal other)`<br>
 Determines whether this object's mantissa and exponent are equal to
 those of another object.
* `boolean equals(Object obj)`<br>
 Determines whether this object's mantissa and exponent are equal to
 those of another object and that other object is an
 arbitrary-precision decimal number.
* `ExtendedDecimal Exp(PrecisionContext ctx)`<br>
 Finds e (the base of natural logarithms) raised to the power of this
 object's value.
* `static ExtendedDecimal FromBigInteger(BigInteger bigint)`<br>
 Converts a big integer to an arbitrary precision decimal.
* `static ExtendedDecimal FromDouble(double dbl)`<br>
 Creates a decimal number from a 64-bit binary floating-point number.
* `static ExtendedDecimal FromExtendedFloat(ExtendedFloat bigfloat)`<br>
 Creates a decimal number from an arbitrary-precision binary floating-point
 number.
* `static ExtendedDecimal FromInt32(int valueSmaller)`<br>
 Creates a decimal number from a 32-bit signed integer.
* `static ExtendedDecimal FromInt64(long valueSmall)`<br>
 Creates a decimal number from a 64-bit signed integer.
* `static ExtendedDecimal FromSingle(float flt)`<br>
 Creates a decimal number from a 32-bit binary floating-point number.
* `static ExtendedDecimal FromString(String str)`<br>
 Creates a decimal number from a string that represents a number.
* `static ExtendedDecimal FromString(String str,
          int offset,
          int length)`<br>
 Creates a decimal number from a string that represents a number.
* `static ExtendedDecimal FromString(String str,
          int offset,
          int length,
          PrecisionContext ctx)`<br>
 Creates a decimal number from a string that represents a number.
* `static ExtendedDecimal FromString(String str,
          PrecisionContext ctx)`<br>
 Creates a decimal number from a string that represents a number.
* `BigInteger getExponent()`<br>
 Gets this object's exponent.
* `BigInteger getMantissa()`<br>
 Gets this object's un-scaled value.
* `BigInteger getUnsignedMantissa()`<br>
 Gets the absolute value of this object's un-scaled value.
* `int hashCode()`<br>
 Calculates this object's hash code.
* `boolean isFinite()`<br>
 Gets a value indicating whether this object is finite (not infinity or NaN).
* `boolean IsInfinity()`<br>
 Gets a value indicating whether this object is positive or negative
 infinity.
* `boolean IsNaN()`<br>
 Gets a value indicating whether this object is not a number (NaN).
* `boolean isNegative()`<br>
 Gets a value indicating whether this object is negative, including negative
 zero.
* `boolean IsNegativeInfinity()`<br>
 Returns whether this object is negative infinity.
* `boolean IsPositiveInfinity()`<br>
 Returns whether this object is positive infinity.
* `boolean IsQuietNaN()`<br>
 Gets a value indicating whether this object is a quiet not-a-number value.
* `boolean IsSignalingNaN()`<br>
 Gets a value indicating whether this object is a signaling not-a-number
 value.
* `boolean isZero()`<br>
 Gets a value indicating whether this object's value equals 0.
* `ExtendedDecimal Log(PrecisionContext ctx)`<br>
 Finds the natural logarithm of this object, that is, the power (exponent)
 that e (the base of natural logarithms) must be raised to in order to
 equal this object's value.
* `ExtendedDecimal Log10(PrecisionContext ctx)`<br>
 Finds the base-10 logarithm of this object, that is, the power (exponent)
 that the number 10 must be raised to in order to equal this
 object's value.
* `static ExtendedDecimal Max(ExtendedDecimal first,
   ExtendedDecimal second)`<br>
 Gets the greater value between two decimal numbers.
* `static ExtendedDecimal Max(ExtendedDecimal first,
   ExtendedDecimal second,
   PrecisionContext ctx)`<br>
 Gets the greater value between two decimal numbers.
* `static ExtendedDecimal MaxMagnitude(ExtendedDecimal first,
            ExtendedDecimal second)`<br>
 Gets the greater value between two values, ignoring their signs.
* `static ExtendedDecimal MaxMagnitude(ExtendedDecimal first,
            ExtendedDecimal second,
            PrecisionContext ctx)`<br>
 Gets the greater value between two values, ignoring their signs.
* `static ExtendedDecimal Min(ExtendedDecimal first,
   ExtendedDecimal second)`<br>
 Gets the lesser value between two decimal numbers.
* `static ExtendedDecimal Min(ExtendedDecimal first,
   ExtendedDecimal second,
   PrecisionContext ctx)`<br>
 Gets the lesser value between two decimal numbers.
* `static ExtendedDecimal MinMagnitude(ExtendedDecimal first,
            ExtendedDecimal second)`<br>
 Gets the lesser value between two values, ignoring their signs.
* `static ExtendedDecimal MinMagnitude(ExtendedDecimal first,
            ExtendedDecimal second,
            PrecisionContext ctx)`<br>
 Gets the lesser value between two values, ignoring their signs.
* `ExtendedDecimal MovePointLeft(BigInteger bigPlaces)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the left.
* `ExtendedDecimal MovePointLeft(BigInteger bigPlaces,
             PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the left.
* `ExtendedDecimal MovePointLeft(int places)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the left.
* `ExtendedDecimal MovePointLeft(int places,
             PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the left.
* `ExtendedDecimal MovePointRight(BigInteger bigPlaces)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the right.
* `ExtendedDecimal MovePointRight(BigInteger bigPlaces,
              PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the right.
* `ExtendedDecimal MovePointRight(int places)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the right.
* `ExtendedDecimal MovePointRight(int places,
              PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the decimal point moved to
 the right.
* `ExtendedDecimal Multiply(ExtendedDecimal otherValue)`<br>
 Multiplies two decimal numbers.
* `ExtendedDecimal Multiply(ExtendedDecimal op,
        PrecisionContext ctx)`<br>
 Multiplies two decimal numbers.
* `ExtendedDecimal MultiplyAndAdd(ExtendedDecimal multiplicand,
              ExtendedDecimal augend)`<br>
 Multiplies by one decimal number, and then adds another decimal number.
* `ExtendedDecimal MultiplyAndAdd(ExtendedDecimal op,
              ExtendedDecimal augend,
              PrecisionContext ctx)`<br>
 Multiplies by one value, and then adds another value.
* `ExtendedDecimal MultiplyAndSubtract(ExtendedDecimal op,
                   ExtendedDecimal subtrahend,
                   PrecisionContext ctx)`<br>
 Multiplies by one value, and then subtracts another value.
* `ExtendedDecimal Negate()`<br>
 Gets an object with the same value as this one, but with the sign reversed.
* `ExtendedDecimal Negate(PrecisionContext context)`<br>
 Returns a decimal number with the same value as this object but with the
 sign reversed.
* `ExtendedDecimal NextMinus(PrecisionContext ctx)`<br>
 Finds the largest value that's smaller than the given value.
* `ExtendedDecimal NextPlus(PrecisionContext ctx)`<br>
 Finds the smallest value that's greater than the given value.
* `ExtendedDecimal NextToward(ExtendedDecimal otherValue,
          PrecisionContext ctx)`<br>
 Finds the next value that is closer to the other object's value than this
 object's value.
* `static ExtendedDecimal PI(PrecisionContext ctx)`<br>
 Finds the constant π.
* `ExtendedDecimal Plus(PrecisionContext ctx)`<br>
 Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent, and also converts negative zero
 to positive zero.
* `ExtendedDecimal Pow(ExtendedDecimal exponent,
   PrecisionContext ctx)`<br>
 Raises this object's value to the given exponent.
* `ExtendedDecimal Pow(int exponentSmall)`<br>
 Raises this object's value to the given exponent.
* `ExtendedDecimal Pow(int exponentSmall,
   PrecisionContext ctx)`<br>
 Raises this object's value to the given exponent.
* `BigInteger Precision()`<br>
 Finds the number of digits in this number's mantissa.
* `ExtendedDecimal Quantize(BigInteger desiredExponent,
        PrecisionContext ctx)`<br>
 Returns a decimal number with the same value but a new exponent.
* `ExtendedDecimal Quantize(ExtendedDecimal otherValue,
        PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but with the
 same exponent as another decimal number.
* `ExtendedDecimal Quantize(int desiredExponentSmall,
        PrecisionContext ctx)`<br>
 Returns a decimal number with the same value but a new exponent.
* `ExtendedDecimal Quantize(int desiredExponentSmall,
        Rounding rounding)`<br>
 Returns a decimal number with the same value as this one but a new exponent.
* `ExtendedDecimal Reduce(PrecisionContext ctx)`<br>
 Removes trailing zeros from this object's mantissa.
* `ExtendedDecimal Remainder(ExtendedDecimal divisor,
         PrecisionContext ctx)`<br>
 Finds the remainder that results when dividing two arbitrary-precision
 decimal numbers.
* `ExtendedDecimal RemainderNaturalScale(ExtendedDecimal divisor)`<br>
 Calculates the remainder of a number by the formula "this" - (("this" /
 "divisor") * "divisor").
* `ExtendedDecimal RemainderNaturalScale(ExtendedDecimal divisor,
                     PrecisionContext ctx)`<br>
 Calculates the remainder of a number by the formula "this" - (("this" /
 "divisor") * "divisor").
* `ExtendedDecimal RemainderNear(ExtendedDecimal divisor,
             PrecisionContext ctx)`<br>
 Finds the distance to the closest multiple of the given divisor, based on
 the result of dividing this object's value by another object's value.
* `ExtendedDecimal RoundToBinaryPrecision(PrecisionContext ctx)`<br>
 Deprecated.
Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.
 Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.
* `ExtendedDecimal RoundToExponent(BigInteger exponent,
               PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but rounded to a
 new exponent if necessary.
* `ExtendedDecimal RoundToExponent(int exponentSmall,
               PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but rounded to a
 new exponent if necessary.
* `ExtendedDecimal RoundToExponentExact(BigInteger exponent,
                    PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but rounded to
 an integer, and signals an invalid operation if the result would be
 inexact.
* `ExtendedDecimal RoundToExponentExact(int exponentSmall,
                    PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but rounded to
 an integer, and signals an invalid operation if the result would be
 inexact.
* `ExtendedDecimal RoundToIntegralExact(PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but rounded to
 an integer, and signals an invalid operation if the result would be
 inexact.
* `ExtendedDecimal RoundToIntegralNoRoundedFlag(PrecisionContext ctx)`<br>
 Returns a decimal number with the same value as this object but rounded to
 an integer, without adding the FlagInexact or FlagRounded flags.
* `ExtendedDecimal RoundToPrecision(PrecisionContext ctx)`<br>
 Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent.
* `ExtendedDecimal ScaleByPowerOfTen(BigInteger bigPlaces)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `ExtendedDecimal ScaleByPowerOfTen(BigInteger bigPlaces,
                 PrecisionContext ctx)`<br>
 Returns a number similar to this number but with its scale adjusted.
* `ExtendedDecimal ScaleByPowerOfTen(int places)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `ExtendedDecimal ScaleByPowerOfTen(int places,
                 PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `int signum()`<br>
 Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `ExtendedDecimal SquareRoot(PrecisionContext ctx)`<br>
 Finds the square root of this object's value.
* `ExtendedDecimal Subtract(ExtendedDecimal otherValue)`<br>
 Subtracts an arbitrary-precision decimal number from this instance and
 returns the result.
* `ExtendedDecimal Subtract(ExtendedDecimal otherValue,
        PrecisionContext ctx)`<br>
 Subtracts an arbitrary-precision decimal number from this instance.
* `BigInteger ToBigInteger()`<br>
 Converts this value to an arbitrary-precision integer.
* `BigInteger ToBigIntegerExact()`<br>
 Converts this value to an arbitrary-precision integer, checking whether the
 fractional part of the integer would be lost.
* `double ToDouble()`<br>
 Converts this value to a 64-bit floating-point number.
* `String ToEngineeringString()`<br>
 Same as toString(), except that when an exponent is used it will be a
 multiple of 3.
* `ExtendedFloat ToExtendedFloat()`<br>
 Creates a binary floating-point number from this object's value.
* `String ToPlainString()`<br>
 Converts this value to a string, but without using exponential notation.
* `float ToSingle()`<br>
 Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
 Converts this value to a string.
* `ExtendedDecimal Ulp()`<br>
 Returns the unit in the last place.

## Field Details

### One
    public static final ExtendedDecimal One
Represents the number 1.
### Zero
    public static final ExtendedDecimal Zero
Represents the number 0.
### NegativeZero
    public static final ExtendedDecimal NegativeZero
Represents the number negative zero.
### Ten
    public static final ExtendedDecimal Ten
Represents the number 10.
### NaN
    public static final ExtendedDecimal NaN
A not-a-number value.
### SignalingNaN
    public static final ExtendedDecimal SignalingNaN
A not-a-number value that signals an invalid operation flag when it&#x27;s
 passed as an argument to any arithmetic operation in
 arbitrary-precision decimal.
### PositiveInfinity
    public static final ExtendedDecimal PositiveInfinity
Positive infinity, greater than any other number.
### NegativeInfinity
    public static final ExtendedDecimal NegativeInfinity
Negative infinity, less than any other number.
## Method Details

### getExponent
    public final BigInteger getExponent()
Gets this object&#x27;s exponent. This object&#x27;s value will be an
 integer if the exponent is positive or zero.

**Returns:**

* This object's exponent. This object's value will be an integer if
 the exponent is positive or zero.

### getUnsignedMantissa
    public final BigInteger getUnsignedMantissa()
Gets the absolute value of this object&#x27;s un-scaled value.

**Returns:**

* The absolute value of this object's un-scaled value.

### getMantissa
    public final BigInteger getMantissa()
Gets this object&#x27;s un-scaled value.

**Returns:**

* This object's un-scaled value. Will be negative if this object's
 value is negative (including a negative NaN).

### equals
    public boolean equals(ExtendedDecimal other)
Determines whether this object&#x27;s mantissa and exponent are equal to
 those of another object.

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

**Returns:**

* True if this object's mantissa and exponent are equal to those of
 another object; otherwise, false.

### equals
    public boolean equals(Object obj)
Determines whether this object&#x27;s mantissa and exponent are equal to
 those of another object and that other object is an
 arbitrary-precision decimal number.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

**Parameters:**

* <code>obj</code> - An arbitrary object.

**Returns:**

* True if the objects are equal; otherwise, false.

### hashCode
    public int hashCode()
Calculates this object&#x27;s hash code.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* This object's hash code.

### Create
    public static ExtendedDecimal Create(int mantissaSmall, int exponentSmall)
Creates a number with the value exponent*10^mantissa.

**Parameters:**

* <code>mantissaSmall</code> - The un-scaled value.

* <code>exponentSmall</code> - The decimal exponent.

**Returns:**

* An arbitrary-precision decimal number.

### Create
    public static ExtendedDecimal Create(BigInteger mantissa, BigInteger exponent)
Creates a number with the value exponent*10^mantissa.

**Parameters:**

* <code>mantissa</code> - The un-scaled value.

* <code>exponent</code> - The decimal exponent.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>mantissa</code> or
 <code>exponent</code> is null.

### CreateNaN
    public static ExtendedDecimal CreateNaN(BigInteger diag)
Creates a not-a-number arbitrary-precision decimal number.

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

**Returns:**

* A quiet not-a-number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null or
 is less than 0.

### CreateNaN
    public static ExtendedDecimal CreateNaN(BigInteger diag, boolean signaling, boolean negative, PrecisionContext ctx)
Creates a not-a-number arbitrary-precision decimal number.

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

* <code>signaling</code> - Whether the return value will be signaling (true) or quiet
 (false).

* <code>negative</code> - Whether the return value is negative.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null or
 is less than 0.

### FromString
    public static ExtendedDecimal FromString(String str)
Creates a decimal number from a string that represents a number. See
 <code>FromString(String, int, int, EContext)</code> for more information.

**Parameters:**

* <code>str</code> - A string that represents a number.

**Returns:**

* An arbitrary-precision decimal number with the same value as the
 given string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>NumberFormatException</code> - The parameter <code>str</code> is not a correctly
 formatted number string.

### FromString
    public static ExtendedDecimal FromString(String str, PrecisionContext ctx)
Creates a decimal number from a string that represents a number. See
 <code>FromString(String, int, int, EContext)</code> for more information.

**Parameters:**

* <code>str</code> - A string that represents a number.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number with the same value as the
 given string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>NumberFormatException</code> - The parameter <code>str</code> is not a correctly
 formatted number string.

### FromString
    public static ExtendedDecimal FromString(String str, int offset, int length)
Creates a decimal number from a string that represents a number. See
 <code>FromString(String, int, int, EContext)</code> for more information.

**Parameters:**

* <code>str</code> - A string that represents a number.

* <code>offset</code> - A zero-based index showing where the desired portion of <code>str</code> begins.

* <code>length</code> - The length, in code units, of the desired portion of <code>str</code> (but not more than <code>str</code> 's length).

**Returns:**

* An arbitrary-precision decimal number with the same value as the
 given string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>NumberFormatException</code> - The parameter <code>str</code> is not a correctly
 formatted number string.

### FromString
    public static ExtendedDecimal FromString(String str, int offset, int length, PrecisionContext ctx)
<p>Creates a decimal number from a string that represents a number.</p>
 <p>The format of the string generally consists of:</p> <ul> <li>An
 optional plus sign ("+" , U+002B) or minus sign ("-", U+002D) (if '-'
 , the value is negative.)</li> <li>One or more digits, with a single
 optional decimal point after the first digit and before the last
 digit.</li> <li>Optionally, "E+"/"e+" (positive exponent) or
 "E-"/"e-" (negative exponent) plus one or more digits specifying the
 exponent.</li></ul> <p>The string can also be "-INF", "-Infinity",
 "Infinity", "INF" , quiet NaN ("NaN" /"-NaN") followed by any number
 of digits, or signaling NaN ("sNaN" /"-sNaN") followed by any number
 of digits, all in any combination of upper and lower case.</p> <p>All
 characters mentioned above are the corresponding characters in the
 Basic Latin range. In particular, the digits must be the basic digits
 0 to 9 (U + 0030 to U + 0039). The string portion is not allowed to
 contain white space characters, including spaces.</p>

**Parameters:**

* <code>str</code> - A text string, a portion of which represents a number.

* <code>offset</code> - A zero-based index that identifies the start of the number.

* <code>length</code> - The length of the number within the string.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number with the same value as the
 given string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>NumberFormatException</code> - The parameter <code>str</code> is not a correctly
 formatted number string.

### CompareToBinary
    public int CompareToBinary(ExtendedFloat other)
Compares an arbitrary-precision binary float with this instance.

**Parameters:**

* <code>other</code> - The other object to compare. Can be null.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater. Returns 0 if
 both values are NaN (even signaling NaN) and 1 if this value is NaN
 (even signaling NaN) and the other isn't, or if the other value is
 null.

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
 fractional part of the integer would be lost.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

* <code>ArithmeticException</code> - This object's value is not an exact integer.

### ToExtendedFloat
    public ExtendedFloat ToExtendedFloat()
Creates a binary floating-point number from this object&#x27;s value. Note
 that if the binary floating-point number contains a negative
 exponent, the resulting value might not be exact. However, the
 resulting binary float will contain enough precision to accurately
 convert it to a 32-bit or 64-bit floating point number (float or
 double).

**Returns:**

* An arbitrary-precision binary float.

### ToSingle
    public float ToSingle()
Converts this value to a 32-bit floating-point number. The half-even
 rounding mode is used. <p>If this value is a NaN, sets the high bit
 of the 32-bit floating point number's mantissa for a quiet NaN, and
 clears it for a signaling NaN. Then the next highest bit of the
 mantissa is cleared for a quiet NaN, and set for a signaling NaN.
 Then the other bits of the mantissa are set to the lowest bits of
 this object's unsigned mantissa.</p>

**Returns:**

* The closest 32-bit floating-point number to this value. The return
 value can be positive infinity or negative infinity if this value
 exceeds the range of a 32-bit floating point number.

### ToDouble
    public double ToDouble()
Converts this value to a 64-bit floating-point number. The half-even
 rounding mode is used. <p>If this value is a NaN, sets the high bit
 of the 64-bit floating point number's mantissa for a quiet NaN, and
 clears it for a signaling NaN. Then the next highest bit of the
 mantissa is cleared for a quiet NaN, and set for a signaling NaN.
 Then the other bits of the mantissa are set to the lowest bits of
 this object's unsigned mantissa.</p>

**Returns:**

* The closest 64-bit floating-point number to this value. The return
 value can be positive infinity or negative infinity if this value
 exceeds the range of a 64-bit floating point number.

### FromSingle
    public static ExtendedDecimal FromSingle(float flt)
Creates a decimal number from a 32-bit binary floating-point number. This
 method computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the floating point
 number to a string first. Remember, though, that the exact value of a
 32-bit binary floating-point number is not always the value that
 results when passing a literal decimal number (for example, calling
 <code>ExtendedDecimal.FromSingle(0.1f)</code>), since not all decimal
 numbers can be converted to exact binary numbers (in the example
 given, the resulting arbitrary-precision decimal will be the the
 value of the closest "float" to 0.1, not 0.1 exactly). To create an
 arbitrary-precision decimal number from a decimal number, use
 FromString instead in most cases (for example:
 <code>ExtendedDecimal.FromString("0.1")</code>).

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.

**Returns:**

* A decimal number with the same value as <code>flt</code>.

### FromBigInteger
    public static ExtendedDecimal FromBigInteger(BigInteger bigint)
Converts a big integer to an arbitrary precision decimal.

**Parameters:**

* <code>bigint</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision decimal number with the exponent set to 0.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigint</code> is null.

### FromInt64
    public static ExtendedDecimal FromInt64(long valueSmall)
Creates a decimal number from a 64-bit signed integer.

**Parameters:**

* <code>valueSmall</code> - A 64-bit signed integer.

**Returns:**

* An arbitrary-precision decimal number with the exponent set to 0.

### FromInt32
    public static ExtendedDecimal FromInt32(int valueSmaller)
Creates a decimal number from a 32-bit signed integer.

**Parameters:**

* <code>valueSmaller</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision decimal number with the exponent set to 0.

### FromDouble
    public static ExtendedDecimal FromDouble(double dbl)
Creates a decimal number from a 64-bit binary floating-point number. This
 method computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the floating point
 number to a string first. Remember, though, that the exact value of a
 64-bit binary floating-point number is not always the value that
 results when passing a literal decimal number (for example, calling
 <code>ExtendedDecimal.FromDouble(0.1f)</code>), since not all decimal
 numbers can be converted to exact binary numbers (in the example
 given, the resulting arbitrary-precision decimal will be the value of
 the closest "double" to 0.1, not 0.1 exactly). To create an
 arbitrary-precision decimal number from a decimal number, use
 FromString instead in most cases (for example:
 <code>ExtendedDecimal.FromString("0.1")</code>).

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.

**Returns:**

* A decimal number with the same value as <code>dbl</code>.

### FromExtendedFloat
    public static ExtendedDecimal FromExtendedFloat(ExtendedFloat bigfloat)
Creates a decimal number from an arbitrary-precision binary floating-point
 number.

**Parameters:**

* <code>bigfloat</code> - An arbitrary-precision binary floating-point number.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigfloat</code> is null.

### toString
    public String toString()
Converts this value to a string. Returns a value compatible with this
 class's FromString method.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object.

### ToEngineeringString
    public String ToEngineeringString()
Same as toString(), except that when an exponent is used it will be a
 multiple of 3.

**Returns:**

* A text string.

### ToPlainString
    public String ToPlainString()
Converts this value to a string, but without using exponential notation.

**Returns:**

* A text string.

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
Gets a value indicating whether this object is not a number (NaN).

**Returns:**

* True if this object is not a number (NaN); otherwise, false.

### IsInfinity
    public boolean IsInfinity()
Gets a value indicating whether this object is positive or negative
 infinity.

**Returns:**

* True if this object is positive or negative infinity; otherwise,
 false.

### isFinite
    public final boolean isFinite()
Gets a value indicating whether this object is finite (not infinity or NaN).

**Returns:**

* True if this object is finite (not infinity or NaN); otherwise,
 false.

### isNegative
    public final boolean isNegative()
Gets a value indicating whether this object is negative, including negative
 zero.

**Returns:**

* True if this object is negative, including negative zero; otherwise,
 false.

### IsQuietNaN
    public boolean IsQuietNaN()
Gets a value indicating whether this object is a quiet not-a-number value.

**Returns:**

* True if this object is a quiet not-a-number value; otherwise, false.

### IsSignalingNaN
    public boolean IsSignalingNaN()
Gets a value indicating whether this object is a signaling not-a-number
 value.

**Returns:**

* True if this object is a signaling not-a-number value; otherwise,
 false.

### signum
    public final int signum()
Gets this value&#x27;s sign: -1 if negative; 1 if positive; 0 if zero.

**Returns:**

* This value's sign: -1 if negative; 1 if positive; 0 if zero.

### isZero
    public final boolean isZero()
Gets a value indicating whether this object&#x27;s value equals 0.

**Returns:**

* True if this object's value equals 0; otherwise, false.

### Abs
    public ExtendedDecimal Abs()
Gets the absolute value of this object.

**Returns:**

* An arbitrary-precision decimal number.

### Negate
    public ExtendedDecimal Negate()
Gets an object with the same value as this one, but with the sign reversed.

**Returns:**

* An arbitrary-precision decimal number. If this value is positive
 zero, returns positive zero.

### Divide
    public ExtendedDecimal Divide(ExtendedDecimal divisor)
Divides this object by another decimal number and returns the result. When
 possible, the result will be exact.

**Parameters:**

* <code>divisor</code> - The divisor.

**Returns:**

* The quotient of the two numbers. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Returns not-a-number (NaN) if the divisor and the dividend are 0.
 Returns NaN if the result can't be exact because it would have a
 nonterminating decimal expansion.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToSameExponent
    public ExtendedDecimal DivideToSameExponent(ExtendedDecimal divisor, Rounding rounding)
Divides this object by another decimal number and returns a result with the
 same exponent as this object (the dividend).

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>rounding</code> - The rounding mode to use if the result must be scaled down
 to have the same exponent as this value.

**Returns:**

* The quotient of the two numbers. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0. Signals FlagInvalid and returns not-a-number
 (NaN) if the rounding mode is Rounding.Unnecessary and the result is
 not exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToIntegerNaturalScale
    public ExtendedDecimal DivideToIntegerNaturalScale(ExtendedDecimal divisor)
Divides two arbitrary-precision decimal numbers, and returns the integer
 part of the result, rounded down, with the preferred exponent set to
 this value's exponent minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

**Returns:**

* The integer part of the quotient of the two objects. Signals
 FlagDivideByZero and returns infinity if the divisor is 0 and the
 dividend is nonzero. Signals FlagInvalid and returns not-a-number
 (NaN) if the divisor and the dividend are 0.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### Reduce
    public ExtendedDecimal Reduce(PrecisionContext ctx)
Removes trailing zeros from this object&#x27;s mantissa. For example, 1.00
 becomes 1. <p>If this object's value is 0, changes the exponent to
 0.</p>

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* This value with trailing zeros removed. Note that if the result has
 a very high exponent and the context says to clamp high exponents,
 there may still be some trailing zeros in the mantissa.

### RemainderNaturalScale
    public ExtendedDecimal RemainderNaturalScale(ExtendedDecimal divisor)
Calculates the remainder of a number by the formula "this" - (("this" /
 "divisor") * "divisor").

**Parameters:**

* <code>divisor</code> - The number to divide by.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### RemainderNaturalScale
    public ExtendedDecimal RemainderNaturalScale(ExtendedDecimal divisor, PrecisionContext ctx)
Calculates the remainder of a number by the formula "this" - (("this" /
 "divisor") * "divisor").

**Parameters:**

* <code>divisor</code> - The number to divide by.

* <code>ctx</code> - A precision context object to control the precision, rounding,
 and exponent range of the result. This context will be used only in
 the division portion of the remainder calculation; as a result, it's
 possible for the return value to have a higher precision than given
 in this context. Flags will be set on the given context only if the
 context's HasFlags is true and the integer part of the division
 result doesn't fit the precision and exponent range without rounding.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToExponent
    public ExtendedDecimal DivideToExponent(ExtendedDecimal divisor, long desiredExponentSmall, PrecisionContext ctx)
Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision decimal number.

* <code>desiredExponentSmall</code> - The desired exponent. A negative number places
 the cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal
 point.

* <code>ctx</code> - A precision context object to control the rounding mode to use if
 the result must be scaled down to have the same exponent as this
 value. If the precision given in the context is other than 0, calls
 the Quantize method with both arguments equal to the result of the
 operation (and can signal FlagInvalid and return NaN if the result
 doesn't fit the given precision). If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags are
 in addition to the pre-existing flags). Can be null, in which case
 the default rounding mode is HalfEven.

**Returns:**

* The quotient of the two objects. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0. Signals FlagInvalid and returns not-a-number
 (NaN) if the context defines an exponent range and the desired
 exponent is outside that range. Signals FlagInvalid and returns
 not-a-number (NaN) if the rounding mode is Rounding.Unnecessary and
 the result is not exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### Divide
    public ExtendedDecimal Divide(ExtendedDecimal divisor, PrecisionContext ctx)
Divides this arbitrary-precision decimal number by another
 arbitrary-precision decimal number. The preferred exponent for the
 result is this object's exponent minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The quotient of the two objects. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0; or, either <code>ctx</code> is null or <code>ctx</code> 's
 precision is 0, and the result would have a nonterminating decimal
 expansion; or, the rounding mode is Rounding.Unnecessary and the
 result is not exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToExponent
    public ExtendedDecimal DivideToExponent(ExtendedDecimal divisor, long desiredExponentSmall, Rounding rounding)
Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision decimal number.

* <code>desiredExponentSmall</code> - The desired exponent. A negative number places
 the cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal
 point.

* <code>rounding</code> - The rounding mode to use if the result must be scaled down
 to have the same exponent as this value.

**Returns:**

* The quotient of the two objects. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0. Signals FlagInvalid and returns not-a-number
 (NaN) if the rounding mode is Rounding.Unnecessary and the result is
 not exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToExponent
    public ExtendedDecimal DivideToExponent(ExtendedDecimal divisor, BigInteger exponent, PrecisionContext ctx)
Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision decimal number.

* <code>exponent</code> - The desired exponent. A negative number places the cutoff
 point to the right of the usual decimal point. A positive number
 places the cutoff point to the left of the usual decimal point.

* <code>ctx</code> - A precision context object to control the rounding mode to use if
 the result must be scaled down to have the same exponent as this
 value. If the precision given in the context is other than 0, calls
 the Quantize method with both arguments equal to the result of the
 operation (and can signal FlagInvalid and return NaN if the result
 doesn't fit the given precision). If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags are
 in addition to the pre-existing flags). Can be null, in which case
 the default rounding mode is HalfEven.

**Returns:**

* The quotient of the two objects. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0. Signals FlagInvalid and returns not-a-number
 (NaN) if the context defines an exponent range and the desired
 exponent is outside that range. Signals FlagInvalid and returns
 not-a-number (NaN) if the rounding mode is Rounding.Unnecessary and
 the result is not exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> or <code>exponent</code> is null.

### DivideToExponent
    public ExtendedDecimal DivideToExponent(ExtendedDecimal divisor, BigInteger desiredExponent, Rounding rounding)
Divides two arbitrary-precision decimal numbers, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision decimal number.

* <code>desiredExponent</code> - The desired exponent. A negative number places the
 cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal
 point.

* <code>rounding</code> - The rounding mode to use if the result must be scaled down
 to have the same exponent as this value.

**Returns:**

* The quotient of the two objects. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Returns not-a-number (NaN) if the divisor and the dividend are 0.
 Returns NaN if the rounding mode is Rounding.Unnecessary and the
 result is not exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> or <code>desiredExponent</code> is null.

### Abs
    public ExtendedDecimal Abs(PrecisionContext context)
Finds the absolute value of this object (if it&#x27;s negative, it becomes
 positive).

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags are
 in addition to the pre-existing flags). Can be null.

**Returns:**

* The absolute value of this object.

### Negate
    public ExtendedDecimal Negate(PrecisionContext context)
Returns a decimal number with the same value as this object but with the
 sign reversed.

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags are
 in addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number. If this value is positive
 zero, returns positive zero.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>context</code> is null.

### Add
    public ExtendedDecimal Add(ExtendedDecimal otherValue)
Adds this object and another decimal number and returns the result.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision decimal number.

**Returns:**

* The sum of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Subtract
    public ExtendedDecimal Subtract(ExtendedDecimal otherValue)
Subtracts an arbitrary-precision decimal number from this instance and
 returns the result.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision decimal number.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Subtract
    public ExtendedDecimal Subtract(ExtendedDecimal otherValue, PrecisionContext ctx)
Subtracts an arbitrary-precision decimal number from this instance.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision decimal number.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Multiply
    public ExtendedDecimal Multiply(ExtendedDecimal otherValue)
Multiplies two decimal numbers. The resulting exponent will be the sum of
 the exponents of the two decimal numbers.

**Parameters:**

* <code>otherValue</code> - Another decimal number.

**Returns:**

* The product of the two decimal numbers.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### MultiplyAndAdd
    public ExtendedDecimal MultiplyAndAdd(ExtendedDecimal multiplicand, ExtendedDecimal augend)
Multiplies by one decimal number, and then adds another decimal number.

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.

**Returns:**

* The result this * <code>multiplicand</code> + <code>augend</code>.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>multiplicand</code> or
 <code>augend</code> is null.

### DivideToIntegerNaturalScale
    public ExtendedDecimal DivideToIntegerNaturalScale(ExtendedDecimal divisor, PrecisionContext ctx)
Divides this object by another object, and returns the integer part of the
 result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision, rounding,
 and exponent range of the integer part of the result. Flags will be
 set on the given context only if the context's HasFlags is true and
 the integer part of the result doesn't fit the precision and exponent
 range without rounding.

**Returns:**

* The integer part of the quotient of the two objects. Signals
 FlagInvalid and returns not-a-number (NaN) if the return value would
 overflow the exponent range. Signals FlagDivideByZero and returns
 infinity if the divisor is 0 and the dividend is nonzero. Signals
 FlagInvalid and returns not-a-number (NaN) if the divisor and the
 dividend are 0. Signals FlagInvalid and returns not-a-number (NaN) if
 the rounding mode is Rounding.Unnecessary and the result is not
 exact.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToIntegerZeroScale
    public ExtendedDecimal DivideToIntegerZeroScale(ExtendedDecimal divisor, PrecisionContext ctx)
Divides this object by another object, and returns the integer part of the
 result, with the exponent set to 0.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision. The rounding
 and exponent range settings of this context are ignored. If HasFlags
 of the context is true, will also store the flags resulting from the
 operation (the flags are in addition to the pre-existing flags). Can
 be null.

**Returns:**

* The integer part of the quotient of the two objects. The exponent
 will be set to 0. Signals FlagDivideByZero and returns infinity if
 the divisor is 0 and the dividend is nonzero. Signals FlagInvalid and
 returns not-a-number (NaN) if the divisor and the dividend are 0, or
 if the result doesn't fit the given precision.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### Remainder
    public ExtendedDecimal Remainder(ExtendedDecimal divisor, PrecisionContext ctx)
Finds the remainder that results when dividing two arbitrary-precision
 decimal numbers.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision decimal number.

* <code>ctx</code> - The parameter <code>ctx</code> is not documented yet.

**Returns:**

* The remainder of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### RemainderNear
    public ExtendedDecimal RemainderNear(ExtendedDecimal divisor, PrecisionContext ctx)
Finds the distance to the closest multiple of the given divisor, based on
 the result of dividing this object's value by another object's value.
 <ul> <li>If this and the other object divide evenly, the result is
 0.</li> <li>If the remainder's absolute value is less than half of
 the divisor's absolute value, the result has the same sign as this
 object and will be the distance to the closest multiple.</li> <li>If
 the remainder's absolute value is more than half of the divisor' s
 absolute value, the result has the opposite sign of this object and
 will be the distance to the closest multiple.</li> <li>If the
 remainder's absolute value is exactly half of the divisor's absolute
 value, the result has the opposite sign of this object if the
 quotient, rounded down, is odd, and has the same sign as this object
 if the quotient, rounded down, is even, and the result's absolute
 value is half of the divisor's absolute value.</li></ul> This
 function is also known as the "IEEE Remainder" function.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision. The rounding
 and exponent range settings of this context are ignored (the rounding
 mode is always treated as HalfEven). If HasFlags of the context is
 true, will also store the flags resulting from the operation (the
 flags are in addition to the pre-existing flags). Can be null.

**Returns:**

* The distance of the closest multiple. Signals FlagInvalid and
 returns not-a-number (NaN) if the divisor is 0, or either the result
 of integer division (the quotient) or the remainder wouldn't fit the
 given precision.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### NextMinus
    public ExtendedDecimal NextMinus(PrecisionContext ctx)
Finds the largest value that&#x27;s smaller than the given value.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and exponent
 range of the result. The rounding mode from this context is ignored.
 If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags).

**Returns:**

* Returns the largest value that's less than the given value. Returns
 negative infinity if the result is negative infinity. Signals
 FlagInvalid and returns not-a-number (NaN) if the parameter <code>ctx</code> is null, the precision is 0, or <code>ctx</code> has an unlimited
 exponent range.

### NextPlus
    public ExtendedDecimal NextPlus(PrecisionContext ctx)
Finds the smallest value that&#x27;s greater than the given value.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and exponent
 range of the result. The rounding mode from this context is ignored.
 If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags).

**Returns:**

* Returns the smallest value that's greater than the given
 value.Signals FlagInvalid and returns not-a-number (NaN) if the
 parameter <code>ctx</code> is null, the precision is 0, or <code>ctx</code> has
 an unlimited exponent range.

### NextToward
    public ExtendedDecimal NextToward(ExtendedDecimal otherValue, PrecisionContext ctx)
Finds the next value that is closer to the other object's value than this
 object's value. Returns a copy of this value with the same sign as
 the other value if both values are equal.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision decimal number.

* <code>ctx</code> - A precision context object to control the precision and exponent
 range of the result. The rounding mode from this context is ignored.
 If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags).

**Returns:**

* Returns the next value that is closer to the other object' s value
 than this object's value. Signals FlagInvalid and returns NaN if the
 parameter <code>ctx</code> is null, the precision is 0, or <code>ctx</code> has
 an unlimited exponent range.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Max
    public static ExtendedDecimal Max(ExtendedDecimal first, ExtendedDecimal second, PrecisionContext ctx)
Gets the greater value between two decimal numbers.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The larger value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### Min
    public static ExtendedDecimal Min(ExtendedDecimal first, ExtendedDecimal second, PrecisionContext ctx)
Gets the lesser value between two decimal numbers.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The smaller value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MaxMagnitude
    public static ExtendedDecimal MaxMagnitude(ExtendedDecimal first, ExtendedDecimal second, PrecisionContext ctx)
Gets the greater value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MinMagnitude
    public static ExtendedDecimal MinMagnitude(ExtendedDecimal first, ExtendedDecimal second, PrecisionContext ctx)
Gets the lesser value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### Max
    public static ExtendedDecimal Max(ExtendedDecimal first, ExtendedDecimal second)
Gets the greater value between two decimal numbers.

**Parameters:**

* <code>first</code> - An arbitrary-precision decimal number.

* <code>second</code> - Another arbitrary-precision decimal number.

**Returns:**

* The larger value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### Min
    public static ExtendedDecimal Min(ExtendedDecimal first, ExtendedDecimal second)
Gets the lesser value between two decimal numbers.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

**Returns:**

* The smaller value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MaxMagnitude
    public static ExtendedDecimal MaxMagnitude(ExtendedDecimal first, ExtendedDecimal second)
Gets the greater value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MinMagnitude
    public static ExtendedDecimal MinMagnitude(ExtendedDecimal first, ExtendedDecimal second)
Gets the lesser value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - The first value to compare.

* <code>second</code> - The second value to compare.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### compareTo
    public int compareTo(ExtendedDecimal other)
Compares the mathematical values of this object and another object,
 accepting NaN values. <p>This method is not consistent with the
 Equals method because two different numbers with the same
 mathematical value, but different exponents, will compare as
 equal.</p> <p>In this method, negative zero and positive zero are
 considered equal.</p> <p>If this object or the other object is a
 quiet NaN or signaling NaN, this method will not trigger an error.
 Instead, NaN will compare greater than any other number, including
 infinity. Two different NaN values will be considered equal.</p>

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;ExtendedDecimal&gt;</code>

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

**Returns:**

* Less than 0 if this object's value is less than the other value, or
 greater than 0 if this object's value is greater than the other value
 or if <code>other</code> is null, or 0 if both values are equal.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### CompareToWithContext
    public ExtendedDecimal CompareToWithContext(ExtendedDecimal other, PrecisionContext ctx)
Compares the mathematical values of this object and another object. <p>In
 this method, negative zero and positive zero are considered
 equal.</p> <p>If this object or the other object is a quiet NaN or
 signaling NaN, this method returns a quiet NaN, and will signal a
 FlagInvalid flag if either is a signaling NaN.</p>

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

* <code>ctx</code> - A precision context. The precision, rounding, and exponent range
 are ignored. If HasFlags of the context is true, will store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null.

**Returns:**

* Quiet NaN if this object or the other object is NaN, or 0 if both
 objects have the same value, or -1 if this object is less than the
 other value, or 1 if this object is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### CompareToSignal
    public ExtendedDecimal CompareToSignal(ExtendedDecimal other, PrecisionContext ctx)
Compares the mathematical values of this object and another object, treating
 quiet NaN as signaling. <p>In this method, negative zero and positive
 zero are considered equal.</p> <p>If this object or the other object
 is a quiet NaN or signaling NaN, this method will return a quiet NaN
 and will signal a FlagInvalid flag.</p>

**Parameters:**

* <code>other</code> - An arbitrary-precision decimal number.

* <code>ctx</code> - A precision context. The precision, rounding, and exponent range
 are ignored. If HasFlags of the context is true, will store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null.

**Returns:**

* Quiet NaN if this object or the other object is NaN, or 0 if both
 objects have the same value, or -1 if this object is less than the
 other value, or 1 if this object is greater.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### Add
    public ExtendedDecimal Add(ExtendedDecimal otherValue, PrecisionContext ctx)
Finds the sum of this object and another object. The result's exponent is
 set to the lower of the exponents of the two operands.

**Parameters:**

* <code>otherValue</code> - The number to add to.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The sum of thisValue and the other object.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Quantize
    public ExtendedDecimal Quantize(BigInteger desiredExponent, PrecisionContext ctx)
Returns a decimal number with the same value but a new exponent. <p>Note
 that this is not always the same as rounding to a given number of
 decimal places, since it can fail if the difference between this
 value's exponent and the desired exponent is too big, depending on
 the maximum precision. If rounding to a number of decimal places is
 desired, it's better to use the RoundToExponent and RoundToIntegral
 methods instead.</p>

**Parameters:**

* <code>desiredExponent</code> - An arbitrary-precision integer.

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

**Returns:**

* A decimal number with the same value as this object but with the
 exponent changed. Signals FlagInvalid and returns not-a-number (NaN)
 if the rounded result can't fit the given precision, or if the
 context defines an exponent range and the given exponent is outside
 that range.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>desiredExponent</code>
 is null.

### Quantize
    public ExtendedDecimal Quantize(int desiredExponentSmall, Rounding rounding)
Returns a decimal number with the same value as this one but a new exponent.

**Parameters:**

* <code>desiredExponentSmall</code> - A 32-bit signed integer.

* <code>rounding</code> - The parameter <code>rounding</code> is not documented yet.

**Returns:**

* A decimal number with the same value as this object but with the
 exponent changed. Returns not-a-number (NaN) if the rounding mode is
 Rounding.Unnecessary and the result is not exact.

### Quantize
    public ExtendedDecimal Quantize(int desiredExponentSmall, PrecisionContext ctx)
Returns a decimal number with the same value but a new exponent. <p>Note
 that this is not always the same as rounding to a given number of
 decimal places, since it can fail if the difference between this
 value's exponent and the desired exponent is too big, depending on
 the maximum precision. If rounding to a number of decimal places is
 desired, it's better to use the RoundToExponent and RoundToIntegral
 methods instead.</p>

**Parameters:**

* <code>desiredExponentSmall</code> - The desired exponent for the result. The
 exponent is the number of fractional digits in the result, expressed
 as a negative number. Can also be positive, which eliminates
 lower-order places from the number. For example, -3 means round to
 the thousandth (10^-3, 0.0001), and 3 means round to the thousand
 (10^3, 1000). A value of 0 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

**Returns:**

* A decimal number with the same value as this object but with the
 exponent changed. Signals FlagInvalid and returns not-a-number (NaN)
 if the rounded result can't fit the given precision, or if the
 context defines an exponent range and the given exponent is outside
 that range.

### Quantize
    public ExtendedDecimal Quantize(ExtendedDecimal otherValue, PrecisionContext ctx)
Returns a decimal number with the same value as this object but with the
 same exponent as another decimal number. <p>Note that this is not
 always the same as rounding to a given number of decimal places,
 since it can fail if the difference between this value's exponent and
 the desired exponent is too big, depending on the maximum precision.
 If rounding to a number of decimal places is desired, it's better to
 use the RoundToExponent and RoundToIntegral methods instead.</p>

**Parameters:**

* <code>otherValue</code> - A decimal number containing the desired exponent of the
 result. The mantissa is ignored. The exponent is the number of
 fractional digits in the result, expressed as a negative number. Can
 also be positive, which eliminates lower-order places from the
 number. For example, -3 means round to the thousandth (10^-3,
 0.0001), and 3 means round to the thousand (10^3, 1000). A value of 0
 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

**Returns:**

* A decimal number with the same value as this object but with the
 exponent changed. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding, or if
 the precision context defines an exponent range and the given
 exponent is outside that range.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### RoundToIntegralExact
    public ExtendedDecimal RoundToIntegralExact(PrecisionContext ctx)
Returns a decimal number with the same value as this object but rounded to
 an integer, and signals an invalid operation if the result would be
 inexact.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

**Returns:**

* A decimal number rounded to the closest integer representable in the
 given precision. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding. Signals
 FlagInvalid and returns not-a-number (NaN) if the precision context
 defines an exponent range, the new exponent must be changed to 0 when
 rounding, and 0 is outside of the valid range of the precision
 context.

### RoundToIntegralNoRoundedFlag
    public ExtendedDecimal RoundToIntegralNoRoundedFlag(PrecisionContext ctx)
Returns a decimal number with the same value as this object but rounded to
 an integer, without adding the FlagInexact or FlagRounded flags.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags), except that this function will never add the
 FlagRounded and FlagInexact flags (the only difference between this
 and RoundToExponentExact). Can be null, in which case the default
 rounding mode is HalfEven.

**Returns:**

* A decimal number rounded to the closest integer representable in the
 given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Signals FlagInvalid
 and returns not-a-number (NaN) if the precision context defines an
 exponent range, the new exponent must be changed to 0 when rounding,
 and 0 is outside of the valid range of the precision context.

### RoundToExponentExact
    public ExtendedDecimal RoundToExponentExact(BigInteger exponent, PrecisionContext ctx)
Returns a decimal number with the same value as this object but rounded to
 an integer, and signals an invalid operation if the result would be
 inexact.

**Parameters:**

* <code>exponent</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the thousandth
 (10^-3, 0.0001), and 3 means round to the thousand (10^3, 1000). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

**Returns:**

* A decimal number rounded to the closest value representable in the
 given precision. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding. Signals
 FlagInvalid and returns not-a-number (NaN) if the precision context
 defines an exponent range, the new exponent must be changed to the
 given exponent when rounding, and the given exponent is outside of
 the valid range of the precision context.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### RoundToExponent
    public ExtendedDecimal RoundToExponent(BigInteger exponent, PrecisionContext ctx)
Returns a decimal number with the same value as this object but rounded to a
 new exponent if necessary.

**Parameters:**

* <code>exponent</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the thousandth
 (10^-3, 0.0001), and 3 means round to the thousand (10^3, 1000). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null, in which case the
 default rounding mode is HalfEven.

**Returns:**

* A decimal number rounded to the closest value representable in the
 given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Signals FlagInvalid
 and returns not-a-number (NaN) if the precision context defines an
 exponent range, the new exponent must be changed to the given
 exponent when rounding, and the given exponent is outside of the
 valid range of the precision context.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### RoundToExponentExact
    public ExtendedDecimal RoundToExponentExact(int exponentSmall, PrecisionContext ctx)
Returns a decimal number with the same value as this object but rounded to
 an integer, and signals an invalid operation if the result would be
 inexact.

**Parameters:**

* <code>exponentSmall</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the thousandth
 (10^-3, 0.0001), and 3 means round to the thousand (10^3, 1000). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

**Returns:**

* A decimal number rounded to the closest value representable in the
 given precision. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding. Signals
 FlagInvalid and returns not-a-number (NaN) if the precision context
 defines an exponent range, the new exponent must be changed to the
 given exponent when rounding, and the given exponent is outside of
 the valid range of the precision context.

### RoundToExponent
    public ExtendedDecimal RoundToExponent(int exponentSmall, PrecisionContext ctx)
Returns a decimal number with the same value as this object but rounded to a
 new exponent if necessary.

**Parameters:**

* <code>exponentSmall</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the thousandth
 (10^-3, 0.0001), and 3 means round to the thousand (10^3, 1000). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null, in which case the
 default rounding mode is HalfEven.

**Returns:**

* A decimal number rounded to the closest value representable in the
 given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Signals FlagInvalid
 and returns not-a-number (NaN) if the precision context defines an
 exponent range, the new exponent must be changed to the given
 exponent when rounding, and the given exponent is outside of the
 valid range of the precision context.

### Multiply
    public ExtendedDecimal Multiply(ExtendedDecimal op, PrecisionContext ctx)
Multiplies two decimal numbers. The resulting scale will be the sum of the
 scales of the two decimal numbers. The result's sign is positive if
 both operands have the same sign, and negative if they have different
 signs.

**Parameters:**

* <code>op</code> - Another decimal number.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The product of the two decimal numbers.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>op</code> is null.

### MultiplyAndAdd
    public ExtendedDecimal MultiplyAndAdd(ExtendedDecimal op, ExtendedDecimal augend, PrecisionContext ctx)
Multiplies by one value, and then adds another value.

**Parameters:**

* <code>op</code> - The value to multiply.

* <code>augend</code> - The value to add.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The result thisValue * multiplicand + augend.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>op</code> or <code>augend</code> is null.

### MultiplyAndSubtract
    public ExtendedDecimal MultiplyAndSubtract(ExtendedDecimal op, ExtendedDecimal subtrahend, PrecisionContext ctx)
Multiplies by one value, and then subtracts another value.

**Parameters:**

* <code>op</code> - The value to multiply.

* <code>subtrahend</code> - The value to subtract.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The result thisValue * multiplicand - subtrahend.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>op</code> or <code>subtrahend</code> is null.

### RoundToPrecision
    public ExtendedDecimal RoundToPrecision(PrecisionContext ctx)
Rounds this object&#x27;s value to a given precision, using the given
 rounding mode and range of exponent.

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode, and
 exponent range. Can be null.

**Returns:**

* The closest value to this object's value, rounded to the specified
 precision. Returns the same value as this object if <code>ctx</code> is
 null or the precision and exponent range are unlimited.

### Plus
    public ExtendedDecimal Plus(PrecisionContext ctx)
Rounds this object&#x27;s value to a given precision, using the given
 rounding mode and range of exponent, and also converts negative zero
 to positive zero.

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode, and
 exponent range. Can be null.

**Returns:**

* The closest value to this object's value, rounded to the specified
 precision. Returns the same value as this object if <code>ctx</code> is
 null or the precision and exponent range are unlimited.

### RoundToBinaryPrecision
    @Deprecated public ExtendedDecimal RoundToBinaryPrecision(PrecisionContext ctx)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.</span>

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode, and
 exponent range. The precision is interpreted as the maximum bit
 length of the mantissa. Can be null.

**Returns:**

* The closest value to this object's value, rounded to the specified
 precision. Returns the same value as this object if <code>ctx</code> is
 null or the precision and exponent range are unlimited.

### SquareRoot
    public ExtendedDecimal SquareRoot(PrecisionContext ctx)
Finds the square root of this object&#x27;s value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as the square root function's results are generally not exact
 for many inputs.</i>

**Returns:**

* The square root. Signals the flag FlagInvalid and returns NaN if
 this object is less than 0 (the square root would be a complex
 number, but the return value is still NaN). Signals FlagInvalid and
 returns not-a-number (NaN) if the parameter <code>ctx</code> is null or
 the precision is unlimited (the context's Precision property is 0).

### Exp
    public ExtendedDecimal Exp(PrecisionContext ctx)
Finds e (the base of natural logarithms) raised to the power of this
 object&#x27;s value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as the exponential function's results are generally not
 exact.</i>

**Returns:**

* Exponential of this object. If this object's value is 1, returns an
 approximation to " e" within the given precision. Signals FlagInvalid
 and returns not-a-number (NaN) if the parameter <code>ctx</code> is null
 or the precision is unlimited (the context's Precision property is
 0).

### Log
    public ExtendedDecimal Log(PrecisionContext ctx)
Finds the natural logarithm of this object, that is, the power (exponent)
 that e (the base of natural logarithms) must be raised to in order to
 equal this object&#x27;s value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as the ln function's results are generally not exact.</i>

**Returns:**

* Ln(this object). Signals the flag FlagInvalid and returns NaN if
 this object is less than 0 (the result would be a complex number with
 a real part equal to Ln of this object's absolute value and an
 imaginary part equal to pi, but the return value is still NaN.).
 Signals FlagInvalid and returns not-a-number (NaN) if the parameter
 <code>ctx</code> is null or the precision is unlimited (the context's
 Precision property is 0). Signals no flags and returns negative
 infinity if this object's value is 0.

### Log10
    public ExtendedDecimal Log10(PrecisionContext ctx)
Finds the base-10 logarithm of this object, that is, the power (exponent)
 that the number 10 must be raised to in order to equal this
 object&#x27;s value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as the ln function's results are generally not exact.</i>

**Returns:**

* Ln(this object)/Ln(10). Signals the flag FlagInvalid and returns
 not-a-number (NaN) if this object is less than 0. Signals FlagInvalid
 and returns not-a-number (NaN) if the parameter <code>ctx</code> is null
 or the precision is unlimited (the context's Precision property is
 0).

### Pow
    public ExtendedDecimal Pow(ExtendedDecimal exponent, PrecisionContext ctx)
Raises this object's value to the given exponent.

**Parameters:**

* <code>exponent</code> - An arbitrary-precision decimal number.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags).

**Returns:**

* This^exponent. Signals the flag FlagInvalid and returns NaN if this
 object and exponent are both 0; or if this value is less than 0 and
 the exponent either has a fractional part or is infinity. Signals
 FlagInvalid and returns not-a-number (NaN) if the parameter <code>ctx</code> is null or the precision is unlimited (the context's Precision
 property is 0), and the exponent has a fractional part.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### Pow
    public ExtendedDecimal Pow(int exponentSmall, PrecisionContext ctx)
Raises this object&#x27;s value to the given exponent.

**Parameters:**

* <code>exponentSmall</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags).

**Returns:**

* This^exponent. Signals the flag FlagInvalid and returns NaN if this
 object and exponent are both 0.

### Pow
    public ExtendedDecimal Pow(int exponentSmall)
Raises this object&#x27;s value to the given exponent.

**Parameters:**

* <code>exponentSmall</code> - A 32-bit signed integer.

**Returns:**

* This^exponent. Returns not-a-number (NaN) if this object and
 exponent are both 0.

### PI
    public static ExtendedDecimal PI(PrecisionContext ctx)
Finds the constant &#x3c0;.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as &#x3c0; can never be represented exactly.</i>

**Returns:**

* π rounded to the given precision. Signals FlagInvalid and returns
 not-a-number (NaN) if the parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### MovePointLeft
    public ExtendedDecimal MovePointLeft(int places)
Returns a number similar to this number but with the decimal point moved to
 the left.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision decimal number.

### MovePointLeft
    public ExtendedDecimal MovePointLeft(int places, PrecisionContext ctx)
Returns a number similar to this number but with the decimal point moved to
 the left.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number.

### MovePointLeft
    public ExtendedDecimal MovePointLeft(BigInteger bigPlaces)
Returns a number similar to this number but with the decimal point moved to
 the left.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### MovePointLeft
    public ExtendedDecimal MovePointLeft(BigInteger bigPlaces, PrecisionContext ctx)
Returns a number similar to this number but with the decimal point moved to
 the left.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### MovePointRight
    public ExtendedDecimal MovePointRight(int places)
Returns a number similar to this number but with the decimal point moved to
 the right.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision decimal number.

### MovePointRight
    public ExtendedDecimal MovePointRight(int places, PrecisionContext ctx)
Returns a number similar to this number but with the decimal point moved to
 the right.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number.

### MovePointRight
    public ExtendedDecimal MovePointRight(BigInteger bigPlaces)
Returns a number similar to this number but with the decimal point moved to
 the right.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### MovePointRight
    public ExtendedDecimal MovePointRight(BigInteger bigPlaces, PrecisionContext ctx)
Returns a number similar to this number but with the decimal point moved to
 the right.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* A number whose scale is increased by <code>bigPlaces</code>, but not to
 more than 0.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### ScaleByPowerOfTen
    public ExtendedDecimal ScaleByPowerOfTen(int places)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision decimal number.

### ScaleByPowerOfTen
    public ExtendedDecimal ScaleByPowerOfTen(int places, PrecisionContext ctx)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision decimal number.

### ScaleByPowerOfTen
    public ExtendedDecimal ScaleByPowerOfTen(BigInteger bigPlaces)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision decimal number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### ScaleByPowerOfTen
    public ExtendedDecimal ScaleByPowerOfTen(BigInteger bigPlaces, PrecisionContext ctx)
Returns a number similar to this number but with its scale adjusted.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* A number whose scale is increased by <code>bigPlaces</code>.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### Precision
    public BigInteger Precision()
Finds the number of digits in this number's mantissa. Returns 1 if this
 value is 0, and 0 if this value is infinity or NaN.

**Returns:**

* An arbitrary-precision integer.

### Ulp
    public ExtendedDecimal Ulp()
Returns the unit in the last place. The mantissa will be 1 and the exponent
 will be this number's exponent. Returns 1 with an exponent of 0 if
 this number is infinity or NaN.

**Returns:**

* An arbitrary-precision decimal number.

### DivideAndRemainderNaturalScale
    public ExtendedDecimal[] DivideAndRemainderNaturalScale(ExtendedDecimal divisor)
Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.

**Parameters:**

* <code>divisor</code> - The number to divide by.

**Returns:**

* A 2 element array consisting of the quotient and remainder in that
 order.

### DivideAndRemainderNaturalScale
    public ExtendedDecimal[] DivideAndRemainderNaturalScale(ExtendedDecimal divisor, PrecisionContext ctx)
Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.

**Parameters:**

* <code>divisor</code> - The number to divide by.

* <code>ctx</code> - A precision context object to control the precision, rounding,
 and exponent range of the result. This context will be used only in
 the division portion of the remainder calculation; as a result, it's
 possible for the remainder to have a higher precision than given in
 this context. Flags will be set on the given context only if the
 context's HasFlags is true and the integer part of the division
 result doesn't fit the precision and exponent range without rounding.

**Returns:**

* A 2 element array consisting of the quotient and remainder in that
 order.
