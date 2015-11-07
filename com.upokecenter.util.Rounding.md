# com.upokecenter.util.Rounding

    public enum Rounding extends java.lang.Enum<Rounding>

Specifies the mode to use when &#x22;shortening&#x22; numbers that otherwise
 can&#x27;t fit a given number of digits, so that the shortened number
 has about the same value. This &#x22;shortening&#x22; is known as
 rounding.
## Enum Constants

* `Ceiling`<br>
 If there is a fractional part, the number is rounded to the highest
 representable number that's closest to it.
* `Down`<br>
 The fractional part is discarded (the number is truncated).
* `Floor`<br>
 If there is a fractional part, the number is rounded to the lowest
 representable number that's closest to it.
* `HalfDown`<br>
 Rounded to the nearest number; if the fractional part is exactly half, it is
 discarded.
* `HalfEven`<br>
 Rounded to the nearest number; if the fractional part is exactly half, the
 number is rounded to the closest representable number that is even.
* `HalfUp`<br>
 Rounded to the nearest number; if the fractional part is exactly half, the
 number is rounded to the closest representable number away from zero.
* `Odd`<br>
 If there is a fractional part and the whole number part is even, the number
 is rounded to the closest representable odd number away from zero.
* `OddOrZeroFiveUp`<br>
 For binary floating point numbers, this is the same as Odd.
* `Unnecessary`<br>
 Indicates that rounding will not be used.
* `Up`<br>
 If there is a fractional part, the number is rounded to the closest
 representable number away from zero.
* `ZeroFiveUp`<br>
 If there is a fractional part and if the last digit before rounding is 0 or
 half the radix, the number is rounded to the closest representable
 number away from zero; otherwise the fractional part is discarded.

## Methods

* `static Rounding valueOf(java.lang.String name)`<br>
 Returns the enum constant of this type with the specified name.
* `static Rounding[] values()`<br>
 Returns an array containing the constants of this enum type, in
the order they are declared.

## Method Details

### Up
    public static final Rounding Up
### Down
    public static final Rounding Down
### Ceiling
    public static final Rounding Ceiling
### Floor
    public static final Rounding Floor
### HalfUp
    public static final Rounding HalfUp
### HalfDown
    public static final Rounding HalfDown
### HalfEven
    public static final Rounding HalfEven
### Unnecessary
    public static final Rounding Unnecessary
### ZeroFiveUp
    public static final Rounding ZeroFiveUp
### Odd
    public static final Rounding Odd
### OddOrZeroFiveUp
    public static final Rounding OddOrZeroFiveUp
### values
    public static Rounding[] values()
### valueOf
    public static Rounding valueOf(java.lang.String name)
## Enum Constant Details

### Up
    public static final Rounding Up
If there is a fractional part, the number is rounded to the closest
 representable number away from zero.
### Down
    public static final Rounding Down
The fractional part is discarded (the number is truncated).
### Ceiling
    public static final Rounding Ceiling
If there is a fractional part, the number is rounded to the highest
 representable number that&#x27;s closest to it.
### Floor
    public static final Rounding Floor
If there is a fractional part, the number is rounded to the lowest
 representable number that&#x27;s closest to it.
### HalfUp
    public static final Rounding HalfUp
Rounded to the nearest number; if the fractional part is exactly half, the
 number is rounded to the closest representable number away from zero.
 This is the most familiar rounding mode for many people.
### HalfDown
    public static final Rounding HalfDown
Rounded to the nearest number; if the fractional part is exactly half, it is
 discarded.
### HalfEven
    public static final Rounding HalfEven
Rounded to the nearest number; if the fractional part is exactly half, the
 number is rounded to the closest representable number that is even.
 This is sometimes also known as &#x22;banker&#x27;s rounding&#x22;.
### Unnecessary
    public static final Rounding Unnecessary
Indicates that rounding will not be used. If rounding is required, the
 rounding operation will report an error.
### ZeroFiveUp
    public static final Rounding ZeroFiveUp
If there is a fractional part and if the last digit before rounding is 0 or
 half the radix, the number is rounded to the closest representable
 number away from zero; otherwise the fractional part is discarded. In
 overflow, the fractional part is always discarded.
### Odd
    public static final Rounding Odd
If there is a fractional part and the whole number part is even, the number
 is rounded to the closest representable odd number away from zero.
### OddOrZeroFiveUp
    public static final Rounding OddOrZeroFiveUp
For binary floating point numbers, this is the same as Odd. For other bases
 (including decimal numbers), this is the same as ZeroFiveUp. This
 rounding mode is useful for rounding intermediate results at a
 slightly higher precision (at least 2 bits more for binary) than the
 final precision.
