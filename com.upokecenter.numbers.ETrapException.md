# com.upokecenter.numbers.ETrapException

    public class ETrapException extends ArithmeticException

Exception thrown for arithmetic trap errors.

## Methods

* `ETrapException(int flag,
              EContext ctx,
              Object result)`<br>
 Initializes a new instance of the  class.
* `EContext getContext()`<br>
 Gets the precision context used during the operation that triggered the
 trap.
* `int getError()`<br>
 Gets the flag that specifies the kind of error (PrecisionContext.FlagXXX).
* `Object getResult()`<br>
 Gets the defined result of the operation that caused the trap.

## Constructors

* `ETrapException(int flag,
              EContext ctx,
              Object result)`<br>
 Initializes a new instance of the  class.

## Method Details

### ETrapException
    public ETrapException(int flag, EContext ctx, Object result)
Initializes a new instance of the <see cref='T:PeterO.Numbers.ETrapException'/> class.

**Parameters:**

* <code>flag</code> - A flag that specifies the kind of error (EContext.FlagXXX). This
 will only be one flag, such as FlagInexact or FlagSubnormal.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

* <code>result</code> - An arbitrary object.

### ETrapException
    public ETrapException(int flag, EContext ctx, Object result)
Initializes a new instance of the <see cref='T:PeterO.Numbers.ETrapException'/> class.

**Parameters:**

* <code>flag</code> - A flag that specifies the kind of error (EContext.FlagXXX). This
 will only be one flag, such as FlagInexact or FlagSubnormal.

* <code>ctx</code> - A context object for arbitrary-precision arithmetic settings.

* <code>result</code> - An arbitrary object.

### getContext
    public final EContext getContext()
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
