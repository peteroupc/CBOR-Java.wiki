# com.upokecenter.cbor.JavaBigDecimal

    public class JavaBigDecimal extends Object

## Fields

* `static JavaBigDecimal ONE`<br>
* `static int ROUND_CEILING`<br>
* `static int ROUND_DOWN`<br>
* `static int ROUND_FLOOR`<br>
* `static int ROUND_HALF_DOWN`<br>
* `static int ROUND_HALF_EVEN`<br>
* `static int ROUND_HALF_UP`<br>
* `static int ROUND_UNNECESSARY`<br>
* `static int ROUND_UP`<br>
* `static JavaBigDecimal TEN`<br>
* `static JavaBigDecimal ZERO`<br>

## Constructors

* `JavaBigDecimal(BigInteger val)`<br>
* `JavaBigDecimal(BigInteger fromString,
              int aScale)`<br>
* `JavaBigDecimal(BigInteger bA,
              int aScale,
              MathContext mc)`<br>
* `JavaBigDecimal(BigInteger bA,
              MathContext mc)`<br>
* `JavaBigDecimal(char[] cs)`<br>
* `JavaBigDecimal(char[] value,
              int offset,
              int len)`<br>
* `JavaBigDecimal(char[] value,
              int offset,
              int len,
              MathContext mc)`<br>
* `JavaBigDecimal(char[] cs,
              MathContext mc)`<br>
* `JavaBigDecimal(double a)`<br>
* `JavaBigDecimal(double a,
              MathContext mc)`<br>
* `JavaBigDecimal(int a)`<br>
* `JavaBigDecimal(int a,
              MathContext mc)`<br>
* `JavaBigDecimal(long a)`<br>
* `JavaBigDecimal(long a,
              MathContext mc)`<br>
* `JavaBigDecimal(String value)`<br>
* `JavaBigDecimal(String value,
              int offset,
              int len)`<br>
* `JavaBigDecimal(String value,
              int offset,
              int len,
              MathContext mc)`<br>
* `JavaBigDecimal(String a,
              MathContext mc)`<br>

## Methods

* `JavaBigDecimal abs()`<br>
* `JavaBigDecimal abs(MathContext mc)`<br>
* `JavaBigDecimal add(JavaBigDecimal augend)`<br>
* `JavaBigDecimal add(JavaBigDecimal augend,
   MathContext mc)`<br>
* `byte byteValueExact()`<br>
* `int compareTo(JavaBigDecimal val)`<br>
* `JavaBigDecimal divide(JavaBigDecimal divisor)`<br>
* `JavaBigDecimal divide(JavaBigDecimal divisor,
      int roundingMode)`<br>
* `JavaBigDecimal divide(JavaBigDecimal divisor,
      int scale,
      int roundingMode)`<br>
* `JavaBigDecimal divide(JavaBigDecimal divisor,
      int scale,
      RoundingMode roundingMode)`<br>
* `JavaBigDecimal divide(JavaBigDecimal divisor,
      MathContext mc)`<br>
* `JavaBigDecimal divide(JavaBigDecimal divisor,
      RoundingMode roundingMode)`<br>
* `JavaBigDecimal[] divideAndRemainder(JavaBigDecimal divisor)`<br>
* `JavaBigDecimal[] divideAndRemainder(JavaBigDecimal divisor,
                  MathContext mc)`<br>
* `JavaBigDecimal divideToIntegralValue(JavaBigDecimal divisor)`<br>
* `JavaBigDecimal divideToIntegralValue(JavaBigDecimal divisor,
                     MathContext mc)`<br>
* `double doubleValue()`<br>
* `boolean equals(Object x)`<br>
* `float floatValue()`<br>
* `int hashCode()`<br>
* `int intValue()`<br>
* `int intValueExact()`<br>
* `long longValue()`<br>
* `long longValueExact()`<br>
* `JavaBigDecimal max(JavaBigDecimal val)`<br>
* `JavaBigDecimal min(JavaBigDecimal val)`<br>
* `JavaBigDecimal movePointLeft(int n)`<br>
* `JavaBigDecimal movePointRight(int n)`<br>
* `JavaBigDecimal multiply(JavaBigDecimal multiplicand)`<br>
* `JavaBigDecimal multiply(JavaBigDecimal multiplicand,
        MathContext mc)`<br>
* `JavaBigDecimal negate()`<br>
* `JavaBigDecimal negate(MathContext mc)`<br>
* `JavaBigDecimal plus()`<br>
* `JavaBigDecimal plus(MathContext mc)`<br>
* `JavaBigDecimal pow(int n)`<br>
* `JavaBigDecimal pow(int n,
   MathContext mc)`<br>
* `int precision()`<br>
* `JavaBigDecimal remainder(JavaBigDecimal divisor)`<br>
* `JavaBigDecimal remainder(JavaBigDecimal divisor,
         MathContext mc)`<br>
* `JavaBigDecimal round(MathContext mc)`<br>
* `int scale()`<br>
* `JavaBigDecimal scaleByPowerOfTen(int n)`<br>
* `JavaBigDecimal setScale(int newScale)`<br>
* `JavaBigDecimal setScale(int newScale,
        int roundingMode)`<br>
* `JavaBigDecimal setScale(int newScale,
        RoundingMode roundingMode)`<br>
* `short shortValueExact()`<br>
* `int signum()`<br>
* `JavaBigDecimal stripTrailingZeros()`<br>
* `JavaBigDecimal subtract(JavaBigDecimal subtrahend)`<br>
* `JavaBigDecimal subtract(JavaBigDecimal subtrahend,
        MathContext mc)`<br>
* `BigInteger toBigInteger()`<br>
* `BigInteger toBigIntegerExact()`<br>
* `String toEngineeringString()`<br>
* `String toPlainString()`<br>
* `String toString()`<br>
* `JavaBigDecimal ulp()`<br>
* `BigInteger unscaledValue()`<br>
* `static JavaBigDecimal valueOf(double value)`<br>
* `static JavaBigDecimal valueOf(int value)`<br>
* `static JavaBigDecimal valueOf(long value)`<br>
* `static JavaBigDecimal valueOf(String str)`<br>

## Field Details

### ZERO
    public static final JavaBigDecimal ZERO
### ONE
    public static final JavaBigDecimal ONE
### TEN
    public static final JavaBigDecimal TEN
### ROUND_UP
    public static final int ROUND_UP
### ROUND_DOWN
    public static final int ROUND_DOWN
### ROUND_CEILING
    public static final int ROUND_CEILING
### ROUND_FLOOR
    public static final int ROUND_FLOOR
### ROUND_HALF_UP
    public static final int ROUND_HALF_UP
### ROUND_HALF_DOWN
    public static final int ROUND_HALF_DOWN
### ROUND_HALF_EVEN
    public static final int ROUND_HALF_EVEN
### ROUND_UNNECESSARY
    public static final int ROUND_UNNECESSARY
## Method Details

### add
    public JavaBigDecimal add(JavaBigDecimal augend)
### add
    public JavaBigDecimal add(JavaBigDecimal augend,
                 MathContext mc)
### subtract
    public JavaBigDecimal subtract(JavaBigDecimal subtrahend)
### subtract
    public JavaBigDecimal subtract(JavaBigDecimal subtrahend,
                      MathContext mc)
### multiply
    public JavaBigDecimal multiply(JavaBigDecimal multiplicand)
### multiply
    public JavaBigDecimal multiply(JavaBigDecimal multiplicand,
                      MathContext mc)
### divide
    public JavaBigDecimal divide(JavaBigDecimal divisor,
                    int scale,
                    RoundingMode roundingMode)
### divide
    public JavaBigDecimal divide(JavaBigDecimal divisor,
                    RoundingMode roundingMode)
### divide
    public JavaBigDecimal divide(JavaBigDecimal divisor)
### divide
    public JavaBigDecimal divide(JavaBigDecimal divisor,
                    MathContext mc)
### divideToIntegralValue
    public JavaBigDecimal divideToIntegralValue(JavaBigDecimal divisor)
### divideToIntegralValue
    public JavaBigDecimal divideToIntegralValue(JavaBigDecimal divisor,
                                   MathContext mc)
### remainder
    public JavaBigDecimal remainder(JavaBigDecimal divisor)
### remainder
    public JavaBigDecimal remainder(JavaBigDecimal divisor,
                       MathContext mc)
### divideAndRemainder
    public JavaBigDecimal[] divideAndRemainder(JavaBigDecimal divisor)
### divideAndRemainder
    public JavaBigDecimal[] divideAndRemainder(JavaBigDecimal divisor,
                                  MathContext mc)
### pow
    public JavaBigDecimal pow(int n)
### pow
    public JavaBigDecimal pow(int n,
                 MathContext mc)
### abs
    public JavaBigDecimal abs()
### abs
    public JavaBigDecimal abs(MathContext mc)
### negate
    public JavaBigDecimal negate()
### negate
    public JavaBigDecimal negate(MathContext mc)
### plus
    public JavaBigDecimal plus()
### plus
    public JavaBigDecimal plus(MathContext mc)
### signum
    public int signum()
### scale
    public int scale()
### precision
    public int precision()
### unscaledValue
    public BigInteger unscaledValue()
### round
    public JavaBigDecimal round(MathContext mc)
### setScale
    public JavaBigDecimal setScale(int newScale,
                      RoundingMode roundingMode)
### setScale
    public JavaBigDecimal setScale(int newScale)
### movePointLeft
    public JavaBigDecimal movePointLeft(int n)
### movePointRight
    public JavaBigDecimal movePointRight(int n)
### scaleByPowerOfTen
    public JavaBigDecimal scaleByPowerOfTen(int n)
### stripTrailingZeros
    public JavaBigDecimal stripTrailingZeros()
### compareTo
    public int compareTo(JavaBigDecimal val)
### equals
    public boolean equals(Object x)

**Overrides:**

* <code>equals</code>&nbsp;in class&nbsp;<code>Object</code>

### min
    public JavaBigDecimal min(JavaBigDecimal val)
### max
    public JavaBigDecimal max(JavaBigDecimal val)
### hashCode
    public int hashCode()

**Overrides:**

* <code>hashCode</code>&nbsp;in class&nbsp;<code>Object</code>

### toString
    public String toString()

**Overrides:**

* <code>toString</code>&nbsp;in class&nbsp;<code>Object</code>

### toEngineeringString
    public String toEngineeringString()
### toPlainString
    public String toPlainString()
### toBigInteger
    public BigInteger toBigInteger()
### toBigIntegerExact
    public BigInteger toBigIntegerExact()
### longValue
    public long longValue()
### longValueExact
    public long longValueExact()
### intValue
    public int intValue()
### intValueExact
    public int intValueExact()
### shortValueExact
    public short shortValueExact()
### byteValueExact
    public byte byteValueExact()
### floatValue
    public float floatValue()
### doubleValue
    public double doubleValue()
### ulp
    public JavaBigDecimal ulp()
### valueOf
    public static JavaBigDecimal valueOf(String str)
### valueOf
    public static JavaBigDecimal valueOf(double value)
### valueOf
    public static JavaBigDecimal valueOf(int value)
### valueOf
    public static JavaBigDecimal valueOf(long value)
### setScale
    public JavaBigDecimal setScale(int newScale,
                      int roundingMode)
### divide
    public JavaBigDecimal divide(JavaBigDecimal divisor,
                    int roundingMode)
### divide
    public JavaBigDecimal divide(JavaBigDecimal divisor,
                    int scale,
                    int roundingMode)
