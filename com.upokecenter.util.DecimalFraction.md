# com.upokecenter.util.DecimalFraction

    @Deprecated public final class DecimalFraction extends Object implements Comparable<DecimalFraction>

<strong>Deprecated.</strong>&nbsp;
<div class="block"><i>Use ExtendedDecimal instead, which supports more kinds of values than DecimalFraction.</i></div>

## Fields

* `static DecimalFraction One`<br>
  Deprecated.  Represents the number 1.
* `static DecimalFraction Ten`<br>
  Deprecated.  Represents the number 10.
* `static DecimalFraction Zero`<br>
  Deprecated.  Represents the number 0.

## Constructors

* `DecimalFraction(BigInteger mantissa,
               BigInteger exponent)`<br>
  Deprecated.  Initializes a new instance of the DecimalFraction class.

## Methods

* `DecimalFraction Abs()`<br>
  Deprecated.  Gets the absolute value of this object.
* `DecimalFraction Abs(PrecisionContext context)`<br>
  Deprecated.  Finds the absolute value of this object (if it's negative, it
 becomes positive).
* `DecimalFraction Add(DecimalFraction decfrac)`<br>
  Deprecated.  Adds this object and another decimal fraction and returns the result.
* `DecimalFraction Add(DecimalFraction decfrac,
   PrecisionContext ctx)`<br>
  Deprecated.  Finds the sum of this object and another object.
* `int compareTo(DecimalFraction other)`<br>
  Deprecated.  Compares the mathematical values of this object and another object.
* `DecimalFraction CompareToSignal(DecimalFraction other,
               PrecisionContext ctx)`<br>
  Deprecated.  Compares a DecimalFraction object with this instance.
* `DecimalFraction CompareToWithContext(DecimalFraction other,
                    PrecisionContext ctx)`<br>
  Deprecated.  Compares a DecimalFraction object with this instance.
* `DecimalFraction Divide(DecimalFraction divisor)`<br>
  Deprecated.  Divides this object by another decimal fraction and returns the result.
* `DecimalFraction Divide(DecimalFraction divisor,
      PrecisionContext ctx)`<br>
  Deprecated.  Divides this DecimalFraction object by another DecimalFraction
 object.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                BigInteger exponent,
                PrecisionContext ctx)`<br>
  Deprecated.  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                BigInteger desiredExponent,
                Rounding rounding)`<br>
  Deprecated.  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                long desiredExponentSmall,
                PrecisionContext ctx)`<br>
  Deprecated.  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToExponent(DecimalFraction divisor,
                long desiredExponentSmall,
                Rounding rounding)`<br>
  Deprecated.  Divides two DecimalFraction objects, and gives a particular exponent
 to the result.
* `DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor)`<br>
  Deprecated.  Divides two DecimalFraction objects, and returns the integer part
 of the result, rounded down, with the preferred exponent set to this
 value's exponent minus the divisor's exponent.
* `DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor,
                           PrecisionContext ctx)`<br>
  Deprecated.  Divides this object by another object, and returns the integer part
 of the result, with the preferred exponent set to this value's
 exponent minus the divisor's exponent.
* `DecimalFraction DivideToIntegerZeroScale(DecimalFraction divisor,
                        PrecisionContext ctx)`<br>
  Deprecated.  Divides this object by another object, and returns the integer part
 of the result, with the exponent set to 0.
* `DecimalFraction DivideToSameExponent(DecimalFraction divisor,
                    Rounding rounding)`<br>
  Deprecated.  Divides this object by another decimal fraction and returns a result
 with the same exponent as this object (the dividend).
* `boolean equals(DecimalFraction other)`<br>
  Deprecated.  Not documented yet.
* `boolean equals(Object obj)`<br>
  Deprecated.  Determines whether this object's mantissa and exponent are
 equal to those of another object and that other object is a decimal
 fraction.
* `boolean EqualsInternal(DecimalFraction other)`<br>
  Deprecated.  Determines whether this object's mantissa and exponent are
 equal to those of another object.
* `static DecimalFraction FromBigFloat(BigFloat bigfloat)`<br>
  Deprecated.  Creates a decimal fraction from an arbitrary-precision binary floating-point
 number.
* `static DecimalFraction FromBigInteger(BigInteger bigint)`<br>
  Deprecated. 
* `static DecimalFraction FromDouble(double dbl)`<br>
  Deprecated.  Creates a decimal fraction from a 64-bit floating-point number.
* `static DecimalFraction FromInt64(long valueSmall)`<br>
  Deprecated. 
* `static DecimalFraction FromSingle(float flt)`<br>
  Deprecated.  Creates a decimal fraction from a 32-bit floating-point number.
* `static DecimalFraction FromString(String str)`<br>
  Deprecated.  Creates a decimal fraction from a string that represents a number.
* `BigInteger getExponent()`<br>
  Deprecated.  Gets this object's exponent.
* `BigInteger getMantissa()`<br>
  Deprecated.  Gets this object's un-scaled value.
* `int hashCode()`<br>
  Deprecated.  Calculates this object's hash code.
* `boolean isZero()`<br>
  Deprecated.  Gets a value indicating whether this object's value equals
 0.
* `static DecimalFraction Max(DecimalFraction first,
   DecimalFraction second)`<br>
  Deprecated.  Gets the greater value between two decimal fractions.
* `static DecimalFraction MaxMagnitude(DecimalFraction first,
            DecimalFraction second)`<br>
  Deprecated.  Gets the greater value between two values, ignoring their signs.
* `static DecimalFraction Min(DecimalFraction first,
   DecimalFraction second)`<br>
  Deprecated.  Gets the lesser value between two decimal fractions.
* `static DecimalFraction MinMagnitude(DecimalFraction first,
            DecimalFraction second)`<br>
  Deprecated.  Gets the lesser value between two values, ignoring their signs.
* `DecimalFraction Multiply(DecimalFraction decfrac)`<br>
  Deprecated.  Multiplies two decimal fractions.
* `DecimalFraction Multiply(DecimalFraction op,
        PrecisionContext ctx)`<br>
  Deprecated.  Multiplies two decimal fractions.
* `DecimalFraction MultiplyAndAdd(DecimalFraction multiplicand,
              DecimalFraction augend)`<br>
  Deprecated.  Multiplies by one decimal fraction, and then adds another decimal
 fraction.
* `DecimalFraction MultiplyAndAdd(DecimalFraction op,
              DecimalFraction augend,
              PrecisionContext ctx)`<br>
  Deprecated.  Multiplies by one value, and then adds another value.
* `DecimalFraction Negate()`<br>
  Deprecated.  Gets an object with the same value as this one, but with the sign reversed.
* `DecimalFraction Negate(PrecisionContext context)`<br>
  Deprecated.  Returns a decimal fraction with the same value as this object but with
 the sign reversed.
* `DecimalFraction NextMinus(PrecisionContext ctx)`<br>
  Deprecated.  Finds the largest value that's smaller than the given value.
* `DecimalFraction NextPlus(PrecisionContext ctx)`<br>
  Deprecated.  Finds the smallest value that's greater than the given value.
* `DecimalFraction NextToward(DecimalFraction otherValue,
          PrecisionContext ctx)`<br>
  Deprecated.  Finds the next value that is closer to the other object's value
 than this object's value.
* `DecimalFraction Quantize(BigInteger desiredExponent,
        PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value but a new exponent.
* `DecimalFraction Quantize(DecimalFraction otherValue,
        PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value as this object but with
 the same exponent as another decimal fraction.
* `DecimalFraction Quantize(int desiredExponentSmall,
        PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value but a new exponent.
* `DecimalFraction Reduce(PrecisionContext ctx)`<br>
  Deprecated.  Removes trailing zeros from this object's mantissa.
* `DecimalFraction Remainder(DecimalFraction divisor,
         PrecisionContext ctx)`<br>
  Deprecated.  Finds the remainder that results when dividing two DecimalFraction
 objects.
* `DecimalFraction RemainderNaturalScale(DecimalFraction divisor)`<br>
  Deprecated.  Not documented yet.
* `DecimalFraction RemainderNaturalScale(DecimalFraction divisor,
                     PrecisionContext ctx)`<br>
  Deprecated.  Not documented yet.
* `DecimalFraction RemainderNear(DecimalFraction divisor,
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
* `DecimalFraction RoundToBinaryPrecision(PrecisionContext ctx)`<br>
  Deprecated.  Rounds this object's value to a given maximum bit length, using
 the given rounding mode and range of exponent.
* `DecimalFraction RoundToExponent(BigInteger exponent,
               PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value as this object but rounded
 to a given exponent, without throwing an exception if the result overflows
 or doesn't fit the precision range.
* `DecimalFraction RoundToExponentExact(BigInteger exponent,
                    PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value as this object but rounded
 to a given exponent.
* `DecimalFraction RoundToIntegralExact(PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value as this object but rounded
 to an integer.
* `DecimalFraction RoundToIntegralNoRoundedFlag(PrecisionContext ctx)`<br>
  Deprecated.  Returns a decimal fraction with the same value as this object but rounded
 to an integer, without adding the FlagInexact or FlagRounded flags.
* `DecimalFraction RoundToPrecision(PrecisionContext ctx)`<br>
  Deprecated.  Rounds this object's value to a given precision, using the given
 rounding mode and range of exponent.
* `int signum()`<br>
  Deprecated.  Gets this value's sign: -1 if negative; 1 if positive; 0 if zero.
* `DecimalFraction Subtract(DecimalFraction decfrac)`<br>
  Deprecated.  Subtracts a DecimalFraction object from this instance and returns
 the result.
* `DecimalFraction Subtract(DecimalFraction decfrac,
        PrecisionContext ctx)`<br>
  Deprecated.  Subtracts a DecimalFraction object from this instance.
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
    public static final DecimalFraction One
<span class="strong">Deprecated.</span>&nbsp;
### Zero
    public static final DecimalFraction Zero
<span class="strong">Deprecated.</span>&nbsp;
### Ten
    public static final DecimalFraction Ten
<span class="strong">Deprecated.</span>&nbsp;
## Method Details

### getExponent
    public BigInteger getExponent()
<span class="strong">Deprecated.</span>&nbsp;
### getMantissa
    public BigInteger getMantissa()
<span class="strong">Deprecated.</span>&nbsp;
### EqualsInternal
    public boolean EqualsInternal(DecimalFraction other)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A DecimalFraction object.


**Returns:**

* A Boolean object.

### equals
    public boolean equals(DecimalFraction other)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A DecimalFraction object.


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

### FromString
    public static DecimalFraction FromString(String str)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>str</code> - A string that represents a number.


**Returns:**

* A DecimalFraction object.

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

### FromSingle
    public static DecimalFraction FromSingle(float flt)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>flt</code> - A 32-bit floating-point number.


**Returns:**

* A decimal fraction with the same value as <code>flt</code>.


**Throws:**

* <code>ArithmeticException</code> - The parameter <code>flt</code> is infinity
 or not-a-number.

### FromBigInteger
    public static DecimalFraction FromBigInteger(BigInteger bigint)
<span class="strong">Deprecated.</span>&nbsp;
### FromInt64
    public static DecimalFraction FromInt64(long valueSmall)
<span class="strong">Deprecated.</span>&nbsp;
### FromDouble
    public static DecimalFraction FromDouble(double dbl)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>dbl</code> - A 64-bit floating-point number.


**Returns:**

* A decimal fraction with the same value as <code>dbl</code>.


**Throws:**

* <code>ArithmeticException</code> - The parameter <code>dbl</code> is infinity
 or not-a-number.

### FromBigFloat
    public static DecimalFraction FromBigFloat(BigFloat bigfloat)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>bigfloat</code> - A big floating-point number.


**Returns:**

* A DecimalFraction object.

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
    public DecimalFraction Abs()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A DecimalFraction object.

### Negate
    public DecimalFraction Negate()
<span class="strong">Deprecated.</span>&nbsp;

**Returns:**

* A DecimalFraction object.

### Divide
    public DecimalFraction Divide(DecimalFraction divisor)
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
    public DecimalFraction DivideToSameExponent(DecimalFraction divisor,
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
    public DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>divisor</code> - The divisor.


**Returns:**

* The integer part of the quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - Attempted to divide by zero.

### Reduce
    public DecimalFraction Reduce(PrecisionContext ctx)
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
    public DecimalFraction RemainderNaturalScale(DecimalFraction divisor)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>divisor</code> - A DecimalFraction object. (2).


**Returns:**

* A DecimalFraction object.

### RemainderNaturalScale
    public DecimalFraction RemainderNaturalScale(DecimalFraction divisor,
                                    PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>divisor</code> - A DecimalFraction object. (2).

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A DecimalFraction object.

### DivideToExponent
    public DecimalFraction DivideToExponent(DecimalFraction divisor,
                               long desiredExponentSmall,
                               PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* The absolute value of this object.

### Negate
    public DecimalFraction Negate(PrecisionContext context)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>context</code> - A precision context to control precision, rounding,
 and exponent range of the result. If HasFlags of the context is true,
 will also store the flags resulting from the operation (the flags
 are in addition to the pre-existing flags). Can be null.


**Returns:**

* A DecimalFraction object.

### Add
    public DecimalFraction Add(DecimalFraction decfrac)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.


**Returns:**

* The sum of the two objects.

### Subtract
    public DecimalFraction Subtract(DecimalFraction decfrac)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.


**Returns:**

* The difference of the two objects.

### Subtract
    public DecimalFraction Subtract(DecimalFraction decfrac,
                       PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - A DecimalFraction object.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The difference of the two objects. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.

### Multiply
    public DecimalFraction Multiply(DecimalFraction decfrac)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>decfrac</code> - Another decimal fraction.


**Returns:**

* The product of the two decimal fractions. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.

### MultiplyAndAdd
    public DecimalFraction MultiplyAndAdd(DecimalFraction multiplicand,
                             DecimalFraction augend)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>multiplicand</code> - The value to multiply.

* <code>augend</code> - The value to add.


**Returns:**

* The result this * multiplicand + augend.

### DivideToIntegerNaturalScale
    public DecimalFraction DivideToIntegerNaturalScale(DecimalFraction divisor,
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
    public DecimalFraction DivideToIntegerZeroScale(DecimalFraction divisor,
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
    public DecimalFraction Remainder(DecimalFraction divisor,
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
    public DecimalFraction RemainderNear(DecimalFraction divisor,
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
    public DecimalFraction NextMinus(PrecisionContext ctx)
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
    public DecimalFraction NextPlus(PrecisionContext ctx)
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
    public DecimalFraction NextToward(DecimalFraction otherValue,
                         PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>otherValue</code> - A DecimalFraction object.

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
    public DecimalFraction Divide(DecimalFraction divisor,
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
    public static DecimalFraction Max(DecimalFraction first,
                  DecimalFraction second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A DecimalFraction object.

* <code>second</code> - A DecimalFraction object. (2).


**Returns:**

* The larger value of the two objects.

### Min
    public static DecimalFraction Min(DecimalFraction first,
                  DecimalFraction second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A DecimalFraction object.

* <code>second</code> - A DecimalFraction object. (2).


**Returns:**

* The smaller value of the two objects.

### MaxMagnitude
    public static DecimalFraction MaxMagnitude(DecimalFraction first,
                           DecimalFraction second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - The first object to compare.

* <code>second</code> - The second object to compare.


**Returns:**

* A DecimalFraction object.

### MinMagnitude
    public static DecimalFraction MinMagnitude(DecimalFraction first,
                           DecimalFraction second)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>first</code> - A DecimalFraction object. (2).

* <code>second</code> - A DecimalFraction object. (3).


**Returns:**

* A DecimalFraction object.

### compareTo
    public int compareTo(DecimalFraction other)
<span class="strong">Deprecated.</span>&nbsp;

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;DecimalFraction&gt;</code>


**Parameters:**

* <code>other</code> - A DecimalFraction object.


**Returns:**

* Less than 0 if this object's value is less than the other value,
 or greater than 0 if this object's value is greater than the other value
 or if <code>other</code> is null, or 0 if both values are equal.

### CompareToWithContext
    public DecimalFraction CompareToWithContext(DecimalFraction other,
                                   PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A DecimalFraction object. (2).

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A DecimalFraction object.

### CompareToSignal
    public DecimalFraction CompareToSignal(DecimalFraction other,
                              PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>other</code> - A DecimalFraction object. (2).

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A DecimalFraction object.

### Add
    public DecimalFraction Add(DecimalFraction decfrac,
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
    public DecimalFraction Quantize(BigInteger desiredExponent,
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

* A decimal fraction with the same value as this object but with
 the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public DecimalFraction Quantize(int desiredExponentSmall,
                       PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>desiredExponentSmall</code> - A 32-bit signed integer.

* <code>ctx</code> - A PrecisionContext object.


**Returns:**

* A decimal fraction with the same value as this object but with
 the exponent changed.


**Throws:**

* <code>ArithmeticException</code> - An overflow error occurred, or the
 result can't fit the given precision without rounding.

* <code>IllegalArgumentException</code> - The exponent is outside of the
 valid range of the precision context, if it defines an exponent range.

### Quantize
    public DecimalFraction Quantize(DecimalFraction otherValue,
                       PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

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
<span class="strong">Deprecated.</span>&nbsp;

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

* A decimal fraction rounded to the closest value representable
 in the given precision, meaning if the result can't fit the precision,
 additional digits are discarded to make it fit. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.


**Throws:**

* <code>IllegalArgumentException</code> - The new exponent must be changed
 when rounding and the new exponent is outside of the valid range of
 the precision context, if it defines an exponent range.

### Multiply
    public DecimalFraction Multiply(DecimalFraction op,
                       PrecisionContext ctx)
<span class="strong">Deprecated.</span>&nbsp;

**Parameters:**

* <code>op</code> - Another decimal fraction.

* <code>ctx</code> - A precision context to control precision, rounding, and
 exponent range of the result. If HasFlags of the context is true, will
 also store the flags resulting from the operation (the flags are in
 addition to the pre-existing flags). Can be null.


**Returns:**

* The product of the two decimal fractions. If a precision context
 is given, returns null if the result of the rounding overflowed the
 exponent range.

### MultiplyAndAdd
    public DecimalFraction MultiplyAndAdd(DecimalFraction op,
                             DecimalFraction augend,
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
    public DecimalFraction RoundToPrecision(PrecisionContext ctx)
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
    public DecimalFraction RoundToBinaryPrecision(PrecisionContext ctx)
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

