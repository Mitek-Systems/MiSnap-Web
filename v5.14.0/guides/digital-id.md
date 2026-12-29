# Digital ID Guide

Use `mitekScienceSDK.digitalId` with your backend and the Mobile Verify Digital Identity session API.

## Overview

1. Create a Digital ID session in the browser (license + providers JSON).
2. Select a provider, collect any required user data, and build an encrypted Start Flow `payload`.
3. Your backend starts the session with Mobile Verify, then polls until a terminal status.
4. On `Completed`, your backend fetches userinfo.

## Create and use a session

```javascript
const session = await mitekScienceSDK.digitalId.create({
  license: "your-license-string",
  // `{ "providers": [ ... ] }` from Mobile Verify
  providers: providersJsonText,
  // Optional path to SDK assets (default: `./mitekSDK/`).
  mitekSDKPath: "./mitekSDK/",
  // Required when a Web-eligible provider supports Redirect flow.
  redirectUri: "https://your.app/callback",
});

// Filter for Web-supported providers.
const providers = session.filterProviders(); 
// Or narrow by country.
const countryProviders = session.filterProviders(["se", "no"]);
// Get supported countries.
const countries = session.getCountries();
// Or get countries for a subset of providers.
const providerCountries = session.getCountries(countryProviders);
// Get a specific provider.
const provider = session.getProvider("your-provider-id");

// Validate userData against a provider's userDataRequirements.
if (provider?.userDataRequirements) {
  const validation = session.validateUserData(provider.id, userData);
  if (!validation.valid) {
    // Flat errors: required / dependentRequired.
    // Branch errors: validation.oneOf?.[i]?.errors / validation.anyOf?.[j]?.errors
    return;
  }
  // Optional: validation.satisfiedOneOf / validation.satisfiedAnyOf
  userData = validation.userData;
}

// Build the Start Flow request payload.
const { payload } = await session.buildStartFlowPayload({
  providerId: provider.id,
  userData,
});

// Your backend sends Start Flow to Mobile Verify. `payload` is required.
// The other fields are optional.
const startFlowBody = {
  payload,
  // Minimum LoA for the session. See `provider.loa` for supported values.
  // requestedLoa: "Substantial",
  // Claim keys from `provider.availableClaims`.
  // requestedClaims: ["given_name", "family_name", "birthdate"],
  // Echoed in Start Flow and userinfo responses when supplied.
  // customerReferenceId: "ORDER-12345",
};
```

## Errors

Any errors will throw `MitekDigitalIdError` (`extends Error`) with a stable `code`. Branch on `code` (or use `instanceof mitekScienceSDK.digitalId.MitekDigitalIdError`). Do not parse or rely on `message`.

| Code | Situation | Typical message |
|------|-----------|-----------------|
| `LICENSE_REQUIRED` | Missing license | `license is required` |
| `LICENSE_INVALID` | Invalid license | `license is not valid (...)` |
| `MISSING_PROVIDERS` | `providers` not a string | `providers must be a JSON string` |
| `INVALID_PROVIDERS` | Providers JSON missing, malformed, or `userDataRequirements` structurally invalid | `providers JSON is invalid` |
| `UNKNOWN_PROVIDER` | Unknown provider id | `unknown providerId "..."` |
| `MISSING_REDIRECT_URI` | A Web-eligible Redirect provider in the list and `redirectUri` missing at `create` | `redirectUri is required when Web provider flowTypes include "Redirect"` |
| `INVALID_REDIRECT_URI` | `redirectUri` is not a valid http(s) URL | `redirectUri must be a valid URL` |
| `INVALID_USER_DATA` | Invalid user data | `userData is invalid` |
| `CREATE_PAYLOAD_FAILED` | Start Flow payload assembly failed | `Failed to create Start Flow payload` |

## Validation

Call `validateUserData` before `buildStartFlowPayload` when you need field-level errors. This will validate against the `userDataRequirements` for the given provider. 

> **Note:** Not all providers have `userDataRequirements`. See `examples/digital-id/providers.sample.json` for generic shapes (`required`, `oneOf`, `anyOf`, `dependentRequired`, and none).

Unlike `buildStartFlowPayload`, `validateUserData` does not throw on field validation errors. On success, the result includes normalized `userData`. On failure, it returns structured field/branch errors. Use this when you need error details. 

Below are some examples of responses from `validateUserData`.

**Success:** Top-level `required` fields are present and valid:

```javascript
{
  valid: true,
  userData: {
    nationalIdentityNumber: "12345678901",
    phoneNumber: "+421901234567"
  }
}
```

**Failure:** Top-level field fails validation:

```javascript
{
  valid: false,
  errors: [{ fieldKey: "nationalIdentityNumber", reason: "pattern" }]
}
```

For branch-level validation, the `validateUserData` response includes `oneOf` / `anyOf` when those constraints exist. Each branch has `{ valid, required, errors }`. When a branch set is satisfied, `satisfiedOneOf` / `satisfiedAnyOf` report the matching index(es). They are omitted when none matched.

**Branch Success:** `oneOf` provider where the email branch matched and was valid (`satisfiedOneOf: 1`):

```javascript
{
  valid: true,
  userData: { email: "user@example.com" },
  satisfiedOneOf: 1
}
```

**Branch Failure:** In this scenario, the top-level `errors` are empty. Use `oneOf[i].errors` (or `anyOf`) for field-level validation messages:

```javascript
{
  valid: false,
  errors: [],
  oneOf: [
    {
      valid: false,
      required: ["identificationNumber", "country"],
      errors: [
        { fieldKey: "identificationNumber", reason: "required" },
        { fieldKey: "country", reason: "required" }
      ]
    },
    {
      valid: false,
      required: ["email"],
      errors: [{ fieldKey: "email", reason: "required" }]
    },
    {
      valid: false,
      required: ["phone"],
      errors: [{ fieldKey: "phone", reason: "required" }]
    }
  ]
}
```

## Verification flows

Start Flow returns a `flowType` of `Qr`, `Redirect`, or `Push`. Handle the handoff, poll the session through your backend, then fetch userinfo when status is `Completed`.

After Start Flow, your app should handle poll timeouts, terminal statuses (`Failed`, `Expired`, `Cancelled`), and userinfo failures.

### Qr

1. Start Flow via your backend. Read `flowDetails.qrData`.
2. On desktop, show a QR code. On mobile, open `qrData` in the browser or identity app. Use `session.isMobile()` to choose which path.
3. Poll the session until a terminal status.
4. On `Completed`, fetch userinfo.

```mermaid
sequenceDiagram
  participant User as User (browser)
  participant Backend as Your Backend
  participant MV as MV Digital ID API
  participant Provider as Provider

  User->>User: buildStartFlowPayload
  User->>Backend: Start Flow (payload)
  Backend->>MV: Start Flow
  MV-->>Backend: flowType Qr, qrData, sessionId
  Backend-->>User: Start Flow response
  User->>User: Show QR or open qrData
  User->>Provider: User completes verification
  loop Poll until terminal
    User->>Backend: GET session
    Backend->>MV: GET session
    MV-->>Backend: status
    Backend-->>User: status
  end
  User->>Backend: userinfo (Completed)
  Backend->>MV: userinfo
  MV-->>Backend: extracted data
  Backend-->>User: userinfo
```

### Redirect

1. Pass `redirectUri` into `digitalId.create`.
2. Start Flow via your backend. Read `flowDetails.authorizationUrl`.
3. Persist `sessionId` / `polling` guidance (for example `sessionStorage`), then navigate to `authorizationUrl`.
4. On your callback page, resume polling, then fetch userinfo on `Completed`.

```mermaid
sequenceDiagram
  participant User as User (browser)
  participant Backend as Your Backend
  participant MV as MV Digital ID API
  participant Provider as Provider

  User->>User: buildStartFlowPayload
  User->>Backend: Start Flow (payload)
  Backend->>MV: Start Flow
  MV-->>Backend: flowType Redirect, authorizationUrl, sessionId
  Backend-->>User: Start Flow response
  User->>User: Persist session context
  User->>Provider: Redirect to authorizationUrl
  Provider-->>User: Return to redirectUri
  loop Poll until terminal
    User->>Backend: GET session
    Backend->>MV: GET session
    MV-->>Backend: status
    Backend-->>User: status
  end
  User->>Backend: userinfo (Completed)
  Backend->>MV: userinfo
  MV-->>Backend: extracted data
  Backend-->>User: userinfo
```

### Push

1. Start Flow via your backend.
2. If present, show `flowDetails.verificationCode` so the user can match it in their identity app.
3. Poll the session until a terminal status.
4. On `Completed`, fetch userinfo.

```mermaid
sequenceDiagram
  participant User as User (browser)
  participant Backend as Your Backend
  participant MV as MV Digital ID API
  participant Provider as Provider

  User->>User: buildStartFlowPayload
  User->>Backend: Start Flow (payload)
  Backend->>MV: Start Flow
  MV-->>Backend: flowType Push, verificationCode, sessionId
  Backend-->>User: Start Flow response
  User->>User: Show verification code
  MV->>Provider: Push notification
  User->>Provider: Confirm in identity app
  loop Poll until terminal
    User->>Backend: GET session
    Backend->>MV: GET session
    MV-->>Backend: status
    Backend-->>User: status
  end
  User->>Backend: userinfo (Completed)
  Backend->>MV: userinfo
  MV-->>Backend: extracted data
  Backend-->>User: userinfo
```

## Run the example

The package includes a Digital ID example under `examples/digital-id/`.

**Start here when reading the example code:** the create-session snippet above, then `digital-id-example.js` (session create and wiring) and `digital-id-api.js` (Start Flow / poll / userinfo calls). The other modules are UI helpers for the full example (provider list, user-data forms, Qr / Redirect / Push handoff).

```bash
cd examples
npm start
```

Open `https://localhost:8080/examples/digital-id/digital-id-example.html`. Your browser will warn about the self-signed certificate. Proceed for the local example page.

By default the page loads `providers.sample.json` and will take you as far as **Start Verification**, which will build the encrypted payload (`buildStartFlowPayload`). 

For live Mobile Verify interaction (Start Flow / poll / userinfo):

1. Copy `examples/digital-id-backend/digital-id-backend.config.example.js` to `digital-id-backend.config.js` (same dir).
2. Fill in your Mobile Verify credentials.
3. Run `npm start` again.

> **Important:** This is intended for **local testing only**. Keep secrets on the server. Do not commit `digital-id-backend.config.js` or put client secrets in frontend JavaScript.

See [Try the Included Examples — Digital ID](../QUICK_START.md#digital-id-example) for more detail.

## Related

- [Installation — TypeScript](../INSTALLATION.md#typescript) — import Digital ID types from `mitek-science-sdk.js`
- [Quick Start — Examples](../QUICK_START.md#try-the-included-examples)
- [Release Notes — 5.14.0](../RELEASE_NOTES.md#5140)
