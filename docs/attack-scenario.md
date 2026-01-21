# Attack Scenario – MITM Session Hijacking

## Scenario Description

This scenario demonstrates how a Man-in-the-Middle (MITM) attacker can hijack
a web session when communication occurs over **unencrypted HTTP**.

Because session cookies are transmitted in plaintext,
an attacker positioned on the same network segment
can intercept and reuse them to impersonate an authenticated user.

---

## Attack Preconditions

The attack is only possible under the following conditions:

- The web application communicates over HTTP
- No transport-layer encryption is enforced
- The attacker has network-level visibility
- Session cookies are used for authentication

These conditions are still found in legacy systems
and misconfigured internal environments.

---

## Attack Phases

### 1. Reconnaissance

- Identify the web application login endpoint
- Confirm the absence of HTTPS
- Observe session cookie behavior after authentication

📸 Screenshot:  
> **Web application login page over HTTP**  
> ![Web application login page over HTTP](screenshots/01-http-login.png)

---

### 2. Traffic Interception

- Client traffic is routed through an interception proxy
- HTTP requests and responses are inspected in transit
- Session cookies are visible in plaintext

📸 Screenshot:  
> **Session cookie intercepted over unencrypted HTTP**  
> ![Session cookie intercepted over unencrypted HTTP](screenshots/02-session-cookie-intercepted.png)

---

### 3. Session Hijacking

- The intercepted session cookie is reused
- Authentication is bypassed without credentials
- The attacker gains access to the authenticated session

The attack remains effective until the session expires
or is explicitly invalidated.

---

## Impact

- Unauthorized access to authenticated resources
- No user awareness or alerting
- Full compromise of session confidentiality

This demonstrates how insecure transport directly undermines
otherwise functional authentication mechanisms.

---

## Defensive Contrast

This scenario highlights that the attack does **not** rely on
advanced exploitation techniques or complex tooling.

Once **HTTPS and secure session management** are enforced,
the same MITM position no longer provides useful access.

Traffic becomes encrypted, session cookies are protected,
and interception attempts fail consistently—demonstrating
the effectiveness of transport-layer defenses.
