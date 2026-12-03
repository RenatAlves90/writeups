# LAB: CSRF where token validation depends on token being present

|                             |                                                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Topic**                   | Cross-site request forgery (CSRF)                                                                                              |
| **Difficulty**              | Practitioner                                                                                                                   |
| **Date**                    | 2026-12-03                                                                                                                     |
| **Time**                    |                           ~10                                                                                                      |
| **Solved without solution** | yes                                                                                                                             |
| **Link**                    | [lab-token-validation-depends-on-token-being-present](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-token-being-present) |

## 1. Objective

Exploit a logic flaw in an application's anti-CSRF implementation where the server validates the CSRF token if it is present in the request, but skips validation entirely if the token parameter is completely omitted.

## 2. Surface

- State-changing endpoint: Email change functionality (`POST /my-account/change-email`).
- Defensive controls: Anti-CSRF token parameter (`csrf`) expected in the request body.
- Flaw context: Conditional verification logic (`if (csrf != null) validate(csrf)` instead of enforcing mandatory token presence).

## 3. Hypothesis

If the server-side backend validates the anti-CSRF token only when the parameter is supplied in the request body, removing the entire `csrf` parameter from a state-changing `POST` request will bypass the validation check, allowing an attacker to execute a standard CSRF attack using an HTML form auto-submission.

## 4. Payload that worked

Request
```http
POST /my-account/change-email HTTP/2
Host: <host>.web-security-academy.net
Cookie: session=sess
Content-Length: 31
Cache-Control: max-age=0
Sec-Ch-Ua: "Not:A-Brand";v="8", "Chromium";v="156"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "Linux"
Accept-Language: en-US,en;q=0.9
Upgrade-Insecure-Requests: 1
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36
Origin: https://<host>.web-security-academy.net
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/jxl,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: https://<host>.web-security-academy.net/my-account?id=wiener
Accept-Encoding: gzip, deflate, br
Priority: u=0, i

email=pwned%40normal-user.net
--
<html>
    <body>
        <form action="https://<host>.web-security-academy.net/my-account/change-email" method="POST">
            <input type="hidden" name="email" value="pwned@evil-user.net" />
        </form>
        <script>
            document.forms[0].submit();
        </script>
    </body>
</html>
```
Response
```http
HTTP/2 302 Found
Location: /login
Set-Cookie: session=ZyAFvFfIB15RO9mgOh29MBtm8loXExJU; Secure; HttpOnly; SameSite=None
X-Frame-Options: SAMEORIGIN
Content-Length: 0
```

## 5. Why it works

1. **Conditional Validation Flaw:** The server-side backend implements anti-CSRF token checking conditionally (`if (csrf != null)`), only executing the validation logic if the `csrf` parameter key exists within the incoming request payload.
2. **Parameter Omission Bypass:** Stripping the `csrf` input field entirely from the HTML form payload prevents the parameter from being sent in the HTTP request body. The application logic interprets the absence of the key as an un-protected request path and skips token verification completely.
3. **Automatic Session Credential Transmission:** Because authentication relies on standard browser cookies without strict `SameSite` isolation, the victim's session cookie is automatically attached to the cross-site POST request upon form auto-submission, executing the email change action.

## 6. What I tried that failed

- Submitting a request with an empty `csrf` parameter (`csrf=`) failed because the server detected the presence of the key, triggered the validation routine, and rejected the request due to an invalid token value.
- Submitting an arbitrary or mismatched string value (e.g., `csrf=invalid`) failed because the backend successfully validated the string against the active session token and returned a `403 Forbidden` response.
  
## 7. In a real target (bounty translation)

- Where it shows up: Endpoints where anti-CSRF validation middleware checks for parameter existence before executing token comparison, or where legacy APIs treat optional parameters loosely.
- Quick detection: Intercepting a state-changing `POST` request in Burp Suite, completely removing the `csrf` parameter key-value pair, and checking if the server processes the request with a `200 OK` or `302 Found` response.
- Impact: Complete CSRF defense bypass, enabling unauthenticated state changes against victim sessions.
- In the report: Detail the conditional parameter existence check, show the request difference between invalid tokens (rejected) and missing tokens (accepted), and recommend enforcing strict, mandatory token validation for all state-changing endpoints.

## 8. Bypass / variants noticed

- Testing parameter presence across all state-changing forms by stripping parameter keys in Burp Suite to identify endpoints using weak presence-based conditional checks (`if key in payload`).
- Combining parameter omission with content-type manipulation (e.g., switching from `application/x-www-form-urlencoded` to `text/plain` or `multipart/form-data`) when WAFs enforce parameter presence only under specific media types.
  
## 9. Takeaway

Anti-CSRF validation must strictly require the presence of a token parameter. Checking validity only when a parameter is provided creates a structural flaw that allows attackers to bypass security controls by simply stripping the parameter from the payload.
