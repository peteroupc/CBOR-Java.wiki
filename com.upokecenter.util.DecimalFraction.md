# com.upokecenter.util.DecimalFraction

    public final class DecimalFraction extends Object implements Comparable<DecimalFraction>

Represents an arbitrary-precision decimal floating-point number.
 Consists of an integer mantissa and an integer exponent, both arbitrary-precision.
 The value of the number is equal to mantissa * 10^exponent.
## Fields

* `static DecimalFraction One`<br>
  Represents the number 1.
* `static DecimalFraction Ten`<br>
  Represents the number 10.
* `static DecimalFraction Zero`<br>
  Represents the number 0.

## Constructors

* `DecimalFraction(BigInteger mantissa,
               BigInteger exponent)`<br>
  Creates a decimal fraction with the value exponent*10^mantissa.

## Methods

* `DecimalFraction Abs()`<br>
  Gets the absolute value of this object.
* `DecimalFraction Abs(PrecisionContext context)`<br>
  Finds the absolute value of this object (if it's negative, it becomes
 positive).
* `DecimalFraction Add(DecimalFraction decfrac)`<br>
  Adds this object and another decimal fraction and returns the result.
* `DecimalFraction Add(DecimalFraction decfrac,
   PrecisionContext ctx)`<br>
  Finds the sum of this object and another object.
* `int compareTo(DecimalFraction other)`<br>
  Compares the mathematical values of this object and another object.
* `DecimalFraction CompareToSignal(DecimalFraction other,
               PrecisionContext ctx)`<br>
* `DecimalFraction CompareToWithContext(DecimalFraction other,
                    PrecisionContext ctx)`<br>
* `DecimalFraction Divide(DecimalFraction divisor)`<br>
  Divides this object by another decimal fraction and returns the result.
* `DecimalFraction Divide(DecimalFraction divisor,
      PrecisionContext ctx)`<br>
  Divides this DecimalFraction object by another DecimalFraction
 object.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                BigInteger exponent,
                PrecisionContext ctx)`<br>
  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                BigInteger desiredExponent,
                Rounding rounding)`<br>
  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                long desiredExponentSmall,
                PrecisionContext ctx)`<br>
  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                long desiredExponentSmall,
                Rounding rounding)`<br>
  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor)`<br>
  Divides two DecimalFraction objects, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value's exponent minus the divisor's exponent.
* `DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor,
                           PrecisionContext ctx)`<br>
  Divides this object by another object, and returns the integer part
 of the result, with the preferred exponent set to this value's exponent
 minus the divisor's exponent.
* `DecimalFraction DivideToIntegerZeroScale(DecimalFraction divisor,
                        PrecisionContext ctx)`<br>
  Divides this object by another object, and returns the integer part
 of the result, with the exponent set to 0.
* `DecimalFraction DivideToSameExponent(DecimalFraction divisor,
                    Rounding rounding)`<br>
  Divides this object by another decimal fraction and returns a result
 with the same exponent as this object (the dividend).
* `boolean equals(DecimalFraction other)`<br>
* `boolean equals(Object obj)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object and that other object is a decimal fraction.
* `boolean EqualsInternal(DecimalFraction other)`<br>
  Determines whether this object's mantissa and exponent are equal
 to those of another object.
* `static DecimalFraction FromBigFloat(BigFloat bigfloat)`<br>
  Creates a decimal fraction from an arbitrary-precision binary floating-point
 number.
* `static DecimalFraction FromBigInteger(BigInteger bigint)`<br>
* `static DecimalFraction FromDouble(double dbl)`<br>
  Creates a decimal fraction from a 64-bit floating-point number.
* `static DecimalFraction FromInt64(long valueSmall)`<br>
* `static DecimalFraction FromSingle(float flt)`<br>
  Creates a decimal fraction from a 32-bit floating-point number.
* `static DecimalFraction FromString(String str)`<br>
  Creates a decimal fraction from a string that represents a number.
* `BigInteger getExponent()`<br>
  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Gets this object's unscaled value.
* `int hashCode()`<br>
  Calculates this object's hash code.
* `boolean isZero()`<br>
  Gets whether this object's value equals 0.
* `static DecimalFraction Max(DecimalFraction first,
   DecimalFraction second)`<br>
  Gets the greater value between two decimal fractions.
* `static DecimalFraction MaxMagnitude(DecimalFraction first,
            DecimalFraction second)`<br>
  Gets the greater value between two values, ignoring their signs.
* `static DecimalFraction Min(DecimalFraction first,
   DecimalFraction second)`<br>
  Gets the lesser value between two decimal fractions.
* `static DecimalFraction MinMagnitude(DecimalFraction first,
            DecimalFraction second)`<br>
  Gets the lesser value between two values, ignoring their signs.
* `DecimalFraction Multiply(DecimalFraction decfrac)`<br>
  Multiplies two decimal fractions.
* `DecimalFraction Multiply(DecimalFraction op,
        PrecisionContext ctx)`<br>
  Multiplies two decimal fractions.
* `DecimalFraction MultiplyAndAdd(DecimalFraction multiplicand,
              DecimalFraction augend)`<br>
  Multiplies by one decimal fraction, and then adds another decimal
 fraction.
* `DecimalFraction MultiplyAndAdd(DecimalFraction op,
              DecimalFraction augend,
              PrecisionContext ctx)`<br>
  Multiplies by one value, and then adds another value.
* `DecimalFraction Negate()`<br>
  Gets an object with the same value as this one, but with the sign reversed.
* `DecimalFraction Negate(PrecisionContext context)`<br>
  Returns a decimal fraction with the same value as this object but with
 the sign reversed.
* `DecimalFraction NextMinus(PrecisionContext ctx)`<br>
  Finds the largest value that's smaller than the given value.
* `DecimalFraction NextPlus(PrecisionContext ctx)`<br>
  Finds the smallest value that's greater than the given value.
* `DecimalFraction NextToward(DecimalFraction otherValue,
          PrecisionContext ctx)`<br>
  Finds the next value that is closer to the other object's value than
 this object's value.
* `DecimalFraction Quantize(BigInteger desiredExponent,
        PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value but a new exponent.
* `DecimalFraction Quantize(DecimalFraction otherValue,
        PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value as this object but with
 the same exponent as another decimal fraction.
* `DecimalFraction Quantize(int desiredExponentSmall,
        PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value but a new exponent.
* `DecimalFraction Reduce(PrecisionContext ctx)`<br>
  Removes trailing zeros from this object's mantissa.
* `DecimalFraction Remainder(DecimalFraction divisor,
         PrecisionContext ctx)`<br>
  Finds the remainder that results when dividing two DecimalFraction
 objects.
* `DecimalFraction RemainderNaturalScale(DecimalFraction divisor)`<br>
* `DecimalFraction RemainderNaturalScale(DecimalFraction divisor,
                     PrecisionContext ctx)`<br>
* `DecimalFraction RemainderNear(DecimalFraction divisor,
             PrecisionContext ctx)`<br>
  Finds the distance to the closest multiple of the given divisor, based
 on the result of dividing this object's value by another object's
 value.
* `DecimalFraction RoundToBinaryPrecision(PrecisionContext ctx)`<br>
  Rounds this object's value to a given maximum bit length, using the
 given rounding mode and range of exponent.
* `DecimalFraction RoundToExponent(BigInteger exponent,
               PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value as this object but rounded
 to a given exponent, without throwing an exception if the result overflows
 or doesn't fit the precision range.
* `DecimalFraction RoundToExponentExact(BigInteger exponent,
                    PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value as this object but rounded
 to a given exponent.
* `DecimalFraction RoundToIntegralExact(PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value as this object but rounded
 to an integer.
* `DecimalFraction RoundToIntegralNoRoundedFlag(PrecisionContext ctx)`<br>
  Returns a decimal fraction with the same value as this object but rounded
 to an integer, without adding the FlagInexact or FlagRounded flags.
* `DecimalFraction RoundToPrecision(PrecisionContext ctx)`<br>
  Rounds this object's value to a given precision, using the given rounding
 mode and range of exponent.
* `int signum()`<br>
  Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `DecimalFraction Subtract(DecimalFraction decfrac)`<br>
  Subtracts a DecimalFraction object from this instance and returns
 the result..
* `DecimalFraction Subtract(DecimalFraction decfrac,
        PrecisionContext ctx)`<br>
  Subtracts a DecimalFraction object from this instance.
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
    public static final DecimalFraction One
Represents the number 1.
### Zero
    public static final DecimalFraction Zero
Represents the number 0.
### Ten
    public static final DecimalFraction Ten
Represents the number 10.
## Method Details

### getExponent
    public BigInteger getExponent()
Gets this object's exponent. This object's value will be an integer
 if the exponent is positive or zero.
### getMantissa
    public BigInteger getMantissa()
Gets this object's unscaled value.
### EqualsInternal
    public boolean EqualsInternal(DecimalFraction other)
Determines whether this object's mantissa and exponent are equal
 to those of another object.

**Parameters:**

* <code>other</code> - A DecimalFraction object.


**Returns:**

* A Boolean object.

### equals
    public boolean equals(DecimalFraction other)

**Parameters:**

* <code>other</code> - A DecimalFraction object.


**Returns:**

* A Boolean object.

### equals
    public boolean equals(Object obj)
Determines whether this object's mantissa and exponent are equal
 to those of another object and that other object is a decimal fraction.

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

### FromString
    public static DecimalFraction FromString(String str)
Creates a decimal fraction from a string that represents a number.
 <p> The format of the string generally consists of:</p><ul> <li> An optional
 '-' or '+' character (if '-', the value is negative.)</li> <li> One
 or more digits, with a single optional decimal point after the first
 digit and before the last digit.</li> <li> Optionally, E+ (positive
 exponent) or E- (negative exponent) plus one or more digits specifying
 the exponent.</li> </ul> <p></p> <p> The format generally follows the
 definition in java.math.BigDecimal(), except that the digits must
 be ASCII digits ('0' through '9').</p>

**Parameters:**

* <code>str</code> - A string that represents a number.


**Returns:**

* A DecimalFraction object.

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

### FromSingle
    public static DecimalFraction FromSingle(float flt)
Creates a decimal fraction from a 32-bit floating-point number.
 This method computes the exact value of the floating point number,
 not an approximation, as is often the case by converting the number
 to a string.

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.


**Returns:**

* A decimal fraction with the same value as "flt".


**Throws:**

* <code>ArithmeticException</code> - "flt" is infinity or not-a-number.

### FromBigInteger
    public static DecimalFraction FromBigInteger(BigInteger bigint)
### FromInt64
    public static DecimalFraction FromInt64(long valueSmall)
### FromDouble
    public static DecimalFraction FromDouble(double dbl)
Creates a decimal fraction from a 64-bit floating-point number.
 This method computes the exact value of the floating point number,
 not an approximation, as is often the case by converting the number
 to a string.

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.


**Returns:**

* A decimal fraction with the same value as "dbl"


**Throws:**

* <code>ArithmeticException</code> - "dbl" is infinity or not-a-number.

### FromBigFloat
    public static DecimalFraction FromBigFloat(BigFloat bigfloat)
Creates a decimal fraction from an arbitrary-precision binary floating-point
 number.

**Parameters:**

* <code>bigfloat</code> - A bigfloat.


**Returns:**

* A DecimalFraction object.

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
    public DecimalFraction Abs()
Gets the absolute value of this object.

**Returns:**

* A DecimalFraction object.

### Negate
    public DecimalFraction Negate()
Gets an object with the same value as this one, but with the sign reversed.

**Returns:**

* A DecimalFraction object.

### Divide
    public DecimalFraction Divide(DecimalFraction divisor)
Divides this object by another decimal fraction and returns the result.
 When possible, the result will be exact.

**Parameters:**

* <code>divisor</code> - The divisor.


**Returns:**

* The quotient of the two numbers.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The result would have a nonterminating
 decimal expansion.

### DivideToSameExponent
    public DecimalFraction DivideToSameExponent(DecimalFraction divisor,
                                   Rounding rounding)
Divides this object by another decimal fraction and returns a result
 with the same exponent as this object (the dividend).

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
    public DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor)
Divides two DecimalFraction objects, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value's exponent minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.


**Returns:**

* The integer part of the quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

### Reduce
    public DecimalFraction Reduce(PrecisionContext ctx)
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
 context is given, returns null if the result of rounding would cause
 an overflow. The caller can handle a null return value by treating
 it as positive or negative infinity depending on the sign of this object's
 value.

### RemainderNaturalScale
    public DecimalFraction RemainderNaturalScale(DecimalFraction divisor)

**Parameters:**

* <code>divisor</code> - A DecimalFraction object.


**Returns:**

* A DecimalFraction object.

### RemainderNaturalScale
    public DecimalFraction RemainderNaturalScale(DecimalFraction divisor,
                                    PrecisionContext ctx)

**Parameters:**

* <code>divisor</code> - A DecimalFraction object.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A DecimalFraction object.

### DivideToExponent
    public DecimalFraction DivideToExponent(DecimalFraction divisor,
                               long desiredExponentSmall,
                               PrecisionContext ctx)
Divides two DecimalFraction objects, and gives a particular exponent
 to the result.

**Parameters:**

* <code>divisor</code> - A DecimalFraction object.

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
    public DecimalFraction DivideToExponent(DecimalFraction divisor,
                               long desiredExponentSmall,
                               Rounding rounding)
Divides two DecimalFraction objects, and gives a particular exponent
 to the result.

**Parameters:**

* <code>divisor</code> - A DecimalFraction object.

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
    public DecimalFraction DivideToExponent(DecimalFraction divisor,
                               BigInteger exponent,
                               PrecisionContext ctx)
Divides two DecimalFraction objects, and gives a particular exponent
 to the result.

**Parameters:**

* <code>divisor</code> - A DecimalFraction object.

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
    public DecimalFraction DivideToExponent(DecimalFraction divisor,
                               BigInteger desiredExponent,
                               Rounding rounding)
Divides two DecimalFraction objects, and gives a particular exponent
 to the result.

**Parameters:**

* <code>divisor</code> - A DecimalFraction object.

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
    public DecimalFraction Abs(PrecisionContext context)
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
    public DecimalFraction Negate(PrecisionContext context)
Returns a decimal fraction with the same value as this object but with
 the sign reversed.

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* A DecimalFraction object.

### Add
    public DecimalFraction Add(DecimalFraction decfrac)
Adds this object and another decimal fraction and returns the result.

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.


**Returns:**

* The sum of the two objects.

### Subtract
    public DecimalFraction Subtract(DecimalFraction decfrac)
Subtracts a DecimalFraction object from this instance and returns
 the result..

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.


**Returns:**

* The difference of the two objects.

### Subtract
    public DecimalFraction Subtract(DecimalFraction decfrac,
                       PrecisionContext ctx)
Subtracts a DecimalFraction object from this instance.

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The difference of the two objects. If a precision context
 is given, returns null if the result of rounding would cause an overflow.

### Multiply
    public DecimalFraction Multiply(DecimalFraction decfrac)
Multiplies two decimal fractions. The resulting scale will be the
 sum of the scales of the two decimal fractions.

**Parameters:**

* <code>decfrac</code> - Another decimal fraction.


**Returns:**

* The product of the two decimal fractions. If a precision context
 is given, returns null if the result of rounding would cause an overflow.
 A caller can handle a null return value by treating it as positive infinity
 if both operands have the same sign or as negative infinity if both
 operands have different signs.

### MultiplyAndAdd
    public DecimalFraction MultiplyAndAdd(DecimalFraction multiplicand,
                             DecimalFraction augend)
Multiplies by one decimal fraction, and then adds another decimal
 fraction.

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.


**Returns:**

* The result this * multiplicand + augend.

### DivideToIntegerNaturalScale
    public DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor,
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

* The integer part of the quotient of the two objects. Returns
 null if the return value would overflow the exponent range. A caller
 can handle a null return value by treating it as positive infinity
 if both operands have the same sign or as negative infinity if both
 operands have different signs.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - The rounding mode is Rounding.Unnecessary
 and the integer part of the result is not exact.

### DivideToIntegerZeroScale
    public DecimalFraction DivideToIntegerZeroScale(DecimalFraction divisor,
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
    public DecimalFraction Remainder(DecimalFraction divisor,
                        PrecisionContext ctx)
Finds the remainder that results when dividing two DecimalFraction
 objects. The remainder is the value that remains when the absolute
 value of this object is divided by the absolute value of the other object;
 the remainder has the same sign (positive or negative) as this object.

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
    public DecimalFraction RemainderNear(DecimalFraction divisor,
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
    public DecimalFraction NextMinus(PrecisionContext ctx)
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
    public DecimalFraction NextPlus(PrecisionContext ctx)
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
    public DecimalFraction NextToward(DecimalFraction otherValue,
                         PrecisionContext ctx)
Finds the next value that is closer to the other object's value than
 this object's value.

**Parameters:**

* <code>otherValue</code> - A DecimalFraction object.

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
    public DecimalFraction Divide(DecimalFraction divisor,
                     PrecisionContext ctx)
Divides this DecimalFraction object by another DecimalFraction
 object. The preferred exponent for the result is this object's exponent
 minus the divisor's exponent.

**Parameters:**

* <code>divisor</code> - The divisor.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The quotient of the two objects. Returns null if the return
 value would overflow the exponent range. A caller can handle a null
 return value by treating it as positive infinity if both operands
 have the same sign or as negative infinity if both operands have different
 signs.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

* <code>ArithmeticException</code> - Either ctx is null or ctx's precision
 is 0, and the result would have a nonterminating decimal expansion;
 or, the rounding mode is Rounding.Unnecessary and the result is not
 exact.

### Max
    public static DecimalFraction Max(DecimalFraction first,
                  DecimalFraction second)
Gets the greater value between two decimal fractions.

**Parameters:**

* <code>first</code> - A DecimalFraction object.

* <code>second</code> - A DecimalFraction object.


**Returns:**

* The larger value of the two objects.

### Min
    public static DecimalFraction Min(DecimalFraction first,
                  DecimalFraction second)
Gets the lesser value between two decimal fractions.

**Parameters:**

* <code>first</code> - A DecimalFraction object.

* <code>second</code> - A DecimalFraction object.


**Returns:**

* The smaller value of the two objects.

### MaxMagnitude
    public static DecimalFraction MaxMagnitude(DecimalFraction first,
                           DecimalFraction second)
Gets the greater value between two values, ignoring their signs.
 If the absolute values are equal, has the same effect as Max.

**Parameters:**

* <code>first</code> - A DecimalFraction object.

* <code>second</code> - A DecimalFraction object.


**Returns:**

* A DecimalFraction object.

### MinMagnitude
    public static DecimalFraction MinMagnitude(DecimalFraction first,
                           DecimalFraction second)
Gets the lesser value between two values, ignoring their signs. If
 the absolute values are equal, has the same effect as Min.

**Parameters:**

* <code>first</code> - A DecimalFraction object.

* <code>second</code> - A DecimalFraction object.


**Returns:**

* A DecimalFraction object.

### compareTo
    public int compareTo(DecimalFraction other)
Compares the mathematical values of this object and another object.
 <p> This method is not consistent with the Equals method because two
 different decimal fractions with the same mathematical value, but
 different exponents, will compare as equal.</p>

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;DecimalFraction&gt;</code>


**Parameters:**

* <code>other</code> - A DecimalFraction object.


**Returns:**

* Less than 0 if this object's value is less than the other
 value, or greater than 0 if this object's value is greater than
 the other value or if "other" is null, or 0 if both values
 are equal.

### CompareToWithContext
    public DecimalFraction CompareToWithContext(DecimalFraction other,
                                   PrecisionContext ctx)

**Parameters:**

* <code>other</code> - A DecimalFraction object.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A DecimalFraction object.

### CompareToSignal
    public DecimalFraction CompareToSignal(DecimalFraction other,
                              PrecisionContext ctx)

**Parameters:**

* <code>other</code> - A DecimalFraction object.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A DecimalFraction object.

### Add
    public DecimalFraction Add(DecimalFraction decfrac,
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

* The sum of thisValue and the other object. Returns null if
 the result would overflow the exponent range.

### Quantize
    public DecimalFraction Quantize(BigInteger desiredExponent,
                       PrecisionContext ctx)
Returns a decimal fraction with the same value but a new exponent.

**Parameters:**

* <code>desiredExponent</code> - The desired exponent of the result.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A decimal fraction with the same value as this object but with
 the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public DecimalFraction Quantize(int desiredExponentSmall,
                       PrecisionContext ctx)
Returns a decimal fraction with the same value but a new exponent.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.

* <code>desiredExponentSmall</code> - A 32-bit signed integer.


**Returns:**

* A decimal fraction with the same value as this object but with
 the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public DecimalFraction Quantize(DecimalFraction otherValue,
                       PrecisionContext ctx)
Returns a decimal fraction with the same value as this object but with
 the same exponent as another decimal fraction.

**Parameters:**

* <code>otherValue</code> - A decimal fraction containing the desired exponent
 of the result. The mantissa is ignored.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A decimal fraction with the same value as this object but with
 the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent is outside of
 the valid range of the precision context, if it defines an exponent
 range.

### RoundToIntegralExact
    public DecimalFraction RoundToIntegralExact(PrecisionContext ctx)
Returns a decimal fraction with the same value as this object but rounded
 to an integer.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A decimal fraction with the same value as this object but rounded
 to an integer.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 to 0 when rounding and 0 is outside of the valid range of the precision
 context, if it defines an exponent range.

### RoundToIntegralNoRoundedFlag
    public DecimalFraction RoundToIntegralNoRoundedFlag(PrecisionContext ctx)
Returns a decimal fraction with the same value as this object but rounded
 to an integer, without adding the FlagInexact or FlagRounded flags.

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags), except that this function will never add the
 FlagRounded and FlagInexact flags (the only difference between
 this and RoundToExponentExact). Can be null, in which case the default
 rounding mode is HalfEven.


**Returns:**

* A decimal fraction with the same value as this object but rounded
 to an integer.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 to 0 when rounding and 0 is outside of the valid range of the precision
 context, if it defines an exponent range.

### RoundToExponentExact
    public DecimalFraction RoundToExponentExact(BigInteger exponent,
                                   PrecisionContext ctx)
Returns a decimal fraction with the same value as this object but rounded
 to a given exponent.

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

* A decimal fraction rounded to the given exponent.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### RoundToExponent
    public DecimalFraction RoundToExponent(BigInteger exponent,
                              PrecisionContext ctx)
Returns a decimal fraction with the same value as this object but rounded
 to a given exponent, without throwing an exception if the result overflows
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

* A decimal fraction rounded to the closest value representable
 in the given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. Returns null if the
 result of the rounding would cause an overflow. The caller can handle
 a null return value by treating it as positive or negative infinity
 depending on the sign of this object's value.


**Throws:**

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### Multiply
    public DecimalFraction Multiply(DecimalFraction op,
                       PrecisionContext ctx)
Multiplies two decimal fractions. The resulting scale will be the
 sum of the scales of the two decimal fractions.

**Parameters:**

* <code>op</code> - Another decimal fraction.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The product of the two decimal fractions. If a precision context
 is given, returns null if the result of rounding would cause an overflow.
 The caller can handle a null return value by treating it as negative
 infinity if this value and the other value have different signs, or
 as positive infinity if this value and the other value have the same
 sign.

### MultiplyAndAdd
    public DecimalFraction MultiplyAndAdd(DecimalFraction op,
                             DecimalFraction augend,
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
 context is given, returns null if the result of rounding would cause
 an overflow. The caller can handle a null return value by treating
 it as negative infinity if this value and the other value have different
 signs, or as positive infinity if this value and the other value have
 the same sign.

### RoundToPrecision
    public DecimalFraction RoundToPrecision(PrecisionContext ctx)
Rounds this object's value to a given precision, using the given rounding
 mode and range of exponent.

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode,
 and exponent range. Can be null.


**Returns:**

* The closest value to this object's value, rounded to
 the specified precision. Returns the same value as this object if
 "context" is null or the precision and exponent range
 are unlimited. Returns null if the result of the rounding would cause
 an overflow. The caller can handle a null return value by treating
 it as positive or negative infinity depending on the sign of this object's
 value.

### RoundToBinaryPrecision
    public DecimalFraction RoundToBinaryPrecision(PrecisionContext ctx)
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
 are unlimited. Returns null if the result of the rounding would cause
 an overflow. The caller can handle a null return value by treating
 it as positive or negative infinity depending on the sign of this object's
 value.

