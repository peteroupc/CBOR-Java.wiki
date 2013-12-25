# com.upokecenter.util.BigFloat

    public final class BigFloat extends Object implements Comparable<BigFloat>

Represents an arbitrary-precision binary floating-point number.
 Consists of an integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 2^exponent.
## Fields

* `static BigFloat One`<br>
  Represents the number 1.
* `static BigFloat Ten`<br>
  Represents the number 10.
* `static BigFloat Zero`<br>
  Represents the number 0.

## Constructors

* `BigFloat(BigInteger mantissa,
        BigInteger exponent)`<br>
  Creates a bigfloat with the value exponent*2^mantissa.

## Methods

* `BigFloat Abs()`<br>
  Gets the absolute value of this object.
* `BigFloat Abs(PrecisionContext context)`<br>
  Finds the absolute value of this object (if it's negative, it becomes
 positive).
* `BigFloat Add(BigFloat decfrac)`<br>
  Adds this object and another bigfloat and returns the result.
* `BigFloat Add(BigFloat decfrac,
   PrecisionContext ctx)`<br>
  Finds the sum of this object and another object.
* `int compareTo(BigFloat other)`<br>
  Compares the mathematical values of this object and another object.
* `BigFloat CompareToSignal(BigFloat other,
               PrecisionContext ctx)`<br>
  Compares a BigFloat object with this instance.
* `BigFloat CompareToWithContext(BigFloat other,
                    PrecisionContext ctx)`<br>
  Compares a BigFloat object with this instance.
* `BigFloat Divide(BigFloat divisor)`<br>
  Divides this object by another bigfloat and returns the result.
* `BigFloat Divide(BigFloat divisor,
      PrecisionContext ctx)`<br>
  Divides this BigFloat object by another BigFloat object.
* `BigFloat DivideToExponent(BigFloat divisor,
                BigInteger exponent,
                PrecisionContext ctx)`<br>
  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToExponent(BigFloat divisor,
                BigInteger desiredExponent,
                Rounding rounding)`<br>
  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToExponent(BigFloat divisor,
                long desiredExponentSmall,
                PrecisionContext ctx)`<br>
  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToExponent(BigFloat divisor,
                long desiredExponentSmall,
                Rounding rounding)`<br>
  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToIntegerNaturalScale(BigFloat divisor)`<br>
  Divides two BigFloat objects, and returns the integer part of the
 result, rounded down, with the preferred exponent set to this value's
 exponent minus the divisor's exponent.
* `BigFloat DivideToIntegerNaturalScale(BigFloat divisor,
                           PrecisionContext ctx)`<br>
  Divides this object by another object, and returns the integer part
 of the result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.
* `BigFloat DivideToIntegerZeroScale(BigFloat divisor,
                        PrecisionContext ctx)`<br>
  Divides this object by another object, and returns the integer part
 of the result, with the exponent set to 0.
* `BigFloat DivideToSameExponent(BigFloat divisor,
                    Rounding rounding)`<br>
  Divides this object by another bigfloat and returns a result with
 the same exponent as this object (the dividend).
* `boolean equals(BigFloat other)`<br>
* `boolean equals(Object obj)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object and that object is a Bigfloat.
* `static BigFloat FromBigInteger(BigInteger bigint)`<br>
* `static BigFloat FromDecimalFraction(DecimalFraction decfrac)`<br>
  Creates a bigfloat from an arbitrary-precision decimal fraction.
* `static BigFloat FromDouble(double dbl)`<br>
  Creates a bigfloat from a 64-bit floating-point number.
* `static BigFloat FromInt64(long numberValue)`<br>
* `static BigFloat FromSingle(float flt)`<br>
  Creates a bigfloat from a 32-bit floating-point number.
* `static BigFloat FromString(String str)`<br>
  Creates a bigfloat from its string representation.
* `BigInteger getExponent()`<br>
  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Gets this object's unscaled value.
* `int hashCode()`<br>
  Calculates this object's hash code.
* `boolean isZero()`<br>
  Gets whether this object's value equals 0.
* `static BigFloat Max(BigFloat first,
   BigFloat second)`<br>
  Gets the greater value between two bigfloats.
* `static BigFloat MaxMagnitude(BigFloat first,
            BigFloat second)`<br>
  Gets the greater value between two values, ignoring their signs.
* `static BigFloat Min(BigFloat first,
   BigFloat second)`<br>
  Gets the lesser value between two bigfloats.
* `static BigFloat MinMagnitude(BigFloat first,
            BigFloat second)`<br>
  Gets the lesser value between two values, ignoring their signs.
* `BigFloat Multiply(BigFloat decfrac)`<br>
  Multiplies two bigfloats.
* `BigFloat Multiply(BigFloat op,
        PrecisionContext ctx)`<br>
  Multiplies two bigfloats.
* `BigFloat MultiplyAndAdd(BigFloat multiplicand,
              BigFloat augend)`<br>
  Multiplies by one bigfloat, and then adds another bigfloat.
* `BigFloat MultiplyAndAdd(BigFloat op,
              BigFloat augend,
              PrecisionContext ctx)`<br>
  Multiplies by one value, and then adds another value.
* `BigFloat Negate()`<br>
  Gets an object with the same value as this one, but with the sign reversed.
* `BigFloat Negate(PrecisionContext context)`<br>
  Returns a bigfloat with the same value as this object but with the sign
 reversed.
* `BigFloat NextMinus(PrecisionContext ctx)`<br>
  Finds the largest value that's smaller than the given value.
* `BigFloat NextPlus(PrecisionContext ctx)`<br>
  Finds the smallest value that's greater than the given value.
* `BigFloat NextToward(BigFloat otherValue,
          PrecisionContext ctx)`<br>
  Finds the next value that is closer to the other object's value than
 this object's value.
* `BigFloat Quantize(BigFloat otherValue,
        PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value as this object but with the same
 exponent as another bigfloat.
* `BigFloat Quantize(BigInteger desiredExponent,
        PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value but a new exponent.
* `BigFloat Quantize(int desiredExponentSmall,
        PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value but a new exponent.
* `BigFloat Reduce(PrecisionContext ctx)`<br>
  Removes trailing zeros from this object's mantissa.
* `BigFloat Remainder(BigFloat divisor,
         PrecisionContext ctx)`<br>
  Finds the remainder that results when dividing two BigFloat objects.
* `BigFloat RemainderNaturalScale(BigFloat divisor)`<br>
* `BigFloat RemainderNaturalScale(BigFloat divisor,
                     PrecisionContext ctx)`<br>
* `BigFloat RemainderNear(BigFloat divisor,
             PrecisionContext ctx)`<br>
  Finds the distance to the closest multiple of the given divisor, based
 on the result of dividing this object's value by another object's
 value.
* `BigFloat RoundToBinaryPrecision(PrecisionContext ctx)`<br>
  Rounds this object's value to a given maximum bit length, using the
 given rounding mode and range of exponent.
* `BigFloat RoundToExponent(BigInteger exponent,
               PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value as this object but rounded to
 a given exponent, without throwing an exception if the result overflows
 or doesn't fit the precision range.
* `BigFloat RoundToExponentExact(BigInteger exponent,
                    PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value as this object but rounded to
 a given exponent.
* `BigFloat RoundToIntegralExact(PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value as this object but rounded to
 an integer.
* `BigFloat RoundToIntegralNoRoundedFlag(PrecisionContext ctx)`<br>
  Returns a bigfloat with the same value as this object but rounded to
 an integer, without adding the FlagInexact or FlagRounded flags.
* `BigFloat RoundToPrecision(PrecisionContext ctx)`<br>
  Rounds this object's value to a given precision, using the given rounding
 mode and range of exponent.
* `int signum()`<br>
  Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `BigFloat Subtract(BigFloat decfrac)`<br>
  Subtracts a BigFloat object from this instance and returns the result.
* `BigFloat Subtract(BigFloat decfrac,
        PrecisionContext ctx)`<br>
  Subtracts a BigFloat object from this instance.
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
  Converts this value to a string.The format of the return value is exactly
 the same as that of the java.math.BigDecimal.toString() method.

## Field Details

### One
    public static final BigFloat One
Represents the number 1.
### Zero
    public static final BigFloat Zero
Represents the number 0.
### Ten
    public static final BigFloat Ten
Represents the number 10.
## Method Details

### getExponent
    public BigInteger getExponent()
Gets this object's exponent. This object's value will be an integer
 if the exponent is positive or zero.
### getMantissa
    public BigInteger getMantissa()
Gets this object's unscaled value.
### equals
    public boolean equals(BigFloat other)

**Parameters:**

* <code>other</code> - A BigFloat object.


**Returns:**

* A Boolean object.

### equals
    public boolean equals(Object obj)
Determines whether this object's mantissa and exponent are equal
 to those of another object and that object is a Bigfloat.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>


**Parameters:**

* <code>obj</code> - An arbitrary object.


**Returns:**

* True if the objects are equal; false otherwise.

### hashCode
    public int hashCode()
Calculates this object's hash code.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* This object's hash code.

### FromBigInteger
    public static BigFloat FromBigInteger(BigInteger bigint)

**Parameters:**

* <code>bigint</code> - A BigInteger object.


**Returns:**

* A BigFloat object.

### FromInt64
    public static BigFloat FromInt64(long numberValue)

**Parameters:**

* <code>numberValue</code> - A 64-bit signed integer.


**Returns:**

* A BigFloat object.

### FromString
    public static BigFloat FromString(String str)
Creates a bigfloat from its string representation. Note that if the
 bigfloat contains a negative exponent, the resulting value might
 not be exact. However, it will contain enough precision to accurately
 convert it to a 32-bit or 64-bit floating point number (float or double).

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* A BigFloat object.

### FromDecimalFraction
    public static BigFloat FromDecimalFraction(DecimalFraction decfrac)
Creates a bigfloat from an arbitrary-precision decimal fraction.
 Note that if the bigfloat contains a negative exponent, the resulting
 value might not be exact. However, it will contain enough precision
 to accurately convert it to a 32-bit or 64-bit floating point number
 (float or double).

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.


**Returns:**

* A BigFloat object.

### FromSingle
    public static BigFloat FromSingle(float flt)
Creates a bigfloat from a 32-bit floating-point number.

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.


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

**Returns:**

* A BigInteger object.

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

### toString
    public String toString()
Converts this value to a string.The format of the return value is exactly
 the same as that of the java.math.BigDecimal.toString() method.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

### ToEngineeringString
    public String ToEngineeringString()
Same as toString(), except that when an exponent is used it will be
 a multiple of 3. The format of the return value follows the format of
 the java.math.BigDecimal.toEngineeringString() method.

**Returns:**

* A string object.

### ToPlainString
    public String ToPlainString()
Converts this value to a string, but without an exponent part. The
 format of the return value follows the format of the java.math.BigDecimal.toPlainString()
 method.

**Returns:**

* A string object.

### signum
    public int signum()
Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
### isZero
    public boolean isZero()
Gets whether this object's value equals 0.
### Abs
    public BigFloat Abs()
Gets the absolute value of this object.

**Returns:**

* A BigFloat object.

### Negate
    public BigFloat Negate()
Gets an object with the same value as this one, but with the sign reversed.

**Returns:**

* A BigFloat object.

### Divide
    public BigFloat Divide(BigFloat divisor)
Divides this object by another bigfloat and returns the result. When
 possible, the result will be exact.

**Parameters:**

* <code>divisor</code> - The divisor.


**Returns:**

* The quotient of the two numbers.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The result would have a nonterminating
 decimal expansion.

### DivideToSameExponent
    public BigFloat DivideToSameExponent(BigFloat divisor,
                            Rounding rounding)
Divides this object by another bigfloat and returns a result with
 the same exponent as this object (the dividend).

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>rounding</code> - The rounding mode to use if the result must be scaled
 down to have the same exponent as this value.


**Returns:**

* The quotient of the two numbers.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the result is not exact.

### DivideToIntegerNaturalScale
    public BigFloat DivideToIntegerNaturalScale(BigFloat divisor)
Divides two BigFloat objects, and returns the integer part of the
 result, rounded down, with the preferred exponent set to this value's
 exponent minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.


**Returns:**

* The integer part of the quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

### Reduce
    public BigFloat Reduce(PrecisionContext ctx)
Removes trailing zeros from this object's mantissa. For example,
 1.000 becomes 1.

**Parameters:**

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* This value with trailing zeros removed. Note that if the result
 has a very high exponent and the context says to clamp high exponents,
 there may still be some trailing zeros in the mantissa. If a precision
 context is given, returns null if the result of the rounding overflowed
 the exponent range.

### RemainderNaturalScale
    public BigFloat RemainderNaturalScale(BigFloat divisor)

**Parameters:**

* <code>divisor</code> - A BigFloat object.


**Returns:**

* A BigFloat object.

### RemainderNaturalScale
    public BigFloat RemainderNaturalScale(BigFloat divisor,
                             PrecisionContext ctx)

**Parameters:**

* <code>divisor</code> - A BigFloat object.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A BigFloat object.

### DivideToExponent
    public BigFloat DivideToExponent(BigFloat divisor,
                        long desiredExponentSmall,
                        PrecisionContext ctx)
Divides two BigFloat objects, and gives a particular exponent to
 the result.

**Parameters:**

* <code>divisor</code> - A BigFloat object.

* <code>desiredExponentSmall</code> - The desired exponent. A negative number
 places the cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal point.

* <code>ctx</code> - A precision context object to control the rounding mode
 to use if the result must be scaled down to have the same exponent as
 this value. The precision setting of this context is ignored. If HasFlags
 of the context is true, will also store the flags resulting from the
 operation (the flags are in addition to the pre-existing flags).
 Can be null, in which case the default rounding mode is HalfEven.


**Returns:**

* The quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The desired exponent is outside of
 the valid range of the precision context, if it defines an exponent
 range.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the result is not exact.

### DivideToExponent
    public BigFloat DivideToExponent(BigFloat divisor,
                        long desiredExponentSmall,
                        Rounding rounding)
Divides two BigFloat objects, and gives a particular exponent to
 the result.

**Parameters:**

* <code>divisor</code> - A BigFloat object.

* <code>desiredExponentSmall</code> - The desired exponent. A negative number
 places the cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal point.

* <code>rounding</code> - The rounding mode to use if the result must be scaled
 down to have the same exponent as this value.


**Returns:**

* The quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the result is not exact.

### DivideToExponent
    public BigFloat DivideToExponent(BigFloat divisor,
                        BigInteger exponent,
                        PrecisionContext ctx)
Divides two BigFloat objects, and gives a particular exponent to
 the result.

**Parameters:**

* <code>divisor</code> - A BigFloat object.

* <code>exponent</code> - The desired exponent. A negative number places the
 cutoff point to the right of the usual decimal point. A positive number
 places the cutoff point to the left of the usual decimal point.

* <code>ctx</code> - A precision context object to control the rounding mode
 to use if the result must be scaled down to have the same exponent as
 this value. The precision setting of this context is ignored. If HasFlags
 of the context is true, will also store the flags resulting from the
 operation (the flags are in addition to the pre-existing flags).
 Can be null, in which case the default rounding mode is HalfEven.


**Returns:**

* The quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The desired exponent is outside of
 the valid range of the precision context, if it defines an exponent
 range.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the result is not exact.

### DivideToExponent
    public BigFloat DivideToExponent(BigFloat divisor,
                        BigInteger desiredExponent,
                        Rounding rounding)
Divides two BigFloat objects, and gives a particular exponent to
 the result.

**Parameters:**

* <code>divisor</code> - A BigFloat object.

* <code>desiredExponent</code> - The desired exponent. A negative number
 places the cutoff point to the right of the usual decimal point. A positive
 number places the cutoff point to the left of the usual decimal point.

* <code>rounding</code> - The rounding mode to use if the result must be scaled
 down to have the same exponent as this value.


**Returns:**

* The quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the result is not exact.

### Abs
    public BigFloat Abs(PrecisionContext context)
Finds the absolute value of this object (if it's negative, it becomes
 positive).

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* The absolute value of this object.

### Negate
    public BigFloat Negate(PrecisionContext context)
Returns a bigfloat with the same value as this object but with the sign
 reversed.

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* A BigFloat object.

### Add
    public BigFloat Add(BigFloat decfrac)
Adds this object and another bigfloat and returns the result.

**Parameters:**

* <code>decfrac</code> - A BigFloat object.


**Returns:**

* The sum of the two objects.

### Subtract
    public BigFloat Subtract(BigFloat decfrac)
Subtracts a BigFloat object from this instance and returns the result.

**Parameters:**

* <code>decfrac</code> - A BigFloat object.


**Returns:**

* The difference of the two objects.

### Subtract
    public BigFloat Subtract(BigFloat decfrac,
                PrecisionContext ctx)
Subtracts a BigFloat object from this instance.

**Parameters:**

* <code>decfrac</code> - A BigFloat object.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The difference of the two objects. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.

### Multiply
    public BigFloat Multiply(BigFloat decfrac)
Multiplies two bigfloats. The resulting scale will be the sum of the
 scales of the two bigfloats.

**Parameters:**

* <code>decfrac</code> - Another bigfloat.


**Returns:**

* The product of the two bigfloats. If a precision context is
 given, returns null if the result of the rounding overflowed the exponent
 range.

### MultiplyAndAdd
    public BigFloat MultiplyAndAdd(BigFloat multiplicand,
                      BigFloat augend)
Multiplies by one bigfloat, and then adds another bigfloat.

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.


**Returns:**

* The result this * multiplicand + augend.

### DivideToIntegerNaturalScale
    public BigFloat DivideToIntegerNaturalScale(BigFloat divisor,
                                   PrecisionContext ctx)
Divides this object by another object, and returns the integer part
 of the result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision, rounding,
 and exponent range of the integer part of the result. Flags will be
 set on the given context only if the context's HasFlags is true
 and the integer part of the result doesn't fit the precision
 and exponent range without rounding.


**Returns:**

* The integer part of the quotient of the two objects. If a precision
 context is given, returns null if the result of the rounding overflowed
 the exponent range.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the integer part of the result is not exact.

### DivideToIntegerZeroScale
    public BigFloat DivideToIntegerZeroScale(BigFloat divisor,
                                PrecisionContext ctx)
Divides this object by another object, and returns the integer part
 of the result, with the exponent set to 0.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision. The
 rounding and exponent range settings of this context are ignored.
 No flags will be set from this operation even if HasFlags of the context
 is true. Can be null.


**Returns:**

* The integer part of the quotient of the two objects. The exponent
 will be set to 0.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The result doesn't fit the given precision.

### Remainder
    public BigFloat Remainder(BigFloat divisor,
                 PrecisionContext ctx)
Finds the remainder that results when dividing two BigFloat objects.
 The remainder is the value that remains when the absolute value of
 this object is divided by the absolute value of the other object; the
 remainder has the same sign (positive or negative) as this object.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision. The
 rounding and exponent range settings of this context are ignored.
 No flags will be set from this operation even if HasFlags of the context
 is true. Can be null.


**Returns:**

* The remainder of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The result of integer division (the
 quotient, not the remainder) wouldn't fit the given precision.

### RemainderNear
    public BigFloat RemainderNear(BigFloat divisor,
                     PrecisionContext ctx)
Finds the distance to the closest multiple of the given divisor, based
 on the result of dividing this object's value by another object's
 value. <ul> <li> If this and the other object divide evenly, the result
 is 0.</li> <li>If the remainder's absolute value is less than half
 of the divisor's absolute value, the result has the same sign as this
 object and will be the distance to the closest multiple.</li> <li>If
 the remainder's absolute value is more than half of the divisor's
 absolute value, the result has the opposite sign of this object and
 will be the distance to the closest multiple.</li> <li>If the remainder's
 absolute value is exactly half of the divisor's absolute value, the
 result has the opposite sign of this object if the quotient, rounded
 down, is odd, and has the same sign as this object if the quotient, rounded
 down, is even, and the result's absolute value is half of the divisor's
 absolute value.</li> </ul> This function is also known as the "IEEE
 Remainder" function.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context object to control the precision. The
 rounding and exponent range settings of this context are ignored
 (the rounding mode is always ((treated instanceof HalfEven) ? (HalfEven)treated
 : null)). No flags will be set from this operation even if HasFlags
 of the context is true. Can be null.


**Returns:**

* The distance of the closest multiple.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - Either the result of integer division
 (the quotient) or the remainder wouldn't fit the given precision.

### NextMinus
    public BigFloat NextMinus(PrecisionContext ctx)
Finds the largest value that's smaller than the given value.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and
 exponent range of the result. The rounding mode from this context
 is ignored. No flags will be set from this operation even if HasFlags
 of the context is true.


**Returns:**

* Returns the largest value that's less than the given
 value. Returns null if the result is negative infinity.


**Throws:**

* <code>IllegalArgumentException</code> - "ctx" is null, the precision
 is 0, or "ctx" has an unlimited exponent range.

### NextPlus
    public BigFloat NextPlus(PrecisionContext ctx)
Finds the smallest value that's greater than the given value.

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and
 exponent range of the result. The rounding mode from this context
 is ignored. No flags will be set from this operation even if HasFlags
 of the context is true.


**Returns:**

* Returns the smallest value that's greater than the
 given value. Returns null if the result is positive infinity.


**Throws:**

* <code>IllegalArgumentException</code> - "ctx" is null, the precision
 is 0, or "ctx" has an unlimited exponent range.

### NextToward
    public BigFloat NextToward(BigFloat otherValue,
                  PrecisionContext ctx)
Finds the next value that is closer to the other object's value than
 this object's value.

**Parameters:**

* <code>otherValue</code> - A BigFloat object.

* <code>ctx</code> - A precision context object to control the precision and
 exponent range of the result. The rounding mode from this context
 is ignored. No flags will be set from this operation even if HasFlags
 of the context is true.


**Returns:**

* Returns the next value that is closer to the other object's
 value than this object's value. Returns null if the result is
 infinity.


**Throws:**

* <code>IllegalArgumentException</code> - "ctx" is null, the precision
 is 0, or "ctx" has an unlimited exponent range.

### Divide
    public BigFloat Divide(BigFloat divisor,
              PrecisionContext ctx)
Divides this BigFloat object by another BigFloat object. The preferred
 exponent for the result is this object's exponent minus the divisor's
 exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The quotient of the two objects. If a precision context is
 given, returns null if the result of the rounding overflowed the exponent
 range.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - Either ctx is null or ctx's precision
 is 0, and the result would have a nonterminating decimal expansion;
 or, the rounding mode is Rounding.Unnecessary and the result is not
 exact.

### Max
    public static BigFloat Max(BigFloat first,
           BigFloat second)
Gets the greater value between two bigfloats.

**Parameters:**

* <code>first</code> - A BigFloat object.

* <code>second</code> - A BigFloat object.


**Returns:**

* The larger value of the two objects.

### Min
    public static BigFloat Min(BigFloat first,
           BigFloat second)
Gets the lesser value between two bigfloats.

**Parameters:**

* <code>first</code> - A BigFloat object.

* <code>second</code> - A BigFloat object.


**Returns:**

* The smaller value of the two objects.

### MaxMagnitude
    public static BigFloat MaxMagnitude(BigFloat first,
                    BigFloat second)
Gets the greater value between two values, ignoring their signs.
 If the absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - A BigFloat object.

* <code>second</code> - A BigFloat object.


**Returns:**

* A BigFloat object.

### MinMagnitude
    public static BigFloat MinMagnitude(BigFloat first,
                    BigFloat second)
Gets the lesser value between two values, ignoring their signs. If
 the absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - A BigFloat object.

* <code>second</code> - A BigFloat object.


**Returns:**

* A BigFloat object.

### compareTo
    public int compareTo(BigFloat other)
Compares the mathematical values of this object and another object.
 <p> This method is not consistent with the Equals method because two
 different bigfloats with the same mathematical value, but different
 exponents, will compare as equal.</p>

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;BigFloat&gt;</code>


**Parameters:**

* <code>other</code> - A BigFloat object.


**Returns:**

* Less than 0 if this object's value is less than the other
 value, or greater than 0 if this object's value is greater than
 the other value or if "other" is null, or 0 if both values
 are equal.

### CompareToWithContext
    public BigFloat CompareToWithContext(BigFloat other,
                            PrecisionContext ctx)
Compares a BigFloat object with this instance.

**Parameters:**

* <code>other</code> - A BigFloat object.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A BigFloat object.

### CompareToSignal
    public BigFloat CompareToSignal(BigFloat other,
                       PrecisionContext ctx)
Compares a BigFloat object with this instance.

**Parameters:**

* <code>other</code> - A BigFloat object.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A BigFloat object.

### Add
    public BigFloat Add(BigFloat decfrac,
           PrecisionContext ctx)
Finds the sum of this object and another object. The result's exponent
 is set to the lower of the exponents of the two operands.

**Parameters:**

* <code>decfrac</code> - The number to add to.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The sum of thisValue and the other object. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.

### Quantize
    public BigFloat Quantize(BigInteger desiredExponent,
                PrecisionContext ctx)
Returns a bigfloat with the same value but a new exponent.

**Parameters:**

* <code>desiredExponent</code> - The desired exponent of the result.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A bigfloat with the same value as this object but with the exponent
 changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public BigFloat Quantize(int desiredExponentSmall,
                PrecisionContext ctx)
Returns a bigfloat with the same value but a new exponent.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

* <code>desiredExponentSmall</code> - A 32-bit signed integer.


**Returns:**

* A bigfloat with the same value as this object but with the exponent
 changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public BigFloat Quantize(BigFloat otherValue,
                PrecisionContext ctx)
Returns a bigfloat with the same value as this object but with the same
 exponent as another bigfloat.

**Parameters:**

* <code>otherValue</code> - A bigfloat containing the desired exponent of
 the result. The mantissa is ignored.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A bigfloat with the same value as this object but with the exponent
 changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent is outside of
 the valid range of the precision context, if it defines an exponent
 range.

### RoundToIntegralExact
    public BigFloat RoundToIntegralExact(PrecisionContext ctx)
Returns a bigfloat with the same value as this object but rounded to
 an integer.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A bigfloat with the same value as this object but rounded to
 an integer.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 to 0 when rounding and 0 is outside of the valid range of the precision
 context, if it defines an exponent range.

### RoundToIntegralNoRoundedFlag
    public BigFloat RoundToIntegralNoRoundedFlag(PrecisionContext ctx)
Returns a bigfloat with the same value as this object but rounded to
 an integer, without adding the FlagInexact or FlagRounded flags.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags), except that this function will never add the
 FlagRounded and FlagInexact flags (the only difference between
 this and RoundToExponentExact). Can be null, in which case the default
 rounding mode is HalfEven.


**Returns:**

* A bigfloat with the same value as this object but rounded to
 an integer.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 to 0 when rounding and 0 is outside of the valid range of the precision
 context, if it defines an exponent range.

### RoundToExponentExact
    public BigFloat RoundToExponentExact(BigInteger exponent,
                            PrecisionContext ctx)
Returns a bigfloat with the same value as this object but rounded to
 a given exponent.

**Parameters:**

* <code>exponent</code> - The minimum exponent the result can have. This is
 the maximum number of fractional digits in the result, expressed
 as a negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the thousandth
 (10^-3), and 3 means round to the thousand (10^3). A value of 0 rounds
 the number to an integer.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A bigfloat rounded to the given exponent.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### RoundToExponent
    public BigFloat RoundToExponent(BigInteger exponent,
                       PrecisionContext ctx)
Returns a bigfloat with the same value as this object but rounded to
 a given exponent, without throwing an exception if the result overflows
 or doesn't fit the precision range.

**Parameters:**

* <code>exponent</code> - The minimum exponent the result can have. This is
 the maximum number of fractional digits in the result, expressed
 as a negative number. Can also be positive, which eliminates lower-order
 places from the number. For example, -3 means round to the thousandth
 (10^-3, 0.0001), and 3 means round to the thousand (10^3, 1000). A
 value of 0 rounds the number to an integer.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null, in which case the
 default rounding mode is HalfEven.


**Returns:**

* A bigfloat rounded to the closest value representable in
 the given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.


**Throws:**

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### Multiply
    public BigFloat Multiply(BigFloat op,
                PrecisionContext ctx)
Multiplies two bigfloats. The resulting scale will be the sum of the
 scales of the two bigfloats.

**Parameters:**

* <code>op</code> - Another bigfloat.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The product of the two bigfloats. If a precision context is
 given, returns null if the result of the rounding overflowed the exponent
 range.

### MultiplyAndAdd
    public BigFloat MultiplyAndAdd(BigFloat op,
                      BigFloat augend,
                      PrecisionContext ctx)
Multiplies by one value, and then adds another value.

**Parameters:**

* <code>op</code> - The value to multiply.

* <code>augend</code> - The value to add.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The result thisValue * multiplicand + augend. If a precision
 context is given, returns null if the result of the rounding overflowed
 the exponent range.

### RoundToPrecision
    public BigFloat RoundToPrecision(PrecisionContext ctx)
Rounds this object's value to a given precision, using the given rounding
 mode and range of exponent.

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode,
 and exponent range. Can be null.


**Returns:**

* The closest value to this object's value, rounded to
 the specified precision. Returns the same value as this object if
 "context" is null or the precision and exponent range
 are unlimited. If a precision context is given, returns null if the
 result of the rounding overflowed the exponent range.

### RoundToBinaryPrecision
    public BigFloat RoundToBinaryPrecision(PrecisionContext ctx)
Rounds this object's value to a given maximum bit length, using the
 given rounding mode and range of exponent.

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode,
 and exponent range. The precision is interpreted as the maximum bit
 length of the mantissa. Can be null.


**Returns:**

* The closest value to this object's value, rounded to
 the specified precision. Returns the same value as this object if
 "context" is null or the precision and exponent range
 are unlimited. Returns null if the result of the rounding overflowed
 the exponent range.

