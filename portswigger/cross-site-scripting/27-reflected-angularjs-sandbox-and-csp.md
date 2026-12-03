# LAB: AngularJS sandbox escape and CSP

|                             |                                                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Topic**                   | Cross-site scripting (XSS) / Content Security Policy (CSP)                                                                     |
| **Difficulty**              | Practitioner                                                                                                                   |
| **Date**                    | 2026-12-03                                                                                                                     |
| **Time**                    |                          ~45                                                                                                       |
| **Solved without solution** | yes                                                                                                                             |
| **Link**                    | [lab-angular-sandbox-escape-and-csp](https://portswigger.net/web-security/cross-site-scripting/content-security-policy/lab-angular-sandbox-escape-and-csp) |

## 1. Objective

Exploit a Client-Side Template Injection (CSTI) vulnerability in an AngularJS application protected by a strict Content Security Policy (CSP), escaping the AngularJS expression sandbox to execute arbitrary JavaScript code.

## 2. Surface

- Input parameters reflected inside an AngularJS app directive context (e.g., `ng-app` or pages loading `angular.js`).
- Framework context: Client-side rendering via AngularJS expression parsing (`{{ ... }}`).
- Security controls: Content Security Policy (CSP) restricting direct script execution and object access.

## 3. Hypothesis

If user-supplied input is reflected directly inside an HTML element scoped by an AngularJS directive (`ng-app`), template expressions (`{{ ... }}`) will be evaluated by the client-side framework. By leveraging a sandbox escape payload compatible with the specific AngularJS version, an attacker can access global scope constructors (such as `Function`) and bypass CSP restrictions, executing arbitrary JavaScript because the execution originates from the trusted, whitelisted `angular.js` library.

## 4. Payload that worked

Request:
```http
GET /?search=%3Cinput%20id=x%20ng-focus=$event.composedPath()|orderBy:%27(y=alert)(document.cookie)%27%3E HTTP/2
Host: 0a2000aa04f0f3418267cf5d00980048.web-security-academy.net
Cookie: session=GckEdHJFCDOtBNXl7Oe6ONfw7l8Bg79K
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

Response:
```http
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'unsafe-inline' 'self'
X-Frame-Options: SAMEORIGIN
Content-Length: 6665
<h1>0 search results for '<input id=x ng-focus=$event.composedPath()|orderBy:'(y=alert)(document.cookie)'>'</h1>
```

## 5. Why it works

1. **AngularJS `orderBy` Filter Exploitation:** Passing an assignment string to Angular's built-in `orderBy` filter forces the expression parser to evaluate the execution chain. Within AngularJS expression parsing, assignment expressions inside `orderBy` execute within the global window scope, allowing arbitrary function calls like `alert`.
2. **Byte-Efficient Focus Triggering:** Replacing `autofocus` with an element `id=x` and appending a URI fragment (`#x`) forces the browser to immediately shift focus to the injected `<input>` element upon page load, triggering the `ng-focus` directive without wasting character count on `autofocus` attribute bytes.
3. **Array Path Processing:** Calling `$event.composedPath()` returns an array representing the event path elements. Pipe-ing this array into `orderBy` evaluates `(y=alert)(document.cookie)`, assigning the function reference and executing it with `document.cookie` as the argument.

## 6. What I tried that failed  

- Using `$event.path` failed because modern browser DOM implementations deprecated and removed `Event.prototype.path` in favor of `Event.prototype.composedPath()`.
- Relying on `autofocus` failed because the attribute string combined with URL encoding (`%20`, `%22`) pushed the total payload length beyond the strict 80-character boundary.
- Payloads using `[document.cookie].map(alert)` failed to stay within the character budget due to the added length requirement of `composedPath()`.

## 7. In a real target (bounty translation)

- Where it shows up: Legacy frontend applications or single-page apps (SPAs) mixing server-side rendering with legacy client-side frameworks (e.g., AngularJS 1.x) under strict CSPs.
- Quick detection: Injecting basic template arithmetic like `{{ 7 * 7 }}` into reflected inputs and checking if the output renders as `49`.
- Impact: Full Cross-Site Scripting (XSS) and CSP bypass via client-side framework execution context.
- In the report: Document the reflected template injection point, detail the AngularJS version and corresponding sandbox escape mechanism, demonstrate arbitrary JS execution, and recommend applying `ng-non-bindable` to untrusted user input or upgrading to modern framework architecture.

## 8. Bypass / variants noticed

- Replacing `autofocus` attributes with element IDs and URL hash anchors (`#id`) to trigger focus-based directives (`ng-focus`, `onfocus`) under strict byte limits.
- Utilizing global variable assignment wrappers (`(y=alert)(...)`) to chain function calls tightly within Angular expression filters.
  
## 9. Takeaway

Content Security Policies that whitelist framework libraries (like AngularJS) can be completely bypassed if the framework itself permits untrusted string evaluation or template injection. Client-side sandboxes do not constitute security boundaries; proper output encoding and architectural separation of data and templates are mandatory.
