With the introduction of new certificates for the issuance of timestamps and advanced and qualified digital signatures, the size of the signature object will increase slightly. Client implementations must consider this, since the approximate size of the signature must be calculated beforehand. This page will include some numbers which should help to adapt the code accordingly, if necessary.

The numbers show the signature size when using:
a) The current issuing Swisscom Saphir and Diamant CA 2 with the current Timestamp Service TSA 3
b) The upcoming issuing Swisscom Saphir and Diamant CA 4 with the current Timestamp Service TSA 3
c) The upcoming issuing Swisscom Saphir and Diamant CA 4 with the upcoming Timestamp Service TSU 4.1

Both the new issuing CAs and the new Timestamp service have an impact on the size of the signature. 

###  a) Swisscom CA 2 with Timestamp Service Swisscom TSA 3 ###
| Signature Type | Issuing CA | Root CA | Timestamp Service | Signature Size |
| -------------- |:----------:| :------:| ----------------- | -------------- |
| Organization | Saphir CA 2 | Root CA 2 | TSA 3 | 12408 |
| Personal Advanced | Saphir CA 2 | Root CA 2 | TSA 3 | 12765 |
| Personal Qualified | Diamant CA 2 | Root CA 2 | TSA 3 | 12964 |
| Timestamp | TSS CA 2 | Root CA 2 | TSA 3 | 8760 |

### b) Swisscom CA 4 with Timestamp Service Swisscom TSA 3 ###
| Signature Type | Issuing CA | Root CA | Timestamp Service | Signature Size |
| -------------- |:----------:| :------:| ----------------- | -------------- |
| Organization Advanced| Saphir CA 4 | Root CA 4 | TSA 3 | 15020 |
| Organization Qualified | Diamant CA 4 | Root CA 4 | TSA 3 | 15387|
| Personal Advanced | Saphir CA 4 | Root CA 4 | TSA 3 | 15332 _(without step-up)_ |
| Personal Qualified | Diamant CA 4 | Root CA 4 | TSA 3 | 15743 |

### c) Swisscom CA 4 with new Timestamp Service Swisscom TSU 4.1 ###
| Signature Type | Issuing CA | Root CA | Timestamp Service | Signature Size |
| -------------- |:----------:| :------:| ----------------- | -------------- |
| Organization Advanced | Saphir CA 4 | Root CA 4 | TSU 4.1 | 17921 |
| Organization Qualified | Diamant CA 4 | Root CA 4 | TSU 4.1 | 18288 |
| Personal Advanced | Saphir CA 4 | Swisscom Root CA 4 | TSU 4.1 | 18344 |
| Personal Qualified | Diamant CA 4 | Swisscom Root CA 4 | TSU 4.1 | 18644 |
| Timestamp | TSS CA 4.1 | Root CA 4 | TSU 4.1 | 12134 |

Taking as a reference the Swisscom All-In Signing iText samples available under these Github account, the client implementation there estimates a size of 30 000 for CMS signatures and 15 000 for timestamps. These numbers still work with the increased sizes, however it must be considered that the margin is smaller and it's recommended to increase this in the client implementation accordingly.

