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





# Creation of ABHA Number using Aadhaar OTP


This guide outlines the step-by-step API calls required to create an ABHA number via Aadhaar OTP authentication.

---

## 1. Generate Session Token

**Endpoint:**
```
POST https://dev.abdm.gov.in/api/hiecm/gateway/v3/sessions
```

**Headers:**
- `REQUEST-ID`: Unique UUID
- `TIMESTAMP`: ISO 8601 format
- `X-CM-ID`: `sbx` or `abdm` (based on environment)

**Body:**
```json
{
  "clientId": "{{ClientId}}",
  "clientSecret": "{{ClientSecret}}",
  "grantType": "client_credentials"
}
```

**Response:**  
Returns `accessToken`.

---

## 2. Encrypt Aadhaar Number

**Public Key API:**
```
GET https://abhasbx.abdm.gov.in/abha/api/v3/profile/public/certificate
```

Use the received `publicKey` and the algorithm `RSA/ECB/OAEPWithSHA-1AndMGF1Padding` to encrypt the Aadhaar number. You may use an external tool such as [[DevGlan RSA Encryptor](https://www.devglan.com/online-tools/rsa-encrypt)](https://www.devglan.com/online-tools/rsa-encrypt).

---

## 3. Login via Aadhaar OTP

**Endpoint:**
```
POST {{base_url}}/v3/enrollment/request/otp
```

**Headers:**
- `Authorization`: Bearer `{{accessToken}}`
- `REQUEST-ID`, `TIMESTAMP`

**Body:**
```json
{
  "txnId": "",
  "scope": ["abha-enrol"],
  "loginHint": "aadhaar",
  "loginId": "{{Encrypted Aadhaar}}",
  "otpSystem": "aadhaar"
}
```

**Response:**  
Returns a `txnId`.

---

## 4. (Optional) Resend Aadhaar OTP

**Endpoint:**
```
POST {{base_url}}/v3/enrollment/request/otp
```

Use the same payload as the previous step.

---

## 5. Enrol ABHA (Submit OTP and Mobile)

**Endpoint:**
```
POST {{base_url}}/v3/enrollment/enrol/byAadhar
```

**Headers:**
- `Authorization`: Bearer `{{accessToken}}`
- `REQUEST-ID`, `TIMESTAMP`

**Body:**
```json
{
  "authData": {
    "authMethods": ["otp"],
    "otp": {
      "txnId": "{{txnId}}",
      "otpValue": "{{Encrypted OTP}}",
      "mobile": "{{MobileNumber}}"
    }
  },
  "consent": {
    "code": "abha-enrollment",
    "version": "1.4"
  }
}
```

**Response:**
- ABHA profile details including `ABHANumber`, `phrAddress`, and `tokens`.

---

## ABHA Created Successfully!

You now have an ABHA number created using Aadhaar OTP.

---


# Create ABHA Address


# Download ABHA Card

# Verification of ABHA Address by scan Health Facility QR

# Verification of ABHA Address By OTP

# Verification of ABHA Address of New vs Returning Patients


# ABDM Service

## Class Diagram

```mermaid
classDiagram
    %% Controller Package
    class AbhaRegistrationController {
        +generateSessionToken() ResponseEntity~SessionTokenResponse~
        +getPublicCertificate() ResponseEntity~PublicKeyResponse~
        +requestAadhaarOtp(AadhaarOtpRequest) ResponseEntity~OtpResponse~
        +resendAadhaarOtp(ResendOtpRequest) ResponseEntity~OtpResponse~
        +enrollAbha(AbhaEnrollmentRequest) ResponseEntity~AbhaEnrollmentResponse~
    }

    %% Service Package
    class AbhaRegistrationService {
        <<interface>>
        +generateSessionToken() SessionTokenResponse
        +getPublicCertificate() PublicKeyResponse
        +requestAadhaarOtp(AadhaarOtpRequest) OtpResponse
        +resendAadhaarOtp(ResendOtpRequest) OtpResponse
        +enrollAbha(AbhaEnrollmentRequest) AbhaEnrollmentResponse
    }

    class AbhaRegistrationServiceImpl {
        -authenticationService AuthenticationService
        -encryptionService EncryptionService
        -restTemplate RestTemplate
        -objectMapper ObjectMapper
        -applicationProperties ApplicationProperties
        +generateSessionToken() SessionTokenResponse
        +getPublicCertificate() PublicKeyResponse
        +requestAadhaarOtp(AadhaarOtpRequest) OtpResponse
        +resendAadhaarOtp(ResendOtpRequest) OtpResponse
        +enrollAbha(AbhaEnrollmentRequest) AbhaEnrollmentResponse
    }

    class AuthenticationService {
        <<interface>>
        +generateSessionToken() String
    }

    class AuthenticationServiceImpl {
        -restTemplate RestTemplate
        -objectMapper ObjectMapper
        -applicationProperties ApplicationProperties
        +generateSessionToken() String
    }

    class EncryptionService {
        <<interface>>
        +getPublicKey() String
        +encryptWithPublicKey(data String, publicKey String) String
    }

    class EncryptionServiceImpl {
        -restTemplate RestTemplate
        -objectMapper ObjectMapper
        -applicationProperties ApplicationProperties
        +getPublicKey() String
        +encryptWithPublicKey(data String, publicKey String) String
    }

    %% Model Request Package
    class AadhaarOtpRequest {
        -txnId String
        -scope List~String~
        -loginHint String
        -loginId String
        -otpSystem String
    }

    class ResendOtpRequest {
        -txnId String
        -scope List~String~
        -loginHint String
        -loginId String
        -otpSystem String
    }

    class AbhaEnrollmentRequest {
        -authData AuthData
        -consent Consent
    }

    class AuthData {
        -authMethods List~String~
        -otp OtpData
    }

    class OtpData {
        -txnId String
        -otpValue String
        -mobile String
    }

    class Consent {
        -code String
        -version String
    }

    %% Model Response Package
    class SessionTokenResponse {
        -accessToken String
        -expiresIn Long
        -refreshToken String
        -refreshExpiresIn Long
        -tokenType String
    }

    class PublicKeyResponse {
        -publicKey String
        -keyId String
    }

    class OtpResponse {
        -txnId String
        -status String
        -message String
    }

    class AbhaEnrollmentResponse {
        -abhaNumber String
        -phrAddress String
        -name String
        -gender String
        -yearOfBirth String
        -monthOfBirth String
        -dayOfBirth String
        -mobile String
        -authMethods List~String~
        -accessToken String
        -refreshToken String
    }

    %% Config Package
    class ApplicationProperties {
        -abhaBaseUrl String
        -clientId String
        -clientSecret String
        -sessionEndpoint String
        -publicKeyEndpoint String
        -otpRequestEndpoint String
        -enrollmentEndpoint String
    }

    class RestTemplateConfig {
        +restTemplate() RestTemplate
        +objectMapper() ObjectMapper
    }

    class GlobalExceptionHandler {
        +handleApiException(ApiException) ResponseEntity~ErrorResponse~
        +handleValidationException(ValidationException) ResponseEntity~ErrorResponse~
        +handleGeneralException(Exception) ResponseEntity~ErrorResponse~
    }

    %% Exception Package
    class ApiException {
        -errorCode String
        -errorMessage String
        -httpStatus HttpStatus
    }

    class ValidationException {
        -errors Map~String,String~
    }

    class ErrorResponse {
        -timestamp LocalDateTime
        -status int
        -error String
        -message String
        -path String
    }

    %% Util Package
    class HeaderUtil {
        +generateRequestId()$ String
        +getTimestamp()$ String
        +addCommonHeaders(HttpHeaders)$ HttpHeaders
    }

    class RsaEncryptionUtil {
        +encrypt(data String, publicKey String)$ String
    }

    %% Relationships
    AbhaRegistrationController --> AbhaRegistrationService
    AbhaRegistrationService <|.. AbhaRegistrationServiceImpl
    AbhaRegistrationServiceImpl --> AuthenticationService
    AbhaRegistrationServiceImpl --> EncryptionService
    AuthenticationService <|.. AuthenticationServiceImpl
    EncryptionService <|.. EncryptionServiceImpl

    AbhaRegistrationServiceImpl --> ApplicationProperties
    AuthenticationServiceImpl --> ApplicationProperties
    EncryptionServiceImpl --> ApplicationProperties
    AbhaRegistrationServiceImpl ..> HeaderUtil
    EncryptionServiceImpl ..> RsaEncryptionUtil

    AbhaRegistrationServiceImpl ..> AadhaarOtpRequest
    AbhaRegistrationServiceImpl ..> ResendOtpRequest
    AbhaRegistrationServiceImpl ..> AbhaEnrollmentRequest
    AbhaRegistrationServiceImpl ..> SessionTokenResponse
    AbhaRegistrationServiceImpl ..> PublicKeyResponse
    AbhaRegistrationServiceImpl ..> OtpResponse
    AbhaRegistrationServiceImpl ..> AbhaEnrollmentResponse

    AbhaEnrollmentRequest *-- AuthData
    AuthData *-- OtpData
    AbhaEnrollmentRequest *-- Consent

    RestTemplateConfig ..> ApplicationProperties
    GlobalExceptionHandler ..> ErrorResponse
    GlobalExceptionHandler ..> ApiException
    GlobalExceptionHandler ..> ValidationException
```