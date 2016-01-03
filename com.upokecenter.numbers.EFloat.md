# com.upokecenter.numbers.EFloat

    public final class EFloat extends Object implements Comparable<EFloat>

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

* `static EFloat NaN`<br>
 A not-a-number value.
* `static EFloat NegativeInfinity`<br>
 Negative infinity, less than any other number.
* `static EFloat NegativeZero`<br>
 Represents the number negative zero.
* `static EFloat One`<br>
 Represents the number 1.
* `static EFloat PositiveInfinity`<br>
 Positive infinity, greater than any other number.
* `static EFloat SignalingNaN`<br>
 A not-a-number value that signals an invalid operation flag when it's
 passed as an argument to any arithmetic operation in
 arbitrary-precision binary float.
* `static EFloat Ten`<br>
 Represents the number 10.
* `static EFloat Zero`<br>
 Represents the number 0.

## Methods

* `EFloat Abs()`<br>
 Gets the absolute value of this object.
* `EFloat Abs(EContext context)`<br>
 Finds the absolute value of this object (if it's negative, it becomes
 positive).
* `EFloat Add(EFloat otherValue)`<br>
 Adds this object and another binary float and returns the result.
* `EFloat Add(EFloat otherValue,
   EContext ctx)`<br>
 Finds the sum of this object and another object.
* `int compareTo(EFloat other)`<br>
 Compares the mathematical values of this object and another object,
 accepting NaN values.
* `EFloat CompareToSignal(EFloat other,
               EContext ctx)`<br>
 Compares the mathematical values of this object and another object, treating
 quiet NaN as signaling.
* `EFloat CompareToWithContext(EFloat other,
                    EContext ctx)`<br>
 Compares the mathematical values of this object and another object.
* `static EFloat Create(EInteger mantissa,
      EInteger exponent)`<br>
 Creates a number with the value exponent*2^mantissa.
* `static EFloat Create(int mantissaSmall,
      int exponentSmall)`<br>
 Creates a number with the value exponent*2^mantissa.
* `static EFloat CreateNaN(EInteger diag)`<br>
 Creates a not-a-number arbitrary-precision binary float.
* `static EFloat CreateNaN(EInteger diag,
         boolean signaling,
         boolean negative,
         EContext ctx)`<br>
 Creates a not-a-number arbitrary-precision binary float.
* `static EFloat CreateWithFlags(EInteger mantissa,
               EInteger exponent,
               int flags)`<br>
* `EFloat Divide(EFloat divisor)`<br>
 Divides this object by another binary float and returns the result.
* `EFloat Divide(EFloat divisor,
      EContext ctx)`<br>
 Divides this arbitrary-precision binary float by another arbitrary-precision
 binary float object.
* `EFloat[] DivideAndRemainderNaturalScale(EFloat divisor)`<br>
 Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.
* `EFloat[] DivideAndRemainderNaturalScale(EFloat divisor,
                              EContext ctx)`<br>
 Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale.
* `EFloat DivideToExponent(EFloat divisor,
                EInteger exponent,
                EContext ctx)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `EFloat DivideToExponent(EFloat divisor,
                EInteger desiredExponent,
                ERounding rounding)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `EFloat DivideToExponent(EFloat divisor,
                long desiredExponentSmall,
                EContext ctx)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `EFloat DivideToExponent(EFloat divisor,
                long desiredExponentSmall,
                ERounding rounding)`<br>
 Divides two arbitrary-precision binary floats, and gives a particular
 exponent to the result.
* `EFloat DivideToIntegerNaturalScale(EFloat divisor)`<br>
 Divides two arbitrary-precision binary floats, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value's exponent minus the divisor's exponent.
* `EFloat DivideToIntegerNaturalScale(EFloat divisor,
                           EContext ctx)`<br>
 Divides this object by another object, and returns the integer part of the
 result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.
* `EFloat DivideToIntegerZeroScale(EFloat divisor,
                        EContext ctx)`<br>
 Divides this object by another object, and returns the integer part of the
 result, with the exponent set to 0.
* `EFloat DivideToSameExponent(EFloat divisor,
                    ERounding rounding)`<br>
 Divides this object by another binary float and returns a result with the
 same exponent as this object (the dividend).
* `boolean equals(EFloat other)`<br>
 Determines whether this object's mantissa and exponent are equal to
 those of another object.
* `boolean equals(Object obj)`<br>
 Determines whether this object's mantissa and exponent are equal to
 those of another object and that other object is an
 arbitrary-precision decimal number.
* `boolean EqualsInternal(EFloat otherValue)`<br>
 Determines whether this object's mantissa and exponent are equal to
 those of another object.
* `EFloat Exp(EContext ctx)`<br>
 Finds e (the base of natural logarithms) raised to the power of this
 object's value.
* `static EFloat FromBigInteger(EInteger bigint)`<br>
 Converts a big integer to the same value as a binary float.
* `static EFloat FromDouble(double dbl)`<br>
 Creates a binary float from a 64-bit floating-point number.
* `static EFloat FromInt32(int valueSmaller)`<br>
 Creates a binary float from a 32-bit signed integer.
* `static EFloat FromInt64(long valueSmall)`<br>
 Converts a 64-bit integer to the same value as a binary float.
* `static EFloat FromSingle(float flt)`<br>
 Creates a binary float from a 32-bit floating-point number.
* `static EFloat FromString(String str)`<br>
 Creates a binary float from a string that represents a number.
* `static EFloat FromString(String str,
          EContext ctx)`<br>
 Not documented yet.
* `static EFloat FromString(String str,
          int offset,
          int length)`<br>
 Not documented yet.
* `static EFloat FromString(String str,
          int offset,
          int length,
          EContext ctx)`<br>
 Creates a binary float from a string that represents a number.
* `EInteger getExponent()`<br>
 Gets this object's exponent.
* `EInteger getMantissa()`<br>
 Gets this object's un-scaled value.
* `EInteger getUnsignedMantissa()`<br>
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
* `EFloat Log(EContext ctx)`<br>
 Finds the natural logarithm of this object, that is, the power (exponent)
 that e (the base of natural logarithms) must be raised to in order to
 equal this object's value.
* `EFloat Log10(EContext ctx)`<br>
 Finds the base-10 logarithm of this object, that is, the power (exponent)
 that the number 10 must be raised to in order to equal this
 object's value.
* `static EFloat Max(EFloat first,
   EFloat second)`<br>
 Gets the greater value between two binary floats.
* `static EFloat Max(EFloat first,
   EFloat second,
   EContext ctx)`<br>
 Gets the greater value between two binary floats.
* `static EFloat MaxMagnitude(EFloat first,
            EFloat second)`<br>
 Gets the greater value between two values, ignoring their signs.
* `static EFloat MaxMagnitude(EFloat first,
            EFloat second,
            EContext ctx)`<br>
 Gets the greater value between two values, ignoring their signs.
* `static EFloat Min(EFloat first,
   EFloat second)`<br>
 Gets the lesser value between two binary floats.
* `static EFloat Min(EFloat first,
   EFloat second,
   EContext ctx)`<br>
 Gets the lesser value between two binary floats.
* `static EFloat MinMagnitude(EFloat first,
            EFloat second)`<br>
 Gets the lesser value between two values, ignoring their signs.
* `static EFloat MinMagnitude(EFloat first,
            EFloat second,
            EContext ctx)`<br>
 Gets the lesser value between two values, ignoring their signs.
* `EFloat MovePointLeft(EInteger bigPlaces)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `EFloat MovePointLeft(EInteger bigPlaces,
             EContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `EFloat MovePointLeft(int places)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `EFloat MovePointLeft(int places,
             EContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the left.
* `EFloat MovePointRight(EInteger bigPlaces)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `EFloat MovePointRight(EInteger bigPlaces,
              EContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `EFloat MovePointRight(int places)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `EFloat MovePointRight(int places,
              EContext ctx)`<br>
 Returns a number similar to this number but with the radix point moved to
 the right.
* `EFloat Multiply(EFloat otherValue)`<br>
 Multiplies two binary floats.
* `EFloat Multiply(EFloat op,
        EContext ctx)`<br>
 Multiplies two binary floats.
* `EFloat MultiplyAndAdd(EFloat multiplicand,
              EFloat augend)`<br>
 Multiplies by one binary float, and then adds another binary float.
* `EFloat MultiplyAndAdd(EFloat op,
              EFloat augend,
              EContext ctx)`<br>
 Multiplies by one value, and then adds another value.
* `EFloat MultiplyAndSubtract(EFloat op,
                   EFloat subtrahend,
                   EContext ctx)`<br>
 Multiplies by one value, and then subtracts another value.
* `EFloat Negate()`<br>
 Gets an object with the same value as this one, but with the sign reversed.
* `EFloat Negate(EContext context)`<br>
 Returns a binary float with the same value as this object but with the sign
 reversed.
* `EFloat NextMinus(EContext ctx)`<br>
 Finds the largest value that's smaller than the given value.
* `EFloat NextPlus(EContext ctx)`<br>
 Finds the smallest value that's greater than the given value.
* `EFloat NextToward(EFloat otherValue,
          EContext ctx)`<br>
 Finds the next value that is closer to the other object's value than this
 object's value.
* `static EFloat PI(EContext ctx)`<br>
 Finds the constant pi.
* `EFloat Plus(EContext ctx)`<br>
 Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent, and also converts negative zero
 to positive zero.
* `EFloat Pow(EFloat exponent,
   EContext ctx)`<br>
 Raises this object's value to the given exponent.
* `EFloat Pow(int exponentSmall)`<br>
 Raises this object's value to the given exponent.
* `EFloat Pow(int exponentSmall,
   EContext ctx)`<br>
 Raises this object's value to the given exponent.
* `EInteger Precision()`<br>
 Finds the number of digits in this number's mantissa.
* `EFloat Quantize(EFloat otherValue,
        EContext ctx)`<br>
 Returns a binary float with the same value as this object but with the same
 exponent as another binary float.
* `EFloat Quantize(EInteger desiredExponent,
        EContext ctx)`<br>
 Returns a binary float with the same value but a new exponent.
* `EFloat Quantize(int desiredExponentSmall,
        EContext ctx)`<br>
 Returns a binary float with the same value but a new exponent.
* `EFloat Reduce(EContext ctx)`<br>
 Removes trailing zeros from this object's mantissa.
* `EFloat Remainder(EFloat divisor,
         EContext ctx)`<br>
 Finds the remainder that results when dividing two arbitrary-precision
 binary floats.
* `EFloat RemainderNaturalScale(EFloat divisor)`<br>
 Not documented yet.
* `EFloat RemainderNaturalScale(EFloat divisor,
                     EContext ctx)`<br>
 Calculates the remainder of a number by the formula this - ((this / divisor)
 * divisor).
* `EFloat RemainderNear(EFloat divisor,
             EContext ctx)`<br>
 Finds the distance to the closest multiple of the given divisor, based on
 the result of dividing this object's value by another
 object's value.
* `EFloat RoundToBinaryPrecision(EContext ctx)`<br>
 Deprecated.
Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.
 Instead of this method use RoundToPrecision and pass a precision context
 with the IsPrecisionInBits property set.
* `EFloat RoundToExponent(EInteger exponent,
               EContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to a
 new exponent if necessary.
* `EFloat RoundToExponent(int exponentSmall,
               EContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to a
 new exponent if necessary.
* `EFloat RoundToExponentExact(EInteger exponent,
                    EContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to
 the given exponent, and signals an invalid operation if the result
 would be inexact.
* `EFloat RoundToExponentExact(int exponentSmall,
                    EContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to
 the given exponent, and signals an invalid operation if the result
 would be inexact.
* `EFloat RoundToIntegralExact(EContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to an
 integer, and signals an invalid operation if the result would be
 inexact.
* `EFloat RoundToIntegralNoRoundedFlag(EContext ctx)`<br>
 Returns a binary number with the same value as this object but rounded to an
 integer, without adding the FlagInexact or FlagRounded flags.
* `EFloat RoundToPrecision(EContext ctx)`<br>
 Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent.
* `EFloat ScaleByPowerOfTwo(EInteger bigPlaces)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `EFloat ScaleByPowerOfTwo(EInteger bigPlaces,
                 EContext ctx)`<br>
 Returns a number similar to this number but with its scale adjusted.
* `EFloat ScaleByPowerOfTwo(int places)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `EFloat ScaleByPowerOfTwo(int places,
                 EContext ctx)`<br>
 Returns a number similar to this number but with the scale adjusted.
* `int signum()`<br>
 Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `EFloat SquareRoot(EContext ctx)`<br>
 Finds the square root of this object's value.
* `EFloat Subtract(EFloat otherValue)`<br>
 Subtracts an arbitrary-precision binary float from this instance and returns
 the result..
* `EFloat Subtract(EFloat otherValue,
        EContext ctx)`<br>
 Subtracts an arbitrary-precision binary float from this instance.
* `EInteger ToBigInteger()`<br>
 Converts this value to an arbitrary-precision integer.
* `EInteger ToBigIntegerExact()`<br>
 Converts this value to an arbitrary-precision integer, checking whether the
 value contains a fractional part.
* `double ToDouble()`<br>
 Converts this value to a 64-bit floating-point number.
* `String ToEngineeringString()`<br>
 Converts this value to an extended decimal, then returns the value of that
 decimal's ToEngineeringString method.
* `EDecimal ToExtendedDecimal()`<br>
* `String ToPlainString()`<br>
 Converts this value to a string, but without exponential notation.
* `float ToSingle()`<br>
 Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
 Converts this value to a string.
* `EFloat Ulp()`<br>
 Returns the unit in the last place.

## Field Details

### One
    public static final EFloat One
Represents the number 1.
### Zero
    public static final EFloat Zero
Represents the number 0.
### NegativeZero
    public static final EFloat NegativeZero
Represents the number negative zero.
### Ten
    public static final EFloat Ten
Represents the number 10.
### NaN
    public static final EFloat NaN
A not-a-number value.
### SignalingNaN
    public static final EFloat SignalingNaN
A not-a-number value that signals an invalid operation flag when it&#x27;s
 passed as an argument to any arithmetic operation in
 arbitrary-precision binary float.
### PositiveInfinity
    public static final EFloat PositiveInfinity
Positive infinity, greater than any other number.
### NegativeInfinity
    public static final EFloat NegativeInfinity
Negative infinity, less than any other number.
## Method Details

### getExponent
    public final EInteger getExponent()
Gets this object&#x27;s exponent. This object&#x27;s value will be an
 integer if the exponent is positive or zero.

**Returns:**

* This object's exponent. This object's value will be an integer if
 the exponent is positive or zero.

### getUnsignedMantissa
    public final EInteger getUnsignedMantissa()
Gets the absolute value of this object&#x27;s un-scaled value.

**Returns:**

* The absolute value of this object's un-scaled value.

### getMantissa
    public final EInteger getMantissa()
Gets this object&#x27;s un-scaled value.

**Returns:**

* This object's un-scaled value. Will be negative if this object's
 value is negative (including a negative NaN).

### EqualsInternal
    public boolean EqualsInternal(EFloat otherValue)
Determines whether this object&#x27;s mantissa and exponent are equal to
 those of another object.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

**Returns:**

* True if this object's mantissa and exponent are equal to those of
 another object; otherwise, false.

### equals
    public boolean equals(EFloat other)
Determines whether this object&#x27;s mantissa and exponent are equal to
 those of another object.

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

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

### CreateNaN
    public static EFloat CreateNaN(EInteger diag)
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
    public static EFloat CreateNaN(EInteger diag, boolean signaling, boolean negative, EContext ctx)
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
    public static EFloat Create(int mantissaSmall, int exponentSmall)
Creates a number with the value exponent*2^mantissa.

**Parameters:**

* <code>mantissaSmall</code> - The un-scaled value.

* <code>exponentSmall</code> - The binary exponent.

**Returns:**

* An arbitrary-precision binary float.

### Create
    public static EFloat Create(EInteger mantissa, EInteger exponent)
Creates a number with the value exponent*2^mantissa.

**Parameters:**

* <code>mantissa</code> - The un-scaled value.

* <code>exponent</code> - The binary exponent.

**Returns:**

* An arbitrary-precision binary float.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>mantissa</code> or
 <code>exponent</code> is null.

### CreateWithFlags
    public static EFloat CreateWithFlags(EInteger mantissa, EInteger exponent, int flags)
### FromString
    public static EFloat FromString(String str, int offset, int length, EContext ctx)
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
    public static EFloat FromString(String str)
Creates a binary float from a string that represents a number. See the
 four-parameter FromString method.

**Parameters:**

* <code>str</code> - The parameter <code>str</code> is not documented yet.

**Returns:**

* The parsed number, converted to arbitrary-precision binary float.

### FromString
    public static EFloat FromString(String str, EContext ctx)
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
    public static EFloat FromString(String str, int offset, int length)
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
    public EInteger ToBigInteger()
Converts this value to an arbitrary-precision integer. Any fractional part
 of this value will be discarded when converting to a big integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is infinity or NaN.

### ToBigIntegerExact
    public EInteger ToBigIntegerExact()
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
    public static EFloat FromSingle(float flt)
Creates a binary float from a 32-bit floating-point number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the floating point
 number to a string first.

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.

**Returns:**

* A binary float with the same value as <code>flt</code>.

### FromBigInteger
    public static EFloat FromBigInteger(EInteger bigint)
Converts a big integer to the same value as a binary float.

**Parameters:**

* <code>bigint</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

### FromInt64
    public static EFloat FromInt64(long valueSmall)
Converts a 64-bit integer to the same value as a binary float.

**Parameters:**

* <code>valueSmall</code> - A 64-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### FromInt32
    public static EFloat FromInt32(int valueSmaller)
Creates a binary float from a 32-bit signed integer.

**Parameters:**

* <code>valueSmaller</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### FromDouble
    public static EFloat FromDouble(double dbl)
Creates a binary float from a 64-bit floating-point number. This method
 computes the exact value of the floating point number, not an
 approximation, as is often the case by converting the floating point
 number to a string first.

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.

**Returns:**

* A binary float with the same value as <code>dbl</code>.

### ToExtendedDecimal
    public EDecimal ToExtendedDecimal()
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
    public EFloat Abs()
Gets the absolute value of this object.

**Returns:**

* An arbitrary-precision binary float.

### Negate
    public EFloat Negate()
Gets an object with the same value as this one, but with the sign reversed.

**Returns:**

* An arbitrary-precision binary float. If this value is positive zero,
 returns positive zero.

### Divide
    public EFloat Divide(EFloat divisor)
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

### DivideToSameExponent
    public EFloat DivideToSameExponent(EFloat divisor, ERounding rounding)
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

### DivideToIntegerNaturalScale
    public EFloat DivideToIntegerNaturalScale(EFloat divisor)
Divides two arbitrary-precision binary floats, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value&#x27;s exponent minus the divisor&#x27;s exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

**Returns:**

* The integer part of the quotient of the two objects. Signals
 FlagDivideByZero and returns infinity if the divisor is 0 and the
 dividend is nonzero. Signals FlagInvalid and returns not-a-number
 (NaN) if the divisor and the dividend are 0.

### Reduce
    public EFloat Reduce(EContext ctx)
Removes trailing zeros from this object&#x27;s mantissa. For example, 1.000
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
    public EFloat RemainderNaturalScale(EFloat divisor)
Not documented yet.

**Parameters:**

* <code>divisor</code> - Another arbitrary-precision binary float.

**Returns:**

* An arbitrary-precision binary float.

### RemainderNaturalScale
    public EFloat RemainderNaturalScale(EFloat divisor, EContext ctx)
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

### DivideToExponent
    public EFloat DivideToExponent(EFloat divisor, long desiredExponentSmall, EContext ctx)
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

### Divide
    public EFloat Divide(EFloat divisor, EContext ctx)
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

### DivideToExponent
    public EFloat DivideToExponent(EFloat divisor, long desiredExponentSmall, ERounding rounding)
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

### DivideToExponent
    public EFloat DivideToExponent(EFloat divisor, EInteger exponent, EContext ctx)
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

### DivideToExponent
    public EFloat DivideToExponent(EFloat divisor, EInteger desiredExponent, ERounding rounding)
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

### Abs
    public EFloat Abs(EContext context)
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
    public EFloat Negate(EContext context)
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

### Add
    public EFloat Add(EFloat otherValue)
Adds this object and another binary float and returns the result.

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

**Returns:**

* The sum of the two objects.

### Subtract
    public EFloat Subtract(EFloat otherValue)
Subtracts an arbitrary-precision binary float from this instance and returns
 the result..

**Parameters:**

* <code>otherValue</code> - An arbitrary-precision binary float.

**Returns:**

* The difference of the two objects.

### Subtract
    public EFloat Subtract(EFloat otherValue, EContext ctx)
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
    public EFloat Multiply(EFloat otherValue)
Multiplies two binary floats. The resulting exponent will be the sum of the
 exponents of the two binary floats.

**Parameters:**

* <code>otherValue</code> - Another binary float.

**Returns:**

* The product of the two binary floats.

### MultiplyAndAdd
    public EFloat MultiplyAndAdd(EFloat multiplicand, EFloat augend)
Multiplies by one binary float, and then adds another binary float.

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.

**Returns:**

* The result this * multiplicand + augend.

### DivideToIntegerNaturalScale
    public EFloat DivideToIntegerNaturalScale(EFloat divisor, EContext ctx)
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

### DivideToIntegerZeroScale
    public EFloat DivideToIntegerZeroScale(EFloat divisor, EContext ctx)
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

### Remainder
    public EFloat Remainder(EFloat divisor, EContext ctx)
Finds the remainder that results when dividing two arbitrary-precision
 binary floats.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision binary float.

* <code>ctx</code> - A PrecisionContext object.

**Returns:**

* The remainder of the two objects.

### RemainderNear
    public EFloat RemainderNear(EFloat divisor, EContext ctx)
Finds the distance to the closest multiple of the given divisor, based on
 the result of dividing this object&#x27;s value by another
 object&#x27;s value. <ul> <li>If this and the other object divide
 evenly, the result is 0.</li> <li>If the remainder's absolute value
 is less than half of the divisor's absolute value, the result has the
 same sign as this object and will be the distance to the closest
 multiple.</li> <li>If the remainder's absolute value is more than
 half of the divisor' s absolute value, the result has the opposite
 sign of this object and will be the distance to the closest
 multiple.</li> <li>If the remainder's absolute value is exactly half
 of the divisor's absolute value, the result has the opposite sign of
 this object if the quotient, rounded down, is odd, and has the same
 sign as this object if the quotient, rounded down, is even, and the
 result's absolute value is half of the divisor's absolute
 value.</li></ul> This function is also known as the "IEEE Remainder"
 function.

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

### NextMinus
    public EFloat NextMinus(EContext ctx)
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
    public EFloat NextPlus(EContext ctx)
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
    public EFloat NextToward(EFloat otherValue, EContext ctx)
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

### Max
    public static EFloat Max(EFloat first, EFloat second, EContext ctx)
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

### Min
    public static EFloat Min(EFloat first, EFloat second, EContext ctx)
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

### MaxMagnitude
    public static EFloat MaxMagnitude(EFloat first, EFloat second, EContext ctx)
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

### MinMagnitude
    public static EFloat MinMagnitude(EFloat first, EFloat second, EContext ctx)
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

### Max
    public static EFloat Max(EFloat first, EFloat second)
Gets the greater value between two binary floats.

**Parameters:**

* <code>first</code> - An arbitrary-precision binary float.

* <code>second</code> - Another arbitrary-precision binary float.

**Returns:**

* The larger value of the two objects.

### Min
    public static EFloat Min(EFloat first, EFloat second)
Gets the lesser value between two binary floats.

**Parameters:**

* <code>first</code> - An arbitrary-precision binary float.

* <code>second</code> - Another arbitrary-precision binary float.

**Returns:**

* The smaller value of the two objects.

### MaxMagnitude
    public static EFloat MaxMagnitude(EFloat first, EFloat second)
Gets the greater value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - Another arbitrary-precision binary float.

* <code>second</code> - An arbitrary-precision binary float. (3).

**Returns:**

* An arbitrary-precision binary float.

### MinMagnitude
    public static EFloat MinMagnitude(EFloat first, EFloat second)
Gets the lesser value between two values, ignoring their signs. If the
 absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - Another arbitrary-precision binary float.

* <code>second</code> - An arbitrary-precision binary float. (3).

**Returns:**

* An arbitrary-precision binary float.

### compareTo
    public int compareTo(EFloat other)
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

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;EFloat&gt;</code>

**Parameters:**

* <code>other</code> - An arbitrary-precision binary float.

**Returns:**

* Less than 0 if this object's value is less than the other value, or
 greater than 0 if this object's value is greater than the other value
 or if <code>other</code> is null, or 0 if both values are equal.

### CompareToWithContext
    public EFloat CompareToWithContext(EFloat other, EContext ctx)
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

### CompareToSignal
    public EFloat CompareToSignal(EFloat other, EContext ctx)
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

### Add
    public EFloat Add(EFloat otherValue, EContext ctx)
Finds the sum of this object and another object. The result&#x27;s exponent
 is set to the lower of the exponents of the two operands.

**Parameters:**

* <code>otherValue</code> - The number to add to.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The sum of thisValue and the other object.

### Quantize
    public EFloat Quantize(EInteger desiredExponent, EContext ctx)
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

### Quantize
    public EFloat Quantize(int desiredExponentSmall, EContext ctx)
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
    public EFloat Quantize(EFloat otherValue, EContext ctx)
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

### RoundToIntegralExact
    public EFloat RoundToIntegralExact(EContext ctx)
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
    public EFloat RoundToIntegralNoRoundedFlag(EContext ctx)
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
    public EFloat RoundToExponentExact(EInteger exponent, EContext ctx)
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

### RoundToExponent
    public EFloat RoundToExponent(EInteger exponent, EContext ctx)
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

### RoundToExponentExact
    public EFloat RoundToExponentExact(int exponentSmall, EContext ctx)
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
    public EFloat RoundToExponent(int exponentSmall, EContext ctx)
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
    public EFloat Multiply(EFloat op, EContext ctx)
Multiplies two binary floats. The resulting scale will be the sum of the
 scales of the two binary floats. The result&#x27;s sign is positive
 if both operands have the same sign, and negative if they have
 different signs.

**Parameters:**

* <code>op</code> - Another binary float.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* The product of the two binary floats.

### MultiplyAndAdd
    public EFloat MultiplyAndAdd(EFloat op, EFloat augend, EContext ctx)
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

### MultiplyAndSubtract
    public EFloat MultiplyAndSubtract(EFloat op, EFloat subtrahend, EContext ctx)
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
    public EFloat RoundToPrecision(EContext ctx)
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
    public EFloat Plus(EContext ctx)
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
    @Deprecated public EFloat RoundToBinaryPrecision(EContext ctx)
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
    public EFloat SquareRoot(EContext ctx)
Finds the square root of this object's value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). --This parameter cannot be null,
 as the square root function's results are generally not exact for
 many inputs.--.

**Returns:**

* The square root. Signals the flag FlagInvalid and returns NaN if
 this object is less than 0 (the square root would be a complex
 number, but the return value is still NaN).

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### Exp
    public EFloat Exp(EContext ctx)
Finds e (the base of natural logarithms) raised to the power of this
 object's value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). --This parameter cannot be null,
 as the exponential function's results are generally not exact.--.

**Returns:**

* Exponential of this object. If this object's value is 1, returns an
 approximation to " e" within the given precision.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### Log
    public EFloat Log(EContext ctx)
Finds the natural logarithm of this object, that is, the power (exponent)
 that e (the base of natural logarithms) must be raised to in order to
 equal this object's value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). --This parameter cannot be null,
 as the ln function's results are generally not exact.--.

**Returns:**

* Ln(this object). Signals the flag FlagInvalid and returns NaN if
 this object is less than 0 (the result would be a complex number with
 a real part equal to Ln of this object's absolute value and an
 imaginary part equal to pi, but the return value is still NaN.).

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### Log10
    public EFloat Log10(EContext ctx)
Finds the base-10 logarithm of this object, that is, the power (exponent)
 that the number 10 must be raised to in order to equal this
 object&#x27;s value.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). --This parameter cannot be null,
 as the ln function's results are generally not exact.--.

**Returns:**

* Ln(this object)/Ln(10). Signals the flag FlagInvalid and returns
 not-a-number (NaN) if this object is less than 0. Signals FlagInvalid
 and returns not-a-number (NaN) if the parameter <code>ctx</code> is null
 or the precision is unlimited (the context's Precision property is
 0).

### Pow
    public EFloat Pow(EFloat exponent, EContext ctx)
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

### Pow
    public EFloat Pow(int exponentSmall, EContext ctx)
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
    public EFloat Pow(int exponentSmall)
Raises this object&#x27;s value to the given exponent.

**Parameters:**

* <code>exponentSmall</code> - A 32-bit signed integer.

**Returns:**

* This^exponent. Returns not-a-number (NaN) if this object and
 exponent are both 0.

### PI
    public static EFloat PI(EContext ctx)
Finds the constant pi.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). --This parameter cannot be null,
 as pi can never be represented exactly.--.

**Returns:**

* Pi rounded to the given precision.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is null or the
 precision is unlimited (the context's Precision property is 0).

### MovePointLeft
    public EFloat MovePointLeft(int places)
Returns a number similar to this number but with the radix point moved to
 the left.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### MovePointLeft
    public EFloat MovePointLeft(int places, EContext ctx)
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
    public EFloat MovePointLeft(EInteger bigPlaces)
Returns a number similar to this number but with the radix point moved to
 the left.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

### MovePointLeft
    public EFloat MovePointLeft(EInteger bigPlaces, EContext ctx)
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

### MovePointRight
    public EFloat MovePointRight(int places)
Returns a number similar to this number but with the radix point moved to
 the right.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### MovePointRight
    public EFloat MovePointRight(int places, EContext ctx)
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
    public EFloat MovePointRight(EInteger bigPlaces)
Returns a number similar to this number but with the radix point moved to
 the right.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

### MovePointRight
    public EFloat MovePointRight(EInteger bigPlaces, EContext ctx)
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

### ScaleByPowerOfTwo
    public EFloat ScaleByPowerOfTwo(int places)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>places</code> - A 32-bit signed integer.

**Returns:**

* An arbitrary-precision binary float.

### ScaleByPowerOfTwo
    public EFloat ScaleByPowerOfTwo(int places, EContext ctx)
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
    public EFloat ScaleByPowerOfTwo(EInteger bigPlaces)
Returns a number similar to this number but with the scale adjusted.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

**Returns:**

* An arbitrary-precision binary float.

### ScaleByPowerOfTwo
    public EFloat ScaleByPowerOfTwo(EInteger bigPlaces, EContext ctx)
Returns a number similar to this number but with its scale adjusted.

**Parameters:**

* <code>bigPlaces</code> - An arbitrary-precision integer.

* <code>ctx</code> - A precision context to control precision, rounding, and exponent
 range of the result. If HasFlags of the context is true, will also
 store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.

**Returns:**

* A number whose scale is increased by <code>bigPlaces</code>.

### Precision
    public EInteger Precision()
Finds the number of digits in this number's mantissa. Returns 1 if this
 value is 0, and 0 if this value is infinity or NaN.

**Returns:**

* An arbitrary-precision integer.

### Ulp
    public EFloat Ulp()
Returns the unit in the last place. The mantissa will be 1 and the exponent
 will be this number's exponent. Returns 1 with an exponent of 0 if
 this number is infinity or NaN.

**Returns:**

* An arbitrary-precision binary float.

### DivideAndRemainderNaturalScale
    public EFloat[] DivideAndRemainderNaturalScale(EFloat divisor)
Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale. This is meant to be similar
 to the divideAndRemainder method in Java's BigDecimal.

**Parameters:**

* <code>divisor</code> - The number to divide by.

**Returns:**

* A 2 element array consisting of the quotient and remainder in that
 order.

### DivideAndRemainderNaturalScale
    public EFloat[] DivideAndRemainderNaturalScale(EFloat divisor, EContext ctx)
Calculates the quotient and remainder using the DivideToIntegerNaturalScale
 and the formula in RemainderNaturalScale. This is meant to be similar
 to the divideAndRemainder method in Java's BigDecimal.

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
