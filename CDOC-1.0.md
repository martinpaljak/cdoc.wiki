## Notes and caveats
 * [CDOC 1.0 format](http://id.ee/public/SK-CDOC-1.0-20120625_EN.pdf) supports only AES-128 in CBC mode
 * CDOC 1.0 format does not mandate the use of MimeType (only way to distinguish an unsigned .ddoc inside payload) [spec](https://www.w3.org/TR/2002/REC-xmlenc-core-20021210/Overview.html#sec-EncryptedType)
 * CDOC 1.0 format and implementations leak the original file name(s) by default
 * CDOC 1.0 format is not valid according to XML-ENC schema (content and attributes of denc:EncryptionProperty are invalid)
 * CDOC 1.0 implementation from libdigidoc actually has the [plaintext IV](https://i.stack.imgur.com/LFHlH.png) in front of the payload inside CipherValue element (different from CDOC cpecification 4.3 and [W3C recommendation](https://www.w3.org/TR/2002/REC-xmlenc-core-20021210/Overview.html#sec-Nonce)).
 * CDOC 1.0 implementations seem to use double padding: PKCS7PAD(X923PAD(payload))
 * idcrypt implementation of CDOC 1.0 supports only the "unsigned ddoc inside cdoc" format, which is: content files base64-d, put inside SignedDoc/DataFile XML elements, resulting XML serialization is encrypted and embedded inside a CDOC as base64 with a special MimeType attribute (in fact a URL to XML Schema). Only necessary (to make qdigidoccrypto recognize the content) non-standard "orig_file" elements inside denc:EncryptionProperty elements are generated with no identifiable names nor original file sizes.
 * CDOC 1.0 is more realistically a living implementation, rather than specified format.