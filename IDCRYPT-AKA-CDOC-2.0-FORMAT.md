## Goals
 - light on resources for processing - no XML wrapping for *data* (but possibly OK for metadata)
 - modern ciphers, modes and key sizes - (256bits, AEAD, incl. non-NIST like Camellia, ChaCha etc)
 - flexibility and "freedom" in algorithm selection without changing format specification
 - usable and meaningful without an eID as well
 - format (and client software) must support use cases from e-government scenarios
 - possible ease of integration with existing software/solutions considered a plus
 

## CDOC v2
- based on ZIP in the form of [OpenDocument v1.2 packages](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html)
  - just like [ASiC](http://www.etsi.org/deliver/etsi_ts/102900_102999/102918/01.03.01_60/ts_102918v010301p.pdf)
  - "permissive" - `mimetype` handling is SHOULD not MUST
- v0.1 implementation may re-use [xmlenc W3C draft](https://www.w3.org/2008/xmlsec/Drafts/xmlenc-core-11/)
  - but claim NO conformance to the specification
- Keying information in `META-INF/recipients.xml`, payload in root
- dedicated mime type (keep `.cdoc` as extension ?) for stand-alone encrypted payload
- re-use CMS (ASN.1 lengths) for actual payload format ?

## Client logic when opening a `.bdoc` (or .asice) file with encrypted payload:
- if manifest contains a (signed) file with mime type `application/x-ee.encrypted`, activate "encrypted payload UI" (decrypt functionality)

### Main use case: encrypt then sign via single workflow
 - Origin authentication via standard XAdES signature inside `.asice`
 - Can re-use manifest parsing code from digidoc4j ? https://github.com/open-eid/digidoc4j/tree/master/src/org/digidoc4j/impl/bdoc/manifest

### Sign then encrypt use case:
 - No authenticated origin information available
 - No point on zip-within-zip-within-zip


----

## Possible solution(s):
 - ZIP container like 
   - keying metadata included in some XML-format, possibly 
   - 0..1 vs 0..N encrypted files, keyed on file name
   - https://en.wikipedia.org/wiki/OpenDocument_technical_specification#Encryption
 - re-use of CMS
 - re-use of ZIP, where the generated "password" is wrapped
  - lack of algorithm agility
  - possible to open with other software