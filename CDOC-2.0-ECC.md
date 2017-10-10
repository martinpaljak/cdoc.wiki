* DEK (AES256): `59D5C20FB85F56E3E7D99E9055C854F730B172947CFE9AD2B1C0E92D52021942`
* Shared secret (ECDH): `A88D0E6F586FDEAB98E2D833C2CE5F55FB92C1A686FB3EA7D53F307D028946E7F3D95BAA6289963D043B5BD752E36BF1`
* KEK (AES256): `3D61B2438FC2B765FF94A50B7A1A9632D77BD4A58ED3D6FCA932E7EB2F92A3B5`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xenc:EncryptedData
      xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
      xmlns:dsig11="http://www.w3.org/2009/xmldsig11#"
      xmlns:xenc="http://www.w3.org/2001/04/xmlenc#"
      xmlns:xenc11="http://www.w3.org/2009/xmlenc11#">
    <xenc:EncryptionMethod Algorithm="http://www.w3.org/2009/xmlenc11#aes256-gcm"/>
    <ds:KeyInfo>
        <xenc:EncryptedKey Recipient="MÄNNIK,MARI-LIIS,61709210005">
            <xenc:EncryptionMethod Algorithm="http://www.w3.org/2001/04/xmlenc#kw-aes256"/>
            <ds:KeyInfo>
                <xenc:AgreementMethod Algorithm="http://www.w3.org/2009/xmlenc11#ECDH-ES">
                    <xenc11:KeyDerivationMethod Algorithm="http://www.w3.org/2009/xmlenc11#ConcatKDF">
                        <xenc11:ConcatKDFParams
                            AlgorithmID="687474703A2F2F7777772E77332E6F72672F323030312F30342F786D6C656E63236B772D616573323536"
                            PartyUInfo="048CA10E76E4D3D4C3FC78A1AF7C727B58890449BE1D30FEC0268872AB41762A9A1E6434B091003837EFA797567DABAAD50A40BC60487A45D682939F4658243575253DC0FA32AFB6E9FADBFD26E791FF4F5D1D8CABA6BC7B791F0F30508BD67568"
                            PartyVInfo="4DC3844E4E494B2C4D4152492D4C4949532C3631373039323130303035">
                            <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha384"/>
                        </xenc11:ConcatKDFParams>
                    </xenc11:KeyDerivationMethod>
                    <xenc:OriginatorKeyInfo>
                        <ds:KeyValue>
                            <dsig11:ECKeyValue>
                                <dsig11:NamedCurve URI="urn:oid:1.3.132.0.34"/>
                                <dsig11:PublicKey>BIyhDnbk09TD/Hihr3xye1iJBEm+HTD+wCaIcqtBdiqaHmQ0sJEAODfvp5dWfauq1QpAvGBIekXWgpOfRlgkNXUlPcD6Mq+26frb/Sbnkf9PXR2Mq6a8e3kfDzBQi9Z1aA==</dsig11:PublicKey>
                            </dsig11:ECKeyValue>
                        </ds:KeyValue>
                    </xenc:OriginatorKeyInfo>
                    <xenc:RecipientKeyInfo>
                        <ds:X509Data>
                            <ds:X509Certificate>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</ds:X509Certificate>
                        </ds:X509Data>
                    </xenc:RecipientKeyInfo>
                </xenc:AgreementMethod>
            </ds:KeyInfo>
            <xenc:CipherData>
                <xenc:CipherValue>omVkx7+1naybL6qVFrkmOg4QvCeSolazxBlrFYOJ+dRxaCX7mrrpsw==</xenc:CipherValue>
            </xenc:CipherData>
        </xenc:EncryptedKey>
    </ds:KeyInfo>
    <xenc:CipherData>
        <xenc:CipherReference URI="payload.zip"/>
    </xenc:CipherData>
</xenc:EncryptedData>
```