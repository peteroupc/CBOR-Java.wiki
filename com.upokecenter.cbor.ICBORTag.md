# com.upokecenter.cbor.ICBORTag

    public interface ICBORTag

Implemented by classes that validate CBOR objects belonging to a
 specific tag.
## Methods

* `CBORTypeFilter GetTypeFilter()`<br>
  Gets a type filter specifying what kinds of CBOR objects are supported
 by this tag.
* `CBORObject ValidateObject(CBORObject obj)`<br>
  Not documented yet.

## Method Details

### GetTypeFilter
    CBORTypeFilter GetTypeFilter()
Gets a type filter specifying what kinds of CBOR objects are supported
 by this tag.

**Returns:**

* A CBOR type filter.

### ValidateObject
    CBORObject ValidateObject(CBORObject obj)
Not documented yet.
