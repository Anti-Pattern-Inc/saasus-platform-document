---
title: "Implementing required PKCE in a SaaS application"
slug: "pkce"
excerpt: "Configure and test required PKCE for the login page provided by SaaSus Platform, initiate login, and exchange temporary codes"
hidden: false
createdAt: "Wed Nov 11 2026 23:16:09 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Mon Dec 21 2026 06:26:43 GMT+0000 (Coordinated Universal Time)"
---

## 1. PKCE overview and settings

With PKCE, the SaaS application generates a secret random value (the verifier) and sends its hash (the challenge) to the login page provided by SaaSus Platform.
After authentication, the application exchanges the temporary code and verifier for tokens.
The code alone cannot be exchanged for tokens.

This example stores the verifier in the browser and calls the Auth API from the SaaS application's backend.
Keep the SaaSus Platform API key and secret key exclusively on the backend.

:::info Supported configuration
The login page must support required PKCE and `/pkce-resume`, and the Auth API must support `POST /credentials/exchange`.
For a custom login UI that obtains tokens directly through `/sign-in`, see [Auth API Implementation Guide](./auth/overview.md).
:::

### Start and callback URLs

The URLs below are examples.
Replace the login page URL with the URL issued for the SaaS application.

| Setting | Example | Purpose |
| --- | --- | --- |
| Login page | `https://auth.example.com/sign-in` | Destination for the challenge |
| Authentication callback `callback_url` | `https://app.example.com/callback` | Receives the authentication code |
| PKCE start URL `pkce_start_url` | Empty string (blank in the console) | Uses `callback_url` to initiate PKCE |
| Application exchange endpoint | `POST https://app.example.com/api/auth/exchange` | Receives the code and verifier from the browser |

In the SaaS Development Console, open the Authentication tab at `/customize` and save the PKCE settings card.
The card provides Require PKCE at login and PKCE start URL.
If the start URL is blank, the URL configured under Basics > Auth Transition (Callback URL) is used.
Enable `pkce_required` only after deploying and verifying the application changes described below.

The start URL accepts an empty string or an HTTP(S) URL without username/password information or a fragment.

When `/callback` handles both initiation and exchange, set `pkce_start_url` to an empty string.
For a dedicated start page, set `pkce_start_url` to a URL such as `https://app.example.com/auth/start`.
A dedicated page starts PKCE on every visit regardless of an existing session, so it does not need to check `login=1`.
If `pkce_start_url` points to the callback itself, an initiation signal is still needed to distinguish login initiation from authenticated display.
Keep verifier storage on the same origin as the callback.
`sessionStorage` is scoped to an origin and a tab, so a different subdomain or port cannot read it.

Allow unauthenticated access to the start and callback pages.
An authentication guard that redirects straight to the login page prevents PKCE initiation and can cause a redirect loop.

### Configuring PKCE through the Auth API

To manage the settings through the Auth API, use `GET /v1/auth/sign-in-settings` and `PUT /v1/auth/sign-in-settings`.
The PUT body has the following structure:

```json
{
  "pkce_settings": {
    "pkce_required": true,
    "pkce_start_url": ""
  }
}
```

GET always includes `pkce_settings` and both fields, returning `false` and an empty string when no settings have been saved.
When including `pkce_settings` in a PUT request, provide both `pkce_required` and `pkce_start_url`.
The supplied values overwrite the saved PKCE settings, so `false` and an empty string reset the requirement and start URL.
Omitting the entire `pkce_settings` group leaves the PKCE settings unchanged.

Retrieve and save the authentication callback `callback_url` separately through `GET /v1/auth/basic-info` and `PUT /v1/auth/basic-info`.
Saving PKCE settings rebuilds and deploys the login page; confirm that the deployment reflects the change before testing.

### How the required setting affects login

The login page handles the required setting and entry parameters as follows.
The same behavior applies to normal login, invitations, and AWS Marketplace.

| Required setting | Entry PKCE parameters | Behavior |
| --- | --- | --- |
| ON | None | Redirect to the application's start URL, prepare PKCE, and resume the original entry |
| ON | Valid challenge and `S256` | Authenticate and issue a code using that challenge |
| OFF | None | Continue the legacy authentication and code-issuance flow without PKCE |
| OFF | Valid challenge and `S256` | Authenticate and issue a PKCE-protected code |
| ON / OFF | Invalid or incomplete parameters | Display an error and stop authentication |

Exchange PKCE-protected codes through `POST /v1/auth/credentials/exchange` with the stored verifier.
Codes issued without PKCE use the legacy `GET /v1/auth/credentials` and cannot be exchanged through POST.
The example on this page uses POST exchange, so application-initiated login always adds a challenge regardless of the required setting.
If direct entry with required PKCE OFF returns a code without a locally stored verifier, start a new PKCE flow instead of exchanging that code.

When PKCE is required, the login page checks the PKCE parameters at entry and again just before requesting a temporary code.
If both parameters are missing at entry, the page redirects to the SaaS start URL. If the stored challenge is missing at code issuance, the page reports an error.
It does not restrict all Auth API code issuance to PKCE.

## 2. Login flow

### Application login and direct entry

For login initiated by the application, store the verifier before navigating to the login page with the challenge.
After authentication, the callback receives `code` and exchanges it.

For a direct visit without a challenge when required PKCE is ON, the login page sends `login=1` and `pkce_flow` to the application's start URL.
The login page adds `login=1` even when `pkce_start_url` is configured, but a dedicated start page can ignore it.
A dedicated start page must still return `pkce_flow` to `/pkce-resume`.
The application starts PKCE and returns the challenge and unchanged `pkce_flow` to `/pkce-resume` on the same origin as the configured login page.
Do not accept an arbitrary return URL from query parameters.

```mermaid
sequenceDiagram
    participant B as Browser
    participant H as Login page
    participant S as SaaS start page
    participant C as SaaS callback
    participant A as SaaS backend
    participant P as Auth API
    B->>H: Open login or invitation entry directly
    H->>S: login=1 and pkce_flow
    S->>S: Generate and store verifier
    S->>H: Challenge and pkce_flow to /pkce-resume
    H->>H: Restore the original entry
    B->>H: Complete login or registration
    H->>C: code
    C->>A: code and verifier
    A->>P: Signed POST /credentials/exchange
    P-->>A: Tokens
    A-->>C: Establish the application session
```

The login page stores the original URL in its own `sessionStorage` for up to 10 minutes. This limit applies to the round trip before authentication.

### Parameters handled by the application

| Parameter | Source and purpose | Handling |
| --- | --- | --- |
| `code_verifier` | Secret random value generated by the application | Store on the SaaS side; send only in the exchange request body |
| `code_challenge` | Base64url-encoded SHA-256 hash of the verifier | Include in the login page URL query |
| `code_challenge_method` | Challenge derivation method | Set to `S256` |
| `login=1` | Initiation signal for a page that also displays authenticated content | A shared page starts a new flow even with an existing session. A dedicated start page does not need to check it. It is not proof of identity |
| `pkce_flow` | Continuation identifier generated by the login page | Return unchanged to `/pkce-resume`; do not use as a verifier |
| `code` | Temporary code issued after successful authentication | Exchange on the backend with the stored verifier |

Encoding 32 cryptographically random bytes as unpadded base64url produces a 43-character verifier.
Derive the challenge as `base64url(SHA-256(verifier))`.
Do not use `Math.random()` or a fixed string.

### Choosing between initiation and exchange

A dedicated start page initiates PKCE without checking `login=1` or an existing session.
When initiation and callback share a page, evaluate conditions in this order:

| Condition | Action |
| --- | --- |
| `code` is present | Exchange before considering an existing session or initiation flags |
| No code, with `login=1` or `pkce_flow` | Start PKCE even if a session exists |
| No code or initiation flag, unauthenticated | Start PKCE |
| No code or initiation flag, authenticated | Display the usual authenticated page |

`login=1` requests a new login flow.
It does not force password re-entry when, for example, Google or SAML can use an existing session.

## 3. Browser implementation

Place the following code in a module such as `pkce.ts`.
Use `startLogin` with either layout, and use `createCallbackHandler` when initiation and callback share a page.
Replace `LOGIN_URL` with the application's login page URL and implement the backend endpoint configured as `EXCHANGE_URL`.
This example uses a one-hour verifier lifetime as an application policy.
Run in a context supporting Web Crypto, such as HTTPS or `localhost` for development.

This example supports application login and direct entry to the login page. Apply the changes in section 7 only if you use AWS Marketplace.

```typescript
const LOGIN_URL = 'https://auth.example.com/sign-in';
const EXCHANGE_URL = '/api/auth/exchange';
const STORAGE_KEY = 'example-saas.pkce';
const MAX_AGE_MS = 60 * 60 * 1000;

type CallbackResult = {
  status: 'redirecting' | 'authenticated';
};

function single(params: URLSearchParams, name: string): string | null {
  const values = params.getAll(name);
  if (values.length > 1) throw new Error('Duplicate authentication parameter');
  return values[0] ?? null;
}

function base64url(bytes: Uint8Array): string {
  return btoa(String.fromCharCode(...bytes))
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=+$/, '');
}

let starting: Promise<void> | undefined;

export function startLogin(
  params = new URLSearchParams(window.location.search),
): Promise<void> {
  if (starting) return starting;
  starting = (async () => {
    const flow = single(params, 'pkce_flow');
    if (flow !== null && !/^[a-f0-9]{64}$/.test(flow)) {
      throw new Error('Invalid continuation');
    }
    const destination = new URL(LOGIN_URL);
    if (flow !== null) {
      destination.pathname = '/pkce-resume';
      destination.search = '';
      destination.searchParams.set('pkce_flow', flow);
    }
    window.sessionStorage.removeItem(STORAGE_KEY);
    const verifier = base64url(crypto.getRandomValues(new Uint8Array(32)));
    const hash = await crypto.subtle.digest(
      'SHA-256',
      new TextEncoder().encode(verifier),
    );
    window.sessionStorage.setItem(
      STORAGE_KEY,
      JSON.stringify({ verifier, createdAt: Date.now() }),
    );
    destination.searchParams.set(
      'code_challenge',
      base64url(new Uint8Array(hash)),
    );
    destination.searchParams.set('code_challenge_method', 'S256');
    window.history.replaceState(null, '', window.location.pathname);
    window.location.replace(destination.toString());
  })().catch((error: unknown) => {
    starting = undefined;
    throw error;
  });
  return starting;
}

function consumeVerifier(): string | null {
  const raw = window.sessionStorage.getItem(STORAGE_KEY);
  window.sessionStorage.removeItem(STORAGE_KEY);
  if (!raw) return null;
  const saved: { verifier?: unknown; createdAt?: unknown } = JSON.parse(raw);
  if (
    typeof saved.verifier !== 'string' ||
    !/^[A-Za-z0-9_-]{43}$/.test(saved.verifier) ||
    typeof saved.createdAt !== 'number' ||
    Date.now() < saved.createdAt ||
    Date.now() - saved.createdAt >= MAX_AGE_MS
  )
    return null;
  return saved.verifier;
}

async function processCallback(
  isLoggedIn: () => Promise<boolean>,
): Promise<CallbackResult> {
  const params = new URLSearchParams(window.location.search);
  const code = single(params, 'code');
  const login = single(params, 'login');
  const flow = single(params, 'pkce_flow');
  if (code !== null) {
    if (!code) throw new Error('Authentication code is missing');
    const verifier = consumeVerifier();
    if (!verifier) {
      await startLogin(params);
      return { status: 'redirecting' };
    }
    window.history.replaceState(null, '', window.location.pathname);
    const response = await fetch(EXCHANGE_URL, {
      method: 'POST',
      credentials: 'same-origin',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ code, code_verifier: verifier }),
    });
    if (!response.ok) throw new Error('Authentication failed');
    return { status: 'authenticated' };
  }
  if (login === '1' || flow !== null || !(await isLoggedIn())) {
    await startLogin(params);
    return { status: 'redirecting' };
  }
  return { status: 'authenticated' };
}

export function createCallbackHandler(
  isLoggedIn: () => Promise<boolean>,
): () => Promise<CallbackResult> {
  let pending: Promise<CallbackResult> | undefined;
  return () => (pending ??= processCallback(isLoggedIn));
}
```

### Dedicated PKCE start page

On the dedicated page configured as `pkce_start_url`, call `startLogin` directly after browser initialization.
Do not add a condition based on `login=1` or an existing session.
`startLogin` reads `pkce_flow` and returns it to `/pkce-resume` when present.

```typescript
await startLogin(new URLSearchParams(window.location.search));
```

Authentication results still arrive at `callback_url`, where the application must exchange the code using the stored verifier.
Separating the pages does not remove exchange validation, verifier consumption, or protection against duplicate exchange.

### Shared initiation and callback page

Implement `isLoggedIn` in your SaaS application to check whether the user is logged in.
You can reuse your existing check for a valid login session.

To avoid asking users to log in again, the handler calls `isLoggedIn` only when the URL contains neither `code` nor a request to start login (`login=1` or `pkce_flow`).
If the result is `true`, the application displays the authenticated page. If it is `false`, the application starts PKCE.

When `code` is present, the handler prioritizes code exchange and skips the login check.
Temporary codes expire 10 seconds after issuance, so avoid unrelated API calls before exchange.

In React, separate rendering from exchange and use one handler per page instance.
In the following integration snippet, `isLoggedIn` and `onAuthenticated` are application functions.
Use `onAuthenticated` to navigate to the authenticated page.

When the Effect runs again, it shares the same promise. Cleanup prevents the previous Effect from navigating or displaying errors.

```tsx
const handler = useRef(createCallbackHandler(isLoggedIn));

useEffect(() => {
  let active = true;
  void handler.current()
    .then((result) => {
      if (active && result.status === 'authenticated') onAuthenticated(result);
    })
    .catch(() => {
      if (!active) return;
      setErrorMessage('Authentication failed. Please start login again.');
    });
  return () => {
    active = false;
  };
}, []);
```

For frameworks such as Next.js, call the handler in the browser after router initialization.
Provide a login button on the error screen that starts a new flow.
Disable the button while initiation is in progress and do not regenerate a verifier during exchange.

Use the same tab for initiation and callback. After reading the required parameters, remove `code` from the URL before sending the exchange request.

## 4. Backend implementation

### Code exchange endpoint in the SaaS application

Add `POST /api/auth/exchange` to the SaaS application.
This is an application endpoint, not an API supplied by SaaSus Platform.
The Auth API does not automatically issue a session cookie for the SaaS application.
The 43-character `code_verifier` in the JSON examples is for illustration only. Never hard-code it. Use the verifier generated and stored at login initiation for both requests.
The browser sends the following request body.

```json
{
  "code": "temporary-code",
  "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
}
```

The backend performs the following steps:

1. Check the allowed Origin and apply the application's CSRF protection to verify the request comes from the application's browser flow.
2. Validate `code` and `code_verifier`; reject missing values and malformed verifiers.
3. Sign and send `POST /v1/auth/credentials/exchange` to the Auth API.
4. Check success and the presence of both ID and access tokens.
5. Store tokens using the existing session system and rotate the session ID.
6. Issue the application's HttpOnly, Secure session cookie, set `Cache-Control: no-store`, and return `204 No Content`.

Set `auth_flow` on the backend.
There is no need to accept an arbitrary flow type or Auth API URL from the browser.

```json
{
  "auth_flow": "tempCodeAuth",
  "code": "temporary-code",
  "code_verifier": "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
}
```

### Exchanging the temporary code with the Go SDK

The Go SDK client created by `auth.AuthWithResponse()` signs requests to the Auth API.
The following example uses `ExchangeAuthCredentialsWithResponse` to exchange the temporary code.
Configure `SAASUS_SAAS_ID`, `SAASUS_API_KEY`, and `SAASUS_SECRET_KEY` on the server.
This function implements steps 3–4 above.
The application must implement input validation, Origin and CSRF checks, session persistence, and cookie issuance in its HTTP handler.

```go
package authentication

import (
	"context"
	"errors"

	"github.com/saasus-platform/saasus-sdk-go/generated/authapi"
	"github.com/saasus-platform/saasus-sdk-go/modules/auth"
)

func Exchange(ctx context.Context, code, verifier string) (*authapi.Credentials, error) {
	client, err := auth.AuthWithResponse()
	if err != nil {
		return nil, errors.New("failed to initialize Auth API client")
	}
	body := authapi.ExchangeAuthCredentialsJSONRequestBody{
		AuthFlow:     authapi.ExchangeAuthCredentialsParamAuthFlowTempCodeAuth,
		Code:         &code,
		CodeVerifier: &verifier,
	}

	res, err := client.ExchangeAuthCredentialsWithResponse(ctx, body)
	if err != nil {
		return nil, errors.New("exchange request failed")
	}
	if res.JSON200 == nil || res.JSON200.IdToken == "" || res.JSON200.AccessToken == "" {
		return nil, errors.New("invalid exchange response")
	}
	return res.JSON200, nil
}
```

The Go SDK helper `GetAuthCredentialsWithTempCodeAuth` uses GET and cannot exchange temporary codes issued with PKCE.
If your callback uses this helper, switch to the POST exchange shown above.
Check the [Auth API reference](/docs/reference/auth-api) and the installed SDK interface.

:::note Session renewal
Continue to use `refreshTokenAuth` for session renewal with a refresh token. Use `tempCodeAuth` for temporary-code exchange.
:::

## 5. Error handling and security considerations

| Condition | Application behavior |
| --- | --- |
| Code present with a missing or expired verifier | Start a new PKCE flow with a fresh verifier/challenge without exchanging the received code |
| Verifier mismatch, missing, expired, or used code | Do not mark authenticated or fall back to GET exchange |
| Auth API returns 400 | Check body and verifier format without logging values |
| Auth API returns 401 or 404 | Handle signing or exchange rejection; support 404 as authentication failure as well |
| Network failure or 5xx | Show an error; recover through a new login rather than automatically resending the same code |
| Storage or Web Crypto unavailable | Show an error instead of proceeding without a challenge |

Never place the verifier in a URL, log, error message, or request to the login page.
HTTP client errors may contain the request body, so do not log the entire error object.

If the continuation expires, restart login from the original entry point.

## 6. Login from invitation emails (supplement)

Use the browser implementation in section 3 unchanged for invitation links.
When PKCE is required and the invitation URL has no challenge, the login page redirects to the SaaS start URL before displaying the invitation.
After the application returns `pkce_flow` and the challenge to `/pkce-resume`, the login page restores the original URL, including the invitation ID.

New users register and existing users sign in before accepting the invitation.
Fetch user information after exchanging the code at the callback.
The start page does not need to call the invitation acceptance API again.

## 7. Additional steps for AWS Marketplace integration (optional)

After a new registration is confirmed, the callback receives only `code`.
For an existing user, it receives both `code` and a `registration_token` identifying the purchase.
Make the following changes to the implementation in section 3.

### 7.1 Add the registration token to the result

Replace the `CallbackResult` type in `pkce.ts` from section 3 with the following definition.

```typescript {3}
type CallbackResult = {
  status: 'redirecting' | 'authenticated';
  registrationToken?: string;
};
```

### 7.2 Add a redirect to the Marketplace login page

In `startLogin`, replace the block from `const destination` through the closing brace of `if (flow !== null)`.
If `pkce_flow` is present, returning to `/pkce-resume` takes precedence.
If the verifier is missing or expired, `startLogin(params)` can now pass the registration token to the Marketplace login page when restarting login.

```typescript {1,7-10}
    const registrationToken = single(params, 'registration_token');
    const destination = new URL(LOGIN_URL);
    if (flow !== null) {
      destination.pathname = '/pkce-resume';
      destination.search = '';
      destination.searchParams.set('pkce_flow', flow);
    } else if (registrationToken) {
      destination.pathname = '/sign-in/aws-marketplace';
      destination.search = '';
      destination.searchParams.set('registration_token', registrationToken);
    }
```

### 7.3 Read the registration token in the callback

At the start of `processCallback`, replace the declarations from `const params` through `const flow`.
Use `single` to reject duplicate `registration_token` parameters and read the value before clearing the query.

```typescript {3}
  const params = new URLSearchParams(window.location.search);
  const code = single(params, 'code');
  const registrationToken = single(params, 'registration_token');
  const login = single(params, 'login');
  const flow = single(params, 'pkce_flow');
```

### 7.4 Return the registration token after code exchange

In `processCallback`, replace `if (!response.ok)` and the `return` statement immediately after it.
Return the registration token only after successful exchange.
Leave the final `return` for users who are already logged in unchanged.

```typescript {2-5}
    if (!response.ok) throw new Error('Authentication failed');
    return {
      status: 'authenticated',
      registrationToken: registrationToken ?? undefined,
    };
```

### 7.5 Choose the destination based on the registration token

Implement `onAuthenticated` from the React example in section 3 as follows.
Open account selection if the registration token is present. Otherwise, show the usual authenticated page.
Implement `selectAccount` and `showHome` in your SaaS application.

```typescript {2-5}
function onAuthenticated(result: { status: string; registrationToken?: string }) {
  if (result.registrationToken) {
    selectAccount(result.registrationToken);
    return;
  }
  showHome();
}
```

Before linking an account, verify the registration information and the authenticated user’s permission to manage that account on the backend.

## 8. Verification checklist

1. Confirm the login page supports required PKCE and `/pkce-resume`.
2. Implement initiation, callback, and the application's exchange endpoint, and verify them in a test environment.
3. Point login buttons, post-logout login, and session-timeout redirects to the application's start URL.
4. Check existing API clients also use POST exchange for codes issued with PKCE.

Test both OFF and ON in a test environment. Wait for the login page to reflect each change before checking the following items.

- Successful login performs one POST exchange and removes the verifier and URL code.
- A dedicated start page initiates PKCE with or without `login=1` and regardless of an existing session.
- A shared callback page handles `login=1` and `pkce_flow` initiation requests even with an existing session.
- Both layouts return a received `pkce_flow` unchanged to `/pkce-resume`.
- Supported MFA, new-password, Google, and SAML paths complete login.
- If using invitations or AWS Marketplace, verify that new and existing users reach the appropriate pages.
- Missing or mismatched verifiers, expired or reused codes, and duplicate parameters do not update credentials.
- New tabs, reloads, and Back navigation reject uninitiated codes and allow restarting from the appropriate entry.
- Framework Effect replays do not execute exchange twice.

After verification, deploy the application to production, enable required PKCE, and check that the login page reflects the change.
