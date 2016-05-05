#### IdP metadata - https://upaya-idp-dev.18f.gov/api/saml/metadata
```
<?xml version="1.0"?>
<EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata" xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion" ID="_b0e454a0-2ffb-0132-36d4-6c40088ec1f6" entityID="https://upaya-idp-dev.18f.gov/api/saml">
  <Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
<SignedInfo>
<CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
<SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256"/>
<Reference URI="#_b0e454a0-2ffb-0132-36d4-6c40088ec1f6">
<Transforms>
<Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature"/>
<Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#"/>
</Transforms>
<DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256"/>
<DigestValue>WpIgMMI9OVtflD/ONRkILzQpi3qchdKuvwxtg2d9TSc=</DigestValue>
</Reference>
</SignedInfo>
<SignatureValue>MldZECzUm6yKY4kLuhpk1E0Q1lujMDeltAkC0V20t2OikkTrGJEE4E2WZuL5f4Dt
20t4ss7ibliFs6JbTnZ5zAM5eozX+yHIHQYsymlagB2o5GQ5teFddH9W4fy2lsz5
DNvVJxYNw7AvNG9tBkPmX+7XzeN/mhDHopNH0VvrVW/rqZWdM70GMEEVeWMY526I
f0GaCbv0BZyYqZJHe4Ur9s2VYPGjCiln84Mjl2ZkojUkVHTyqw5HlTA4x3JoeXZ2
VHNUDXEfXd8wQiLZU6kufc8AXrYJDapPfjVZhRkPlKl6gY8KZAM0Qb6OisA0zKhP
0N8RGh3CSED4K4YaY7KCLQ==</SignatureValue>
<KeyInfo>
<X509Data>
<X509Certificate>MIIHSDCCBjCgAwIBAgIEU0M7wzANBgkqhkiG9w0BAQsFADCBhzELMAkGA1UEBhMC
VVMxGDAWBgNVBAoTD1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVu
dCBvZiBIb21lbGFuZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBB
dXRob3JpdGllczEQMA4GA1UECxMHREhTIENBNDAeFw0xNDEwMzExMzI4MjlaFw0x
NzEwMzExMzU4MjlaMIGeMQswCQYDVQQGEwJVUzEYMBYGA1UEChMPVS5TLiBHb3Zl
cm5tZW50MSgwJgYDVQQLEx9EZXBhcnRtZW50IG9mIEhvbWVsYW5kIFNlY3VyaXR5
MQ4wDAYDVQQLEwVVU0NJUzEQMA4GA1UECxMHRGV2aWNlczEpMCcGA1UEAxMgVVND
SVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVyIElEUDIwggEiMA0GCSqGSIb3DQEBAQUA
A4IBDwAwggEKAoIBAQDW/y4KR0psspYAa0ZPnjhHtsWTfHGNmJwKufKwVmCbI93V
JDO4f+JMA/OLpkTDnAzXC59pyPc4g+L1CsPIlrlbr+gaHaM2qw8Fc2PWeQsrgJp5
eaX5+fKgVo+8F5Kv3gr/ZXGDhcto4oom/Yppa/DVw2uvW/YEF/UY5dFNNLZbDNaU
iy8kg77xl25hhCjZI9XkK+y6q2AhZZp0+WF6NCtBNW3H8mJvOQtNeGFqXnVE16j8
ehGmv+10jInoTs81WBbNi+XeN6JpZZEiKgewexsHx+uGASeJU1202HCkWkRHjYnc
9I2K40+5vMupkKxzK52Ir7PFlLk+bMkZ6g11uPWfAgMBAAGjggOhMIIDnTAOBgNV
HQ8BAf8EBAMCBaAwFwYDVR0gBBAwDjAMBgpghkgBZQMCAQMIMIIBGwYIKwYBBQUH
AQEEggENMIIBCTA0BggrBgEFBQcwAoYoaHR0cDovL3BraS5kaW1jLmRocy5nb3Yv
ZGhzY2FfZWVfYWlhLnA3YzCBqgYIKwYBBQUHMAKGgZ1sZGFwOi8vbGRhcDAxLmRp
bWMuZGhzLmdvdi9vdT1ESFMlMjBDQTQsb3U9Q2VydGlmaWNhdGlvbiUyMEF1dGhv
cml0aWVzLG91PURlcGFydG1lbnQlMjBvZiUyMEhvbWVsYW5kJTIwU2VjdXJpdHks
bz1VLlMuJTIwR292ZXJubWVudCxjPVVTP2NBQ2VydGlmaWNhdGU7YmluYXJ5MCQG
CCsGAQUFBzABhhhodHRwOi8vb2NzcC5kaW1jLmRocy5nb3YwEwYDVR0lBAwwCgYI
KwYBBQUHAwEwTAYDVR0RBEUwQ4IgVVNDSVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVy
IElEUDKCH215QWNjb3VudC1wcmVwcm9kLnVzY2lzLmRocy5nb3YwggGTBgNVHR8E
ggGKMIIBhjCCAVegggFToIIBT6SBnDCBmTELMAkGA1UEBhMCVVMxGDAWBgNVBAoT
D1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVudCBvZiBIb21lbGFu
ZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBBdXRob3JpdGllczEQ
MA4GA1UECxMHREhTIENBNDEQMA4GA1UEAxMHQ1JMMjk5NIaBrWxkYXA6Ly9sZGFw
MDEuZGltYy5kaHMuZ292L2NuPUNSTDI5OTQsb3U9REhTJTIwQ0E0LG91PUNlcnRp
ZmljYXRpb24lMjBBdXRob3JpdGllcyxvdT1EZXBhcnRtZW50JTIwb2YlMjBIb21l
bGFuZCUyMFNlY3VyaXR5LG89VS5TLiUyMEdvdmVybm1lbnQsYz1VUz9jZXJ0aWZp
Y2F0ZVJldm9jYXRpb25MaXN0MCmgJ6AlhiNodHRwOi8vcGtpLmRpbWMuZGhzLmdv
di9ESFNfQ0ExLmNybDAfBgNVHSMEGDAWgBTxJDE2WMOMO9Xp58X2EzImnavTqTAd
BgNVHQ4EFgQU6fPM2SaaW4mzyTWzgAsEj6Dlg7cwGQYJKoZIhvZ9B0EABAwwChsE
VjguMQMCA6gwDQYJKoZIhvcNAQELBQADggEBALYFOlC/D8RUnWSISp8QGzuC0oql
B+tJAH784mcoVPwQBMnBulOhEAXjyYrJK+eIoy5D0Icg19Ig9Z1jBxl93PsSDesk
/nHWECiZYqqa4M6YPQk7f7oYIeB1wRJLvpz0Ol7PcZ+MN9nro49pjT+lcpyONIx0
OjrxsoTrSBfJwheO4LvhSWHdGX3Ab81Kqewysi9A0mod+CTaUM0knys9xtig1Xcn
Ft/0BU0E8JMsAWDpDlHzvzyxxOeYJlUnvXR4eKbU6YhwEC4Zb77Ia/k/TtAtPzfc
DuNlbd8nTgeBl2DC5kL/yALOifdm3i4TE1yGW6VrGHAZDZ/jnX2/sxR1mIQ=</X509Certificate>
</X509Data>
</KeyInfo>
</Signature><IDPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <KeyDescriptor use="signing">
      <KeyInfo xmlns="http://www.w3.org/2000/09/xmldsig#">
        <X509Data>
          <X509Certificate>
MIIHSDCCBjCgAwIBAgIEU0M7wzANBgkqhkiG9w0BAQsFADCBhzELMAkGA1UEBhMC
VVMxGDAWBgNVBAoTD1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVu
dCBvZiBIb21lbGFuZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBB
dXRob3JpdGllczEQMA4GA1UECxMHREhTIENBNDAeFw0xNDEwMzExMzI4MjlaFw0x
NzEwMzExMzU4MjlaMIGeMQswCQYDVQQGEwJVUzEYMBYGA1UEChMPVS5TLiBHb3Zl
cm5tZW50MSgwJgYDVQQLEx9EZXBhcnRtZW50IG9mIEhvbWVsYW5kIFNlY3VyaXR5
MQ4wDAYDVQQLEwVVU0NJUzEQMA4GA1UECxMHRGV2aWNlczEpMCcGA1UEAxMgVVND
SVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVyIElEUDIwggEiMA0GCSqGSIb3DQEBAQUA
A4IBDwAwggEKAoIBAQDW/y4KR0psspYAa0ZPnjhHtsWTfHGNmJwKufKwVmCbI93V
JDO4f+JMA/OLpkTDnAzXC59pyPc4g+L1CsPIlrlbr+gaHaM2qw8Fc2PWeQsrgJp5
eaX5+fKgVo+8F5Kv3gr/ZXGDhcto4oom/Yppa/DVw2uvW/YEF/UY5dFNNLZbDNaU
iy8kg77xl25hhCjZI9XkK+y6q2AhZZp0+WF6NCtBNW3H8mJvOQtNeGFqXnVE16j8
ehGmv+10jInoTs81WBbNi+XeN6JpZZEiKgewexsHx+uGASeJU1202HCkWkRHjYnc
9I2K40+5vMupkKxzK52Ir7PFlLk+bMkZ6g11uPWfAgMBAAGjggOhMIIDnTAOBgNV
HQ8BAf8EBAMCBaAwFwYDVR0gBBAwDjAMBgpghkgBZQMCAQMIMIIBGwYIKwYBBQUH
AQEEggENMIIBCTA0BggrBgEFBQcwAoYoaHR0cDovL3BraS5kaW1jLmRocy5nb3Yv
ZGhzY2FfZWVfYWlhLnA3YzCBqgYIKwYBBQUHMAKGgZ1sZGFwOi8vbGRhcDAxLmRp
bWMuZGhzLmdvdi9vdT1ESFMlMjBDQTQsb3U9Q2VydGlmaWNhdGlvbiUyMEF1dGhv
cml0aWVzLG91PURlcGFydG1lbnQlMjBvZiUyMEhvbWVsYW5kJTIwU2VjdXJpdHks
bz1VLlMuJTIwR292ZXJubWVudCxjPVVTP2NBQ2VydGlmaWNhdGU7YmluYXJ5MCQG
CCsGAQUFBzABhhhodHRwOi8vb2NzcC5kaW1jLmRocy5nb3YwEwYDVR0lBAwwCgYI
KwYBBQUHAwEwTAYDVR0RBEUwQ4IgVVNDSVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVy
IElEUDKCH215QWNjb3VudC1wcmVwcm9kLnVzY2lzLmRocy5nb3YwggGTBgNVHR8E
ggGKMIIBhjCCAVegggFToIIBT6SBnDCBmTELMAkGA1UEBhMCVVMxGDAWBgNVBAoT
D1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVudCBvZiBIb21lbGFu
ZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBBdXRob3JpdGllczEQ
MA4GA1UECxMHREhTIENBNDEQMA4GA1UEAxMHQ1JMMjk5NIaBrWxkYXA6Ly9sZGFw
MDEuZGltYy5kaHMuZ292L2NuPUNSTDI5OTQsb3U9REhTJTIwQ0E0LG91PUNlcnRp
ZmljYXRpb24lMjBBdXRob3JpdGllcyxvdT1EZXBhcnRtZW50JTIwb2YlMjBIb21l
bGFuZCUyMFNlY3VyaXR5LG89VS5TLiUyMEdvdmVybm1lbnQsYz1VUz9jZXJ0aWZp
Y2F0ZVJldm9jYXRpb25MaXN0MCmgJ6AlhiNodHRwOi8vcGtpLmRpbWMuZGhzLmdv
di9ESFNfQ0ExLmNybDAfBgNVHSMEGDAWgBTxJDE2WMOMO9Xp58X2EzImnavTqTAd
BgNVHQ4EFgQU6fPM2SaaW4mzyTWzgAsEj6Dlg7cwGQYJKoZIhvZ9B0EABAwwChsE
VjguMQMCA6gwDQYJKoZIhvcNAQELBQADggEBALYFOlC/D8RUnWSISp8QGzuC0oql
B+tJAH784mcoVPwQBMnBulOhEAXjyYrJK+eIoy5D0Icg19Ig9Z1jBxl93PsSDesk
/nHWECiZYqqa4M6YPQk7f7oYIeB1wRJLvpz0Ol7PcZ+MN9nro49pjT+lcpyONIx0
OjrxsoTrSBfJwheO4LvhSWHdGX3Ab81Kqewysi9A0mod+CTaUM0knys9xtig1Xcn
Ft/0BU0E8JMsAWDpDlHzvzyxxOeYJlUnvXR4eKbU6YhwEC4Zb77Ia/k/TtAtPzfc
DuNlbd8nTgeBl2DC5kL/yALOifdm3i4TE1yGW6VrGHAZDZ/jnX2/sxR1mIQ=

</X509Certificate>
        </X509Data>
      </KeyInfo>
    </KeyDescriptor>
    <SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST" Location="https://upaya-idp-dev.18f.gov/api/saml/logout"/>
    <NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:persistent</NameIDFormat>
    <NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:emailAddress</NameIDFormat>
    <SingleSignOnService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect" Location="https://upaya-idp-dev.18f.gov/api/saml/auth"/>
    <saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent" Name="" FriendlyName="uuid"/>
    <saml:Attribute NameFormat="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress" Name="" FriendlyName="email"/>
    <saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri" Name="" FriendlyName="mobile"/>
  </IDPSSODescriptor>
  <AttributeAuthorityDescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <KeyDescriptor use="signing">
      <KeyInfo xmlns="http://www.w3.org/2000/09/xmldsig#">
        <X509Data>
          <X509Certificate>
MIIHSDCCBjCgAwIBAgIEU0M7wzANBgkqhkiG9w0BAQsFADCBhzELMAkGA1UEBhMC
VVMxGDAWBgNVBAoTD1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVu
dCBvZiBIb21lbGFuZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBB
dXRob3JpdGllczEQMA4GA1UECxMHREhTIENBNDAeFw0xNDEwMzExMzI4MjlaFw0x
NzEwMzExMzU4MjlaMIGeMQswCQYDVQQGEwJVUzEYMBYGA1UEChMPVS5TLiBHb3Zl
cm5tZW50MSgwJgYDVQQLEx9EZXBhcnRtZW50IG9mIEhvbWVsYW5kIFNlY3VyaXR5
MQ4wDAYDVQQLEwVVU0NJUzEQMA4GA1UECxMHRGV2aWNlczEpMCcGA1UEAxMgVVND
SVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVyIElEUDIwggEiMA0GCSqGSIb3DQEBAQUA
A4IBDwAwggEKAoIBAQDW/y4KR0psspYAa0ZPnjhHtsWTfHGNmJwKufKwVmCbI93V
JDO4f+JMA/OLpkTDnAzXC59pyPc4g+L1CsPIlrlbr+gaHaM2qw8Fc2PWeQsrgJp5
eaX5+fKgVo+8F5Kv3gr/ZXGDhcto4oom/Yppa/DVw2uvW/YEF/UY5dFNNLZbDNaU
iy8kg77xl25hhCjZI9XkK+y6q2AhZZp0+WF6NCtBNW3H8mJvOQtNeGFqXnVE16j8
ehGmv+10jInoTs81WBbNi+XeN6JpZZEiKgewexsHx+uGASeJU1202HCkWkRHjYnc
9I2K40+5vMupkKxzK52Ir7PFlLk+bMkZ6g11uPWfAgMBAAGjggOhMIIDnTAOBgNV
HQ8BAf8EBAMCBaAwFwYDVR0gBBAwDjAMBgpghkgBZQMCAQMIMIIBGwYIKwYBBQUH
AQEEggENMIIBCTA0BggrBgEFBQcwAoYoaHR0cDovL3BraS5kaW1jLmRocy5nb3Yv
ZGhzY2FfZWVfYWlhLnA3YzCBqgYIKwYBBQUHMAKGgZ1sZGFwOi8vbGRhcDAxLmRp
bWMuZGhzLmdvdi9vdT1ESFMlMjBDQTQsb3U9Q2VydGlmaWNhdGlvbiUyMEF1dGhv
cml0aWVzLG91PURlcGFydG1lbnQlMjBvZiUyMEhvbWVsYW5kJTIwU2VjdXJpdHks
bz1VLlMuJTIwR292ZXJubWVudCxjPVVTP2NBQ2VydGlmaWNhdGU7YmluYXJ5MCQG
CCsGAQUFBzABhhhodHRwOi8vb2NzcC5kaW1jLmRocy5nb3YwEwYDVR0lBAwwCgYI
KwYBBQUHAwEwTAYDVR0RBEUwQ4IgVVNDSVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVy
IElEUDKCH215QWNjb3VudC1wcmVwcm9kLnVzY2lzLmRocy5nb3YwggGTBgNVHR8E
ggGKMIIBhjCCAVegggFToIIBT6SBnDCBmTELMAkGA1UEBhMCVVMxGDAWBgNVBAoT
D1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVudCBvZiBIb21lbGFu
ZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBBdXRob3JpdGllczEQ
MA4GA1UECxMHREhTIENBNDEQMA4GA1UEAxMHQ1JMMjk5NIaBrWxkYXA6Ly9sZGFw
MDEuZGltYy5kaHMuZ292L2NuPUNSTDI5OTQsb3U9REhTJTIwQ0E0LG91PUNlcnRp
ZmljYXRpb24lMjBBdXRob3JpdGllcyxvdT1EZXBhcnRtZW50JTIwb2YlMjBIb21l
bGFuZCUyMFNlY3VyaXR5LG89VS5TLiUyMEdvdmVybm1lbnQsYz1VUz9jZXJ0aWZp
Y2F0ZVJldm9jYXRpb25MaXN0MCmgJ6AlhiNodHRwOi8vcGtpLmRpbWMuZGhzLmdv
di9ESFNfQ0ExLmNybDAfBgNVHSMEGDAWgBTxJDE2WMOMO9Xp58X2EzImnavTqTAd
BgNVHQ4EFgQU6fPM2SaaW4mzyTWzgAsEj6Dlg7cwGQYJKoZIhvZ9B0EABAwwChsE
VjguMQMCA6gwDQYJKoZIhvcNAQELBQADggEBALYFOlC/D8RUnWSISp8QGzuC0oql
B+tJAH784mcoVPwQBMnBulOhEAXjyYrJK+eIoy5D0Icg19Ig9Z1jBxl93PsSDesk
/nHWECiZYqqa4M6YPQk7f7oYIeB1wRJLvpz0Ol7PcZ+MN9nro49pjT+lcpyONIx0
OjrxsoTrSBfJwheO4LvhSWHdGX3Ab81Kqewysi9A0mod+CTaUM0knys9xtig1Xcn
Ft/0BU0E8JMsAWDpDlHzvzyxxOeYJlUnvXR4eKbU6YhwEC4Zb77Ia/k/TtAtPzfc
DuNlbd8nTgeBl2DC5kL/yALOifdm3i4TE1yGW6VrGHAZDZ/jnX2/sxR1mIQ=

</X509Certificate>
        </X509Data>
      </KeyInfo>
    </KeyDescriptor>
    <Organization>
      <OrganizationName xml:lang="en">18F</OrganizationName>
      <OrganizationDisplayName xml:lang="en">18F</OrganizationDisplayName>
      <OrganizationURL xml:lang="en">http://18f.gsa.gov</OrganizationURL>
    </Organization>
    <ContactPerson contactType="technical"/>
    <AttributeService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect" Location="https://upaya-idp-dev.18f.gov/api/saml/attributes"/>
    <NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:persistent</NameIDFormat>
    <NameIDFormat>urn:oasis:names:tc:SAML:2.0:nameid-format:emailAddress</NameIDFormat>
    <saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent" Name="" FriendlyName="uuid"/>
    <saml:Attribute NameFormat="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress" Name="" FriendlyName="email"/>
    <saml:Attribute NameFormat="urn:oasis:names:tc:SAML:2.0:attrname-format:uri" Name="" FriendlyName="mobile"/>
  </AttributeAuthorityDescriptor>
  <Organization>
    <OrganizationName xml:lang="en">18F</OrganizationName>
    <OrganizationDisplayName xml:lang="en">18F</OrganizationDisplayName>
    <OrganizationURL xml:lang="en">http://18f.gsa.gov</OrganizationURL>
  </Organization>
  <ContactPerson contactType="technical"/>
</EntityDescriptor>

```

### SP metadata - https://upaya-idp-dev.18f.gov/users/auth/saml/metadata
```
<?xml version='1.0' encoding='UTF-8'?>
<md:EntityDescriptor xmlns:md='urn:oasis:names:tc:SAML:2.0:metadata' entityID='https://upaya-idp-dev.18f.gov/users/auth/saml'>
 <md:SPSSODescriptor protocolSupportEnumeration='urn:oasis:names:tc:SAML:2.0:protocol' AuthnRequestsSigned='true' WantAssertionsSigned='true'>
  <md:NameIDFormat>
   urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress
  </md:NameIDFormat>
  <md:AssertionConsumerService Binding='urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST' Location='https://upaya-idp-dev.18f.gov/users/auth/saml/callback' isDefault='true' index='0'/>
  <md:KeyDescriptor use='signing'>
   <ds:KeyInfo xmlns:ds='http://www.w3.org/2000/09/xmldsig#'>
    <ds:X509Data>
     <ds:X509Certificate>
      MIIHSDCCBjCgAwIBAgIEU0M7wzANBgkqhkiG9w0BAQsFADCBhzELMAkGA1UEBhMCVVMxGDAWBgNVBAoTD1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVudCBvZiBIb21lbGFuZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBBdXRob3JpdGllczEQMA4GA1UECxMHREhTIENBNDAeFw0xNDEwMzExMzI4MjlaFw0xNzEwMzExMzU4MjlaMIGeMQswCQYDVQQGEwJVUzEYMBYGA1UEChMPVS5TLiBHb3Zlcm5tZW50MSgwJgYDVQQLEx9EZXBhcnRtZW50IG9mIEhvbWVsYW5kIFNlY3VyaXR5MQ4wDAYDVQQLEwVVU0NJUzEQMA4GA1UECxMHRGV2aWNlczEpMCcGA1UEAxMgVVNDSVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVyIElEUDIwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQDW/y4KR0psspYAa0ZPnjhHtsWTfHGNmJwKufKwVmCbI93VJDO4f+JMA/OLpkTDnAzXC59pyPc4g+L1CsPIlrlbr+gaHaM2qw8Fc2PWeQsrgJp5eaX5+fKgVo+8F5Kv3gr/ZXGDhcto4oom/Yppa/DVw2uvW/YEF/UY5dFNNLZbDNaUiy8kg77xl25hhCjZI9XkK+y6q2AhZZp0+WF6NCtBNW3H8mJvOQtNeGFqXnVE16j8ehGmv+10jInoTs81WBbNi+XeN6JpZZEiKgewexsHx+uGASeJU1202HCkWkRHjYnc9I2K40+5vMupkKxzK52Ir7PFlLk+bMkZ6g11uPWfAgMBAAGjggOhMIIDnTAOBgNVHQ8BAf8EBAMCBaAwFwYDVR0gBBAwDjAMBgpghkgBZQMCAQMIMIIBGwYIKwYBBQUHAQEEggENMIIBCTA0BggrBgEFBQcwAoYoaHR0cDovL3BraS5kaW1jLmRocy5nb3YvZGhzY2FfZWVfYWlhLnA3YzCBqgYIKwYBBQUHMAKGgZ1sZGFwOi8vbGRhcDAxLmRpbWMuZGhzLmdvdi9vdT1ESFMlMjBDQTQsb3U9Q2VydGlmaWNhdGlvbiUyMEF1dGhvcml0aWVzLG91PURlcGFydG1lbnQlMjBvZiUyMEhvbWVsYW5kJTIwU2VjdXJpdHksbz1VLlMuJTIwR292ZXJubWVudCxjPVVTP2NBQ2VydGlmaWNhdGU7YmluYXJ5MCQGCCsGAQUFBzABhhhodHRwOi8vb2NzcC5kaW1jLmRocy5nb3YwEwYDVR0lBAwwCgYIKwYBBQUHAwEwTAYDVR0RBEUwQ4IgVVNDSVMgSUNBTSBQcmVwcm9kIEN1c3RvbWVyIElEUDKCH215QWNjb3VudC1wcmVwcm9kLnVzY2lzLmRocy5nb3YwggGTBgNVHR8EggGKMIIBhjCCAVegggFToIIBT6SBnDCBmTELMAkGA1UEBhMCVVMxGDAWBgNVBAoTD1UuUy4gR292ZXJubWVudDEoMCYGA1UECxMfRGVwYXJ0bWVudCBvZiBIb21lbGFuZCBTZWN1cml0eTEiMCAGA1UECxMZQ2VydGlmaWNhdGlvbiBBdXRob3JpdGllczEQMA4GA1UECxMHREhTIENBNDEQMA4GA1UEAxMHQ1JMMjk5NIaBrWxkYXA6Ly9sZGFwMDEuZGltYy5kaHMuZ292L2NuPUNSTDI5OTQsb3U9REhTJTIwQ0E0LG91PUNlcnRpZmljYXRpb24lMjBBdXRob3JpdGllcyxvdT1EZXBhcnRtZW50JTIwb2YlMjBIb21lbGFuZCUyMFNlY3VyaXR5LG89VS5TLiUyMEdvdmVybm1lbnQsYz1VUz9jZXJ0aWZpY2F0ZVJldm9jYXRpb25MaXN0MCmgJ6AlhiNodHRwOi8vcGtpLmRpbWMuZGhzLmdvdi9ESFNfQ0ExLmNybDAfBgNVHSMEGDAWgBTxJDE2WMOMO9Xp58X2EzImnavTqTAdBgNVHQ4EFgQU6fPM2SaaW4mzyTWzgAsEj6Dlg7cwGQYJKoZIhvZ9B0EABAwwChsEVjguMQMCA6gwDQYJKoZIhvcNAQELBQADggEBALYFOlC/D8RUnWSISp8QGzuC0oqlB+tJAH784mcoVPwQBMnBulOhEAXjyYrJK+eIoy5D0Icg19Ig9Z1jBxl93PsSDesk/nHWECiZYqqa4M6YPQk7f7oYIeB1wRJLvpz0Ol7PcZ+MN9nro49pjT+lcpyONIx0OjrxsoTrSBfJwheO4LvhSWHdGX3Ab81Kqewysi9A0mod+CTaUM0knys9xtig1XcnFt/0BU0E8JMsAWDpDlHzvzyxxOeYJlUnvXR4eKbU6YhwEC4Zb77Ia/k/TtAtPzfcDuNlbd8nTgeBl2DC5kL/yALOifdm3i4TE1yGW6VrGHAZDZ/jnX2/sxR1mIQ=
     </ds:X509Certificate>
    </ds:X509Data>
   </ds:KeyInfo>
  </md:KeyDescriptor>
 </md:SPSSODescriptor>
</md:EntityDescriptor>
```