# com.upokecenter.numbers.EInteger

    public final class EInteger extends Object implements Comparable<EInteger>

An arbitrary-precision integer. <p>Instances of this class are immutable, so
 they are inherently safe for use by multiple threads. Multiple
 instances of this object with the same value are interchangeable, but
 they should be compared using the "Equals" method rather than the
 "==" operator.</p>

## Methods

* `EInteger Abs()`<br>
 Returns the absolute value of this object's value.
* `EInteger Add(EInteger bigintAugend)`<br>
 Adds this object and another object.
* `int AsInt32Checked()`<br>
 Converts this object's value to a 32-bit signed integer, throwing an
 exception if it can't fit.
* `int AsInt32Unchecked()`<br>
 Converts this object's value to a 32-bit signed integer.
* `long AsInt64Checked()`<br>
 Converts this object's value to a 64-bit signed integer, throwing an
 exception if it can't fit.
* `long AsInt64Unchecked()`<br>
 Converts this object's value to a 64-bit signed integer.
* `int bitLength()`<br>
 Finds the minimum number of bits needed to represent this object's
 value, except for its sign.
* `boolean CanFitInInt32()`<br>
 Returns whether this object's value can fit in a 32-bit signed integer.
* `int compareTo(EInteger other)`<br>
 Compares an arbitrary-precision integer with this instance.
* `EInteger Divide(EInteger bigintDivisor)`<br>
 Divides this instance by the value of an arbitrary-precision integer.
* `EInteger[] DivRem(EInteger divisor)`<br>
 Divides this object by another big integer and returns the quotient and
 remainder.
* `boolean equals(Object obj)`<br>
 Determines whether this object and another object are equal.
* `static EInteger FromBytes(byte[] bytes,
         boolean littleEndian)`<br>
 Initializes an arbitrary-precision integer from an array of bytes.
* `static EInteger FromInt32(int intValue)`<br>
 Not documented yet.
* `static EInteger FromInt64(long longerValue)`<br>
 Converts a 64-bit signed integer to a big integer.
* `static EInteger FromRadixString(String str,
               int radix)`<br>
 Converts a string to an arbitrary-precision integer.
* `static EInteger FromRadixSubstring(String str,
                  int radix,
                  int index,
                  int endIndex)`<br>
 Converts a portion of a string to an arbitrary-precision integer in a given
 radix.
* `static EInteger fromString(String str)`<br>
 Converts a string to an arbitrary-precision integer.
* `static EInteger FromSubstring(String str,
             int index,
             int endIndex)`<br>
 Converts a portion of a string to an arbitrary-precision integer.
* `EInteger gcd(EInteger bigintSecond)`<br>
 Returns the greatest common divisor of two integers.
* `int getDigitCount()`<br>
 Finds the number of decimal digits this number has.
* `int getLowBit()`<br>
 Gets the lowest set bit in this number's absolute value.
* `static EInteger getOne()`<br>
 Gets a value not documented yet.
* `static EInteger getTen()`<br>
 Gets a value not documented yet.
* `int getUnsignedBitLength()`<br>
 Finds the minimum number of bits needed to represent this object's
 absolute value.
* `static EInteger getZero()`<br>
 Gets a value not documented yet.
* `int hashCode()`<br>
 Returns the hash code for this instance.
* `boolean isEven()`<br>
 Gets a value indicating whether this value is even.
* `boolean isPowerOfTwo()`<br>
 Gets a value indicating whether this object's value is a power of two.
* `boolean isZero()`<br>
 Gets a value indicating whether this value is 0.
* `EInteger mod(EInteger divisor)`<br>
 Finds the modulus remainder that results when this instance is divided by
 the value of an arbitrary-precision integer.
* `EInteger ModPow(EInteger pow,
      EInteger mod)`<br>
 Calculates the remainder when an arbitrary-precision integer raised to a
 certain power is divided by another arbitrary-precision integer.
* `EInteger Multiply(EInteger bigintMult)`<br>
 Multiplies this instance by the value of an arbitrary-precision integer
 object.
* `EInteger Negate()`<br>
 Gets the value of this object with the sign reversed.
* `EInteger pow(int powerSmall)`<br>
 Raises an arbitrary-precision integer to a power.
* `EInteger PowBigIntVar(EInteger power)`<br>
 Raises an arbitrary-precision integer to a power, which is given as another
 big integer.
* `EInteger Remainder(EInteger divisor)`<br>
 Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision integer.
* `EInteger ShiftLeft(int numberBits)`<br>
 Returns an arbitrary-precision integer with the bits shifted to the left by
 a number of bits.
* `EInteger ShiftRight(int numberBits)`<br>
 Returns an arbitrary-precision integer with the bits shifted to the right.
* `int signum()`<br>
 Gets the sign of this object's value.
* `EInteger Sqrt()`<br>
 Finds the square root of this instance's value, rounded down.
* `EInteger[] SqrtRem()`<br>
 Calculates the square root and the remainder.
* `EInteger Subtract(EInteger subtrahend)`<br>
 Subtracts an arbitrary-precision integer from this arbitrary-precision
 integer.
* `boolean testBit(int index)`<br>
 Returns whether a bit is set in the two's-complement representation of this
 object's value.
* `byte[] ToBytes(boolean littleEndian)`<br>
 Returns a byte array of this object's value.
* `String ToRadixString(int radix)`<br>
 Generates a string representing the value of this object, in the given
 radix.
* `String toString()`<br>
 Converts this object to a text string in base 10.

## Method Details

### getOne
    public static EInteger getOne()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getTen
    public static EInteger getTen()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### getZero
    public static EInteger getZero()
Gets a value not documented yet.

**Returns:**

* A value not documented yet.

### isEven
    public final boolean isEven()
Gets a value indicating whether this value is even.

**Returns:**

* True if this value is even; otherwise, false.

### isZero
    public final boolean isZero()
Gets a value indicating whether this value is 0.

**Returns:**

* True if this value is 0; otherwise, false.

### signum
    public final int signum()
Gets the sign of this object's value.

**Returns:**

* 0 if this value is zero; -1 if this value is negative, or 1 if this
 value is positive.

### FromBytes
    public static EInteger FromBytes(byte[] bytes, boolean littleEndian)
Initializes an arbitrary-precision integer from an array of bytes.

**Parameters:**

* <code>bytes</code> - A byte array consisting of the two's-complement integer
 representation of the arbitrary-precision integer to create. The last
 byte contains the lowest 8-bits, the next-to-last contains the next
 lowest 8 bits, and so on. To encode negative numbers, take the
 absolute value of the number, subtract by 1, encode the number into
 bytes, XOR each byte, and if the most-significant bit of the first
 byte isn't set, add an additional byte at the start with the value
 255. For little-endian, the byte order is reversed from the byte
 order just discussed.

* <code>littleEndian</code> - If true, the byte order is little-endian, or
 least-significant-byte first. If false, the byte order is big-endian,
 or most-significant-byte first.

**Returns:**

* An arbitrary-precision integer. Returns 0 if the byte array's length
 is 0.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bytes</code> is null.

### FromInt32
    public static EInteger FromInt32(int intValue)
Not documented yet.

**Parameters:**

* <code>intValue</code> - The parameter <code>intValue</code> is not documented yet.

**Returns:**

* An EInteger object.

### FromInt64
    public static EInteger FromInt64(long longerValue)
Converts a 64-bit signed integer to a big integer.

**Parameters:**

* <code>longerValue</code> - The parameter <code>longerValue</code> is not documented yet.

**Returns:**

* An arbitrary-precision integer with the same value as the 64-bit
 number.

### FromRadixString
    public static EInteger FromRadixString(String str, int radix)
Converts a string to an arbitrary-precision integer.

**Parameters:**

* <code>str</code> - A text string. The string must contain only characters allowed by
 the given radix, except that it may start with a minus sign ("-",
 U + 002D) to indicate a negative number. The string is not allowed to
 contain white space characters, including spaces.

* <code>radix</code> - A base from 2 to 36. Depending on the radix, the string can use
 the basic digits 0 to 9 (U + 0030 to U + 0039) and then the basic letters
 A to Z (U + 0041 to U + 005A). For example, 0-9 in radix 10, and 0-9,
 then A-F in radix 16.

**Returns:**

* An arbitrary-precision integer with the same value as given in the
 string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>radix</code> is less than 2
 or greater than 36.

* <code>NumberFormatException</code> - The string is empty or in an invalid format.

### FromRadixSubstring
    public static EInteger FromRadixSubstring(String str, int radix, int index, int endIndex)
Converts a portion of a string to an arbitrary-precision integer in a given
 radix.

**Parameters:**

* <code>str</code> - A text string. The desired portion of the string must contain
 only characters allowed by the given radix, except that it may start
 with a minus sign ("-", U+002D) to indicate a negative number. The
 desired portion is not allowed to contain white space characters,
 including spaces.

* <code>radix</code> - A base from 2 to 36. Depending on the radix, the string can use
 the basic digits 0 to 9 (U + 0030 to U + 0039) and then the basic letters
 A to Z (U + 0041 to U + 005A). For example, 0-9 in radix 10, and 0-9,
 then A-F in radix 16.

* <code>index</code> - The index of the string that starts the string portion.

* <code>endIndex</code> - The index of the string that ends the string portion. The
 length will be index + endIndex - 1.

**Returns:**

* An arbitrary-precision integer with the same value as given in the
 string portion.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>index</code> is less than 0,
 <code>endIndex</code> is less than 0, or either is greater than the
 string's length, or <code>endIndex</code> is less than <code>index</code>.

* <code>NumberFormatException</code> - The string portion is empty or in an invalid
 format.

### fromString
    public static EInteger fromString(String str)
Converts a string to an arbitrary-precision integer.

**Parameters:**

* <code>str</code> - A text string. The string must contain only basic digits 0 to 9
 (U+0030 to U+0039), except that it may start with a minus sign ("-",
 U + 002D) to indicate a negative number. The string is not allowed to
 contain white space characters, including spaces.

**Returns:**

* An arbitrary-precision integer with the same value as given in the
 string.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>NumberFormatException</code> - The parameter <code>str</code> is in an invalid
 format.

### FromSubstring
    public static EInteger FromSubstring(String str, int index, int endIndex)
Converts a portion of a string to an arbitrary-precision integer.

**Parameters:**

* <code>str</code> - A text string. The desired portion of the string must contain
 only basic digits 0 to 9 (U + 0030 to U + 0039), except that it may start
 with a minus sign ("-", U+002D) to indicate a negative number. The
 desired portion is not allowed to contain white space characters,
 including spaces.

* <code>index</code> - The index of the string that starts the string portion.

* <code>endIndex</code> - The index of the string that ends the string portion. The
 length will be index + endIndex - 1.

**Returns:**

* An arbitrary-precision integer with the same value as given in the
 string portion.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>str</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>index</code> is less than 0,
 <code>endIndex</code> is less than 0, or either is greater than the
 string's length, or <code>endIndex</code> is less than <code>index</code>.

* <code>NumberFormatException</code> - The string portion is empty or in an invalid
 format.

### Abs
    public EInteger Abs()
Returns the absolute value of this object's value.

**Returns:**

* This object's value with the sign removed.

### Add
    public EInteger Add(EInteger bigintAugend)
Adds this object and another object.

**Parameters:**

* <code>bigintAugend</code> - Another arbitrary-precision integer.

**Returns:**

* The sum of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintAugend</code> is
 null.

### AsInt32Checked
    public int AsInt32Checked()
Converts this object's value to a 32-bit signed integer, throwing an
 exception if it can't fit.

**Returns:**

* A 32-bit signed integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is too big to fit a
 32-bit signed integer.

### AsInt32Unchecked
    public int AsInt32Unchecked()
Converts this object's value to a 32-bit signed integer. If the value can't
 fit in a 32-bit integer, returns the lower 32 bits of this object's
 two's complement representation (in which case the return value might
 have a different sign than this object's value).

**Returns:**

* A 32-bit signed integer.

### bitLength
    public int bitLength()
Finds the minimum number of bits needed to represent this object&#x27;s
 value, except for its sign. If the value is negative, finds the
 number of bits in a value equal to this object's absolute value minus
 1.

**Returns:**

* The number of bits in this object's value. Returns 0 if this
 object's value is 0 or negative 1.

### CanFitInInt32
    public boolean CanFitInInt32()
Returns whether this object's value can fit in a 32-bit signed integer.

**Returns:**

* True if this object's value is MinValue or greater, and MaxValue or
 less; otherwise, false.

### compareTo
    public int compareTo(EInteger other)
Compares an arbitrary-precision integer with this instance.

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;EInteger&gt;</code>

**Parameters:**

* <code>other</code> - The parameter <code>other</code> is not documented yet.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

### isPowerOfTwo
    public final boolean isPowerOfTwo()
Gets a value indicating whether this object&#x27;s value is a power of two.

**Returns:**

* True if this object's value is a power of two; otherwise, false.

### Divide
    public EInteger Divide(EInteger bigintDivisor)
Divides this instance by the value of an arbitrary-precision integer. The
 result is rounded down (the fractional part is discarded). Except if
 the result is 0, it will be negative if this object is positive and
 the other is negative, or vice versa, and will be positive if both
 are positive or both are negative.

**Parameters:**

* <code>bigintDivisor</code> - Another arbitrary-precision integer.

**Returns:**

* The quotient of the two objects.

**Throws:**

* <code>ArithmeticException</code> - The divisor is zero.

* <code>NullPointerException</code> - The parameter <code>bigintDivisor</code> is
 null.

* <code>ArithmeticException</code> - Attempted to divide by zero.

### DivRem
    public EInteger[] DivRem(EInteger divisor)
Divides this object by another big integer and returns the quotient and
 remainder.

**Parameters:**

* <code>divisor</code> - The parameter <code>divisor</code> is not documented yet.

**Returns:**

* An array with two big integers: the first is the quotient, and the
 second is the remainder.

**Throws:**

* <code>NullPointerException</code> - The parameter divisor is null.

* <code>ArithmeticException</code> - The parameter divisor is 0.

* <code>ArithmeticException</code> - Attempted to divide by zero.

### equals
    public boolean equals(Object obj)
Determines whether this object and another object are equal.

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

**Parameters:**

* <code>obj</code> - An arbitrary object.

**Returns:**

* True if this object and another object are equal; otherwise, false.

### gcd
    public EInteger gcd(EInteger bigintSecond)
Returns the greatest common divisor of two integers. The greatest common
 divisor (GCD) is also known as the greatest common factor (GCF).

**Parameters:**

* <code>bigintSecond</code> - Another arbitrary-precision integer.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintSecond</code> is
 null.

### getDigitCount
    public int getDigitCount()
Finds the number of decimal digits this number has.

**Returns:**

* The number of decimal digits. Returns 1 if this object' s value is
 0.

### hashCode
    public int hashCode()
Returns the hash code for this instance.

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A 32-bit signed integer.

### getLowBit
    public int getLowBit()
Gets the lowest set bit in this number's absolute value.

**Returns:**

* The lowest bit set in the number, starting at 0. Returns 0 if this
 value is 0 or odd. (NOTE: In future versions, may return -1 instead
 if this value is 0.).

### getUnsignedBitLength
    public int getUnsignedBitLength()
Finds the minimum number of bits needed to represent this object&#x27;s
 absolute value.

**Returns:**

* The number of bits in this object's value. Returns 0 if this
 object's value is 0, and returns 1 if the value is negative 1.

### AsInt64Checked
    public long AsInt64Checked()
Converts this object's value to a 64-bit signed integer, throwing an
 exception if it can't fit.

**Returns:**

* A 64-bit signed integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is too big to fit a
 64-bit signed integer.

### AsInt64Unchecked
    public long AsInt64Unchecked()
Converts this object's value to a 64-bit signed integer. If the value can't
 fit in a 64-bit integer, returns the lower 64 bits of this object's
 two's complement representation (in which case the return value might
 have a different sign than this object's value).

**Returns:**

* A 64-bit signed integer.

### mod
    public EInteger mod(EInteger divisor)
Finds the modulus remainder that results when this instance is divided by
 the value of an arbitrary-precision integer. The modulus remainder is
 the same as the normal remainder if the normal remainder is positive,
 and equals divisor plus normal remainder if the normal remainder is
 negative.

**Parameters:**

* <code>divisor</code> - A divisor greater than 0 (the modulus).

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>ArithmeticException</code> - The parameter <code>divisor</code> is negative.

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

### ModPow
    public EInteger ModPow(EInteger pow, EInteger mod)
Calculates the remainder when an arbitrary-precision integer raised to a
 certain power is divided by another arbitrary-precision integer.

**Parameters:**

* <code>pow</code> - Another arbitrary-precision integer.

* <code>mod</code> - An arbitrary-precision integer. (3).

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>pow</code> or <code>mod</code> is null.

### Multiply
    public EInteger Multiply(EInteger bigintMult)
Multiplies this instance by the value of an arbitrary-precision integer
 object.

**Parameters:**

* <code>bigintMult</code> - Another arbitrary-precision integer.

**Returns:**

* The product of the two numbers.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintMult</code> is
 null.

### Negate
    public EInteger Negate()
Gets the value of this object with the sign reversed.

**Returns:**

* This object's value with the sign reversed.

### pow
    public EInteger pow(int powerSmall)
Raises an arbitrary-precision integer to a power.

**Parameters:**

* <code>powerSmall</code> - The exponent to raise to.

**Returns:**

* The result. Returns 1 if <code>powerSmall</code> is 0.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>powerSmall</code> is less
 than 0.

### PowBigIntVar
    public EInteger PowBigIntVar(EInteger power)
Raises an arbitrary-precision integer to a power, which is given as another
 big integer.

**Parameters:**

* <code>power</code> - The exponent to raise to.

**Returns:**

* The result. Returns 1 if <code>power</code> is 0.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>power</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>power</code> is less than 0.

### Remainder
    public EInteger Remainder(EInteger divisor)
Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision integer. The remainder is the value that
 remains when the absolute value of this object is divided by the
 absolute value of the other object; the remainder has the same sign
 (positive or negative) as this object.

**Parameters:**

* <code>divisor</code> - Another arbitrary-precision integer.

**Returns:**

* The remainder of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

* <code>ArithmeticException</code> - Attempted to divide by zero.

### ShiftLeft
    public EInteger ShiftLeft(int numberBits)
Returns an arbitrary-precision integer with the bits shifted to the left by
 a number of bits. A value of 1 doubles this value, a value of 2
 multiplies it by 4, a value of 3 by 8, a value of 4 by 16, and so on.

**Parameters:**

* <code>numberBits</code> - The number of bits to shift. Can be negative, in which
 case this is the same as shiftRight with the absolute value of
 numberBits.

**Returns:**

* An arbitrary-precision integer.

### ShiftRight
    public EInteger ShiftRight(int numberBits)
Returns an arbitrary-precision integer with the bits shifted to the right.
 For this operation, the big integer is treated as a two's complement
 representation. Thus, for negative values, the arbitrary-precision
 integer is sign-extended.

**Parameters:**

* <code>numberBits</code> - Number of bits to shift right.

**Returns:**

* An arbitrary-precision integer.

### Sqrt
    public EInteger Sqrt()
Finds the square root of this instance&#x27;s value, rounded down.

**Returns:**

* The square root of this object's value. Returns 0 if this value is 0
 or less.

### SqrtRem
    public EInteger[] SqrtRem()
Calculates the square root and the remainder.

**Returns:**

* An array of two big integers: the first integer is the square root,
 and the second is the difference between this value and the square of
 the first integer. Returns two zeros if this value is 0 or less, or
 one and zero if this value equals 1.

### Subtract
    public EInteger Subtract(EInteger subtrahend)
Subtracts an arbitrary-precision integer from this arbitrary-precision
 integer.

**Parameters:**

* <code>subtrahend</code> - Another arbitrary-precision integer.

**Returns:**

* The difference of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>subtrahend</code> is
 null.

### testBit
    public boolean testBit(int index)
Returns whether a bit is set in the two's-complement representation of this
 object's value.

**Parameters:**

* <code>index</code> - Zero based index of the bit to test. 0 means the least
 significant bit.

**Returns:**

* True if a bit is set in the two's-complement representation of this
 object's value; otherwise, false.

### ToBytes
    public byte[] ToBytes(boolean littleEndian)
Returns a byte array of this object&#x27;s value. The byte array will take
 the form of the number's two' s-complement representation, using the
 fewest bytes necessary to represent its value unambiguously. If this
 value is negative, the bits that appear "before" the most significant
 bit of the number will be all ones.

**Parameters:**

* <code>littleEndian</code> - If true, the least significant bits will appear first.

**Returns:**

* A byte array. If this value is 0, returns a byte array with the
 single element 0.

### ToRadixString
    public String ToRadixString(int radix)
Generates a string representing the value of this object, in the given
 radix.

**Parameters:**

* <code>radix</code> - A radix from 2 through 36. For example, to generate a
 hexadecimal (base-16) string, specify 16. To generate a decimal
 (base-10) string, specify 10.

**Returns:**

* A string representing the value of this object. If this value is 0,
 returns "0". If negative, the string will begin with a hyphen/minus
 ("-"). Depending on the radix, the string will use the basic digits 0
 to 9 (U + 0030 to U + 0039) and then the basic letters A to Z (U + 0041 to
 U + 005A). For example, 0-9 in radix 10, and 0-9, then A-F in radix 16.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter "index" is less than 0,
 "endIndex" is less than 0, or either is greater than the string's
 length, or "endIndex" is less than "index" ; or radix is less than 2
 or greater than 36.

### toString
    public String toString()
Converts this object to a text string in base 10.

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

**Returns:**

* A string representation of this object. If negative, the string will
 begin with a minus sign ("-", U+002D). The string will use the basic
 digits 0 to 9 (U + 0030 to U + 0039).
