# com.upokecenter.numbers.DecimalUtility

    public final class DecimalUtility extends Object

## Methods

* `static int BitPrecisionInt(int numberValue)`<br>
* `static EInteger FindPowerOfFive(int precision)`<br>
* `static EInteger FindPowerOfFiveFromBig(EInteger diff)`<br>
* `static EInteger FindPowerOfTen(int precision)`<br>
* `static EInteger FindPowerOfTenFromBig(EInteger bigintExponent)`<br>
* `static boolean HasBitSet(int[] arr,
         int bit)`<br>
* `static EInteger ReduceTrailingZeros(EInteger bigmant,
                   FastInteger exponentMutable,
                   int radix,
                   FastInteger digits,
                   FastInteger precision,
                   FastInteger idealExp)`<br>
* `static int ShiftAwayTrailingZerosTwoElements(int[] arr)`<br>
* `static EInteger ShiftLeft(EInteger val,
         EInteger bigShift)`<br>
* `static EInteger ShiftLeftInt(EInteger val,
            int shift)`<br>
* `static int ShiftLeftOne(int[] arr)`<br>

## Method Details

### ShiftLeftOne
    public static int ShiftLeftOne(int[] arr)
### BitPrecisionInt
    public static int BitPrecisionInt(int numberValue)
### ShiftAwayTrailingZerosTwoElements
    public static int ShiftAwayTrailingZerosTwoElements(int[] arr)
### ShiftLeft
    public static EInteger ShiftLeft(EInteger val, EInteger bigShift)
### ShiftLeftInt
    public static EInteger ShiftLeftInt(EInteger val, int shift)
### HasBitSet
    public static boolean HasBitSet(int[] arr, int bit)
### FindPowerOfFiveFromBig
    public static EInteger FindPowerOfFiveFromBig(EInteger diff)
### FindPowerOfTenFromBig
    public static EInteger FindPowerOfTenFromBig(EInteger bigintExponent)
### FindPowerOfFive
    public static EInteger FindPowerOfFive(int precision)
### FindPowerOfTen
    public static EInteger FindPowerOfTen(int precision)
### ReduceTrailingZeros
    public static EInteger ReduceTrailingZeros(EInteger bigmant, FastInteger exponentMutable, int radix, FastInteger digits, FastInteger precision, FastInteger idealExp)
