# com.upokecenter.util.BigFloat

    @Deprecated public final class BigFloat extends Object implements Comparable<BigFloat>

<strong>Deprecated.</strong>&nbsp;
<div class="block"><i>Use ExtendedFloat instead, which supports more kinds of values than BigFloat.</i></div>

## Fields

* `static BigFloat One`<br>
  Deprecated.  Represents the number 1.
* `static BigFloat Ten`<br>
  Deprecated.  Represents the number 10.
* `static BigFloat Zero`<br>
  Deprecated.  Represents the number 0.

## Constructors

* `BigFloat(BigInteger mantissa,
        BigInteger exponent)`<br>
  Deprecated.  Initializes a new instance of the BigFloat class.

## Methods

* `BigFloat Abs()`<br>
  Deprecated.  Gets the absolute value of this object.
* `BigFloat Abs(PrecisionContext context)`<br>
  Deprecated.  Finds the absolute value of this object (if it's negative, it
 becomes positive).
* `BigFloat Add(BigFloat decfrac)`<br>
  Deprecated.  Adds this object and another binary floating-point number and returns
 the result.
* `BigFloat Add(BigFloat decfrac,
   PrecisionContext ctx)`<br>
  Deprecated.  Finds the sum of this object and another object.
* `int compareTo(BigFloat other)`<br>
  Deprecated.  Compares the mathematical values of this object and another object.
* `BigFloat CompareToSignal(BigFloat other,
               PrecisionContext ctx)`<br>
  Deprecated.  Compares a BigFloat object with this instance.
* `BigFloat CompareToWithContext(BigFloat other,
                    PrecisionContext ctx)`<br>
  Deprecated.  Compares a BigFloat object with this instance.
* `BigFloat Divide(BigFloat divisor)`<br>
  Deprecated.  Divides this object by another binary floating-point number and
 returns the result.
* `BigFloat Divide(BigFloat divisor,
      PrecisionContext ctx)`<br>
  Deprecated.  Divides this BigFloat object by another BigFloat object.
* `BigFloat DivideToExponent(BigFloat divisor,
                BigInteger exponent,
                PrecisionContext ctx)`<br>
  Deprecated.  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToExponent(BigFloat divisor,
                BigInteger desiredExponent,
                Rounding rounding)`<br>
  Deprecated.  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToExponent(BigFloat divisor,
                long desiredExponentSmall,
                PrecisionContext ctx)`<br>
  Deprecated.  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToExponent(BigFloat divisor,
                long desiredExponentSmall,
                Rounding rounding)`<br>
  Deprecated.  Divides two BigFloat objects, and gives a particular exponent to
 the result.
* `BigFloat DivideToIntegerNaturalScale(BigFloat divisor)`<br>
  Deprecated.  Divides two BigFloat objects, and returns the integer part of the
 result, rounded down, with the preferred exponent set to this value's
 exponent minus the divisor's exponent.
* `BigFloat DivideToIntegerNaturalScale(BigFloat divisor,
                           PrecisionContext ctx)`<br>
  Deprecated.  Divides this object by another object, and returns the integer part
 of the result, with the preferred exponent set to this value's
 exponent minus the divisor's exponent.
* `BigFloat DivideToIntegerZeroScale(BigFloat divisor,
                        PrecisionContext ctx)`<br>
  Deprecated.  Divides this object by another object, and returns the integer part
 of the result, with the exponent set to 0.
* `BigFloat DivideToSameExponent(BigFloat divisor,
                    Rounding rounding)`<br>
  Deprecated.  Divides this object by another binary floating-point number and
 returns a result with the same exponent as this object (the dividend).
* `boolean equals(BigFloat other)`<br>
  Deprecated.  Not documented yet.
* `boolean equals(Object obj)`<br>
  Deprecated.  Determines whether this object's mantissa and exponent are
 equal to those of another object and that object has the same type as
 this one.
* `static BigFloat FromBigInteger(BigInteger bigint)`<br>
  Deprecated.  Not documented yet.
* `static BigFloat FromDouble(double dbl)`<br>
  Deprecated.  Creates a binary floating-point number from a 64-bit floating-point
 number.
* `static BigFloat FromExtendedFloat(ExtendedFloat ef)`<br>
  Deprecated. 
* `static BigFloat FromInt64(long numberValue)`<br>
  Deprecated.  Not documented yet.
* `static BigFloat FromSingle(float flt)`<br>
  Deprecated.  Creates a binary floating-point number from a 32-bit floating-point
 number.
* `static BigFloat FromString(String str)`<br>
  Deprecated.  Creates a binary floating-point number from its string representation.
* `BigInteger getExponent()`<br>
  Deprecated.  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Deprecated.  Gets this object's un-scaled value.
* `int hashCode()`<br>
  Deprecated.  Calculates this object's hash code.
* `boolean isZero()`<br>
  Deprecated.  Gets a value indicating whether this object's value equals
 0.
* `static BigFloat Max(BigFloat first,
   BigFloat second)`<br>
  Deprecated.  Gets the greater value between two binary floating-point numbers.
* `static BigFloat MaxMagnitude(BigFloat first,
            BigFloat second)`<br>
  Deprecated.  Gets the greater value between two values, ignoring their signs.
* `static BigFloat Min(BigFloat first,
   BigFloat second)`<br>
  Deprecated.  Gets the lesser value between two binary floating-point numbers.
* `static BigFloat MinMagnitude(BigFloat first,
            BigFloat second)`<br>
  Deprecated.  Gets the lesser value between two values, ignoring their signs.
* `BigFloat Multiply(BigFloat decfrac)`<br>
  Deprecated.  Multiplies two binary floating-point numbers.
* `BigFloat Multiply(BigFloat op,
        PrecisionContext ctx)`<br>
  Deprecated.  Multiplies two binary floating-point numbers.
* `BigFloat MultiplyAndAdd(BigFloat multiplicand,
              BigFloat augend)`<br>
  Deprecated.  Multiplies by one binary floating-point number, and then adds another
 binary floating-point number.
* `BigFloat MultiplyAndAdd(BigFloat op,
              BigFloat augend,
              PrecisionContext ctx)`<br>
  Deprecated.  Multiplies by one value, and then adds another value.
* `BigFloat Negate()`<br>
  Deprecated.  Gets an object with the same value as this one, but with the sign reversed.
* `BigFloat Negate(PrecisionContext context)`<br>
  Deprecated.  Returns a binary floating-point number with the same value as this
 object but with the sign reversed.
* `BigFloat NextMinus(PrecisionContext ctx)`<br>
  Deprecated.  Finds the largest value that's smaller than the given value.
* `BigFloat NextPlus(PrecisionContext ctx)`<br>
  Deprecated.  Finds the smallest value that's greater than the given value.
* `BigFloat NextToward(BigFloat otherValue,
          PrecisionContext ctx)`<br>
  Deprecated.  Finds the next value that is closer to the other object's value
 than this object's value.
* `BigFloat Quantize(BigFloat otherValue,
        PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value as this
 object but with the same exponent as another binary floating-point
 number.
* `BigFloat Quantize(BigInteger desiredExponent,
        PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value but a new
 exponent.
* `BigFloat Quantize(int desiredExponentSmall,
        PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value but a new
 exponent.
* `BigFloat Reduce(PrecisionContext ctx)`<br>
  Deprecated.  Removes trailing zeros from this object's mantissa.
* `BigFloat Remainder(BigFloat divisor,
         PrecisionContext ctx)`<br>
  Deprecated.  Finds the remainder that results when dividing two BigFloat objects.
* `BigFloat RemainderNaturalScale(BigFloat divisor)`<br>
  Deprecated.  Not documented yet.
* `BigFloat RemainderNaturalScale(BigFloat divisor,
                     PrecisionContext ctx)`<br>
  Deprecated.  Not documented yet.
* `BigFloat RemainderNear(BigFloat divisor,
             PrecisionContext ctx)`<br>
  Deprecated.  Finds the distance to the closest multiple of the given divisor, based
 on the result of dividing this object's value by another object's
 value.  If this and the other object divide evenly, the result
 is 0. If the remainder's absolute value is less than half
 of the divisor's absolute value, the result has the same sign as this
 object and will be the distance to the closest multiple. If
 the remainder's absolute value is more than half of the divisor's
 absolute value, the result has the opposite sign of this object and
 will be the distance to the closest multiple. If the remainder's
 absolute value is exactly half of the divisor's absolute value, the
 result has the opposite sign of this object if the quotient, rounded
 down, is odd, and has the same sign as this object if the quotient, rounded
 down, is even, and the result's absolute value is half of the divisor's
 absolute value.  This function is also known as the "IEEE
 Remainder" function.
* `BigFloat RoundToBinaryPrecision(PrecisionContext ctx)`<br>
  Deprecated.  Rounds this object's value to a given maximum bit length, using
 the given rounding mode and range of exponent.
* `BigFloat RoundToExponent(BigInteger exponent,
               PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value as this
 object but rounded to a given exponent, without throwing an exception
 if the result overflows or doesn't fit the precision range.
* `BigFloat RoundToExponentExact(BigInteger exponent,
                    PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value as this
 object but rounded to a given exponent.
* `BigFloat RoundToIntegralExact(PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value as this
 object but rounded to an integer.
* `BigFloat RoundToIntegralNoRoundedFlag(PrecisionContext ctx)`<br>
  Deprecated.  Returns a binary floating-point number with the same value as this
 object but rounded to an integer, without adding the FlagInexact
 or FlagRounded flags.
* `BigFloat RoundToPrecision(PrecisionContext ctx)`<br>
  Deprecated.  Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent.
* `int signum()`<br>
  Deprecated.  Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `BigFloat Subtract(BigFloat decfrac)`<br>
  Deprecated.  Subtracts a BigFloat object from this instance and returns the result.
* `BigFloat Subtract(BigFloat decfrac,
        PrecisionContext ctx)`<br>
  Deprecated.  Subtracts a BigFloat object from this instance.
* `BigInteger ToBigInteger()`<br>
  Deprecated.  Converts this value to an arbitrary-precision integer.
* `double ToDouble()`<br>
  Deprecated.  Converts this value to a 64-bit floating-point number.
* `String ToEngineeringString()`<br>
  Deprecated.  Same as toString(), except that when an exponent is used it will be
 a multiple of 3.
* `String ToPlainString()`<br>
  Deprecated.  Converts this value to a string, but without an exponent part.
* `float ToSingle()`<br>
  Deprecated.  Converts this value to a 32-bit floating-point number.
* `String toString()`<br>
  Deprecated.  Converts this value to a string.The format of the return value is exactly
 the same as that of the java.math.getBigDecimal().toString() method.

## Field Details

### One
    public static final BigFloat One
<span class="strong">Deprecated.</span>&nbsp;
### Zero
    public static final BigFloat Zero
<span class="strong">Deprecated.</span>&nbsp;
### Ten
    public static final BigFloat Ten
<span class="strong">Deprecated.</span>&nbsp;
## Method Details

### getExponent
    public BigInteger getExponent()
<span class="strong">Deprecated.</span>&nbsp;
### getMantissa
    public BigInteger getMantissa()
<span class="strong">Deprecated.</span>&nbsp;
### equals
    public boolean equals(BigFloat other)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A BigFloat object.


**Returns:**

* A Boolean object.

### equals
    public boolean equals(Object obj)
<span class="strong">Deprecated.</span>&nbsp;

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>


**Parameters:**

* <code>obj</code> - An arbitrary object.


**Returns:**

* True if the objects are equal; false otherwise.

### hashCode
    public int hashCode()
<span class="strong">Deprecated.</span>&nbsp;

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* This object's hash code.

### FromBigInteger
    public static BigFloat FromBigInteger(BigInteger bigint)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>bigint</code> - A BigInteger object.


**Returns:**

* A BigFloat object.

### FromInt64
    public static BigFloat FromInt64(long numberValue)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>numberValue</code> - A 64-bit signed integer.


**Returns:**

* A BigFloat object.

### FromExtendedFloat
    public static BigFloat FromExtendedFloat(ExtendedFloat ef)
<span class="strong">Deprecated.</span>&nbsp;
### FromString
    public static BigFloat FromString(String str)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* A BigFloat object.

### FromSingle
    public static BigFloat FromSingle(float flt)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.


**Returns:**

* A big floating-point number with the same value as <code>flt</code>.


**Throws:**

* <code>ArithmeticException</code> - The parameter <code>flt</code> is infinity
 or not-a-number.

### FromDouble
    public static BigFloat FromDouble(double dbl)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.


**Returns:**

* A big floating-point number with the same value as <code>dbl</code>.


**Throws:**

* <code>ArithmeticException</code> - The parameter <code>dbl</code> is infinity
 or not-a-number.

### ToBigInteger
    public BigInteger ToBigInteger()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A BigInteger object.

### ToSingle
    public float ToSingle()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* The closest 32-bit floating-point number to this value.
 The return value can be positive infinity or negative infinity if
 this value exceeds the range of a 32-bit floating point number.

### ToDouble
    public double ToDouble()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* The closest 64-bit floating-point number to this value.
 The return value can be positive infinity or negative infinity if
 this value exceeds the range of a 64-bit floating point number.

### toString
    public String toString()
<span class="strong">Deprecated.</span>&nbsp;

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

### ToEngineeringString
    public String ToEngineeringString()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A string object.

### ToPlainString
    public String ToPlainString()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A string object.

### signum
    public int signum()
<span class="strong">Deprecated.</span>&nbsp;
### isZero
    public boolean isZero()
<span class="strong">Deprecated.</span>&nbsp;
### Abs
    public BigFloat Abs()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A BigFloat object.

### Negate
    public BigFloat Negate()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A BigFloat object.

### Divide
    public BigFloat Divide(BigFloat divisor)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>divisor</code> - The divisor.


**Returns:**

* The integer part of the quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

### Reduce
    public BigFloat Reduce(PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>divisor</code> - A BigFloat object. (2).


**Returns:**

* A BigFloat object.

### RemainderNaturalScale
    public BigFloat RemainderNaturalScale(BigFloat divisor,
                             PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>divisor</code> - A BigFloat object. (2).

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A BigFloat object.

### DivideToExponent
    public BigFloat DivideToExponent(BigFloat divisor,
                        long desiredExponentSmall,
                        PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* The absolute value of this object.

### Negate
    public BigFloat Negate(PrecisionContext context)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* A BigFloat object.

### Add
    public BigFloat Add(BigFloat decfrac)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - A BigFloat object.


**Returns:**

* The sum of the two objects.

### Subtract
    public BigFloat Subtract(BigFloat decfrac)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - A BigFloat object.


**Returns:**

* The difference of the two objects.

### Subtract
    public BigFloat Subtract(BigFloat decfrac,
                PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - Another big floating-point number.


**Returns:**

* The product of the two big floating-point numbers. If a precision
 context is given, returns null if the result of the rounding overflowed
 the exponent range.

### MultiplyAndAdd
    public BigFloat MultiplyAndAdd(BigFloat multiplicand,
                      BigFloat augend)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.


**Returns:**

* The result this * multiplicand + augend.

### DivideToIntegerNaturalScale
    public BigFloat DivideToIntegerNaturalScale(BigFloat divisor,
                                   PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and
 exponent range of the result. The rounding mode from this context
 is ignored. No flags will be set from this operation even if HasFlags
 of the context is true.


**Returns:**

* Returns the largest value that's less than the given value.
 Returns null if the result is negative infinity.


**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is
 null, the precision is 0, or <code>ctx</code> has an unlimited exponent
 range.

### NextPlus
    public BigFloat NextPlus(PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>ctx</code> - A precision context object to control the precision and
 exponent range of the result. The rounding mode from this context
 is ignored. No flags will be set from this operation even if HasFlags
 of the context is true.


**Returns:**

* Returns the smallest value that's greater than the given
 value. Returns null if the result is positive infinity.


**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is
 null, the precision is 0, or <code>ctx</code> has an unlimited exponent
 range.

### NextToward
    public BigFloat NextToward(BigFloat otherValue,
                  PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>otherValue</code> - A BigFloat object.

* <code>ctx</code> - A precision context object to control the precision and
 exponent range of the result. The rounding mode from this context
 is ignored. No flags will be set from this operation even if HasFlags
 of the context is true.


**Returns:**

* Returns the next value that is closer to the other object'
 s value than this object's value. Returns null if the result is infinity.


**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>ctx</code> is
 null, the precision is 0, or <code>ctx</code> has an unlimited exponent
 range.

### Divide
    public BigFloat Divide(BigFloat divisor,
              PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A BigFloat object.

* <code>second</code> - A BigFloat object. (2).


**Returns:**

* The larger value of the two objects.

### Min
    public static BigFloat Min(BigFloat first,
           BigFloat second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A BigFloat object.

* <code>second</code> - A BigFloat object. (2).


**Returns:**

* The smaller value of the two objects.

### MaxMagnitude
    public static BigFloat MaxMagnitude(BigFloat first,
                    BigFloat second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A BigFloat object. (2).

* <code>second</code> - A BigFloat object. (3).


**Returns:**

* A BigFloat object.

### MinMagnitude
    public static BigFloat MinMagnitude(BigFloat first,
                    BigFloat second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A BigFloat object. (2).

* <code>second</code> - A BigFloat object. (3).


**Returns:**

* A BigFloat object.

### compareTo
    public int compareTo(BigFloat other)
<span class="strong">Deprecated.</span>&nbsp;

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;BigFloat&gt;</code>


**Parameters:**

* <code>other</code> - A BigFloat object.


**Returns:**

* Less than 0 if this object's value is less than the other value,
 or greater than 0 if this object's value is greater than the other value
 or if <code>other</code> is null, or 0 if both values are equal.

### CompareToWithContext
    public BigFloat CompareToWithContext(BigFloat other,
                            PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A BigFloat object. (2).

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A BigFloat object.

### CompareToSignal
    public BigFloat CompareToSignal(BigFloat other,
                       PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A BigFloat object. (2).

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A BigFloat object.

### Add
    public BigFloat Add(BigFloat decfrac,
           PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>desiredExponent</code> - The desired exponent of the result.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A big floating-point number with the same value as this object
 but with the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public BigFloat Quantize(int desiredExponentSmall,
                PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>desiredExponentSmall</code> - A 32-bit signed integer.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A big floating-point number with the same value as this object
 but with the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public BigFloat Quantize(BigFloat otherValue,
                PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>otherValue</code> - A big floating-point number containing the desired
 exponent of the result. The mantissa is ignored.

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A big floating-point number with the same value as this object
 but with the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent is outside of
 the valid range of the precision context, if it defines an exponent
 range.

### RoundToIntegralExact
    public BigFloat RoundToIntegralExact(PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags). Can be null, in which case the default rounding
 mode is HalfEven.


**Returns:**

* A big floating-point number with the same value as this object
 but rounded to an integer.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 to 0 when rounding and 0 is outside of the valid range of the precision
 context, if it defines an exponent range.

### RoundToIntegralNoRoundedFlag
    public BigFloat RoundToIntegralNoRoundedFlag(PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>ctx</code> - A precision context to control precision and rounding
 of the result. If HasFlags of the context is true, will also store the
 flags resulting from the operation (the flags are in addition to the
 pre-existing flags), except that this function will never add the
 FlagRounded and FlagInexact flags (the only difference between
 this and RoundToExponentExact). Can be null, in which case the default
 rounding mode is HalfEven.


**Returns:**

* A big floating-point number with the same value as this object
 but rounded to an integer.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 to 0 when rounding and 0 is outside of the valid range of the precision
 context, if it defines an exponent range.

### RoundToExponentExact
    public BigFloat RoundToExponentExact(BigInteger exponent,
                            PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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

* A big floating-point number rounded to the given exponent.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### RoundToExponent
    public BigFloat RoundToExponent(BigInteger exponent,
                       PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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

* A big floating-point number rounded to the closest value
 representable in the given precision, meaning if the result can't
 fit the precision, additional digits are discarded to make it fit.
 If a precision context is given, returns null if the result of the rounding
 overflowed the exponent range.


**Throws:**

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### Multiply
    public BigFloat Multiply(BigFloat op,
                PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>op</code> - Another big floating-point number.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The product of the two big floating-point numbers. If a precision
 context is given, returns null if the result of the rounding overflowed
 the exponent range.

### MultiplyAndAdd
    public BigFloat MultiplyAndAdd(BigFloat op,
                      BigFloat augend,
                      PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode,
 and exponent range. Can be null.


**Returns:**

* The closest value to this object's value, rounded to the specified
 precision. Returns the same value as this object if " context" is null
 or the precision and exponent range are unlimited. If a precision
 context is given, returns null if the result of the rounding overflowed
 the exponent range.

### RoundToBinaryPrecision
    public BigFloat RoundToBinaryPrecision(PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>ctx</code> - A context for controlling the precision, rounding mode,
 and exponent range. The precision is interpreted as the maximum bit
 length of the mantissa. Can be null.


**Returns:**

* The closest value to this object's value, rounded to the specified
 precision. Returns the same value as this object if " context" is null
 or the precision and exponent range are unlimited. Returns null if
 the result of the rounding overflowed the exponent range.

