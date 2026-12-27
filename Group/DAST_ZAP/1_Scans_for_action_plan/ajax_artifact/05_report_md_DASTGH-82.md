# ZAP Scanning Report

ZAP by [Checkmarx](https://checkmarx.com/).


## Summary of Alerts

| Risk Level | Number of Alerts |
| --- | --- |
| High | 0 |
| Medium | 4 |
| Low | 7 |
| Informational | 5 |




## Insights

| Level | Reason | Site | Description | Statistic |
| --- | --- | --- | --- | --- |
| Low | Warning |  | ZAP errors logged - see the zap.log file for details | 142    |
| Low | Warning |  | ZAP warnings logged - see the zap.log file for details | 83    |
| Info | Informational | http://localhost:3000 | Percentage of responses with status code 2xx | 64 % |
| Info | Informational | http://localhost:3000 | Percentage of responses with status code 3xx | 35 % |
| Info | Informational | http://localhost:3000 | Percentage of responses with status code 4xx | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type application/javascript | 22 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type application/json | 4 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type font/woff | 2 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type font/woff2 | 2 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type image/jpeg | 20 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type image/png | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type image/x-icon | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type text/css | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type text/html | 31 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type text/x-component | 11 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with method GET | 98 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with method POST | 1 % |
| Info | Informational | http://localhost:3000 | Count of total endpoints | 135    |
| Info | Informational | http://localhost:3000 | Percentage of slow responses | 1 % |
| Info | Informational | https://elfsightcdn.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://elfsightcdn.com | Percentage of endpoints with content type application/javascript | 100 % |
| Info | Informational | https://elfsightcdn.com | Percentage of endpoints with method GET | 100 % |
| Info | Informational | https://elfsightcdn.com | Count of total endpoints | 1    |
| Info | Informational | https://elfsightcdn.com | Percentage of slow responses | 14 % |







## Alerts

| Name | Risk Level | Number of Instances |
| --- | --- | --- |
| CSP: Wildcard Directive | Medium | Systemic |
| CSP: style-src unsafe-inline | Medium | Systemic |
| Content Security Policy (CSP) Header Not Set | Medium | 1 |
| Sub Resource Integrity Attribute Missing | Medium | Systemic |
| Big Redirect Detected (Potential Sensitive Information Leak) | Low | 2 |
| Cookie No HttpOnly Flag | Low | Systemic |
| Cross-Origin-Embedder-Policy Header Missing or Invalid | Low | 4 |
| Cross-Origin-Opener-Policy Header Missing or Invalid | Low | 4 |
| Cross-Origin-Resource-Policy Header Missing or Invalid | Low | 4 |
| Permissions Policy Header Not Set | Low | Systemic |
| Server Leaks Information via "X-Powered-By" HTTP Response Header Field(s) | Low | Systemic |
| Information Disclosure - Sensitive Information in URL | Informational | 1 |
| Modern Web Application | Informational | Systemic |
| Non-Storable Content | Informational | Systemic |
| Retrieved from Cache | Informational | Systemic |
| Session Management Response Identified | Informational | 1 |




## Alert Detail



### [ CSP: Wildcard Directive ](https://www.zaproxy.org/docs/alerts/10055/)



##### Medium (High)

### Description

Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks. Including (but not limited to) Cross Site Scripting (XSS), and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-N2IzZTRmMmItNmE5NS00MDViLWI4NzgtYWQ0Zjg2NDYzY2U0' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-NDRmYTg0ZDEtMGI3OC00OTJhLTg3NDgtZTE4NDU4ZGE4NDcw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-YjE3OGFhNDItZjc2MS00OWNmLThmMjYtM2Q4NjcyNDIzMGRh' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MzA1MmMwMDQtZWE1MS00YmUzLTk5MjgtMjRlYzIwNTAwMzIw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MjBmYjIxMWMtZmJhZS00ZTEzLWFiM2EtMjQ1M2MyMjE1ZWYw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`

Instances: Systemic


### Solution

Ensure that your web server, application server, load balancer, etc. is properly configured to set the Content-Security-Policy header.

### Reference


* [ https://www.w3.org/TR/CSP/ ](https://www.w3.org/TR/CSP/)
* [ https://caniuse.com/#search=content+security+policy ](https://caniuse.com/#search=content+security+policy)
* [ https://content-security-policy.com/ ](https://content-security-policy.com/)
* [ https://github.com/HtmlUnit/htmlunit-csp ](https://github.com/HtmlUnit/htmlunit-csp)
* [ https://web.dev/articles/csp#resource-options ](https://web.dev/articles/csp#resource-options)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 15

#### Source ID: 3

### [ CSP: style-src unsafe-inline ](https://www.zaproxy.org/docs/alerts/10055/)



##### Medium (High)

### Description

Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks. Including (but not limited to) Cross Site Scripting (XSS), and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-N2IzZTRmMmItNmE5NS00MDViLWI4NzgtYWQ0Zjg2NDYzY2U0' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-NDRmYTg0ZDEtMGI3OC00OTJhLTg3NDgtZTE4NDU4ZGE4NDcw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-YjE3OGFhNDItZjc2MS00OWNmLThmMjYtM2Q4NjcyNDIzMGRh' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MzA1MmMwMDQtZWE1MS00YmUzLTk5MjgtMjRlYzIwNTAwMzIw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MjBmYjIxMWMtZmJhZS00ZTEzLWFiM2EtMjQ1M2MyMjE1ZWYw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`

Instances: Systemic


### Solution

Ensure that your web server, application server, load balancer, etc. is properly configured to set the Content-Security-Policy header.

### Reference


* [ https://www.w3.org/TR/CSP/ ](https://www.w3.org/TR/CSP/)
* [ https://caniuse.com/#search=content+security+policy ](https://caniuse.com/#search=content+security+policy)
* [ https://content-security-policy.com/ ](https://content-security-policy.com/)
* [ https://github.com/HtmlUnit/htmlunit-csp ](https://github.com/HtmlUnit/htmlunit-csp)
* [ https://web.dev/articles/csp#resource-options ](https://web.dev/articles/csp#resource-options)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 15

#### Source ID: 3

### [ Content Security Policy (CSP) Header Not Set ](https://www.zaproxy.org/docs/alerts/10038/)



##### Medium (High)

### Description

Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks, including Cross Site Scripting (XSS) and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

* URL: http://localhost:3000/api/auth
  * Node Name: `http://localhost:3000/api/auth`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: ``


Instances: 1

### Solution

Ensure that your web server, application server, load balancer, etc. is configured to set the Content-Security-Policy header.

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
* [ https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html ](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
* [ https://www.w3.org/TR/CSP/ ](https://www.w3.org/TR/CSP/)
* [ https://w3c.github.io/webappsec-csp/ ](https://w3c.github.io/webappsec-csp/)
* [ https://web.dev/articles/csp ](https://web.dev/articles/csp)
* [ https://caniuse.com/#feat=contentsecuritypolicy ](https://caniuse.com/#feat=contentsecuritypolicy)
* [ https://content-security-policy.com/ ](https://content-security-policy.com/)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 15

#### Source ID: 3

### [ Sub Resource Integrity Attribute Missing ](https://www.zaproxy.org/docs/alerts/90003/)



##### Medium (High)

### Description

The integrity attribute is missing on a script or link tag served by an external server. The integrity tag prevents an attacker who have gained access to this server from injecting a malicious content.

* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="M2IxNTIwNWYtNzU0Yy00YTEzLTk4YjUtMDA5ZDQ2NzYyZDcx"/>`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="NzFiM2E4MmItZTQ4NS00ZDBjLWFkMzYtNzBmYzViOTlkNmQ0"/>`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="NzY4NWZjNDMtN2FkNC00OTg3LWI0ZjYtMzNiMjQ0OTU0MzFh"/>`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="YjE3OGFhNDItZjc2MS00OWNmLThmMjYtM2Q4NjcyNDIzMGRh"/>`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="ZjYzZTEyMzQtYWJmYS00MWFlLWI2M2ItM2EyZDk3MGFiOGVk"/>`
  * Other Info: ``

Instances: Systemic


### Solution

Provide a valid integrity attribute to the tag.

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity ](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Subresource_Integrity)


#### CWE Id: [ 345 ](https://cwe.mitre.org/data/definitions/345.html)


#### WASC Id: 15

#### Source ID: 3

### [ Big Redirect Detected (Potential Sensitive Information Leak) ](https://www.zaproxy.org/docs/alerts/10044/)



##### Low (Medium)

### Description

The server has responded with a redirect that seems to provide a large response. This may indicate that although the server sent a redirect it also responded with body content (which may include sensitive details, PII, etc.).

* URL: http://localhost:3000
  * Node Name: `http://localhost:3000`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Location header URI length: 5 [/home].
Predicted response size: 305.
Response Body Length: 8,383.`
* URL: http://localhost:3000/
  * Node Name: `http://localhost:3000/`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Location header URI length: 5 [/home].
Predicted response size: 305.
Response Body Length: 8,383.`


Instances: 2

### Solution

Ensure that no sensitive information is leaked via redirect responses. Redirect responses should have almost no content.

### Reference



#### CWE Id: [ 201 ](https://cwe.mitre.org/data/definitions/201.html)


#### WASC Id: 13

#### Source ID: 3

### [ Cookie No HttpOnly Flag ](https://www.zaproxy.org/docs/alerts/10010/)



##### Low (Medium)

### Description

A cookie has been set without the HttpOnly flag, which means that the cookie can be accessed by JavaScript. If a malicious script can be run on this page then the cookie will be accessible and can be transmitted to another site. If this is a session cookie then session hijacking may be possible.

* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `nc_currency`
  * Attack: ``
  * Evidence: `set-cookie: nc_currency`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `nc_market`
  * Attack: ``
  * Evidence: `set-cookie: nc_market`
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `nc_currency`
  * Attack: ``
  * Evidence: `set-cookie: nc_currency`
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `nc_market`
  * Attack: ``
  * Evidence: `set-cookie: nc_market`
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `nc_currency`
  * Attack: ``
  * Evidence: `set-cookie: nc_currency`
  * Other Info: ``

Instances: Systemic


### Solution

Ensure that the HttpOnly flag is set for all cookies.

### Reference


* [ https://community.owasp.org/HttpOnly ](https://community.owasp.org/HttpOnly)


#### CWE Id: [ 1004 ](https://cwe.mitre.org/data/definitions/1004.html)


#### WASC Id: 13

#### Source ID: 3

### [ Cross-Origin-Embedder-Policy Header Missing or Invalid ](https://www.zaproxy.org/docs/alerts/90004/)



##### Low (Medium)

### Description

Cross-Origin-Embedder-Policy header is a response header that prevents a document from loading any cross-origin resources that don't explicitly grant the document permission (using CORP or CORS).

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: `Cross-Origin-Embedder-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `Cross-Origin-Embedder-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `Cross-Origin-Embedder-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `Cross-Origin-Embedder-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``


Instances: 4

### Solution

Ensure that the application/web server sets the Cross-Origin-Embedder-Policy header appropriately, and that it sets the Cross-Origin-Embedder-Policy header to 'require-corp' for documents.
If possible, ensure that the end user uses a standards-compliant and modern web browser that supports the Cross-Origin-Embedder-Policy header (https://caniuse.com/mdn-http_headers_cross-origin-embedder-policy).

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 14

#### Source ID: 3

### [ Cross-Origin-Opener-Policy Header Missing or Invalid ](https://www.zaproxy.org/docs/alerts/90004/)



##### Low (Medium)

### Description

Cross-Origin-Opener-Policy header is a response header that allows a site to control if others included documents share the same browsing context. Sharing the same browsing context with untrusted documents might lead to data leak.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: `Cross-Origin-Opener-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `Cross-Origin-Opener-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `Cross-Origin-Opener-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `Cross-Origin-Opener-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``


Instances: 4

### Solution

Ensure that the application/web server sets the Cross-Origin-Opener-Policy header appropriately, and that it sets the Cross-Origin-Opener-Policy header to 'same-origin' for documents.
'same-origin-allow-popups' is considered as less secured and should be avoided.
If possible, ensure that the end user uses a standards-compliant and modern web browser that supports the Cross-Origin-Opener-Policy header (https://caniuse.com/mdn-http_headers_cross-origin-opener-policy).

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 14

#### Source ID: 3

### [ Cross-Origin-Resource-Policy Header Missing or Invalid ](https://www.zaproxy.org/docs/alerts/90004/)



##### Low (Medium)

### Description

Cross-Origin-Resource-Policy header is an opt-in header designed to counter side-channels attacks like Spectre. Resource should be specifically set as shareable amongst different origins.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: `Cross-Origin-Resource-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `Cross-Origin-Resource-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `Cross-Origin-Resource-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `Cross-Origin-Resource-Policy`
  * Attack: ``
  * Evidence: ``
  * Other Info: ``


Instances: 4

### Solution

Ensure that the application/web server sets the Cross-Origin-Resource-Policy header appropriately, and that it sets the Cross-Origin-Resource-Policy header to 'same-origin' for all web pages.
'same-site' is considered as less secured and should be avoided.
If resources must be shared, set the header to 'cross-origin'.
If possible, ensure that the end user uses a standards-compliant and modern web browser that supports the Cross-Origin-Resource-Policy header (https://caniuse.com/mdn-http_headers_cross-origin-resource-policy).

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 14

#### Source ID: 3

### [ Permissions Policy Header Not Set ](https://www.zaproxy.org/docs/alerts/10063/)



##### Low (Medium)

### Description

Permissions Policy Header is an added layer of security that helps to restrict from unauthorized access or usage of browser/client features by web resources. This policy ensures the user privacy by limiting or specifying the features of the browsers can be used by the web resources. Permissions Policy provides a set of standard HTTP headers that allow website owners to limit which features of browsers can be used by the page such as camera, microphone, location, full screen etc.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: ``

Instances: Systemic


### Solution

Ensure that your web server, application server, load balancer, etc. is configured to set the Permissions-Policy header.

### Reference


* [ https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy)
* [ https://developer.chrome.com/blog/feature-policy/ ](https://developer.chrome.com/blog/feature-policy/)
* [ https://scotthelme.co.uk/a-new-security-header-feature-policy/ ](https://scotthelme.co.uk/a-new-security-header-feature-policy/)
* [ https://w3c.github.io/webappsec-feature-policy/ ](https://w3c.github.io/webappsec-feature-policy/)
* [ https://www.smashingmagazine.com/2018/12/feature-policy/ ](https://www.smashingmagazine.com/2018/12/feature-policy/)


#### CWE Id: [ 693 ](https://cwe.mitre.org/data/definitions/693.html)


#### WASC Id: 15

#### Source ID: 3

### [ Server Leaks Information via "X-Powered-By" HTTP Response Header Field(s) ](https://www.zaproxy.org/docs/alerts/10037/)



##### Low (Medium)

### Description

The web/application server is leaking information via one or more "X-Powered-By" HTTP response headers. Access to such information may facilitate attackers identifying other frameworks/components your web application is reliant upon and the vulnerabilities such components may be subject to.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `X-Powered-By: Next.js`
  * Other Info: ``
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `X-Powered-By: Next.js`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `X-Powered-By: Next.js`
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `X-Powered-By: Next.js`
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `X-Powered-By: Next.js`
  * Other Info: ``

Instances: Systemic


### Solution

Ensure that your web server, application server, load balancer, etc. is configured to suppress "X-Powered-By" headers.

### Reference


* [ https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework/ ](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/01-Information_Gathering/08-Fingerprint_Web_Application_Framework/)
* [ https://www.troyhunt.com/shhh-dont-let-your-response-headers/ ](https://www.troyhunt.com/shhh-dont-let-your-response-headers/)


#### CWE Id: [ 497 ](https://cwe.mitre.org/data/definitions/497.html)


#### WASC Id: 13

#### Source ID: 3

### [ Information Disclosure - Sensitive Information in URL ](https://www.zaproxy.org/docs/alerts/10024/)



##### Informational (Medium)

### Description

The request appeared to contain sensitive information leaked in the URL. This can violate PCI and most organizational compliance policies. You can configure the list of strings for this check to add or remove values specific to your environment.

* URL: http://localhost:3000/contact%3Femail=zaproxy%2540example.com&firstName=ZAP&message=Zaproxy+alias+impedit+expedita+quisquam+pariatur+exercitationem.+Nemo+rerum+eveniet+dolores+rem+quia+dignissimos.&phone=9999999999&subject=Zaproxy+dolore+alias+impedit+expedita+quisquam.
  * Node Name: `http://localhost:3000/contact (email,firstName,message,phone,subject)`
  * Method: `GET`
  * Parameter: `email`
  * Attack: ``
  * Evidence: `zaproxy@example.com`
  * Other Info: `The URL contains email address(es).`


Instances: 1

### Solution

Do not pass sensitive information in URIs.

### Reference



#### CWE Id: [ 598 ](https://cwe.mitre.org/data/definitions/598.html)


#### WASC Id: 13

#### Source ID: 3

### [ Modern Web Application ](https://www.zaproxy.org/docs/alerts/10109/)



##### Informational (Medium)

### Description

The application appears to be a modern web application. If you need to explore it automatically then the Client Spider may well be more effective than the standard one.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-primary transition-colors"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-facebook" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg></a>`
  * Other Info: `Links have been found that do not have traditional href attributes, which is an indication that this is a modern web application.`
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-primary transition-colors"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-facebook" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg></a>`
  * Other Info: `Links have been found that do not have traditional href attributes, which is an indication that this is a modern web application.`
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-primary transition-colors"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-facebook" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg></a>`
  * Other Info: `Links have been found that do not have traditional href attributes, which is an indication that this is a modern web application.`
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-primary transition-colors"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-facebook" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg></a>`
  * Other Info: `Links have been found that do not have traditional href attributes, which is an indication that this is a modern web application.`
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<a href="#" class="w-10 h-10 bg-gray-800 rounded-full flex items-center justify-center hover:bg-primary transition-colors"><svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-facebook" aria-hidden="true"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg></a>`
  * Other Info: `Links have been found that do not have traditional href attributes, which is an indication that this is a modern web application.`

Instances: Systemic


### Solution

This is an informational alert and so no changes are required.

### Reference




#### Source ID: 3

### [ Non-Storable Content ](https://www.zaproxy.org/docs/alerts/10049/)



##### Informational (Medium)

### Description

The response contents are not storable by caching components such as proxy servers. If the response does not contain sensitive, personal or user-specific information, it may benefit from being stored and cached, to improve performance.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `no-store`
  * Other Info: ``
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `no-store`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `no-store`
  * Other Info: ``
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `no-store`
  * Other Info: ``
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `no-store`
  * Other Info: ``

Instances: Systemic


### Solution

The content may be marked as storable by ensuring that the following conditions are satisfied:
The request method must be understood by the cache and defined as being cacheable ("GET", "HEAD", and "POST" are currently defined as cacheable)
The response status code must be understood by the cache (one of the 1XX, 2XX, 3XX, 4XX, or 5XX response classes are generally understood)
The "no-store" cache directive must not appear in the request or response header fields
For caching by "shared" caches such as "proxy" caches, the "private" response directive must not appear in the response
For caching by "shared" caches such as "proxy" caches, the "Authorization" header field must not appear in the request, unless the response explicitly allows it (using one of the "must-revalidate", "public", or "s-maxage" Cache-Control response directives)
In addition to the conditions above, at least one of the following conditions must also be satisfied by the response:
It must contain an "Expires" header field
It must contain a "max-age" response directive
For "shared" caches such as "proxy" caches, it must contain a "s-maxage" response directive
It must contain a "Cache Control Extension" that allows it to be cached
It must have a status code that is defined as cacheable by default (200, 203, 204, 206, 300, 301, 404, 405, 410, 414, 501).

### Reference


* [ https://datatracker.ietf.org/doc/html/rfc7234 ](https://datatracker.ietf.org/doc/html/rfc7234)
* [ https://datatracker.ietf.org/doc/html/rfc7231 ](https://datatracker.ietf.org/doc/html/rfc7231)
* [ https://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html ](https://www.w3.org/Protocols/rfc2616/rfc2616-sec13.html)


#### CWE Id: [ 524 ](https://cwe.mitre.org/data/definitions/524.html)


#### WASC Id: 13

#### Source ID: 3

### [ Retrieved from Cache ](https://www.zaproxy.org/docs/alerts/10050/)



##### Informational (Medium)

### Description

The content was retrieved from a shared cache. If the response data is sensitive, personal or user-specific, this may result in sensitive information being leaked. In some cases, this may even result in a user gaining complete control of the session of another user, depending on the configuration of the caching components in use in their environment. This is primarily an issue where caching servers such as "proxy" caches are configured on the local network. This configuration is typically found in corporate or educational environments, for instance.

* URL: https://elfsightcdn.com/platform.js
  * Node Name: `https://elfsightcdn.com/platform.js`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `Age: 2224`
  * Other Info: `The presence of the 'Age' header indicates that a HTTP/1.1 compliant caching server is in use.`
* URL: https://elfsightcdn.com/platform.js
  * Node Name: `https://elfsightcdn.com/platform.js`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `Age: 2358`
  * Other Info: `The presence of the 'Age' header indicates that a HTTP/1.1 compliant caching server is in use.`
* URL: https://elfsightcdn.com/platform.js
  * Node Name: `https://elfsightcdn.com/platform.js`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `Age: 2480`
  * Other Info: `The presence of the 'Age' header indicates that a HTTP/1.1 compliant caching server is in use.`
* URL: https://elfsightcdn.com/platform.js
  * Node Name: `https://elfsightcdn.com/platform.js`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `Age: 2605`
  * Other Info: `The presence of the 'Age' header indicates that a HTTP/1.1 compliant caching server is in use.`
* URL: https://elfsightcdn.com/platform.js
  * Node Name: `https://elfsightcdn.com/platform.js`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `Age: 2732`
  * Other Info: `The presence of the 'Age' header indicates that a HTTP/1.1 compliant caching server is in use.`

Instances: Systemic


### Solution

Validate that the response does not contain sensitive, personal or user-specific information. If it does, consider the use of the following HTTP response headers, to limit, or prevent the content being stored and retrieved from the cache by another user:
Cache-Control: no-cache, no-store, must-revalidate, private
Pragma: no-cache
Expires: 0
This configuration directs both HTTP 1.0 and HTTP 1.1 compliant caching servers to not store the response, and to not retrieve the response (without validation) from the cache, in response to a similar request.

### Reference


* [ https://datatracker.ietf.org/doc/html/rfc7234 ](https://datatracker.ietf.org/doc/html/rfc7234)
* [ https://datatracker.ietf.org/doc/html/rfc7231 ](https://datatracker.ietf.org/doc/html/rfc7231)
* [ https://www.rfc-editor.org/rfc/rfc9110.html ](https://www.rfc-editor.org/rfc/rfc9110.html)


#### CWE Id: [ 525 ](https://cwe.mitre.org/data/definitions/525.html)


#### Source ID: 3

### [ Session Management Response Identified ](https://www.zaproxy.org/docs/alerts/10112/)



##### Informational (Medium)

### Description

The given response has been identified as containing a session management token. The 'Other Info' field contains a set of header tokens that can be used in the Header Based Session Management Method. If the request is in a context which has a Session Management Method set to "Auto-Detect" then this rule will change the session management to use the tokens identified.

* URL: http://localhost:3000/api/auth/session
  * Node Name: `http://localhost:3000/api/auth/session`
  * Method: `GET`
  * Parameter: `next-auth.callback-url`
  * Attack: ``
  * Evidence: `next-auth.callback-url`
  * Other Info: `cookie:next-auth.callback-url
cookie:next-auth.csrf-token`


Instances: 1

### Solution

This is an informational alert rather than a vulnerability and so there is nothing to fix.

### Reference


* [ https://www.zaproxy.org/docs/desktop/addons/authentication-helper/session-mgmt-id/ ](https://www.zaproxy.org/docs/desktop/addons/authentication-helper/session-mgmt-id/)



#### Source ID: 3


