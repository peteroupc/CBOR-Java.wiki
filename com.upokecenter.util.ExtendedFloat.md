# com.upokecenter.util.ExtendedFloat

    public final class ExtendedFloat extends Object implements Comparable<ExtendedFloat>

Represents an arbitrary-precision binary floating-point number. Consists of
 an integer mantissa and an integer exponent, both
 arbitrary-precision. The value of the number equals mantissa *
 2^exponent. This class also supports values for negative zero,
 not-a-number (NaN) values, and infinity. <p>Passing a signaling NaN
 to any arithmetic operation shown here will signal the flag
 FlagInvalid and return a quiet NaN, even if another operand to that
 operation is a quiet NaN, unless noted otherwise.</p> <p>Passing a
 quiet NaN to any arithmetic operation shown here will return a quiet
 NaN, unless noted otherwise.</p> <p>Unless noted otherwise, passing a
 null arbitrary-precision binary float argument to any method here
 will throw an exception.</p> <p>When an arithmetic operation signals
 the flag FlagInvalid, FlagOverflow, or FlagDivideByZero, it will not
 throw an exception too, unless the operation's trap is enabled in the
 precision context (see PrecisionContext's Traps property).</p> <p>An
 arbitrary-precision binary float value can be serialized in one of
 the following ways:</p> <ul> <li>By calling the toString() method.
 However, not all strings can be converted back to an
 arbitrary-precision binary float without loss, especially if the
 string has a fractional part.</li> <li>By calling the
 UnsignedMantissa, Exponent, and IsNegative properties, and calling
 the IsInfinity, IsQuietNaN, and IsSignalingNaN methods. The return
 values combined will uniquely identify a particular
 arbitrary-precision binary float value.</li></ul> <p>If an operation
 requires creating an intermediate value that might be too big to fit
 in memory (or might require more than 2 gigabytes of memory to store
 -- due to the current use of a 32-bit integer internally as a
 length), the operation may signal an invalid-operation flag and
 return not-a-number (NaN). In certain rare cases, the compareTo
 method may throw OutOfMemoryError (called OutOfMemoryError in
 Java) in the same circumstances.</p> <p><b>Thread
 safety:</b>Instances of this class are immutable, so they are
 inherently safe for use by multiple threads. Multiple instances of
 this object with the same properties are interchangeable, so they
 should not be compared using the "==" operator (which only checks if
 each side of the operator is the same instance).</p>

## Fields

* `static ExtendedFloat NaN`<br>
 A not-a-number value.
* `static ExtendedFloat NegativeInfinity`<br>
 Negative infinity, less than any other number.
* `static ExtendedFloat NegativeZero`<br>
 Represents the number negative zero.
* `static ExtendedFloat One`<br>
 Represents the number 1.
* `static ExtendedFloat PositiveInfinity`<br>
 Positive infinity, greater than any other number.
* `static ExtendedFloat SignalingNaN`<br>
 A not-a-number value that signals an invalid operation flag when it's
 passed as an argument to any arithmetic operation in
 arbitrary-precision binary float.
* `static ExtendedFloat Ten`<br>
 Represents the number 10.
* `static ExtendedFloat Zero`<br>
 Represents the number 0.

## Methods

* `ExtendedFloat Abs()`<br>
 Gets the absolute value of this object.
* `ExtendedFloat Abs(PrecisionContext context)`<br>
 Finds the absolute value of this object (if it's negative, it becomes
 positive).
* `ExtendedFloat Add(ExtendedFloat otherValue)`<br>
 Adds this object and another binary float and returns the result.
* `ExtendedFloat Add(ExtendedFloat otherValue,
   PrecisionContext ctx)`<br>
 Finds the sum of this object and another object.
* `int compareTo(ExtendedFloat other)`<br>
 Compares the mathematical values of this object and another object,
 accepting NaN values.
* `ExtendedFloat CompareToSignal(ExtendedFloat other,
               PrecisionContext ctx)`<br>
 Compares the mathematical values of this object and another object, treating
 quiet NaN as signaling.
* `ExtendedFloat CompareToWithContext(ExtendedFloat other,
                    PrecisionContext ctx)`<br>
 Compares the mathematical values of this object and another object.
* `static ExtendedFloat Create(BigInteger mantissa,
      BigInteger exponent)`<br>
 Creates a number with the value exponent*2^mantissa.
* `static ExtendedFloat Create(int mantissaSmall,
      int exponentSmall)`<br>
 Creates a number with the value exponent*2^mantissa.
* `static ExtendedFloat CreateNaN(BigInteger diag)`<br>
 Creates a not-a-number arbitrary-precision binary float.
* `static ExtendedFloat CreateNaN(BigInteger diag,
         boolean signaling,
         boolean negative,
         PrecisionContext ctx)`<br>
 Creates a not-a-number arbitrary-precision binary float.
* `ExtendedFloat Divide(ExtendedFloat divisor)`<br>
 Divides this object by another binary float and returns the result.
* `ExtendedFloat Divide(ExtendedFloat divisor,
      PrecisionContext ctx)`<br>
 Divides this arbitrary-precision binary float by another arbitrary-precision
 binary float object.
* `ExtendedFloat[] DivideAndRemainderNaturalScale(ExtendedFloat divisor)`<br>
 Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.
* `ExtendedFloat[] DivideAndRemainderNaturalScale(ExtendedFloat divisor,
                              PrecisionContext ctx)`<br>
 Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.
* `ExtendedFloat DivideToExponent(ExtendedFloat divisor,
                BigInteger exponent,
                PrecisionContext ctx)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `ExtendedFloat DivideToExponent(ExtendedFloat divisor,
                BigInteger desiredExponent,
                Rounding rounding)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `ExtendedFloat DivideToExponent(ExtendedFloat divisor,
                long desiredExponentSmall,
                PrecisionContext ctx)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `ExtendedFloat DivideToExponent(ExtendedFloat divisor,
                long desiredExponentSmall,
                Rounding rounding)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `ExtendedFloat DivideToIntegerNaturalScale(ExtendedFloat divisor)`<br>
 Divides two arbitrary-precision binary floats, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value's exponent minus the divisor's exponent.
* `ExtendedFloat DivideToIntegerNaturalScale(ExtendedFloat divisor,
                           PrecisionContext ctx)`<br>
 Divides this object by another object, and returns the integer part of the
 result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.
* `ExtendedFloat DivideToIntegerZeroScale(ExtendedFloat divisor,
                        PrecisionContext ctx)`<br>
 Divides this object by another object, and returns the integer part of the
 result, with the exponent set to 0.
* `ExtendedFloat DivideToSameExponent(ExtendedFloat divisor,
                    Rounding rounding)`<br>
 Divides this object by another binary float and returns a result with the
 same exponent as this object (the dividend).
* `boolean equals(ExtendedFloat other)`<br>
 Determines whether this object's mantissa and exponent are equal to those of
 another object.
* `boolean equals(Object obj)`<br>
 Determines whether this object's mantissa and exponent are equal to
 those of another object and that other object is an
 arbitrary-precision decimal number.
* `boolean EqualsInternal(ExtendedFloat otherValue)`<br>
 Determines whether this object's mantissa and exponent are equal to those of
 another object.
* `ExtendedFloat Exp(PrecisionContext ctx)`<br>
 Finds e (the base of natural logarithms) raised to the power of this
 object's value.
* `static ExtendedFloat FromBigInteger(BigInteger bigint)`<br>
 Converts a big integer to the same value as a binary float.
* `static ExtendedFloat FromDouble(double dbl)`<br>
 Creates a binary float from a 64-bit floating-point number.
* `static ExtendedFloat FromInt32(int valueSmaller)`<br>
 Creates a binary float from a 32-bit signed integer.
* `static ExtendedFloat FromInt64(long valueSmall)`<br>
 Converts a 64-bit integer to the same value as a binary float.
* `static ExtendedFloat FromSingle(float flt)`<br>
 Creates a binary float from a 32-bit floating-point number.
* `static ExtendedFloat FromString(String str)`<br>
 Creates a binary float from a string that represents a number.
* `static ExtendedFloat FromString(String str,
          int offset,
          int length)`<br>
 Not documented yet.
* `static ExtendedFloat FromString(String str,
          int offset,
          int length,
          PrecisionContext ctx)`<br>
 Creates a binary float from a string that represents a number.
* `static ExtendedFloat FromString(String str,
          PrecisionContext ctx)`<br>
 Not documented yet.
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
 Returns whether this object is a not-a-number value.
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
* `ExtendedFloat Log(PrecisionContext ctx)`<br>
 Finds the natural logarithm of this object, that is, the power (exponent)
 that e (the base of natural logarithms) must be raised to in order to
 equal this object's value.
* `ExtendedFloat Log10(PrecisionContext ctx)`<br>
 Finds the base-10 logarithm of this object, that is, the power (exponent)
 that the number 10 must be raised to in order to equal this
 object's value.
* `static ExtendedFloat Max(ExtendedFloat first,
   ExtendedFloat second)`<br>
 Gets the greater value between two binary floats.
* `static ExtendedFloat Max(ExtendedFloat first,
   ExtendedFloat second,
   PrecisionContext ctx)`<br>
 Gets the greater value between two binary floats.
* `static ExtendedFloat MaxMagnitude(ExtendedFloat first,
            ExtendedFloat second)`<br>
 Gets the greater value between two values, ignoring their signs.
* `static ExtendedFloat MaxMagnitude(ExtendedFloat first,
            ExtendedFloat second,
            PrecisionContext ctx)`<br>
 Gets the greater value between two values, ignoring their signs.
* `static ExtendedFloat Min(ExtendedFloat first,
   ExtendedFloat second)`<br>
 Gets the lesser value between two binary floats.
* `static ExtendedFloat Min(ExtendedFloat first,
   ExtendedFloat second,
   PrecisionContext ctx)`<br>
 Gets the lesser value between two binary floats.
* `static ExtendedFloat MinMagnitude(ExtendedFloat first,
            ExtendedFloat second)`<br>
 Gets the lesser value between two values, ignoring their signs.
* `static ExtendedFloat MinMagnitude(ExtendedFloat first,
            ExtendedFloat second,
            PrecisionContext ctx)`<br>
 Gets the lesser value between two values, ignoring their signs.
* `ExtendedFloat MovePointLeft(BigInteger bigPlaces)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `ExtendedFloat MovePointLeft(BigInteger bigPlaces,
             PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `ExtendedFloat MovePointLeft(int places)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `ExtendedFloat MovePointLeft(int places,
             PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `ExtendedFloat MovePointRight(BigInteger bigPlaces)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `ExtendedFloat MovePointRight(BigInteger bigPlaces,
              PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `ExtendedFloat MovePointRight(int places)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `ExtendedFloat MovePointRight(int places,
              PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `ExtendedFloat Multiply(ExtendedFloat otherValue)`<br>
 Multiplies two binary floats.
* `ExtendedFloat Multiply(ExtendedFloat op,
        PrecisionContext ctx)`<br>
 Multiplies two binary floats.
* `ExtendedFloat MultiplyAndAdd(ExtendedFloat multiplicand,
              ExtendedFloat augend)`<br>
 Multiplies by one binary float, and then adds another binary float.
* `ExtendedFloat MultiplyAndAdd(ExtendedFloat op,
              ExtendedFloat augend,
              PrecisionContext ctx)`<br>
 Multiplies by one value, and then adds another value.
* `ExtendedFloat MultiplyAndSubtract(ExtendedFloat op,
                   ExtendedFloat subtrahend,
                   PrecisionContext ctx)`<br>
 Multiplies by one value, and then subtracts another value.
* `ExtendedFloat Negate()`<br>
 Gets an object with the same value as this one, but with the sign reversed.
* `ExtendedFloat Negate(PrecisionContext context)`<br>
 Returns a binary float with the same value as this object but with the sign
 reversed.
* `ExtendedFloat NextMinus(PrecisionContext ctx)`<br>
 Finds the largest value that's smaller than the given value.
* `ExtendedFloat NextPlus(PrecisionContext ctx)`<br>
 Finds the smallest value that's greater than the given value.
* `ExtendedFloat NextToward(ExtendedFloat otherValue,
          PrecisionContext ctx)`<br>
 Finds the next value that is closer to the other object's value than this
 object's value.
* `static ExtendedFloat PI(PrecisionContext ctx)`<br>
 Finds the constant π.
* `ExtendedFloat Plus(PrecisionContext ctx)`<br>
 Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent, and also converts negative zero
 to positive zero.
* `ExtendedFloat Pow(ExtendedFloat exponent,
   PrecisionContext ctx)`<br>
 Raises this object's value to the given exponent.
* `ExtendedFloat Pow(int exponentSmall)`<br>
 Raises this object's value to the given exponent.
* `ExtendedFloat Pow(int exponentSmall,
   PrecisionContext ctx)`<br>
 Raises this object's value to the given exponent.
* `BigInteger Precision()`<br>
 Finds the number of digits in this number's mantissa.
* `ExtendedFloat Quantize(BigInteger desiredExponent,
        PrecisionContext ctx)`<br>
 Returns a binary float with the same value but a new exponent.
* `ExtendedFloat Quantize(ExtendedFloat otherValue,
        PrecisionContext ctx)`<br>
 Returns a binary float with the same value as this object but with the same
 exponent as another binary float.
* `ExtendedFloat Quantize(int desiredExponentSmall,
        PrecisionContext ctx)`<br>
 Returns a binary float with the same value but a new exponent.
* `ExtendedFloat Reduce(PrecisionContext ctx)`<br>
 Removes trailing zeros from this object's mantissa.
* `ExtendedFloat Remainder(ExtendedFloat divisor,
         PrecisionContext ctx)`<br>
 Finds the remainder that results when dividing two arbitrary-precision
 binary floats.
* `ExtendedFloat RemainderNaturalScale(ExtendedFloat divisor)`<br>
 Not documented yet.
* `ExtendedFloat RemainderNaturalScale(ExtendedFloat divisor,
                     PrecisionContext ctx)`<br>
 Calculates the remainder of a number by the formula this - ((this / divisor)
 * divisor).
* `ExtendedFloat RemainderNear(ExtendedFloat divisor,
             PrecisionContext ctx)`<br>
 Finds the distance to the closest multiple of the given divisor, based on
 the result of dividing this object's value by another object's value.
* `ExtendedFloat RoundToBinaryPrecision(PrecisionContext ctx)`<br>
 Deprecated.
Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.
 Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.
* `ExtendedFloat RoundToExponent(BigInteger exponent,
               PrecisionContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to a
 new exponent if necessary.
* `ExtendedFloat RoundToExponent(int exponentSmall,
               PrecisionContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to a
 new exponent if necessary.
* `ExtendedFloat RoundToExponentExact(BigInteger exponent,
                    PrecisionContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to
 the given exponent, and signals an invalid operation if the result
 would be inexact.
* `ExtendedFloat RoundToExponentExact(int exponentSmall,
                    PrecisionContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to
 the given exponent, and signals an invalid operation if the result
 would be inexact.
* `ExtendedFloat RoundToIntegralExact(PrecisionContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to an
 integer, and signals an invalid operation if the result would be
 inexact.
* `ExtendedFloat RoundToIntegralNoRoundedFlag(PrecisionContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to an
 integer, without adding the FlagInexact or FlagRounded flags.
* `ExtendedFloat RoundToPrecision(PrecisionContext ctx)`<br>
 Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent.
* `ExtendedFloat ScaleByPowerOfTwo(BigInteger bigPlaces)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `ExtendedFloat ScaleByPowerOfTwo(BigInteger bigPlaces,
                 PrecisionContext ctx)`<br>
 Returns a number similar to this number but with its scale adjusted.
* `ExtendedFloat ScaleByPowerOfTwo(int places)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `ExtendedFloat ScaleByPowerOfTwo(int places,
                 PrecisionContext ctx)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `int signum()`<br>
 Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `ExtendedFloat SquareRoot(PrecisionContext ctx)`<br>
 Finds the square root of this object's value.
* `ExtendedFloat Subtract(ExtendedFloat otherValue)`<br>
 Subtracts an arbitrary-precision binary float from this instance and returns
 the result..
* `ExtendedFloat Subtract(ExtendedFloat otherValue,
        PrecisionContext ctx)`<br>
 Subtracts an arbitrary-precision binary float from this instance.
* `BigInteger ToBigInteger()`<br>
 Converts this value to an arbitrary-precision integer.
* `BigInteger ToBigIntegerExact()`<br>
 Converts this value to an arbitrary-precision integer, checking whether the
 value contains a fractional part.
* `double ToDouble()`<br>
 Converts this value to a 64-bit floating-point number.
* `String ToEngineeringString()`<br>
 Converts this value to an extended decimal, then returns the value of that
 decimal's ToEngineeringString method.
* `ExtendedDecimal ToExtendedDecimal()`<br>
 Converts this value to an extended decimal.
* `String ToPlainString()`<br>
 Converts this value to a string, but without exponential notation.
* `float ToSingle()`<br>
 Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
 Converts this value to a string.
* `ExtendedFloat Ulp()`<br>
 Returns the unit in the last place.

## Field Details

### One
    public static final ExtendedFloat One
Represents the number 1.
### Zero
    public static final ExtendedFloat Zero
Represents the number 0.
### NegativeZero
    public static final ExtendedFloat NegativeZero
Represents the number negative zero.
### Ten
    public static final ExtendedFloat Ten
Represents the number 10.
### NaN
    public static final ExtendedFloat NaN
A not-a-number value.
### SignalingNaN
    public static final ExtendedFloat SignalingNaN
A not-a-number value that signals an invalid operation flag when it&#x27;s
 passed as an argument to any arithmetic operation in
 arbitrary-precision binary float.
### PositiveInfinity
    public static final ExtendedFloat PositiveInfinity
Positive infinity, greater than any other number.
### NegativeInfinity
    public static final ExtendedFloat NegativeInfinity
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

### EqualsInternal
    public boolean EqualsInternal(ExtendedFloat otherValue)
Determines whether this object's mantissa and exponent are equal to those of
 another object.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

**Returns:**

* True if this object's mantissa and exponent are equal to those of
 another object; otherwise, false.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### equals
    public boolean equals(ExtendedFloat other)
Determines whether this object's mantissa and exponent are equal to those of
 another object.

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

**Returns:**

* True if this object's mantissa and exponent are equal to those of
 another object; otherwise, false.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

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

### CreateNaN
    public static ExtendedFloat CreateNaN(BigInteger diag)
Creates a not-a-number arbitrary-precision binary float.

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

**Returns:**

* A quiet not-a-number.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>diag</code> is less than 0.

### CreateNaN
    public static ExtendedFloat CreateNaN(BigInteger diag, boolean signaling, boolean negative, PrecisionContext ctx)
Creates a not-a-number arbitrary-precision binary float.

**Parameters:**

* <code>diag</code> - A number to use as diagnostic information associated with this
 object. If none is needed, should be zero.

* <code>signaling</code> - Whether the return value will be signaling (true) or quiet
 (false).

* <code>negative</code> - Whether the return value is negative.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>diag</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>diag</code> is less than 0.

### Create
    public static ExtendedFloat Create(int mantissaSmall, int exponentSmall)
Creates a number with the value exponent*2^mantissa.

**Parameters:**

* <code>mantissaSmall</code> - The un-scaled value.

* <code>exponentSmall</code> - The binary exponent.

**Returns:**

* An arbitrary-precision binary float.

### Create
    public static ExtendedFloat Create(BigInteger mantissa, BigInteger exponent)
Creates a number with the value exponent*2^mantissa.

**Parameters:**

* <code>mantissa</code> - The un-scaled value.

* <code>exponent</code> - The binary exponent.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>mantissa</code> or
 <code>exponent</code> is null.

### FromString
    public static ExtendedFloat FromString(String str, int offset, int length, PrecisionContext ctx)
Creates a binary float from a string that represents a number. Note that if
 the string contains a negative exponent, the resulting value might
 not be exact. However, the resulting binary float will contain enough
 precision to accurately convert it to a 32-bit or 64-bit floating
 point number (float or double). <p>The format of the string generally
 consists of:</p> <ul> <li>An optional plus sign ("+" , U+002B) or
 minus sign ("-", U+002D) (if '-' , the value is negative.)</li>
 <li>One or more digits, with a single optional decimal point after
 the first digit and before the last digit.</li> <li>Optionally,
 "E+"/"e+" (positive exponent) or "E-"/"e-" (negative exponent) plus
 one or more digits specifying the exponent.</li></ul> <p>The string
 can also be "-INF", "-Infinity", "Infinity", "INF", quiet NaN ("NaN")
 followed by any number of digits, or signaling NaN ("sNaN") followed
 by any number of digits, all in any combination of upper and lower
 case.</p> <p>All characters mentioned above are the corresponding
 characters in the Basic Latin range. In particular, the digits must
 be the basic digits 0 to 9 (U + 0030 to U + 0039). The string is not
 allowed to contain white space characters, including spaces.</p>

**Parameters:**

* <code>str</code> - A text string.

* <code>offset</code> - A zero-based index showing where the desired portion of <code>str</code> begins.

* <code>length</code> - The length, in code units, of the desired portion of <code>str</code> (but not more than <code>str</code> 's length).

* <code>ctx</code> - A PrecisionContext object specifying the precision, rounding, and
 exponent range to apply to the parsed number. Can be null.

**Returns:**

* The parsed number, converted to arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>IllegalArgumentException</code> - Either <code>offset</code> or <code>length</code> is
 less than 0 or greater than <code>str</code> 's length, or <code>str</code> ' s
 length minus <code>offset</code> is less than <code>length</code>.

### FromString
    public static ExtendedFloat FromString(String str)
Creates a binary float from a string that represents a number. See the
 four-parameter FromString method.

**Parameters:**

* <code>str</code> - The parameter <code>str</code> is not documented yet.

**Returns:**

* The parsed number, converted to arbitrary-precision binary float.

### FromString
    public static ExtendedFloat FromString(String str, PrecisionContext ctx)
Not documented yet.

**Parameters:**

* <code>str</code> - A text string.

* <code>ctx</code> - A PrecisionContext object specifying the precision, rounding, and
 exponent range to apply to the parsed number. Can be null.

**Returns:**

* The parsed number, converted to arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

### FromString
    public static ExtendedFloat FromString(String str, int offset, int length)
Not documented yet.

**Parameters:**

* <code>str</code> - A text string.

* <code>offset</code> - A zero-based index showing where the desired portion of <code>str</code> begins.

* <code>length</code> - The length, in code units, of the desired portion of <code>str</code> (but not more than <code>str</code> 's length).

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>IllegalArgumentException</code> - Either <code>offset</code> or <code>length</code> is
 less than 0 or greater than <code>str</code> 's length, or <code>str</code> ' s
 length minus <code>offset</code> is less than <code>length</code>.

### ToBigInteger
    public BigInteger ToBigInteger()
Converts this value to an arbitrary-precision integer. Any fractional part
 of this value will be discarded when converting to a big integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

### ToBigIntegerExact
    public BigInteger ToBigIntegerExact()
Converts this value to an arbitrary-precision integer, checking whether the
 value contains a fractional part.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

* <code>ArithmeticException</code> - This object's value is not an exact integer.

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
    public static ExtendedFloat FromSingle(float flt)
Creates a binary float from a 32-bit floating-point number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the floating point
 number to a string first.

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.

**Returns:**

* A binary float with the same value as <code>flt</code>.

### FromBigInteger
    public static ExtendedFloat FromBigInteger(BigInteger bigint)
Converts a big integer to the same value as a binary float.

**Parameters:**

* <code>bigint</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigint</code> is null.

### FromInt64
    public static ExtendedFloat FromInt64(long valueSmall)
Converts a 64-bit integer to the same value as a binary float.

**Parameters:**

* <code>valueSmall</code> - A 64-bit signed integer.

**Returns:**

* An arbitrary-precision binary float with the exponent set to 0.

### FromInt32
    public static ExtendedFloat FromInt32(int valueSmaller)
Creates a binary float from a 32-bit signed integer.

**Parameters:**

* <code>valueSmaller</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float with the exponent set to 0.

### FromDouble
    public static ExtendedFloat FromDouble(double dbl)
Creates a binary float from a 64-bit floating-point number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the floating point
 number to a string first.

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.

**Returns:**

* A binary float with the same value as <code>dbl</code>.

### ToExtendedDecimal
    public ExtendedDecimal ToExtendedDecimal()
Converts this value to an extended decimal.

**Returns:**

* An extended decimal with the same value as this extended float.

### toString
    public String toString()
Converts this value to a string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object. The value is converted to
 decimal and the decimal form of this number's value is returned.

### ToEngineeringString
    public String ToEngineeringString()
Converts this value to an extended decimal, then returns the value of that
 decimal's ToEngineeringString method.

**Returns:**

* A text string.

### ToPlainString
    public String ToPlainString()
Converts this value to a string, but without exponential notation.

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
Returns whether this object is a not-a-number value.

**Returns:**

* True if this object is a not-a-number value; otherwise, false.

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
    public ExtendedFloat Abs()
Gets the absolute value of this object.

**Returns:**

* An arbitrary-precision binary float.

### Negate
    public ExtendedFloat Negate()
Gets an object with the same value as this one, but with the sign reversed.

**Returns:**

* An arbitrary-precision binary float. If this value is positive zero,
 returns positive zero.

### Divide
    public ExtendedFloat Divide(ExtendedFloat divisor)
Divides this object by another binary float and returns the result. When
 possible, the result will be exact.

**Parameters:**

* <code>divisor</code> - The divisor.

**Returns:**

* The quotient of the two numbers. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0.

**Throws:**

* <code>ArithmeticException</code> - The result can't be exact because it would have
 a nonterminating binary expansion.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToSameExponent
    public ExtendedFloat DivideToSameExponent(ExtendedFloat divisor, Rounding rounding)
Divides this object by another binary float and returns a result with the
 same exponent as this object (the dividend).

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>rounding</code> - The rounding mode to use if the result must be scaled down
 to have the same exponent as this value.

**Returns:**

* The quotient of the two numbers. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0.

**Throws:**

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary and
 the result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToIntegerNaturalScale
    public ExtendedFloat DivideToIntegerNaturalScale(ExtendedFloat divisor)
Divides two arbitrary-precision binary floats, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value's exponent minus the divisor's exponent.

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
    public ExtendedFloat Reduce(PrecisionContext ctx)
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
    public ExtendedFloat RemainderNaturalScale(ExtendedFloat divisor)
Not documented yet.

**Parameters:**

* <code>divisor</code> - Another arbitrary-precision binary float.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### RemainderNaturalScale
    public ExtendedFloat RemainderNaturalScale(ExtendedFloat divisor, PrecisionContext ctx)
Calculates the remainder of a number by the formula this - ((this / divisor)
 * divisor). This is meant to be similar to the remainder operation in
 Java's BigDecimal.

**Parameters:**

* <code>divisor</code> - Another arbitrary-precision binary float.

* <code>ctx</code> - A precision context object to control the precision, rounding,
 and exponent range of the integer part of the result. This context
 will be used only in the division portion of the remainder
 calculation. Flags will be set on the given context only if the
 context's HasFlags is true and the integer part of the division
 result doesn't fit the precision and exponent range without rounding.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToExponent
    public ExtendedFloat DivideToExponent(ExtendedFloat divisor, long desiredExponentSmall, PrecisionContext ctx)
Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision binary float.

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
 exponent is outside that range.

**Throws:**

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary and
 the result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### Divide
    public ExtendedFloat Divide(ExtendedFloat divisor, PrecisionContext ctx)
Divides this arbitrary-precision binary float by another arbitrary-precision
 binary float object. The preferred exponent for the result is this
 object's exponent minus the divisor's exponent.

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
 the dividend are 0.

**Throws:**

* <code>ArithmeticException</code> - Either <code>ctx</code> is null or <code>ctx</code> 's
 precision is 0, and the result would have a nonterminating binary
 expansion; or, the rounding mode is Rounding.Unnecessary and the
 result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToExponent
    public ExtendedFloat DivideToExponent(ExtendedFloat divisor, long desiredExponentSmall, Rounding rounding)
Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision binary float.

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
 the dividend are 0.

**Throws:**

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary and
 the result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToExponent
    public ExtendedFloat DivideToExponent(ExtendedFloat divisor, BigInteger exponent, PrecisionContext ctx)
Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision binary float.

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
 exponent is outside that range.

**Throws:**

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary and
 the result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> or <code>exponent</code> is null.

### DivideToExponent
    public ExtendedFloat DivideToExponent(ExtendedFloat divisor, BigInteger desiredExponent, Rounding rounding)
Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision binary float.

* <code>desiredExponent</code> - The desired exponent. A negative number places the
 cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal
 point.

* <code>rounding</code> - The rounding mode to use if the result must be scaled down
 to have the same exponent as this value.

**Returns:**

* The quotient of the two objects. Signals FlagDivideByZero and
 returns infinity if the divisor is 0 and the dividend is nonzero.
 Signals FlagInvalid and returns not-a-number (NaN) if the divisor and
 the dividend are 0.

**Throws:**

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary and
 the result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> or <code>desiredExponent</code> is null.

### Abs
    public ExtendedFloat Abs(PrecisionContext context)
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
    public ExtendedFloat Negate(PrecisionContext context)
Returns a binary float with the same value as this object but with the sign
 reversed.

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags are
 in addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float. If this value is positive zero,
 returns positive zero.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>context</code> is null.

### Add
    public ExtendedFloat Add(ExtendedFloat otherValue)
Adds this object and another binary float and returns the result.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

**Returns:**

* The sum of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Subtract
    public ExtendedFloat Subtract(ExtendedFloat otherValue)
Subtracts an arbitrary-precision binary float from this instance and returns
 the result..

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Subtract
    public ExtendedFloat Subtract(ExtendedFloat otherValue, PrecisionContext ctx)
Subtracts an arbitrary-precision binary float from this instance.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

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
    public ExtendedFloat Multiply(ExtendedFloat otherValue)
Multiplies two binary floats. The resulting exponent will be the sum of the
 exponents of the two binary floats.

**Parameters:**

* <code>otherValue</code> - Another binary float.

**Returns:**

* The product of the two binary floats.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### MultiplyAndAdd
    public ExtendedFloat MultiplyAndAdd(ExtendedFloat multiplicand, ExtendedFloat augend)
Multiplies by one binary float, and then adds another binary float.

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.

**Returns:**

* The result this * multiplicand + augend.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>multiplicand</code> or
 <code>augend</code> is null.

### DivideToIntegerNaturalScale
    public ExtendedFloat DivideToIntegerNaturalScale(ExtendedFloat divisor, PrecisionContext ctx)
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

* The integer part of the quotient of the two objects. Returns null if
 the return value would overflow the exponent range. A caller can
 handle a null return value by treating it as positive infinity if
 both operands have the same sign or as negative infinity if both
 operands have different signs. Signals FlagDivideByZero and returns
 infinity if the divisor is 0 and the dividend is nonzero. Signals
 FlagInvalid and returns not-a-number (NaN) if the divisor and the
 dividend are 0.

**Throws:**

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary and
 the integer part of the result is not exact.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### DivideToIntegerZeroScale
    public ExtendedFloat DivideToIntegerZeroScale(ExtendedFloat divisor, PrecisionContext ctx)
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
    public ExtendedFloat Remainder(ExtendedFloat divisor, PrecisionContext ctx)
Finds the remainder that results when dividing two arbitrary-precision
 binary floats.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision binary float.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* The remainder of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### RemainderNear
    public ExtendedFloat RemainderNear(ExtendedFloat divisor, PrecisionContext ctx)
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
    public ExtendedFloat NextMinus(PrecisionContext ctx)
Finds the largest value that's smaller than the given value.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and exponent
 range of the result. The rounding mode from this context is ignored.
 If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags).

**Returns:**

* Returns the largest value that's less than the given value. Returns
 negative infinity if the result is negative infinity.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null, the
 precision is 0, or <code>ctx</code> has an unlimited exponent range.

### NextPlus
    public ExtendedFloat NextPlus(PrecisionContext ctx)
Finds the smallest value that's greater than the given value.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and exponent
 range of the result. The rounding mode from this context is ignored.
 If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags).

**Returns:**

* Returns the smallest value that's greater than the given value.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null, the
 precision is 0, or <code>ctx</code> has an unlimited exponent range.

### NextToward
    public ExtendedFloat NextToward(ExtendedFloat otherValue, PrecisionContext ctx)
Finds the next value that is closer to the other object's value than this
 object's value.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

* <code>ctx</code> - A precision context object to control the precision and exponent
 range of the result. The rounding mode from this context is ignored.
 If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags).

**Returns:**

* Returns the next value that is closer to the other object' s value
 than this object's value.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null, the
 precision is 0, or <code>ctx</code> has an unlimited exponent range.

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### Max
    public static ExtendedFloat Max(ExtendedFloat first, ExtendedFloat second, PrecisionContext ctx)
Gets the greater value between two binary floats.

**Parameters:**

* <code>first</code> - An arbitrary-precision binary float.

* <code>second</code> - Another arbitrary-precision binary float.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The larger value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### Min
    public static ExtendedFloat Min(ExtendedFloat first, ExtendedFloat second, PrecisionContext ctx)
Gets the lesser value between two binary floats.

**Parameters:**

* <code>first</code> - An arbitrary-precision binary float.

* <code>second</code> - Another arbitrary-precision binary float.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The smaller value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MaxMagnitude
    public static ExtendedFloat MaxMagnitude(ExtendedFloat first, ExtendedFloat second, PrecisionContext ctx)
Gets the greater value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - Another arbitrary-precision binary float.

* <code>second</code> - An arbitrary-precision binary float. (3).

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MinMagnitude
    public static ExtendedFloat MinMagnitude(ExtendedFloat first, ExtendedFloat second, PrecisionContext ctx)
Gets the lesser value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - Another arbitrary-precision binary float.

* <code>second</code> - An arbitrary-precision binary float. (3).

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### Max
    public static ExtendedFloat Max(ExtendedFloat first, ExtendedFloat second)
Gets the greater value between two binary floats.

**Parameters:**

* <code>first</code> - An arbitrary-precision binary float.

* <code>second</code> - Another arbitrary-precision binary float.

**Returns:**

* The larger value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### Min
    public static ExtendedFloat Min(ExtendedFloat first, ExtendedFloat second)
Gets the lesser value between two binary floats.

**Parameters:**

* <code>first</code> - An arbitrary-precision binary float.

* <code>second</code> - Another arbitrary-precision binary float.

**Returns:**

* The smaller value of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MaxMagnitude
    public static ExtendedFloat MaxMagnitude(ExtendedFloat first, ExtendedFloat second)
Gets the greater value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - Another arbitrary-precision binary float.

* <code>second</code> - An arbitrary-precision binary float. (3).

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### MinMagnitude
    public static ExtendedFloat MinMagnitude(ExtendedFloat first, ExtendedFloat second)
Gets the lesser value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - Another arbitrary-precision binary float.

* <code>second</code> - An arbitrary-precision binary float. (3).

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>first</code> or <code>second</code> is null.

### compareTo
    public int compareTo(ExtendedFloat other)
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

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;ExtendedFloat&gt;</code>

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

**Returns:**

* Less than 0 if this object's value is less than the other value, or
 greater than 0 if this object's value is greater than the other value
 or if <code>other</code> is null, or 0 if both values are equal.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>other</code> is null.

### CompareToWithContext
    public ExtendedFloat CompareToWithContext(ExtendedFloat other, PrecisionContext ctx)
Compares the mathematical values of this object and another object. <p>In
 this method, negative zero and positive zero are considered
 equal.</p> <p>If this object or the other object is a quiet NaN or
 signaling NaN, this method returns a quiet NaN, and will signal a
 FlagInvalid flag if either is a signaling NaN.</p>

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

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
    public ExtendedFloat CompareToSignal(ExtendedFloat other, PrecisionContext ctx)
Compares the mathematical values of this object and another object, treating
 quiet NaN as signaling. <p>In this method, negative zero and positive
 zero are considered equal.</p> <p>If this object or the other object
 is a quiet NaN or signaling NaN, this method will return a quiet NaN
 and will signal a FlagInvalid flag.</p>

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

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
    public ExtendedFloat Add(ExtendedFloat otherValue, PrecisionContext ctx)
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
    public ExtendedFloat Quantize(BigInteger desiredExponent, PrecisionContext ctx)
Returns a binary float with the same value but a new exponent.

**Parameters:**

* <code>desiredExponent</code> - An arbitrary-precision integer.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* A binary float with the same value as this object but with the
 exponent changed. Signals FlagInvalid and returns not-a-number (NaN)
 if an overflow error occurred, or the rounded result can't fit the
 given precision, or if the context defines an exponent range and the
 given exponent is outside that range.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>desiredExponent</code>
 is null.

### Quantize
    public ExtendedFloat Quantize(int desiredExponentSmall, PrecisionContext ctx)
Returns a binary float with the same value but a new exponent.

**Parameters:**

* <code>desiredExponentSmall</code> - A 32-bit signed integer.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* A binary float with the same value as this object but with the
 exponent changed. Signals FlagInvalid and returns not-a-number (NaN)
 if an overflow error occurred, or the rounded result can't fit the
 given precision, or if the context defines an exponent range and the
 given exponent is outside that range.

### Quantize
    public ExtendedFloat Quantize(ExtendedFloat otherValue, PrecisionContext ctx)
Returns a binary float with the same value as this object but with the same
 exponent as another binary float.

**Parameters:**

* <code>otherValue</code> - A binary float containing the desired exponent of the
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

* A binary float with the same value as this object but with the
 exponent changed. Signals FlagInvalid and returns not-a-number (NaN)
 if an overflow error occurred, or the result can't fit the given
 precision without rounding. Signals FlagInvalid and returns
 not-a-number (NaN) if the new exponent is outside of the valid range
 of the precision context, if it defines an exponent range.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>otherValue</code> is
 null.

### RoundToIntegralExact
    public ExtendedFloat RoundToIntegralExact(PrecisionContext ctx)
Returns a binary number with the same value as this object but rounded to an
 integer, and signals an invalid operation if the result would be
 inexact.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

**Returns:**

* A binary number rounded to the closest integer representable in the
 given precision. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding. Signals
 FlagInvalid and returns not-a-number (NaN) if the precision context
 defines an exponent range, the new exponent must be changed to 0 when
 rounding, and 0 is outside of the valid range of the precision
 context.

### RoundToIntegralNoRoundedFlag
    public ExtendedFloat RoundToIntegralNoRoundedFlag(PrecisionContext ctx)
Returns a binary number with the same value as this object but rounded to an
 integer, without adding the FlagInexact or FlagRounded flags.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding of the
 result. If HasFlags of the context is true, will also store the flags
 resulting from the operation (the flags are in addition to the
 pre-existing flags), except that this function will never add the
 FlagRounded and FlagInexact flags (the only difference between this
 and RoundToExponentExact). Can be null, in which case the default
 rounding mode is HalfEven.

**Returns:**

* A binary number rounded to the closest integer representable in the
 given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Signals FlagInvalid
 and returns not-a-number (NaN) if the precision context defines an
 exponent range, the new exponent must be changed to 0 when rounding,
 and 0 is outside of the valid range of the precision context.

### RoundToExponentExact
    public ExtendedFloat RoundToExponentExact(BigInteger exponent, PrecisionContext ctx)
Returns a binary number with the same value as this object but rounded to
 the given exponent, and signals an invalid operation if the result
 would be inexact.

**Parameters:**

* <code>exponent</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the sixteenth
 (10b^-3, 0.0001b), and 3 means round to the sixteen-place (10b^3,
 1000b). A value of 0 rounds the number to an integer.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* A binary number rounded to the closest value representable in the
 given precision. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding. Signals
 FlagInvalid and returns not-a-number (NaN) if the precision context
 defines an exponent range, the new exponent must be changed to the
 given exponent when rounding, and the given exponent is outside of
 the valid range of the precision context.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### RoundToExponent
    public ExtendedFloat RoundToExponent(BigInteger exponent, PrecisionContext ctx)
Returns a binary number with the same value as this object but rounded to a
 new exponent if necessary.

**Parameters:**

* <code>exponent</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the sixteenth
 (10b^-3, 0.0001b), and 3 means round to the sixteen-place (10b^3,
 1000b). A value of 0 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null, in which case the
 default rounding mode is HalfEven.

**Returns:**

* A binary number rounded to the closest value representable in the
 given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Signals FlagInvalid
 and returns not-a-number (NaN) if the precision context defines an
 exponent range, the new exponent must be changed to the given
 exponent when rounding, and the given exponent is outside of the
 valid range of the precision context.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### RoundToExponentExact
    public ExtendedFloat RoundToExponentExact(int exponentSmall, PrecisionContext ctx)
Returns a binary number with the same value as this object but rounded to
 the given exponent, and signals an invalid operation if the result
 would be inexact.

**Parameters:**

* <code>exponentSmall</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places number. For example, -3 means round to the sixteenth (10b^-3,
 0.0001b), and 3 means round to the sixteen-place (10b^3, 1000b). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* A binary number rounded to the closest value representable in the
 given precision. Signals FlagInvalid and returns not-a-number (NaN)
 if the result can't fit the given precision without rounding. Signals
 FlagInvalid and returns not-a-number (NaN) if the precision context
 defines an exponent range, the new exponent must be changed to the
 given exponent when rounding, and the given exponent is outside of
 the valid range of the precision context.

### RoundToExponent
    public ExtendedFloat RoundToExponent(int exponentSmall, PrecisionContext ctx)
Returns a binary number with the same value as this object but rounded to a
 new exponent if necessary.

**Parameters:**

* <code>exponentSmall</code> - The minimum exponent the result can have. This is the
 maximum number of fractional digits in the result, expressed as a
 negative number. Can also be positive, which eliminates lower-order
 places number. For example, -3 means round to the sixteenth (10b^-3,
 0.0001b), and 3 means round to the sixteen-place (10b^3, 1000b). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null, in which case the
 default rounding mode is HalfEven.

**Returns:**

* A binary number rounded to the closest value representable in the
 given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Signals FlagInvalid
 and returns not-a-number (NaN) if the precision context defines an
 exponent range, the new exponent must be changed to the given
 exponent when rounding, and the given exponent is outside of the
 valid range of the precision context.

### Multiply
    public ExtendedFloat Multiply(ExtendedFloat op, PrecisionContext ctx)
Multiplies two binary floats. The resulting scale will be the sum of the
 scales of the two binary floats. The result's sign is positive if
 both operands have the same sign, and negative if they have different
 signs.

**Parameters:**

* <code>op</code> - Another binary float.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The product of the two binary floats.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>op</code> is null.

### MultiplyAndAdd
    public ExtendedFloat MultiplyAndAdd(ExtendedFloat op, ExtendedFloat augend, PrecisionContext ctx)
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
    public ExtendedFloat MultiplyAndSubtract(ExtendedFloat op, ExtendedFloat subtrahend, PrecisionContext ctx)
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
    public ExtendedFloat RoundToPrecision(PrecisionContext ctx)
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
    public ExtendedFloat Plus(PrecisionContext ctx)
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
    @Deprecated public ExtendedFloat RoundToBinaryPrecision(PrecisionContext ctx)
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
    public ExtendedFloat SquareRoot(PrecisionContext ctx)
Finds the square root of this object's value.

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
 number, but the return value is still NaN).

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### Exp
    public ExtendedFloat Exp(PrecisionContext ctx)
Finds e (the base of natural logarithms) raised to the power of this
 object's value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as the exponential function's results are generally not
 exact.</i>

**Returns:**

* Exponential of this object. If this object's value is 1, returns an
 approximation to " e" within the given precision.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### Log
    public ExtendedFloat Log(PrecisionContext ctx)
Finds the natural logarithm of this object, that is, the power (exponent)
 that e (the base of natural logarithms) must be raised to in order to
 equal this object's value.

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

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### Log10
    public ExtendedFloat Log10(PrecisionContext ctx)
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
    public ExtendedFloat Pow(ExtendedFloat exponent, PrecisionContext ctx)
Raises this object's value to the given exponent.

**Parameters:**

* <code>exponent</code> - An arbitrary-precision binary float.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* This^exponent. Signals the flag FlagInvalid and returns NaN if this
 object and exponent are both 0; or if this value is less than 0 and
 the exponent either has a fractional part or is infinity.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0), and
 the exponent has a fractional part.

* <code>NullPointerException</code> - The parameter <code>exponent</code> is null.

### Pow
    public ExtendedFloat Pow(int exponentSmall, PrecisionContext ctx)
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
    public ExtendedFloat Pow(int exponentSmall)
Raises this object&#x27;s value to the given exponent.

**Parameters:**

* <code>exponentSmall</code> - A 32-bit signed integer.

**Returns:**

* This^exponent. Returns not-a-number (NaN) if this object and
 exponent are both 0.

### PI
    public static ExtendedFloat PI(PrecisionContext ctx)
Finds the constant &#x3c0;.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). <i>This parameter cannot be
 null, as &#x3c0; can never be represented exactly.</i>

**Returns:**

* π rounded to the given precision.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### MovePointLeft
    public ExtendedFloat MovePointLeft(int places)
Returns a number similar to this number but with the radix point moved to
 the left.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### MovePointLeft
    public ExtendedFloat MovePointLeft(int places, PrecisionContext ctx)
Returns a number similar to this number but with the radix point moved to
 the left.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float.

### MovePointLeft
    public ExtendedFloat MovePointLeft(BigInteger bigPlaces)
Returns a number similar to this number but with the radix point moved to
 the left.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### MovePointLeft
    public ExtendedFloat MovePointLeft(BigInteger bigPlaces, PrecisionContext ctx)
Returns a number similar to this number but with the radix point moved to
 the left.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### MovePointRight
    public ExtendedFloat MovePointRight(int places)
Returns a number similar to this number but with the radix point moved to
 the right.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### MovePointRight
    public ExtendedFloat MovePointRight(int places, PrecisionContext ctx)
Returns a number similar to this number but with the radix point moved to
 the right.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float.

### MovePointRight
    public ExtendedFloat MovePointRight(BigInteger bigPlaces)
Returns a number similar to this number but with the radix point moved to
 the right.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### MovePointRight
    public ExtendedFloat MovePointRight(BigInteger bigPlaces, PrecisionContext ctx)
Returns a number similar to this number but with the radix point moved to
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

### ScaleByPowerOfTwo
    public ExtendedFloat ScaleByPowerOfTwo(int places)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### ScaleByPowerOfTwo
    public ExtendedFloat ScaleByPowerOfTwo(int places, PrecisionContext ctx)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* An arbitrary-precision binary float.

### ScaleByPowerOfTwo
    public ExtendedFloat ScaleByPowerOfTwo(BigInteger bigPlaces)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigPlaces</code> is
 null.

### ScaleByPowerOfTwo
    public ExtendedFloat ScaleByPowerOfTwo(BigInteger bigPlaces, PrecisionContext ctx)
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
    public ExtendedFloat Ulp()
Returns the unit in the last place. The mantissa will be 1 and the exponent
 will be this number's exponent. Returns 1 with an exponent of 0 if
 this number is infinity or NaN.

**Returns:**

* An arbitrary-precision binary float.

### DivideAndRemainderNaturalScale
    public ExtendedFloat[] DivideAndRemainderNaturalScale(ExtendedFloat divisor)
Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.

**Parameters:**

* <code>divisor</code> - The number to divide by.

**Returns:**

* A 2 element array consisting of the quotient and remainder in that
 order.

### DivideAndRemainderNaturalScale
    public ExtendedFloat[] DivideAndRemainderNaturalScale(ExtendedFloat divisor, PrecisionContext ctx)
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
