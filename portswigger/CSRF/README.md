# Cross-Site Request Forgery (CSRF)

Labs, notes, and takeaways for Cross-Site Request Forgery vulnerabilities and defense bypass mechanisms.

## Labs

### Apprentice
- [ ] CSRF vulnerability with no defenses — [writeup](./01-csrf-vulnerability-with-no-defenses.md)

### Practitioner
- [ ] CSRF where token validation depends on request method — [writeup](./02-csrf-token-validation-depends-on-request-method.md)
- [ ] CSRF where token validation depends on token being present — [writeup](./03-csrf-token-validation-depends-on-token-being-present.md)
- [ ] CSRF where token is not tied to user session — [writeup](./04-csrf-token-not-tied-to-user-session.md)
- [ ] CSRF where token is tied to non-session cookie — [writeup](./05-csrf-token-tied-to-non-session-cookie.md)
- [ ] CSRF where token is duplicated in cookie — [writeup](./06-csrf-token-duplicated-in-cookie.md)
- [ ] SameSite Lax bypass via method override — [writeup](./07-samesite-lax-bypass-via-method-override.md)
- [ ] SameSite Strict bypass via client-side redirect — [writeup](./08-samesite-strict-bypass-via-client-side-redirect.md)
- [ ] SameSite Strict bypass via sibling domain — [writeup](./09-samesite-strict-bypass-via-sibling-domain.md)
- [ ] CSRF where Referer validation depends on header being present — [writeup](./10-csrf-referer-validation-depends-on-header-being-present.md)
- [ ] CSRF with broken Referer validation — [writeup](./11-csrf-with-broken-referer-validation.md)

## Takeaways

CSRF analysis always answers two fundamental questions: **Is the action state-changing and authenticated via ambient credentials (cookies)?** and **Is there an unpredictable, request-bound validation token enforced on the server side?** If an attack succeeds, it is because the application blindly executes requests sent on behalf of an authenticated victim without verifying origin intent.

Checklist before any payload:

1. Identify state-changing HTTP requests (e.g., POST/GET endpoints updating email, password, or account settings).
2. Check credential handling: confirm if authentication relies exclusively on browser-managed cookies (`Cookie: session=...`).
3. Test Anti-CSRF tokens: evaluate if tokens can be omitted, swapped with another user's token, or bypassed by changing request methods (POST to GET).
4. Evaluate header controls and cookie attributes: inspect `SameSite` flags (`Lax`, `Strict`, `None`) and test validation logic of `Referer` or `Origin` headers under missing or manipulated conditions.

## Notes

- `SameSite=Lax` cookies are sent on top-level cross-site GET navigations, but blocked on cross-site POST requests unless overridden (e.g., via `_method` parameters).
- Double-submit cookie patterns fail if an attacker can manipulate or set arbitrary cookies via subdomains or secondary parameters.
- Removing headers entirely (using `<meta name="referrer" content="no-referrer">`) can bypass conditional `Referer` header validation logic.
