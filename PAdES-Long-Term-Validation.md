_**PAdES**_ (PDF Advanced Electronic Signatures) is a set of restrictions and extensions to PDF making it suitable for Electronic Signatures.

* The signature is included in a data structure in the PDF as a CMS binary encoded object

* _**Validation Data**_ is the data necessary to validate an electronic signature: CA Certificate(s), OCSP, CRL

* A _**LTV (Long-Term Validation)**_ signature is valid after the signing certificate is expired, even after the Validation Data is not available online anymore

**To issue a PADES-LTV-conform signature with Swisscom's All-In Signing Service:**

* the _**SignatureStandard**_ element must be set to _**PAdES**_ in order for AIS to correctly process and embed in the signature object the corresponding attributes as defined by the standard
* the _**AddTimestampp**_ element must be present, in order for the timestamp to be included in the signature
* the _**AddRevocationInformation**_ element must be present so the validation information is delivered by the service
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

**To ensure your signed PDF is LTV-enabled:**

You must ensure that the Validation Information is included in the document. Considerations:

* For PAdES signatures, the Validation Information is embedded in the signature object as an unauthenticated attribute 
* However: the timestamp validation information must also be available in the document
* Since the timestamp is a CAdES signature, its validation information is delivered as a separated object in the _**OptionalOutputs**_ element
* It's up to the signing application (i.e. the one invoking the service) to embed these validation information in the PDF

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

The delivered OCSPs and CRLs must be included in the DSS dictionary object. See PDF specification for further information. 

### How do you check this with Adobe Reader? 

Open the signed PDF with Adobe. Now a couple of clicks:

1. Signature Panel -> Signatures -> right-click on the Signature -> Show Signature Properties
2. Signature Properties -> Advanced Properties -> Timestamp Authority -> Show Certificate 
3. Certificate Viewer -> go to tab "Revocation". 

There you must read something like the following:
_The selected certificate is considered valid because it has not been revoked as verified using the Online Certificate Status Protocol (OCSP) response that was **embedded in the document**._

### References:

https://documents.swisscom.com/product/1000255-Digital_Signing_Service/Documents/Reference_Guide/Reference_Guide-All-in-Signing-Service-en.pdf

https://en.wikipedia.org/wiki/PDF

https://en.wikipedia.org/wiki/PAdES

http://www.etsi.org/deliver/etsi_ts%5C102700_102799%5C10277804%5C01.01.02_60%5Cts_10277804v010102p.pdf


