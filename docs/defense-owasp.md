# Defensive Measures – OWASP Secure Session Management

## Defensive Approach

Defensive controls in this lab are implemented according to
**OWASP Secure Session Management** and transport-layer security best practices.

The objective is to protect session confidentiality and integrity
even in the presence of a Man-in-the-Middle (MITM) attacker.

---

## HTTPS Enforcement

All HTTP endpoints were migrated to HTTPS.

- Traffic is encrypted using TLS
- Prevents passive and active interception
- Protects credentials and session identifiers in transit

📸 Screenshot:  
> **HTTPS enabled using a self-signed certificate (lab environment)**  
> ![HTTPS enabled using a self-signed certificate](screenshots/03-https-enabled.png)

---

## HTTP Strict Transport Security (HSTS)

HSTS was enabled to ensure that compliant browsers:
- Automatically enforce HTTPS
- Reject protocol downgrade attempts
- Prevent SSL stripping attacks

This ensures that users cannot accidentally connect over HTTP
after HTTPS has been configured.

---

## Cookie Security Flags

Session cookies were configured with the following attributes:

- `Secure` – transmitted only over HTTPS
- `HttpOnly` – inaccessible to client-side scripts
- `SameSite` – reduces cross-site request abuse

These flags significantly reduce the risk of session theft,
even if application-level vulnerabilities exist.

---

## Session Lifecycle Hardening

Additional session protections include:
- Regeneration of session IDs after authentication
- Explicit session invalidation on logout
- Reduced session lifetime to limit exposure

---

## Certificate Considerations (Lab Context)

To enable HTTPS within the lab environment, a **self-signed TLS certificate**
was used intentionally.

This decision was appropriate because:
- The environment is fully isolated
- No public trust chain is required
- The objective is encryption, not public identity validation

As expected:
- Browsers display certificate warnings
- Certificate inspection tools show the self-signed issuer
- Interception tools cannot decrypt traffic without explicit trust

Despite the lack of public trust, the certificate **successfully enforces
confidentiality and integrity**, which is the primary defensive goal
in this scenario.

---

## Defensive Validation

After applying the defensive controls:
- Session cookies are no longer visible in intercepted traffic
- HTTP inspection tools display encrypted payloads
- Manual session hijacking attempts consistently fail

📸 Screenshot:  
> **Encrypted HTTPS traffic not readable without certificate trust**  
> ![Encrypted HTTPS traffic not readable without certificate trust](screenshots/04-encrypted-traffic.png)

---

## Result

The MITM attack is fully mitigated by correct configuration
of transport-layer and session-level security controls.

This demonstrates that effective defense often relies on
proper implementation of existing standards rather than
complex tooling.
