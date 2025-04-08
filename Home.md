# ABDM M1

<h2 style="box-sizing: inherit; font-size: 24px; color: rgba(0, 0, 0, 0.87); font-family: Roboto, Helvetica, Arial, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: 0.15008px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; margin-left: 0px;">M1 Test Cases mapping by Role</h2><div class="raw-html-embed" style="box-sizing: inherit; width: 878px; color: rgba(0, 0, 0, 0.87); font-family: Roboto, Helvetica, Arial, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: 0.15008px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><center style="box-sizing: inherit;">
</center></div>

## Creation of ABHA Number

Applicable To | Private Application | Government Application
-- | -- | --
Using Aadhaar OTP | Mandatory | Mandatory
Using Aadhaar Biometrics | Optional | Mandatory
Using Aadhaar Demographics (Offline) | NA | Mandatory
Using Driving License | Optional | Optional
Create ABHA Address | Mandatory | Mandatory
Download ABHA Card | Mandatory | Mandatory
Profile Update | Optional | Optional

## Verification of ABHA Address

| Applicable To | Private Application | Government Application |
| -- | -- | -- |
| Scan Health Facility QR | Mandatory | Mandatory |
Scan User ABHA QR | Optional | Optional |  
By OTP | Mandatory | Mandatory |  
New vs Returning Patients | Mandatory | Mandatory





## Creation of ABHA Number using Aadhaar OTP

Reference Document : https://sandboxcms.abdm.gov.in/uploads/ABDM_ABHA_V3_AP_Is_SOP_V1_3_4891a3e4a0.pdf

### Create session token

Environment URLs {{base_url}}:

SBX: https://abhasbx.abdm.gov.in/abha/api

Prod: https://abha.abdm.gov.in/api/abha

Note: Base URLs for ABHA Address verification (applicable to section 12 of this document only):

SBX: https://abhasbx.abdm.gov.in/abha/api/v3/phr/web

PROD: https://phr.abdm.gov.in/api/phr/web/v3

1.0 Generate session token

This API generates Session token using client_id and client_secret.

V3 Session:

https://dev.abdm.gov.in/api/hiecm/gateway/v3/sessions

Method: POST

V3 Request Headers: 

REQUEST-ID
TIMESTAMP
X-CM-ID


### Create via Aadhaar OTP

This API accepts encrypted Aadhaar Number and then Generates OTP for Aadhaar linked mobile
number.

V3 URL: {{base_url}}/v3/enrollment/request/otp

V3 Request: POST

V3 Request Headers: 
```
REQUEST-ID
TIMESTAMP
X-CM-ID
```

V3 Request Body:
```JSON

{
 "txnId": "",
 "scope": [
 "abha-enrol"
 ],
 "loginHint": "aadhaar",
 "loginId": "{{Aadhaar_encrypted_Output}}",
 "otpSystem": "aadhaar"
}
```



## Create ABHA Address


## Download ABHA Card

## Verification of ABHA Address by scan Health Facility QR

## Verification of ABHA Address By OTP

## Verification of ABHA Address of New vs Returning Patients