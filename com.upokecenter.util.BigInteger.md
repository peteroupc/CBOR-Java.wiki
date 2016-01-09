# com.upokecenter.util.BigInteger

    public final class BigInteger extends Object implements Comparable<BigInteger>

An arbitrary-precision integer. <p><b>Thread safety:</b>Instances of this
 class are immutable, so they are inherently safe for use by multiple
 threads. Multiple instances of this object with the same value are
 interchangeable, but they should be compared using the "Equals"
 method rather than the "==" operator.</p>

## Fields

* `static BigInteger ONE`<br>
 BigInteger for the number one.
* `static BigInteger TEN`<br>
 BigInteger for the number ten.
* `static BigInteger ZERO`<br>
 BigInteger for the number zero.

## Methods

* `BigInteger abs()`<br>
 Returns the absolute value of this object's value.
* `BigInteger add(BigInteger bigintAugend)`<br>
 Adds this object and another object.
* `int bitLength()`<br>
 Finds the minimum number of bits needed to represent this object's
 value, except for its sign.
* `boolean canFitInInt()`<br>
 Returns whether this object's value can fit in a 32-bit signed integer.
* `int compareTo(BigInteger other)`<br>
 Compares an arbitrary-precision integer with this instance.
* `BigInteger divide(BigInteger bigintDivisor)`<br>
 Divides this instance by the value of an arbitrary-precision integer.
* `BigInteger[] divideAndRemainder(BigInteger divisor)`<br>
 Divides this object by another big integer and returns the quotient and
 remainder.
* `boolean equals(Object obj)`<br>
 Determines whether this object and another object are equal.
* `static BigInteger fromByteArray(byte[] bytes,
             boolean littleEndian)`<br>
 Deprecated.
Renamed to 'fromBytes'.
 Renamed to 'fromBytes'.
* `static BigInteger fromBytes(byte[] bytes,
         boolean littleEndian)`<br>
 Initializes an arbitrary-precision integer from an array of bytes.
* `static BigInteger fromRadixString(String str,
               int radix)`<br>
 Converts a string to an arbitrary-precision integer.
* `static BigInteger fromRadixSubstring(String str,
                  int radix,
                  int index,
                  int endIndex)`<br>
 Converts a portion of a string to an arbitrary-precision integer in a given
 radix.
* `static BigInteger fromString(String str)`<br>
 Converts a string to an arbitrary-precision integer.
* `static BigInteger fromSubstring(String str,
             int index,
             int endIndex)`<br>
 Converts a portion of a string to an arbitrary-precision integer.
* `BigInteger gcd(BigInteger bigintSecond)`<br>
 Returns the greatest common divisor of two integers.
* `int getDigitCount()`<br>
 Finds the number of decimal digits this number has.
* `int getLowBit()`<br>
 Gets the lowest set bit in this number's absolute value.
* `int getLowestSetBit()`<br>
 Deprecated.
Renamed to getLowBit.
 Renamed to getLowBit.
* `int getUnsignedBitLength()`<br>
 Finds the minimum number of bits needed to represent this object's
 absolute value.
* `int hashCode()`<br>
 Returns the hash code for this instance.
* `int intValue()`<br>
 Deprecated.
To make the conversion intention clearer use the 'intValueChecked' and
'intValueUnchecked' methods instead.
 To make the conversion intention clearer use the 'intValueChecked' and
'intValueUnchecked' methods instead.
* `int intValueChecked()`<br>
 Converts this object's value to a 32-bit signed integer.
* `int intValueUnchecked()`<br>
 Converts this object's value to a 32-bit signed integer.
* `boolean isEven()`<br>
 Gets a value indicating whether this value is even.
* `boolean isZero()`<br>
 Gets a value indicating whether this value is 0.
* `long longValue()`<br>
 Deprecated.
To make the conversion intention clearer use the 'longValueChecked' and
'longValueUnchecked' methods instead.
 To make the conversion intention clearer use the 'longValueChecked' and
'longValueUnchecked' methods instead.
* `long longValueChecked()`<br>
 Converts this object's value to a 64-bit signed integer, throwing an
 exception if it can't fit.
* `long longValueUnchecked()`<br>
 Converts this object's value to a 64-bit signed integer.
* `BigInteger mod(BigInteger divisor)`<br>
 Finds the modulus remainder that results when this instance is divided by
 the value of an arbitrary-precision integer.
* `BigInteger ModPow(BigInteger pow,
      BigInteger mod)`<br>
 Calculates the remainder when an arbitrary-precision integer raised to a
 certain power is divided by another arbitrary-precision integer.
* `BigInteger multiply(BigInteger bigintMult)`<br>
 Multiplies this instance by the value of an arbitrary-precision integer
 object.
* `BigInteger negate()`<br>
 Gets the value of this object with the sign reversed.
* `BigInteger pow(int powerSmall)`<br>
 Raises a big integer to a power.
* `BigInteger PowBigIntVar(BigInteger power)`<br>
 Raises a big integer to a power, which is given as another big integer.
* `BigInteger remainder(BigInteger divisor)`<br>
 Finds the remainder that results when this instance is divided by the value
 of an arbitrary-precision integer.
* `BigInteger shiftLeft(int numberBits)`<br>
 Returns a big integer with the bits shifted to the left by a number of bits.
* `BigInteger shiftRight(int numberBits)`<br>
 Returns a big integer with the bits shifted to the right.
* `int signum()`<br>
 Gets the sign of this object's value.
* `BigInteger sqrt()`<br>
 Finds the square root of this instance's value, rounded down.
* `BigInteger[] sqrtWithRemainder()`<br>
 Calculates the square root and the remainder.
* `BigInteger subtract(BigInteger subtrahend)`<br>
 Subtracts an arbitrary-precision integer from this arbitrary-precision
 integer.
* `boolean testBit(int index)`<br>
 Returns whether a bit is set in the two's-complement representation of this
 object's value.
* `byte[] toByteArray(boolean littleEndian)`<br>
 Deprecated.
Renamed to 'toBytes'.
 Renamed to 'toBytes'.
* `byte[] toBytes(boolean littleEndian)`<br>
 Returns a byte array of this object's value.
* `String toRadixString(int radix)`<br>
 Generates a string representing the value of this object, in the given
 radix.
* `String toString()`<br>
 Converts this object to a text string in base 10.
* `static BigInteger valueOf(long longerValue)`<br>
 Converts a 64-bit signed integer to a big integer.

## Field Details

### ONE
    public static final BigInteger ONE
BigInteger for the number one.
### TEN
    public static final BigInteger TEN
BigInteger for the number ten.
### ZERO
    public static final BigInteger ZERO
BigInteger for the number zero.
## Method Details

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

### fromByteArray
    @Deprecated public static BigInteger fromByteArray(byte[] bytes, boolean littleEndian)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Renamed to 'fromBytes'.</span>

**Parameters:**

* <code>bytes</code> - A byte array.

* <code>littleEndian</code> - A Boolean object.

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bytes</code> is null.

### fromBytes
    public static BigInteger fromBytes(byte[] bytes, boolean littleEndian)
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

### fromRadixString
    public static BigInteger fromRadixString(String str, int radix)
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

### fromRadixSubstring
    public static BigInteger fromRadixSubstring(String str, int radix, int index, int endIndex)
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
    public static BigInteger fromString(String str)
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

### fromSubstring
    public static BigInteger fromSubstring(String str, int index, int endIndex)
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

### valueOf
    public static BigInteger valueOf(long longerValue)
Converts a 64-bit signed integer to a big integer.

**Parameters:**

* <code>longerValue</code> - A 64-bit signed integer.

**Returns:**

* An arbitrary-precision integer with the same value as the 64-bit
 number.

### abs
    public BigInteger abs()
Returns the absolute value of this object's value.

**Returns:**

* This object's value with the sign removed.

### add
    public BigInteger add(BigInteger bigintAugend)
Adds this object and another object.

**Parameters:**

* <code>bigintAugend</code> - Another arbitrary-precision integer.

**Returns:**

* The sum of the two objects.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintAugend</code> is
 null.

### bitLength
    public int bitLength()
Finds the minimum number of bits needed to represent this object&#x27;s
 value, except for its sign. If the value is negative, finds the
 number of bits in a value equal to this object's absolute value minus
 1.

**Returns:**

* The number of bits in this object's value. Returns 0 if this
 object's value is 0 or negative 1.

### canFitInInt
    public boolean canFitInInt()
Returns whether this object's value can fit in a 32-bit signed integer.

**Returns:**

* True if this object's value is MinValue or greater, and MaxValue or
 less; otherwise, false.

### compareTo
    public int compareTo(BigInteger other)
Compares an arbitrary-precision integer with this instance.

**Specified by:**

* <code>compareTo</code>&nbsp;in interface&nbsp;<code>Comparable&lt;BigInteger&gt;</code>

**Parameters:**

* <code>other</code> - The parameter <code>other</code> is not documented yet.

**Returns:**

* Zero if the values are equal; a negative number if this instance is
 less, or a positive number if this instance is greater.

### divide
    public BigInteger divide(BigInteger bigintDivisor)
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

### divideAndRemainder
    public BigInteger[] divideAndRemainder(BigInteger divisor)
Divides this object by another big integer and returns the quotient and
 remainder.

**Parameters:**

* <code>divisor</code> - An arbitrary-precision integer.

**Returns:**

* An array with two big integers: the first is the quotient, and the
 second is the remainder.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>divisor</code> is null.

* <code>ArithmeticException</code> - The parameter <code>divisor</code> is 0.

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
    public BigInteger gcd(BigInteger bigintSecond)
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

### getLowestSetBit
    @Deprecated public int getLowestSetBit()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Renamed to getLowBit.</span>

**Returns:**

* See getLowBit().

### getUnsignedBitLength
    public int getUnsignedBitLength()
Finds the minimum number of bits needed to represent this object&#x27;s
 absolute value.

**Returns:**

* The number of bits in this object's value. Returns 0 if this
 object's value is 0, and returns 1 if the value is negative 1.

### intValue
    @Deprecated public int intValue()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>To make the conversion intention clearer use the 'intValueChecked' and
'intValueUnchecked' methods instead.</span>

**Returns:**

* A 32-bit signed integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is too big to fit a
 32-bit signed integer.

### intValueChecked
    public int intValueChecked()
Converts this object's value to a 32-bit signed integer.

**Returns:**

* A 32-bit signed integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is too big to fit a
 32-bit signed integer.

### intValueUnchecked
    public int intValueUnchecked()
Converts this object's value to a 32-bit signed integer. If the value can't
 fit in a 32-bit integer, returns the lower 32 bits of this object's
 two's complement representation (in which case the return value might
 have a different sign than this object's value).

**Returns:**

* A 32-bit signed integer.

### longValue
    @Deprecated public long longValue()
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>To make the conversion intention clearer use the 'longValueChecked' and
'longValueUnchecked' methods instead.</span>

**Returns:**

* A 64-bit signed integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is too big to fit a
 64-bit signed integer.

### longValueChecked
    public long longValueChecked()
Converts this object's value to a 64-bit signed integer, throwing an
 exception if it can't fit.

**Returns:**

* A 64-bit signed integer.

**Throws:**

* <code>ArithmeticException</code> - This object's value is too big to fit a
 64-bit signed integer.

### longValueUnchecked
    public long longValueUnchecked()
Converts this object's value to a 64-bit signed integer. If the value can't
 fit in a 64-bit integer, returns the lower 64 bits of this object's
 two's complement representation (in which case the return value might
 have a different sign than this object's value).

**Returns:**

* A 64-bit signed integer.

### mod
    public BigInteger mod(BigInteger divisor)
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
    public BigInteger ModPow(BigInteger pow, BigInteger mod)
Calculates the remainder when an arbitrary-precision integer raised to a
 certain power is divided by another arbitrary-precision integer.

**Parameters:**

* <code>pow</code> - Another arbitrary-precision integer.

* <code>mod</code> - An arbitrary-precision integer. (3).

**Returns:**

* An arbitrary-precision integer.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>pow</code> or <code>mod</code> is null.

### multiply
    public BigInteger multiply(BigInteger bigintMult)
Multiplies this instance by the value of an arbitrary-precision integer
 object.

**Parameters:**

* <code>bigintMult</code> - Another arbitrary-precision integer.

**Returns:**

* The product of the two numbers.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>bigintMult</code> is
 null.

### negate
    public BigInteger negate()
Gets the value of this object with the sign reversed.

**Returns:**

* This object's value with the sign reversed.

### pow
    public BigInteger pow(int powerSmall)
Raises a big integer to a power.

**Parameters:**

* <code>powerSmall</code> - The exponent to raise to.

**Returns:**

* The result. Returns 1 if <code>powerSmall</code> is 0.

**Throws:**

* <code>IllegalArgumentException</code> - The parameter <code>powerSmall</code> is less
 than 0.

### PowBigIntVar
    public BigInteger PowBigIntVar(BigInteger power)
Raises a big integer to a power, which is given as another big integer.

**Parameters:**

* <code>power</code> - The exponent to raise to.

**Returns:**

* The result. Returns 1 if <code>power</code> is 0.

**Throws:**

* <code>NullPointerException</code> - The parameter <code>power</code> is null.

* <code>IllegalArgumentException</code> - The parameter <code>power</code> is less than 0.

### remainder
    public BigInteger remainder(BigInteger divisor)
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

### shiftLeft
    public BigInteger shiftLeft(int numberBits)
Returns a big integer with the bits shifted to the left by a number of bits.
 A value of 1 doubles this value, a value of 2 multiplies it by 4, a
 value of 3 by 8, a value of 4 by 16, and so on.

**Parameters:**

* <code>numberBits</code> - The number of bits to shift. Can be negative, in which
 case this is the same as shiftRight with the absolute value of
 numberBits.

**Returns:**

* An arbitrary-precision integer.

### shiftRight
    public BigInteger shiftRight(int numberBits)
Returns a big integer with the bits shifted to the right. For this
 operation, the arbitrary-precision integer is treated as a two's
 complement representation. Thus, for negative values, the
 arbitrary-precision integer is sign-extended.

**Parameters:**

* <code>numberBits</code> - Number of bits to shift right.

**Returns:**

* An arbitrary-precision integer.

### sqrt
    public BigInteger sqrt()
Finds the square root of this instance&#x27;s value, rounded down.

**Returns:**

* The square root of this object's value. Returns 0 if this value is 0
 or less.

### sqrtWithRemainder
    public BigInteger[] sqrtWithRemainder()
Calculates the square root and the remainder.

**Returns:**

* An array of two big integers: the first integer is the square root,
 and the second is the difference between this value and the square of
 the first integer. Returns two zeros if this value is 0 or less, or
 one and zero if this value equals 1.

### subtract
    public BigInteger subtract(BigInteger subtrahend)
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

### toByteArray
    @Deprecated public byte[] toByteArray(boolean littleEndian)
<span class='deprecatedLabel'>Deprecated.</span>&nbsp;<span class='deprecationComment'>Renamed to 'toBytes'.</span>

**Parameters:**

* <code>littleEndian</code> - A Boolean object.

**Returns:**

* A byte array.

### toBytes
    public byte[] toBytes(boolean littleEndian)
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

### toRadixString
    public String toRadixString(int radix)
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
