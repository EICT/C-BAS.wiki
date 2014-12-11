# C-BAS API methods
C-BAS is fully compliant with GENI Common Federation API version 2. In addition, C-BAS supports following method calls:
``` python
"""
Verifies if given slice credential is valid. If successful, a list of privileges 
embedded in given credential is returned.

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
def delegate_credentials(self, delegetee_cert, issuer_key, privileges_list, expiration, delegatable, certificate, credentials)
```

``` python
def update_credentials_for_member(self, member_urn, certificate, credentials, options)    
```    

