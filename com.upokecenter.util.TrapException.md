# com.upokecenter.util.TrapException

    public class TrapException extends ArithmeticException

Exception thrown for arithmetic trap errors.

## Methods

* `TrapException(int flag,
             PrecisionContext ctx,
             Object result)`<br>
 Initializes a new instance of the
 class.
* `PrecisionContext getContext()`<br>
 Gets the precision context used during the operation that triggered the
 trap.
* `int getError()`<br>
 Gets the flag that specifies the kind of error (PrecisionContext.FlagXXX).
* `Object getResult()`<br>
 Gets the defined result of the operation that caused the trap.

## Constructors

* `TrapException(int flag,
             PrecisionContext ctx,
             Object result)`<br>
 Initializes a new instance of the
 class.

## Method Details

### TrapException
    public TrapException(int flag, PrecisionContext ctx, Object result)
Initializes a new instance of the <see cref='T:PeterO.TrapException'/>
 class.

**Parameters:**

* <code>flag</code> - A flag that specifies the kind of error
 (PrecisionContext.FlagXXX). This will only be one flag, such as
 FlagInexact or FlagSubnormal.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

* <code>result</code> - The desired result of the operation that caused the trap, such
 as an <code>ExtendedDecimal</code> or <code>ExtendedFloat</code>.

### TrapException
    public TrapException(int flag, PrecisionContext ctx, Object result)
Initializes a new instance of the <see cref='T:PeterO.TrapException'/>
 class.

**Parameters:**

* <code>flag</code> - A flag that specifies the kind of error
 (PrecisionContext.FlagXXX). This will only be one flag, such as
 FlagInexact or FlagSubnormal.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

* <code>result</code> - The desired result of the operation that caused the trap, such
 as an <code>ExtendedDecimal</code> or <code>ExtendedFloat</code>.

### getContext
    public final PrecisionContext getContext()
Gets the precision context used during the operation that triggered the
 trap. May be null.

**Returns:**

* The precision context used during the operation that triggered the
 trap. May be null.

### getResult
    public final Object getResult()
Gets the defined result of the operation that caused the trap.

**Returns:**

* The defined result of the operation that caused the trap.

### getError
    public final int getError()
Gets the flag that specifies the kind of error (PrecisionContext.FlagXXX).
 This will only be one flag, such as FlagInexact or FlagSubnormal.

**Returns:**

* The flag that specifies the kind of error
 (PrecisionContext.FlagXXX). This will only be one flag, such as
 FlagInexact or FlagSubnormal.
