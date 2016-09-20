#### Goals
 - light on resources for processing - no XML wrapping for *data* (but OK for metadata)
 - modern ciphers, modes and key sizes - (256bits, AEAD, incl. non-NIST like Camellia, ChaCha etc)
 - algorithm agility without changing the core format specification
 - usable and meaningful without an eID as well
 - format (and client software) must support use cases from e-government scenarios
 - origin authentication SHALL be ensured for all end user use cases by implementations

# **CDOCv2** DRAFT v0.1
- **mime type: `application/x-cryptodoc` extension: `.cdoc`** (currently application/x-cdoc)
- *"metainfo as XML, payload as blob, inside a ZIP, with mime types"*
- based on [OpenDocument v1.2 packages](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html), conforming to [OpenDocument Extended Package](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html#__RefHeading__752793_826425813)
  - just like [ASiC](http://www.etsi.org/deliver/etsi_ts/102900_102999/102918/01.03.01_60/ts_102918v010301p.pdf) and BDOC
  - idcrypt claims conformance to [section 2.3.2: OpenDocument Package Extended Producer](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html#__RefHeading__752799_826425813)
  - implementations SHALL be permissive on mimetype handling when opening containers
- Keying information in `META-INF/recipients.xml`, payload file(s) in root
- v0.1 implementation shall re-use elements from [xmlenc W3C draft](https://www.w3.org/2008/xmlsec/Drafts/xmlenc-core-11/) for `META-INF/recipients.xml`
  - in essence same as CDOC 1.0
  - but claims NO conformance to the xmlenc specification. The file SHOULD validate to xmlenc schema but MAY choose not to
  - draft itself must be extended to include non-standard ciphers (ChaCha), see [RFC 6931](https://tools.ietf.org/html/rfc6931)
  - XML SHALL be UTF-8 *only*
- Method for auto-detection of `.cdoc` version:
  - v2.0 has the bytes `PK` as the first two bytes of the file
  - v1.0 has the XML header `<?` or relevant BOM in the first bytes of the file
- packaging of encrypted files SHALL conform to [section 3.4.1](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html#__RefHeading__752813_826425813) of OpenDocument (except everything related to actual keying and encryption process itself)
- initial cipher list shall depend on available implementations in BouncyCastle and OpenSSL
- TODO: re-use CMS for actual payload encapsulation ?
- TODO: encrypted manifest for original mime type and other metadata?

## Requirements for implementations
- implementations SHOULD support Zip64 for files larger than 4GB
  - implementations MUST note in accompanying documentation if they DO NOT support Zip64 

## Client logic when opening a `.bdoc` (or `.asice`) file with encrypted payload:
- if manifest contains a **signed** file with mime type `application/x-cryptodoc`, activate "encrypted payload UI" (decrypt functionality)
 - TODO: nested view from triple wrap?

### Main use case: encrypt then sign via single workflow
 - The recommended end-user flow for making encrypted files
 - Origin authentication via standard XAdES signature inside `.bdoc` ?
  - TODO: make use of authentication certificate by default / "sign" in this context should allow the use of identification/authentication certificate

### Use case: encrypt then stamp (speeding ticket)
 - content is encrypted
 - encrypted content packaged inside .bdoc and sealed by DMS
 - origin authentication via digital e-seal

### Use case: sensitive signature ([triple wrap](https://tools.ietf.org/html/rfc2634#section-1.1))
 - to be implemented not inside format, but with end-user application UX hints for the use case
 - single signed file inside decrypted .cdoc inside a .bdoc to be opened automatically by client software, either inside a new window or with some UI hints that relate it to the verified outer envelope

## libasic
 - Manages the specialized ZIP creation + manifest
 - minimal or no dependencies
   - https://github.com/vrk-kpa/xroad-public/tree/master/src/asic-util/src/main/java/ee/ria/xroad/common/asic
   - https://github.com/open-eid/digidoc4j/tree/master/src/org/digidoc4j/impl/bdoc/asic
   - https://github.com/difi/asic

## Implementation steps
 - command line POC `idcrypt` Q2 2016
 - `qcryptodoc` GUI in Qt Q3 (latest Q4) 2016
