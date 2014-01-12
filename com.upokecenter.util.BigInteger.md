# com.upokecenter.util.BigInteger

    public final class BigInteger extends Object implements Comparable<BigInteger>

An arbitrary-precision integer.
## Fields

* `static BigInteger ONE`<br>
  BigInteger object for the number one.
* `static BigInteger TEN`<br>
  BigInteger object for the number ten.
* `static BigInteger ZERO`<br>
  BigInteger object for the number zero.

## Methods

* `BigInteger abs()`<br>
* `BigInteger add(BigInteger bigintAugend)`<br>
  Adds this object and another object.
* `int bitLength()`<br>
  Finds the minimum number of bits needed to represent this object's
 value, except for its sign.
* `boolean canFitInInt()`<br>
* `int compareTo(BigInteger other)`<br>
  Compares a BigInteger object with this instance.
* `BigInteger divide(BigInteger bigintDivisor)`<br>
  Divides this instance by the value of a BigInteger object.
* `BigInteger[] divideAndRemainder(BigInteger divisor)`<br>
* `boolean equals(Object obj)`<br>
  Determines whether this object and another object are equal.
* `static BigInteger fromByteArray(byte[] bytes,
             boolean littleEndian)`<br>
  Initializes a BigInteger object from an array of bytes.
* `static BigInteger fromString(String str)`<br>
* `static BigInteger fromSubstring(String str,
             int index,
             int endIndex)`<br>
* `BigInteger gcd(BigInteger bigintSecond)`<br>
  Returns the greatest common divisor of two integers.
* `int getDigitCount()`<br>
  Finds the number of decimal digits this number has.
* `int getLowestSetBit()`<br>
* `int getUnsignedBitLength()`<br>
  Finds the minimum number of bits needed to represent this object's
 absolute value.
* `int hashCode()`<br>
  Returns the hash code for this instance.
* `int intValue()`<br>
* `boolean isEven()`<br>
  Gets whether this value is even.
* `boolean isZero()`<br>
* `long longValue()`<br>
* `BigInteger mod(BigInteger divisor)`<br>
  Finds the modulus remainder that results when this instance is divided
 by the value of a BigInteger object.
* `BigInteger ModPow(BigInteger pow,
      BigInteger mod)`<br>
  Calculates the remainder when a BigInteger raised to a certain power
 is divided by another BigInteger.
* `BigInteger multiply(BigInteger bigintMult)`<br>
  Multiplies this instance by the value of a BigInteger object.
* `BigInteger negate()`<br>
* `BigInteger pow(int powerSmall)`<br>
* `BigInteger PowBigIntVar(BigInteger power)`<br>
* `BigInteger remainder(BigInteger divisor)`<br>
  Finds the remainder that results when this instance is divided by
 the value of a BigInteger object.
* `BigInteger shiftLeft(int numberBits)`<br>
  Shifts this object's value by a number of bits.
* `BigInteger shiftRight(int numberBits)`<br>
* `int signum()`<br>
* `BigInteger sqrt()`<br>
  Finds the square root of this instance's value, rounded down.
* `BigInteger[] sqrtWithRemainder()`<br>
* `BigInteger subtract(BigInteger subtrahend)`<br>
  Subtracts a BigInteger from this BigInteger.
* `boolean testBit(int index)`<br>
* `byte[] toByteArray(boolean littleEndian)`<br>
  Returns a byte array of this object's value.
* `String toString()`<br>
  Converts this object to a text string.
* `static BigInteger valueOf(long longerValue)`<br>

## Field Details

### ZERO
    public static final BigInteger ZERO
BigInteger object for the number zero.
### ONE
    public static final BigInteger ONE
BigInteger object for the number one.
### TEN
    public static final BigInteger TEN
BigInteger object for the number ten.
## Method Details

### fromByteArray
    public static BigInteger fromByteArray(byte[] bytes,
                       boolean littleEndian)
Initializes a BigInteger object from an array of bytes.

**Parameters:**

* <code>bytes</code> - A byte[] object.

* <code>littleEndian</code> - A Boolean object.


**Returns:**

* A BigInteger object.

### testBit
    public boolean testBit(int index)

**Parameters:**

* <code>index</code> - A 32-bit unsigned integer.


**Returns:**

* A Boolean object.

### toByteArray
    public byte[] toByteArray(boolean littleEndian)
Returns a byte array of this object's value.

**Parameters:**

* <code>littleEndian</code> - A Boolean object.


**Returns:**

* A byte array that represents the value of this object.

### shiftLeft
    public BigInteger shiftLeft(int numberBits)
Shifts this object's value by a number of bits. A value of 1 doubles
 this value, a value of 2 multiplies it by 4, a value of 3 by 8, a value of
 4 by 16, and so on.

**Parameters:**

* <code>numberBits</code> - The number of bits to shift. Can be negative, in
 which case this is the same as shiftRight with the absolute value of
 numberBits.


**Returns:**

* A BigInteger object.

### shiftRight
    public BigInteger shiftRight(int numberBits)

**Parameters:**

* <code>numberBits</code> - A 32-bit signed integer.


**Returns:**

* A BigInteger object.

### valueOf
    public static BigInteger valueOf(long longerValue)

**Parameters:**

* <code>longerValue</code> - A 64-bit signed integer.


**Returns:**

* A BigInteger object.

### intValue
    public int intValue()

**Returns:**

* A 32-bit signed integer.

### canFitInInt
    public boolean canFitInInt()

**Returns:**

* A Boolean object.

### longValue
    public long longValue()

**Returns:**

* A 64-bit signed integer.

### PowBigIntVar
    public BigInteger PowBigIntVar(BigInteger power)

**Parameters:**

* <code>power</code> - A BigInteger object.


**Returns:**

* A BigInteger object.

### pow
    public BigInteger pow(int powerSmall)

**Parameters:**

* <code>powerSmall</code> - A 32-bit signed integer.


**Returns:**

* A BigInteger object.

### negate
    public BigInteger negate()

**Returns:**

* A BigInteger object.

### abs
    public BigInteger abs()

**Returns:**

* A BigInteger object.

### getUnsignedBitLength
    public int getUnsignedBitLength()
Finds the minimum number of bits needed to represent this object's
 absolute value.

**Returns:**

* The number of bits in this object's value. Returns 0
 if this object's value is 0, and returns 1 if the value is negative
 1

### bitLength
    public int bitLength()
Finds the minimum number of bits needed to represent this object's
 value, except for its sign. If the value is negative, finds the number
 of bits in (its absolute value minus 1).

**Returns:**

* The number of bits in this object's value. Returns 0
 if this object's value is 0 or negative 1.

### getDigitCount
    public int getDigitCount()
Finds the number of decimal digits this number has.

**Returns:**

* The number of decimal digits. Returns 1 if this object's
 value is 0.

### toString
    public String toString()
Converts this object to a text string.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A string representation of this object.

### fromString
    public static BigInteger fromString(String str)

**Parameters:**

* <code>str</code> - A string object.


**Returns:**

* A BigInteger object.

### fromSubstring
    public static BigInteger fromSubstring(String str,
                       int index,
                       int endIndex)
### getLowestSetBit
    public int getLowestSetBit()

**Returns:**

* A 32-bit signed integer.

### gcd
    public BigInteger gcd(BigInteger bigintSecond)
Returns the greatest common divisor of two integers.

**Parameters:**

* <code>bigintSecond</code> - A BigInteger object.


**Returns:**

* A BigInteger object.

### ModPow
    public BigInteger ModPow(BigInteger pow,
                BigInteger mod)
Calculates the remainder when a BigInteger raised to a certain power
 is divided by another BigInteger.

**Parameters:**

* <code>pow</code> - A BigInteger object.

* <code>mod</code> - A BigInteger object.


**Returns:**

* A BigInteger object.

### equals
    public boolean equals(Object obj)
Determines whether this object and another object are equal.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>


**Parameters:**

* <code>obj</code> - An arbitrary object.


**Returns:**

* True if the objects are equal; false otherwise.

### hashCode
    public int hashCode()
Returns the hash code for this instance.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>


**Returns:**

* A 32-bit hash code.

### add
    public BigInteger add(BigInteger bigintAugend)
Adds this object and another object.

**Parameters:**

* <code>bigintAugend</code> - A BigInteger object.


**Returns:**

* The sum of the two objects.

### subtract
    public BigInteger subtract(BigInteger subtrahend)
Subtracts a BigInteger from this BigInteger.

**Parameters:**

* <code>subtrahend</code> - A BigInteger object.


**Returns:**

* The difference of the two objects.

### multiply
    public BigInteger multiply(BigInteger bigintMult)
Multiplies this instance by the value of a BigInteger object.

**Parameters:**

* <code>bigintMult</code> - A BigInteger object.


**Returns:**

* The product of the two objects.

### divide
    public BigInteger divide(BigInteger bigintDivisor)
Divides this instance by the value of a BigInteger object. The result
 is rounded down (the fractional part is discarded). Except if the
 result is 0, it will be negative if this object is positive and the other
 is negative, or vice versa, and will be positive if both are positive
 or both are negative.

**Parameters:**

* <code>bigintDivisor</code> - A BigInteger object.


**Returns:**

* The quotient of the two objects.


**Throws:**

* <code>ArithmeticException</code> - The divisor is zero.

### divideAndRemainder
    public BigInteger[] divideAndRemainder(BigInteger divisor)

**Parameters:**

* <code>divisor</code> - A BigInteger object.


**Returns:**

* A BigInteger[] object.

### mod
    public BigInteger mod(BigInteger divisor)
Finds the modulus remainder that results when this instance is divided
 by the value of a BigInteger object. The modulus remainder is the same
 as the normal remainder if the normal remainder is positive, and equals
 divisor minus normal remainder if the normal remainder is negative.

**Parameters:**

* <code>divisor</code> - A divisor greater than 0.


**Returns:**

* A BigInteger object.

### remainder
    public BigInteger remainder(BigInteger divisor)
Finds the remainder that results when this instance is divided by
 the value of a BigInteger object. The remainder is the value that remains
 when the absolute value of this object is divided by the absolute value
 of the other object; the remainder has the same sign (positive or negative)
 as this object.

**Parameters:**

* <code>divisor</code> - A BigInteger object.


**Returns:**

* The remainder of the two objects.

### compareTo
    public int compareTo(BigInteger other)
Compares a BigInteger object with this instance.

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;BigInteger&gt;</code>


**Parameters:**

* <code>other</code> - A BigInteger object.


**Returns:**

* Zero if the values are equal; a negative number if this instance
 is less, or a positive number if this instance is greater.

### signum
    public int signum()
### isZero
    public boolean isZero()
### sqrt
    public BigInteger sqrt()
Finds the square root of this instance's value, rounded down.

**Returns:**

* The square root of this object's value. Returns 0 if
 this value is 0 or less.

### sqrtWithRemainder
    public BigInteger[] sqrtWithRemainder()
### isEven
    public boolean isEven()
Gets whether this value is even.
