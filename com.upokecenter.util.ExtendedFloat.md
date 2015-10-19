# com.upokecenter.util.ExtendedFloat

    public final class ExtendedFloat extends java.lang.Object implements java.lang.Comparable<ExtendedFloat>

Represents an arbitrary-precision binary floating-point number. Consists of
 an integer mantissa and an integer exponent, both
 arbitrary-precision. The value of the number equals mantissa *
 2^exponent. This class also supports values for negative zero,
 not-a-number (NaN) values, and infinity. <p>Passing a signaling NaN
 to any arithmetic operation shown here will signal the flag
 FlagInvalid and return a quiet NaN, even if another operand to that
 operation is a quiet NaN, unless noted otherwise.</p> <p>Passing a
 quiet NaN to any arithmetic operation shown here will return a quiet
 NaN, unless noted otherwise.</p> <p>Unless noted otherwise, passing a
 null ExtendedFloat argument to any method here will throw an
 exception.</p> <p>When an arithmetic operation signals the flag
 FlagInvalid, FlagOverflow, or FlagDivideByZero, it will not throw an
 exception too, unless the operation's trap is enabled in the
 precision context (see PrecisionContext's Traps property).</p> <p>An
 ExtendedFloat value can be serialized in one of the following
 ways:</p> <ul><li>By calling the toString() method. However, not all
 strings can be converted back to an ExtendedFloat without loss,
 especially if the string has a fractional part.</li> <li>By calling
 the UnsignedMantissa, Exponent, and IsNegative properties, and
 calling the IsInfinity, IsQuietNaN, and IsSignalingNaN methods. The
 return values combined will uniquely identify a particular
 ExtendedFloat value.</li> </ul>
