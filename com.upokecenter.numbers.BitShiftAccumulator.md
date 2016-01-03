# com.upokecenter.numbers.BitShiftAccumulator

    public final class BitShiftAccumulator extends Object

## Methods

* `BitShiftAccumulator(EInteger bigint,
                   int lastDiscarded,
                   int olderDiscarded)`<br>
* `static BitShiftAccumulator FromInt32(int smallNumber)`<br>
* `FastInteger GetDigitLength()`<br>
* `FastInteger getDiscardedDigitCount()`<br>
 Gets the number of digits discarded.
* `int getLastDiscardedDigit()`<br>
 Gets a value indicating whether the last discarded bit was set.
* `int getOlderDiscardedDigits()`<br>
 Gets a value indicating whether any of the discarded bits to the right of
 the last one was set.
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
Gets a value indicating whether the last discarded bit was set.

**Returns:**

* True if the last discarded bit was set; otherwise, false.

### getOlderDiscardedDigits
    public final int getOlderDiscardedDigits()
Gets a value indicating whether any of the discarded bits to the right of
 the last one was set.

**Returns:**

* True if any of the discarded bits to the right of the last one was
 set; otherwise, false.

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
Gets the number of digits discarded.

**Returns:**

* The number of digits discarded.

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
