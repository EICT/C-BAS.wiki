# C-BAS API methods
C-BAS is fully compliant with GENI Common Federation API version [v2](http://groups.geni.net/geni/wiki/CommonFederationAPIv2). In addition, C-BAS supports following method calls:

## Slice Authority (SA) API methods
``` python
"""
Verifies if given slice credential is valid. If successful, a list of privileges 
embedded in given credential is returned. This method also supports verification 
of delegated credentials.

Arguments:
   creds_to_verify: Slice credentials to be verified in SFA string format.
   cert_to_verify: Slice certificate
   target_urn: Slice URN
   certificate: Certificate of the method calling entity
   credentials: Credentials of the method calling entity

Return:
   If successful, a list of privileges provided by slice credentials in strings format. 
Otherwise, error code and its description is returned.
"""
def verify_credentials(creds_to_verify, cert_to_verify, target_urn, certificate, credentials)
```

``` python
"""
Generates delegated slice credentials. The generated delegated credentials are not stored in the database.

Arguments:
   delegatee_cert: Certificate of delegatee
   issuer_key: Private key of the delegator 
   privileges_list: List of privileges to be delegated. This must be a subset of privileges 
                    embedded in credentials. 
   expiration: Expiry date and time for delegated credentials
   delegatable: Boolean value to indicate if delegated credentials can further be delegated.
   issuer_certificate: Certificate of delegator
   slice_credentials: Slice credentials owned by delegator and to be delegated

Return:
If successful SFA formated delegated credentials    
"""
def delegate_credentials(delegatee_cert, issuer_key, privileges_list, expiration, delegatable, 
                         issuer_certificate, slice_credentials)
```

``` python
"""
Updates project & slice credentials after member certificate is regenerated due to his membership 
renewal or revocation. 
When a member's certificate is renewed, all credentials generated with previous certificate become obsolete. 
With the help of this method, member certificate information in all relevant credentials can be updated. 
This method is not applicable for delegated credentials because they are not stored in SA database.

Arguments:
   member_urn: URN of the member whose certificate information has to be updated in slice and project credentials
   certificate: Certificate of the method calling entity
   credentials: Credentials of the method calling entity
   options: A dictionary containing new member certificate

Return:
   None if successful, otherwise error code.
"""
def update_credentials_for_member(member_urn, certificate, credentials, options)    
```    

## Member Authority (MA) API methods
``` python
"""
Verifies if given certificate is valid and Trusted by this C-BAS instance. It is intended for use 
with login mechanism, e.g., certificate based login in Expedient.

Arguments:
   cert_to_verify: certificate to verify
   certificate: Certificate of the method calling entity
   credentials: Credentials of the method calling entity

Return:
Error message in case of failure.
"""
def verify_certificate(cert_to_verify, certificate, credentials):
```
``` python
"""
Returns an updated Certificate Revocation List (CRL). That must be used in conjunction
with certificate and credential verification process.

Arguments:
   certificate: Certificate of the method calling entity
   credentials: Credentials of the method calling entity

Return:
CRL in PEM format digitally signed by MA
"""
def get_crl(certificate, credentials)
```