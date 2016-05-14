#### Goals
 - light on resources for processing - no XML wrapping for *data* (but possibly OK for metadata)
 - modern ciphers, modes and key sizes - (256bits, AEAD, incl. non-NIST like Camellia, ChaCha etc)
 - flexibility and "freedom" in algorithm selection without changing format specification
 - usable and meaningful without an eID as well
 - format (and client software) must support use cases from e-government scenarios
 - possible ease of integration with existing software/solutions considered a plus
 

# **CDOC v2**
- mime type: `application/x-digidoc`, extension `.cdoc`
- based on [OpenDocument v1.2 packages](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html), conforming to [OpenDocument Extended Package](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html#__RefHeading__752793_826425813)
  - just like [ASiC](http://www.etsi.org/deliver/etsi_ts/102900_102999/102918/01.03.01_60/ts_102918v010301p.pdf)
  - idcrypt claims conformance to [section 2.3.2: OpenDocument Package Extended Producer](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html#__RefHeading__752799_826425813)
- Keying information in `META-INF/recipients.xml`, payload file(s) in root
  - TODO: how to handle multiple files
- v0.1 implementation shall re-use elements from [xmlenc W3C draft](https://www.w3.org/2008/xmlsec/Drafts/xmlenc-core-11/) for `META-INF/recipients.xml`
  - but claims NO conformance to the xmlenc specification
  - draft must be "extended" to include non-standard ciphers
- Supports auto-detection of `.cdoc` version:
  - v2.0 has the bytes `PK` as the first bytes of the file
  - v1.0 has the XML header `<?xml` or relevant BOM in the first bytes of the file
- packaging of encrypted files shall conform to [section 3.4.1](https://docs.oasis-open.org/office/v1.2/os/OpenDocument-v1.2-os-part3.html#__RefHeading__752813_826425813) of OpenDocument (except everything related to actual keying and encryption process
- re-use CMS (ASN.1 lengths) for actual payload format ?
- original cipher list shall depend on available implementations in BouncyCastle and OpenSSL

## Client logic when opening a `.bdoc` (or .asice) file with encrypted payload:
- if manifest contains a (**signed**) file with mime type `application/x-ee.encrypted`, activate "encrypted payload UI" (decrypt functionality)

### Main use case: encrypt then sign via single workflow
 - Origin authentication via standard XAdES signature inside `.asice`
 - Can re-use manifest parsing code from digidoc4j ? https://github.com/open-eid/digidoc4j/tree/master/src/org/digidoc4j/impl/bdoc/manifest

### Sign then encrypt use case:
 - No authenticated origin information available
 - No point on zip-within-zip-within-zip
