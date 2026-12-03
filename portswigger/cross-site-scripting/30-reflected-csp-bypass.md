# LAB: Reflected XSS into a strict CSP with nonce and controls bypass

|                             |                                                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Topic**                   | Cross-site scripting (XSS) / Content Security Policy (CSP)                                                                     |
| **Difficulty**              | Expert                                                                                                                   |
| **Date**                    | 2026-12-03                                                                                                                     |
| **Time**                    | ~45m                                                                                                                           |
| **Solved without solution** | yes                                                                                                                             |
| **Link**                    | [lab-csp-bypass](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-csp-bypass)           |

## 1. Objective

Bypass a strict Content Security Policy (CSP) enforcing script nonces and origin restrictions by exploiting an unencoded HTTP header reflection parameter to inject an overriding CSP directive (`script-src-elem`), allowing arbitrary inline JavaScript execution.

## 2. Surface

- Reflected query parameter (`token`) reflected directly into an HTTP response header context (`/csp-report?token=`).
- HTTP Response Header: `Content-Security-Policy` / `Content-Security-Policy-Report-Only`.
- Reflection Context: Absence of delimiter validation (specifically lack of semicolon `;` sanitization) within header values.

## 3. Hypothesis

If a user-supplied URL parameter (such as `token`) is reflected into a CSP-related HTTP response header without filtering boundary characters (`;`), an attacker can inject an additional directive (`script-src-elem 'unsafe-inline'`). Because the W3C CSP specification dictates that `script-src-elem` takes precedence over the fallback `script-src` directive, injecting this directive will override the default policy restrictions and allow inline `<script>` tags to execute without a valid nonce.

## 4. Payload that worked

Response
```http
GET /?token=;script-src-elem+%27unsafe-inline%27&search=%3Cscript%3Ealert%28document.domain%29%3C%2Fscript%3E HTTP/2
Host: <host>.web-security-academy.net
Cookie: session=sess
Sec-Ch-Ua: "Not:A-Brand";v="8", "Chromium";v="156"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "Linux"
Accept-Language: en-US,en;q=0.9
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/jxl,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Sec-Fetch-Site: none
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Accept-Encoding: gzip, deflate, br
Priority: u=0, i
```

Request
```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
Content-Security-Policy: default-src 'self'; object-src 'none';script-src 'self'; style-src 'self'; report-uri /csp-report?token=;script-src-elem 'unsafe-inline'
X-Frame-Options: SAMEORIGIN
Content-Length: 3289
<h1>0 search results for '<script>alert(document.domain)</script>'</h1>
```

## 5. Why it works

1. **Header Parameter Reflection:** The `token` query parameter is concatenated directly into the response header without sanitizing control characters like `;`.
2. **CSP Directive Precedence:** Under W3C CSP Level 3 rules, `script-src-elem` explicitly controls `<script>` element execution and overrides the broader fallback `script-src` directive.
3. **Policy Overriding via Injection:** Appending `;script-src-elem 'unsafe-inline'` introduces a higher-precedence directive into the parsed policy chain. The browser evaluates this overriding directive and executes the inline `<script>` block without enforcing nonce verification.

## 6. What I tried that failed

- Injecting wildcard origins (`script-src-elem *`) failed because wildcards in CSP govern host domains/URLs and do not permit inline script execution without specifying `'unsafe-inline'`.
- Submitting standard inline XSS payloads without header manipulation failed because the base `script-src 'self'` directive blocked all nonced or inline script execution.

## 7. In a real target (bounty translation)

- Where it shows up: Web applications reflecting dynamic session, tracking, or telemetry tokens into `Content-Security-Policy-Report-Only` or `Report-To` headers without header attribute sanitization.
- Quick detection: Testing whether characters like `;` or `%0d%0a` reflected in HTTP headers alter parsed header directives in the browser developer tools.
- Impact: Full CSP defense bypass, enabling stored/reflected HTML injection to elevate to arbitrary JavaScript execution.
- In the report: Detail the response header reflection point, show how `script-src-elem` overrides existing `script-src` protections, demonstrate JS execution proof-of-concept, and recommend stripping header delimiters (`;`, `\r`, `\n`) from parameters before writing to response headers.

## 8. Bypass / variants noticed

- Injecting `script-src-attr 'unsafe-inline'` to enable inline HTML event handlers (`onload`, `onerror`) when script element tags are filtered.
- Using CRLF injection (`%0d%0a`) to inject an entirely new `Content-Security-Policy` header on servers vulnerable to HTTP response splitting.

## 9. Takeaway

CSP protections rely entirely on the integrity of the HTTP headers delivering them. Unsanitized parameter reflections inside header directives allow attackers to inject overriding directives like `script-src-elem`, rendering nonce and origin restrictions ineffective.
