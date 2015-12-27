# com.upokecenter.numbers.ExtendedOrSimpleRadixMath

    public class ExtendedOrSimpleRadixMath<T> extends Object

## Methods

* `ExtendedOrSimpleRadixMath(com.upokecenter.numbers.IRadixMathHelper<T> helper)`<br>
* `T Abs(T value,
   EContext ctx)`<br>
* `T Add(T thisValue,
   T other,
   EContext ctx)`<br>
* `T AddEx(T thisValue,
     T other,
     EContext ctx,
     boolean roundToOperandPrecision)`<br>
* `int compareTo(T thisValue,
         T otherValue)`<br>
* `T CompareToWithContext(T thisValue,
                    T otherValue,
                    boolean treatQuietNansAsSignaling,
                    EContext ctx)`<br>
* `T Divide(T thisValue,
      T divisor,
      EContext ctx)`<br>
* `T DivideToExponent(T thisValue,
                T divisor,
                EInteger desiredExponent,
                EContext ctx)`<br>
* `T DivideToIntegerNaturalScale(T thisValue,
                           T divisor,
                           EContext ctx)`<br>
* `T DivideToIntegerZeroScale(T thisValue,
                        T divisor,
                        EContext ctx)`<br>
* `T Exp(T thisValue,
   EContext ctx)`<br>
* `com.upokecenter.numbers.IRadixMathHelper<T> GetHelper()`<br>
* `T Ln(T thisValue,
  EContext ctx)`<br>
* `T Log10(T thisValue,
     EContext ctx)`<br>
* `T Max(T a,
   T b,
   EContext ctx)`<br>
* `T MaxMagnitude(T a,
            T b,
            EContext ctx)`<br>
* `T Min(T a,
   T b,
   EContext ctx)`<br>
* `T MinMagnitude(T a,
            T b,
            EContext ctx)`<br>
* `T Multiply(T thisValue,
        T other,
        EContext ctx)`<br>
* `T MultiplyAndAdd(T thisValue,
              T multiplicand,
              T augend,
              EContext ctx)`<br>
* `T Negate(T value,
      EContext ctx)`<br>
* `T NextMinus(T thisValue,
         EContext ctx)`<br>
* `T NextPlus(T thisValue,
        EContext ctx)`<br>
* `T NextToward(T thisValue,
          T otherValue,
          EContext ctx)`<br>
* `T Pi(EContext ctx)`<br>
* `T Plus(T thisValue,
    EContext ctx)`<br>
* `T Power(T thisValue,
     T pow,
     EContext ctx)`<br>
* `T Quantize(T thisValue,
        T otherValue,
        EContext ctx)`<br>
* `T Reduce(T thisValue,
      EContext ctx)`<br>
* `T Remainder(T thisValue,
         T divisor,
         EContext ctx)`<br>
* `T RemainderNear(T thisValue,
             T divisor,
             EContext ctx)`<br>
* `T RoundAfterConversion(T thisValue,
                    EContext ctx)`<br>
* `T RoundToExponentExact(T thisValue,
                    EInteger expOther,
                    EContext ctx)`<br>
* `T RoundToExponentNoRoundedFlag(T thisValue,
                            EInteger exponent,
                            EContext ctx)`<br>
* `T RoundToExponentSimple(T thisValue,
                     EInteger expOther,
                     EContext ctx)`<br>
* `T RoundToPrecision(T thisValue,
                EContext ctx)`<br>
* `T SquareRoot(T thisValue,
          EContext ctx)`<br>

## Constructors

* `ExtendedOrSimpleRadixMath(com.upokecenter.numbers.IRadixMathHelper<T> helper)`<br>

## Method Details

### ExtendedOrSimpleRadixMath
    public ExtendedOrSimpleRadixMath(com.upokecenter.numbers.IRadixMathHelper<T> helper)
### ExtendedOrSimpleRadixMath
    public ExtendedOrSimpleRadixMath(com.upokecenter.numbers.IRadixMathHelper<T> helper)
### GetHelper
    public com.upokecenter.numbers.IRadixMathHelper<T> GetHelper()
### DivideToIntegerNaturalScale
    public T DivideToIntegerNaturalScale(T thisValue, T divisor, EContext ctx)
### DivideToIntegerZeroScale
    public T DivideToIntegerZeroScale(T thisValue, T divisor, EContext ctx)
### Abs
    public T Abs(T value, EContext ctx)
### Negate
    public T Negate(T value, EContext ctx)
### Remainder
    public T Remainder(T thisValue, T divisor, EContext ctx)
### RemainderNear
    public T RemainderNear(T thisValue, T divisor, EContext ctx)
### Pi
    public T Pi(EContext ctx)
### Power
    public T Power(T thisValue, T pow, EContext ctx)
### Log10
    public T Log10(T thisValue, EContext ctx)
### Ln
    public T Ln(T thisValue, EContext ctx)
### Exp
    public T Exp(T thisValue, EContext ctx)
### SquareRoot
    public T SquareRoot(T thisValue, EContext ctx)
### NextMinus
    public T NextMinus(T thisValue, EContext ctx)
### NextToward
    public T NextToward(T thisValue, T otherValue, EContext ctx)
### NextPlus
    public T NextPlus(T thisValue, EContext ctx)
### DivideToExponent
    public T DivideToExponent(T thisValue, T divisor, EInteger desiredExponent, EContext ctx)
### Divide
    public T Divide(T thisValue, T divisor, EContext ctx)
### MinMagnitude
    public T MinMagnitude(T a, T b, EContext ctx)
### MaxMagnitude
    public T MaxMagnitude(T a, T b, EContext ctx)
### Max
    public T Max(T a, T b, EContext ctx)
### Min
    public T Min(T a, T b, EContext ctx)
### Multiply
    public T Multiply(T thisValue, T other, EContext ctx)
### MultiplyAndAdd
    public T MultiplyAndAdd(T thisValue, T multiplicand, T augend, EContext ctx)
### Plus
    public T Plus(T thisValue, EContext ctx)
### RoundToPrecision
    public T RoundToPrecision(T thisValue, EContext ctx)
### RoundAfterConversion
    public T RoundAfterConversion(T thisValue, EContext ctx)
### Quantize
    public T Quantize(T thisValue, T otherValue, EContext ctx)
### RoundToExponentExact
    public T RoundToExponentExact(T thisValue, EInteger expOther, EContext ctx)
### RoundToExponentSimple
    public T RoundToExponentSimple(T thisValue, EInteger expOther, EContext ctx)
### RoundToExponentNoRoundedFlag
    public T RoundToExponentNoRoundedFlag(T thisValue, EInteger exponent, EContext ctx)
### Reduce
    public T Reduce(T thisValue, EContext ctx)
### Add
    public T Add(T thisValue, T other, EContext ctx)
### AddEx
    public T AddEx(T thisValue, T other, EContext ctx, boolean roundToOperandPrecision)
### CompareToWithContext
    public T CompareToWithContext(T thisValue, T otherValue, boolean treatQuietNansAsSignaling, EContext ctx)
### compareTo
    public int compareTo(T thisValue, T otherValue)
