# com.upokecenter.numbers.BitShiftAccumulator

    public final class BitShiftAccumulator extends Object

## Methods

* `BitShiftAccumulator(EInteger bigint,
                   int lastDiscarded,
                   int olderDiscarded)`<br>
* `static BitShiftAccumulator FromInt32(int smallNumber)`<br>
* `FastInteger GetDigitLength()`<br>
* `FastInteger getDiscardedDigitCount()`<br>
* `int getLastDiscardedDigit()`<br>
* `int getOlderDiscardedDigits()`<br>
* `EInteger getShiftedInt()`<br>
* `FastInteger getShiftedIntFast()`<br>
* `void ShiftRight(FastInteger fastint)`<br>
* `void ShiftRightInt(int bits)`<br>
* `void ShiftToDigits(FastInteger bits)`<br>
* `void ShiftToDigitsInt(int bits)`<br>
* `void TruncateRight(FastInteger fastint)`<br>

## Constructors

* `BitShiftAccumulator(EInteger bigint,
                   int lastDiscarded,
                   int olderDiscarded)`<br>

## Method Details

### BitShiftAccumulator
    public BitShiftAccumulator(EInteger bigint, int lastDiscarded, int olderDiscarded)
### BitShiftAccumulator
    public BitShiftAccumulator(EInteger bigint, int lastDiscarded, int olderDiscarded)
### getLastDiscardedDigit
    public final int getLastDiscardedDigit()
### getOlderDiscardedDigits
    public final int getOlderDiscardedDigits()
### GetDigitLength
    public FastInteger GetDigitLength()
### ShiftToDigits
    public void ShiftToDigits(FastInteger bits)
### getShiftedInt
    public final EInteger getShiftedInt()
### getShiftedIntFast
    public final FastInteger getShiftedIntFast()
### getDiscardedDigitCount
    public final FastInteger getDiscardedDigitCount()
### FromInt32
    public static BitShiftAccumulator FromInt32(int smallNumber)
### TruncateRight
    public void TruncateRight(FastInteger fastint)
### ShiftRight
    public void ShiftRight(FastInteger fastint)
### ShiftRightInt
    public void ShiftRightInt(int bits)
### ShiftToDigitsInt
    public void ShiftToDigitsInt(int bits)
