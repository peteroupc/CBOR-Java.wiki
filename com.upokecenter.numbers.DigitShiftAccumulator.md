# com.upokecenter.numbers.DigitShiftAccumulator

    public final class DigitShiftAccumulator extends Object

## Methods

* `DigitShiftAccumulator(EInteger bigint,
                     int lastDiscarded,
                     int olderDiscarded)`<br>
* `FastInteger GetDigitLength()`<br>
* `FastInteger getDiscardedDigitCount()`<br>
* `int getLastDiscardedDigit()`<br>
 Gets a value indicating whether the last discarded digit was set.
* `int getOlderDiscardedDigits()`<br>
 Gets a value indicating whether any of the discarded digits to the right of
 the last one was set.
* `EInteger getShiftedInt()`<br>
 Gets the current integer after shifting.
* `FastInteger getShiftedIntFast()`<br>
* `void ShiftRight(FastInteger fastint)`<br>
* `void ShiftRightInt(int digits)`<br>
* `void ShiftToDigits(FastInteger bits)`<br>
* `void ShiftToDigitsInt(int digits)`<br>
* `void TruncateRight(FastInteger fastint)`<br>

## Constructors

* `DigitShiftAccumulator(EInteger bigint,
                     int lastDiscarded,
                     int olderDiscarded)`<br>

## Method Details

### DigitShiftAccumulator
    public DigitShiftAccumulator(EInteger bigint, int lastDiscarded, int olderDiscarded)
### DigitShiftAccumulator
    public DigitShiftAccumulator(EInteger bigint, int lastDiscarded, int olderDiscarded)
### getLastDiscardedDigit
    public final int getLastDiscardedDigit()
Gets a value indicating whether the last discarded digit was set.

**Returns:**

* True if the last discarded digit was set; otherwise, false.

### getOlderDiscardedDigits
    public final int getOlderDiscardedDigits()
Gets a value indicating whether any of the discarded digits to the right of
 the last one was set.

**Returns:**

* True if any of the discarded digits to the right of the last one was
 set; otherwise, false.

### GetDigitLength
    public FastInteger GetDigitLength()
### getDiscardedDigitCount
    public final FastInteger getDiscardedDigitCount()
### getShiftedInt
    public final EInteger getShiftedInt()
Gets the current integer after shifting.

**Returns:**

* The current integer after shifting.

### getShiftedIntFast
    public final FastInteger getShiftedIntFast()
### ShiftRight
    public void ShiftRight(FastInteger fastint)
### TruncateRight
    public void TruncateRight(FastInteger fastint)
### ShiftRightInt
    public void ShiftRightInt(int digits)
### ShiftToDigits
    public void ShiftToDigits(FastInteger bits)
### ShiftToDigitsInt
    public void ShiftToDigitsInt(int digits)
