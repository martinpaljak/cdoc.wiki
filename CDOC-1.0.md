Issues with CDOC 1.0 (and the ECC amendment, CDOC 1.1)
## General notes and caveats
 * [CDOC 1.0 format](http://id.ee/public/SK-CDOC-1.0-20120625_EN.pdf) supports only AES-128 in CBC mode
   * [CDOC 1.1 amendment](https://github.com/martinpaljak/cdoc/blob/master/cdoc/src/test/resources/CDOC-A-101-7.pdf) adds support for AES-256 in GCM mode, but the payload issues remain
 * CDOC 1.x does not mandate the use of `MimeType` (only way to distinguish an unsigned .ddoc inside payload, which in turn enables support for multiple payload files) [spec](https://www.w3.org/TR/2002/REC-xmlenc-core-20021210/Overview.html#sec-EncryptedType)
 * CDOC 1.0 implementations seem to use double padding: PKCS7PAD(X923PAD(payload))
   * CDOC 1.1 does not exhibit this issue, as GCM mode does not use padding
## Payload considerations
 * CDOC 1.x format and implementations leak the original file name(s) by default via `EncryptionProperty`
   * It is also not valid according to XML-ENC schema (content and attributes of `EncryptionProperty` are invalid)
 * CDOC 1.x has no _sensible_ support for multiple files.
 * CDOC 1.x is extra wasteful if multiple files are encrypted. The file with payload shall become XML(BASE64(AES(XML(BASE64(FILES)))) (that is: XML with base64 cryptogram inside, that decrypts to XML containing base64 encoded content).
## Conclusion
 * CDOC 1.x is more realistically a living implementation within [qdigidoc crypto module](https://github.com/open-eid/qdigidoc/tree/master/crypto), rather than a specified format.