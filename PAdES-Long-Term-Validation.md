## PAdES

PAdES (PDF Advanced Electronic Signatures) is a set of restrictions and extensions to PDF making it suitable for Advanced Electronic Signature.

According to the PADES standard:

* the signature is included in a data structure in the PDF as a CMS binary encoded object

If you want to issue a PADES-conform signature with Swisscom's All-In Signing Service:

* the SignatureStandard element must be set correctly in order for AIS to correctly process and embed the corresponding elements which belong in the electronic signature
* the AddRevocationInformation element must be present so the validation information is delivered by the service
* for CMS signatures (both static and on-demand) the type of the AddRevocationInformation is not necessary, since it will automatically match the defined signature standard. 

```
"SignRequest": {
        ...
        "OptionalInputs": {
            ...
            "SignatureType": "urn:ietf:rfc:3369",
            "sc.SignatureStandard" : "PAdES",
            ...
        }
        "AddTimestamp": {
            "@Type": "urn:ietf:rfc:3161"
        },
        "sc.AddRevocationInformation": {}
}
```

## PAdES Long-Term Validation 

According to the PAdES Long-Term standard:

* the Validation Data is the Data necessary to validate an electronic signature: CA Certificate(s), OCSP, CRL
* a LTV (Long-Term Validation) signature is valid after the signing certificate is expired, even after the Validation Data is not available online anymore

In order to ensure the signed PDF is LTV-enabled, all Validation Information must be available in the signed document. 

For the PAdES standard, AIS includes the Validation Information related to the signature as an unauthenticated attribute in the signature object. However, the Validation Information related to the Timestamp is delivered as a separated object in the SignResponse:

```
"SignResponse": {
   "@RequestID": "2020-08-11T11:25:41.145+0200",
   "@Profile": "http://ais.swisscom.ch/1.1",
   "Result": {"ResultMajor": "urn:oasis:names:tc:dss:1.0:resultmajor:Success"},
   "OptionalOutputs": {"sc.RevocationInformation":    {
      "sc.CRLs": {"sc.CRL": "MIIFbT...sgEnCA=="},
      "sc.OCSPs": {"sc.OCSP": "MIIItw...0lUAuO"}
   }},
   "SignatureObject": {"Base64Signature":    {
      "@Type": "urn:ietf:rfc:3369",
      "$": "MII8Fg...CNAVmw="
   }}
}
```
**It must be ensured by the signing application that these information is embedded in the PDF document.**

The OCSPs and CRLs must be included in the document as part of the DSS dictionary object. See PDF specification for further information. 

### References:
https://documents.swisscom.com/product/1000255-Digital_Signing_Service/Documents/Reference_Guide/Reference_Guide-All-in-Signing-Service-en.pdf
https://en.wikipedia.org/wiki/PDF
https://en.wikipedia.org/wiki/PAdES
http://www.etsi.org/deliver/etsi_ts%5C102700_102799%5C10277804%5C01.01.02_60%5Cts_10277804v010102p.pdf


