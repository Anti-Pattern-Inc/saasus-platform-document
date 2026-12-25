---
title: "Login CSRF Protection with PKCE"
slug: "authentication-pkce"
excerpt: "How to add PKCE to an authentication flow using the hosted login screen"
hidden: false
createdAt: "Tue Oct 06 2026 00:00:00 GMT+0000 (Coordinated Universal Time)"
updatedAt: "Wed Dec 23 2026 02:43:36 GMT+0000 (Coordinated Universal Time)"
---
import Tabs from "@theme/Tabs";
import TabItem from "@theme/TabItem";

This guide uses the sample application to explain how to add PKCE to an authentication flow using the hosted login screen.

:::info
PKCE is optional, and you can also make it required in the SaaSus Platform console. Before requiring PKCE, update your application to support it.
:::

## Overview

When you use the hosted login screen, a temporary code is passed to the post-authentication redirect, and your application exchanges it for tokens. If a third party prepares a temporary code and has a victim exchange it, a login CSRF (authorization code injection) attack can succeed.

PKCE (Proof Key for Code Exchange) prevents this by binding the temporary code to the client that started the login. The application generates a verifier string (the code verifier) when starting the login, and sends only its hash (the code challenge) to the login screen. At the token exchange, it presents the code verifier, and SaaSus Platform verifies the pair. A temporary code issued for another session cannot be exchanged.

The conventional flow and the PKCE flow differ in these points.

- Conventional flow: obtains tokens from the temporary code alone.
- PKCE flow: sends the code challenge when starting the login, and presents the code verifier at the exchange.

## Process Flow Comparison

The conventional flow obtains tokens from the temporary code alone.

```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#f5f5f5', 'noteBorderColor': '#cccccc', 'noteTextColor': '#333333'}}}%%
sequenceDiagram
    participant F as Frontend (React)
    participant B as Backend
    participant S as SaaSus Platform

    Note over S: User logs in
    S-->>F: 1. Redirect to the callback<br/>with the temporary code
    F->>B: 2. Send the temporary code
    B->>S: 3. Get credentials with<br/>the temporary code
    S-->>B: 4. Return tokens
    B-->>F: 5. Return tokens
```

The PKCE flow adds a code challenge at login start and a code verifier at the exchange.

```mermaid
%%{init: {'themeVariables': {'noteBkgColor': '#f5f5f5', 'noteBorderColor': '#cccccc', 'noteTextColor': '#333333'}}}%%
sequenceDiagram
    participant F as Frontend (React)
    participant B as Backend
    participant S as SaaSus Platform

    F->>F: 1. Generate the code<br/>verifier and challenge
    F->>S: 2. Redirect to the login screen<br/>with the code challenge
    Note over S: User logs in
    S-->>F: 3. Redirect to the callback<br/>with the temporary code
    F->>B: 4. Send the temporary code<br/>and code verifier
    B->>S: 5. Exchange the temporary code<br/>and code verifier for tokens
    S-->>B: 6. Verify the code verifier<br/>and return tokens
    B-->>F: 7. Return tokens
```

## Provide a Login Entry Point in Your Application

When using PKCE, provide a login entry point in your application, such as `/login`. The application generates and stores a code verifier, then redirects to the login screen with a code challenge.

Route login paths initiated by the application, such as when a user is unauthenticated or logs out, through this entry point.

In the SaaS Development Console, open **Authentication Authorization > Advanced Settings**, then select the **Authentication** tab.
Under **PKCE settings**, enable **Require PKCE at login**, set **PKCE start URL (optional)** to `http://localhost:3000/login` for this sample, and save the settings. If a user opens the SaaSus Platform login screen directly without a code challenge, the flow goes through the configured start URL and returns to the original screen.

### Resuming from the Login Screen

When PKCE is required and a user opens the login screen without a code challenge, SaaSus Platform redirects to the start URL with `pkce_flow`. The application generates and stores a code verifier, then sends `pkce_flow`, `code_challenge`, and `code_challenge_method=S256` to `/pkce-resume` on the login screen's origin. SaaSus Platform checks `pkce_flow` and resumes the original screen. The application keeps the code verifier; it does not send it to `/pkce-resume`.

```mermaid
sequenceDiagram
    participant U as Browser
    participant S as SaaSus Platform login screen
    participant F as Application
    U->>S: Open the screen without a challenge
    S-->>F: Redirect to the start URL with pkce_flow
    F->>F: Generate and store verifier and generate challenge
    F->>S: Send pkce_flow and challenge to /pkce-resume
    S-->>U: Resume the original screen
```

## Generating the Parameters

Generate the PKCE parameters as follows.

- Code verifier (`code_verifier`): Base64URL encoding of 32 random bytes (for example, a 43-character string).
- Code challenge (`code_challenge`): Base64URL encoding of the SHA-256 hash of the code verifier.
- Transformation method (`code_challenge_method`): S256.

Base64URL encoding does not use `+`, `/`, or `=`. Replace `+` with `-`, `/` with `_`, and remove trailing `=`.

## Frontend Implementation

### Login Entry Point (/login)

- [Login.tsx](https://github.com/saasus-platform/implementation-sample-front-react/blob/main/src/pages/Login.tsx)

This is the entry point for PKCE login. Accessing `/login` calls `redirectToLogin`, which generates and stores the code verifier, appends the code challenge, and then redirects to the SaaSus Platform login screen.

To try it with this sample application, open `http://localhost:3000/login` in your browser to start a PKCE login.

### Generating PKCE Parameters and Starting Login

- [pkce.ts](https://github.com/saasus-platform/implementation-sample-front-react/blob/main/src/pkce.ts)

This file groups the PKCE parameter generation and the redirect to the login screen. `redirectToLogin` generates a code verifier and stores it in session storage. For a normal login, it redirects to the login URL with the code challenge and transformation method (S256). When it receives `pkce_flow`, it passes the value and challenge to `/pkce-resume` to resume the original screen.

The code verifier is retrieved from the same tab after authentication, so use the same browser tab from login start through the callback.

### Post-authentication Redirect Screen (Callback)

- [Callback.tsx](https://github.com/saasus-platform/implementation-sample-front-react/blob/main/src/pages/Callback.tsx)

At the post-authentication redirect, the application retrieves the stored code verifier (`consumePkceCodeVerifier`) and sends it with the temporary code to the backend (`POST /credentials`) to obtain tokens.

This sample supports both conventional and PKCE flows, so it uses the conventional `GET /credentials` when the code verifier is missing. An application that uses only PKCE should treat a missing code verifier as an error and restart login. After obtaining tokens with PKCE, you can use the existing processing to retrieve user information and navigate to the appropriate screen.

## Backend Implementation

The backend exchanges the temporary code and code verifier received from the frontend for tokens. In the sample, this is implemented in the handler of the endpoint that receives the request from the frontend (`POST /credentials`).

### Endpoint Summary

<div className="table-scroll">
  <table className="nowrap-table">
    <thead>
      <tr>
        <th>Type</th>
        <th>Method &amp; Path</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Token exchange</td>
        <td><code>POST /credentials</code></td>
        <td>Receives the temporary code and code verifier from the frontend, exchanges them for tokens, and returns them.</td>
      </tr>
    </tbody>
  </table>
</div>

The implementation of the sample application endpoint (`POST /credentials`) is as follows.

<Tabs>
<TabItem value="go" label="Go" default>

```go
// Receives the temporary code (code) returned from the hosted login screen and the
// code_verifier generated and stored by the frontend, and exchanges them for tokens.
func exchangeCredentials(c echo.Context) error {
	var request struct {
		Code         string `json:"code"`
		CodeVerifier string `json:"code_verifier"`
	}
	if err := c.Bind(&request); err != nil || request.Code == "" || request.CodeVerifier == "" {
		return c.JSON(http.StatusBadRequest, echo.Map{"error": "invalid authentication request"})
	}

	// Specify the temporary code authentication flow and pass the temporary code and code verifier.
	code := authapi.Uuid(request.Code)
	body := authapi.ExchangeAuthCredentialsJSONRequestBody{
		AuthFlow:     authapi.ExchangeAuthCredentialsParamAuthFlowTempCodeAuth,
		Code:         &code,
		CodeVerifier: &request.CodeVerifier,
	}

	res, err := authClient.ExchangeAuthCredentialsWithResponse(c.Request().Context(), body)
	if err != nil {
		c.Logger().Errorf("failed to exchange credentials: %v", err)
		return c.String(http.StatusInternalServerError, "internal server error")
	}
	// Return 401 (such as a PKCE verification failure) to the frontend as is to show an error.
	if res.JSON401 != nil {
		return c.JSON(http.StatusUnauthorized, res.JSON401)
	}
	if res.JSON404 != nil {
		return c.JSON(http.StatusNotFound, res.JSON404)
	}
	if res.JSON200 == nil {
		c.Logger().Errorf("failed to exchange credentials: %s", res.Body)
		return c.String(http.StatusInternalServerError, "internal server error")
	}

	return c.JSON(http.StatusOK, res.JSON200)
}
```

</TabItem>
</Tabs>

#### Implementation Links

The implementation of this endpoint is included in the following link.  
Search for the function name to find the relevant part.

- **Go (Echo)**: [`exchangeCredentials`](https://github.com/saasus-platform/implementation-sample-api-go/blob/main/main.go)
- **Other languages**: in preparation
