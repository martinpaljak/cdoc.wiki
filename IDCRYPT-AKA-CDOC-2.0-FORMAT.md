## Goals
 - light on resources for processing - no XML wrapping for *data* (but possibly OK for metadata)
 - modern ciphers, modes and key sizes - (256bits, AEAD, non-NIST like Camellia etc)
 - flexibility and "freedom" in algorithm selection without changing format specification
 - usable and meaningful without an eID as well
 - format (and client software) must support use cases from e-government usages
 - possible ease of integration with existing software/solutions considered a plus

## Client logic when opening a `.bdoc` file with encrypted payload:
 - if manifest contains a (signed) file with mime type `TODO`, activate "encrypted payload UI" ("decrypt functionality")
 - dedicated mime type (keep `.cdoc` as extension ?) for stand-alone encrypted payload ?

## Encrypt then sign
 - Origin authentication via standard XAdES signature inside .asice
 - encrypted payload inside a signed .zip file with a specific mime type in the `manifest.xml` (`application/x-cryptodoc` ?)
   - Can re-use manifest parsing code from digidoc4j ? https://github.com/open-eid/digidoc4j/tree/master/src/org/digidoc4j/impl/bdoc/manifest
 - TODO: where to keep the meta-info about payload, inside the wrapped .zip or separately ?


## Possible solution(s):
 - ZIP container like [ASiC] (http://www.etsi.org/deliver/etsi_ts/102900_102999/102918/01.03.01_60/ts_102918v010301p.pdf) (OpenDocument container)
   - keying metadata included in some XML-format, possibly [W3C draft](https://www.w3.org/2008/xmlsec/Drafts/xmlenc-core-11/)
   - 0..1 vs 0..N encrypted files, keyed on file name
   - https://en.wikipedia.org/wiki/OpenDocument_technical_specification#Encryption
 - re-use of CMS
 - re-use of ZIP, where the "password" is wrapped
  - lack of algorithm agility
  - possible to open with other software