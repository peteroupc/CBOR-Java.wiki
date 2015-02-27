# com.upokecenter.util.BEncoding

    public final class BEncoding extends Object

Contains methods for reading and writing objects represented in
 BEncode, a serialization format used in the BitTorrent protocol.
 For more information, see: [https://wiki.theory.org/BitTorrentSpecification#bencoding](https://wiki.theory.org/BitTorrentSpecification#bencoding)
 This class accepts BEncoded strings in UTF-8, and outputs BEncoded
 strings in UTF-8. This class also demonstrates how CBORObject supports
 predefined serialization formats.
## Methods

* `static CBORObject Read(InputStream stream)`<br>
* `static void Write(CBORObject obj,
     OutputStream stream)`<br>

## Method Details

### Read
    public static CBORObject Read(InputStream stream)
                       throws IOException

**Throws:**

* <code>IOException</code>

### Write
    public static void Write(CBORObject obj,
         OutputStream stream)
                  throws IOException

**Throws:**

* <code>IOException</code>
