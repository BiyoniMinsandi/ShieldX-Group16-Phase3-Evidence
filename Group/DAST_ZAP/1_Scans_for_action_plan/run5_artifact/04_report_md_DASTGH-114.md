# ZAP Scanning Report

ZAP by [Checkmarx](https://checkmarx.com/).


## Summary of Alerts

| Risk Level | Number of Alerts |
| --- | --- |
| High | 1 |
| Medium | 4 |
| Low | 7 |
| Informational | 5 |




## Insights

| Level | Reason | Site | Description | Statistic |
| --- | --- | --- | --- | --- |
| Medium | Exceeded High | http://localhost:3000 | Percentage of responses with status code 4xx | 50 % |
| Low | Warning |  | ZAP errors logged - see the zap.log file for details | 24    |
| Low | Warning |  | ZAP warnings logged - see the zap.log file for details | 21    |
| Low | Exceeded High | https://wa.me | Percentage of slow responses | 60 % |
| Info | Informational | http://localhost:3000 | Percentage of responses with status code 2xx | 68 % |
| Info | Informational | http://localhost:3000 | Percentage of responses with status code 3xx | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type application/javascript | 29 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type image/jpeg | 24 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type image/png | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type image/x-icon | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type text/css | 1 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with content type text/html | 41 % |
| Info | Informational | http://localhost:3000 | Percentage of endpoints with method GET | 100 % |
| Info | Informational | http://localhost:3000 | Count of total endpoints | 105    |
| Info | Informational | http://localhost:3000 | Percentage of slow responses | 1 % |
| Info | Informational | https://core.service.elfsight.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://core.service.elfsight.com | Percentage of slow responses | 68 % |
| Info | Informational | https://elfsightcdn.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://elfsightcdn.com | Percentage of slow responses | 100 % |
| Info | Informational | https://fonts.googleapis.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://fonts.gstatic.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://lh3.googleusercontent.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://lh3.googleusercontent.com | Percentage of slow responses | 10 % |
| Info | Informational | https://mail.google.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://maps.googleapis.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://maps.googleapis.com | Percentage of slow responses | 6 % |
| Info | Informational | https://maps.gstatic.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://mt0.google.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://mt0.google.com | Percentage of slow responses | 1 % |
| Info | Informational | https://ogads-pa.clients6.google.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://phosphor.utils.elfsightcdn.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://phosphor.utils.elfsightcdn.com | Percentage of slow responses | 27 % |
| Info | Informational | https://places.googleapis.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://play.google.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://service-reviews-ultimate.elfsight.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://service-reviews-ultimate.elfsight.com | Percentage of slow responses | 82 % |
| Info | Informational | https://static.elfsight.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://static.elfsight.com | Percentage of slow responses | 40 % |
| Info | Informational | https://static.whatsapp.net | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://static.whatsapp.net | Percentage of slow responses | 26 % |
| Info | Informational | https://tpc.googlesyndication.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://universe-static.elfsightcdn.com | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://universe-static.elfsightcdn.com | Percentage of slow responses | 41 % |
| Info | Informational | https://wa.me | Percentage of responses with status code 2xx | 100 % |
| Info | Informational | https://www.google.com | Percentage of responses with status code 2xx | 100 % |
| Info | Exceeded Low | https://www.google.com | Percentage of slow responses | 15 % |
| Info | Informational | https://www.gstatic.com | Percentage of responses with status code 2xx | 100 % |







## Alerts

| Name | Risk Level | Number of Instances |
| --- | --- | --- |
| Source Code Disclosure - File Inclusion | High | 1 |
| CSP: Wildcard Directive | Medium | Systemic |
| CSP: style-src unsafe-inline | Medium | Systemic |
| Content Security Policy (CSP) Header Not Set | Medium | 1 |
| Sub Resource Integrity Attribute Missing | Medium | 3 |
| Big Redirect Detected (Potential Sensitive Information Leak) | Low | 2 |
| Cookie No HttpOnly Flag | Low | Systemic |
| Cross-Origin-Embedder-Policy Header Missing or Invalid | Low | 4 |
| Cross-Origin-Opener-Policy Header Missing or Invalid | Low | 4 |
| Cross-Origin-Resource-Policy Header Missing or Invalid | Low | 4 |
| Permissions Policy Header Not Set | Low | Systemic |
| Server Leaks Information via "X-Powered-By" HTTP Response Header Field(s) | Low | Systemic |
| Cookie Slack Detector | Informational | Systemic |
| Information Disclosure - Sensitive Information in URL | Informational | 1 |
| Modern Web Application | Informational | Systemic |
| Non-Storable Content | Informational | Systemic |
| User Agent Fuzzer | Informational | Systemic |




## Alert Detail



### [ Source Code Disclosure - File Inclusion ](https://www.zaproxy.org/docs/alerts/43/)



##### High (Medium)

### Description

The Path Traversal attack technique allows an attacker access to files, directories, and commands that potentially reside outside the web document root directory. An attacker may manipulate a URL in such a way that the web site will execute or reveal the contents of arbitrary files anywhere on the web server. Any device that exposes an HTTP-based interface is potentially vulnerable to Path Traversal.

Most web sites restrict user access to a specific portion of the file-system, typically called the "web document root" or "CGI root" directory. These directories contain the files intended for user access and the executable necessary to drive web application functionality. To access files or execute commands anywhere on the file-system, Path Traversal attacks will utilize the ability of special-characters sequences.

The most basic Path Traversal attack uses the "../" special-character sequence to alter the resource location requested in the URL. Although most popular web servers will prevent this technique from escaping the web document root, alternate encodings of the "../" sequence may help bypass the security filters. These method variations include valid and invalid Unicode-encoding ("..%u2216" or "..%c0%af") of the forward slash character, backslash characters ("..\") on Windows-based servers, URL encoded characters "%2e%2e%2f"), and double URL encoding ("..%255c") of the backslash character.

Even if the web server properly restricts Path Traversal attempts in the URL path, a web application itself may still be vulnerable due to improper handling of user-supplied input. This is a common problem of web applications that use template mechanisms or load static text from files. In variations of the attack, the original URL parameter value is substituted with the file name of one of the web application's dynamic scripts. Consequently, the results can reveal source code because the file is interpreted as text instead of an executable script. These techniques often employ additional special characters such as the dot (".") to reveal the listing of the current working directory, or "%00" NULL characters in order to bypass rudimentary file extension checks.

* URL: http://localhost:3000/_next/image%3Fq=75&url=%252Fimages%252Fteam%252F4.jpeg&w=640
  * Node Name: `http://localhost:3000/_next/image (q,url,w)`
  * Method: `GET`
  * Parameter: `url`
  * Attack: `/image`
  * Evidence: ``
  * Other Info: `The output for the source code filename [/image] differs sufficiently from that of the random parameter [sdlefftxvtkchyoldxlzhcxfybioboxmgbzdqo], at [26%], compared to a threshold of [75%]`


Instances: 1

### Solution

Assume all input is malicious. Use an "accept known good" input validation strategy, i.e., use an allow list of acceptable inputs that strictly conform to specifications. Reject any input that does not strictly conform to specifications, or transform it into something that does. Do not rely exclusively on looking for malicious or malformed inputs (i.e., do not rely on a deny list). However, deny lists can be useful for detecting potential attacks or determining which inputs are so malformed that they should be rejected outright.

When performing input validation, consider all potentially relevant properties, including length, type of input, the full range of acceptable values, missing or extra inputs, syntax, consistency across related fields, and conformance to business rules. As an example of business rule logic, "boat" may be syntactically valid because it only contains alphanumeric characters, but it is not valid if you are expecting colors such as "red" or "blue."

For filenames, use stringent allow lists that limit the character set to be used. If feasible, only allow a single "." character in the filename to avoid weaknesses, and exclude directory separators such as "/". Use an allow list of allowable file extensions.

Warning: if you attempt to cleanse your data, then do so that the end result is not in the form that can be dangerous. A sanitizing mechanism can remove characters such as '.' and ';' which may be required for some exploits. An attacker can try to fool the sanitizing mechanism into "cleaning" data into a dangerous form. Suppose the attacker injects a '.' inside a filename (e.g. "sensi.tiveFile") and the sanitizing mechanism removes the character resulting in the valid filename, "sensitiveFile". If the input data are now assumed to be safe, then the file may be compromised. 

Inputs should be decoded and canonicalized to the application's current internal representation before being validated. Make sure that your application does not decode the same input twice. Such errors could be used to bypass allow list schemes by introducing dangerous inputs after they have been checked.

Use a built-in path canonicalization function (such as realpath() in C) that produces the canonical version of the pathname, which effectively removes ".." sequences and symbolic links.

Run your code using the lowest privileges that are required to accomplish the necessary tasks. If possible, create isolated accounts with limited privileges that are only used for a single task. That way, a successful attack will not immediately give the attacker access to the rest of the software or its environment. For example, database applications rarely need to run as the database administrator, especially in day-to-day operations.

When the set of acceptable objects, such as filenames or URLs, is limited or known, create a mapping from a set of fixed input values (such as numeric IDs) to the actual filenames or URLs, and reject all other inputs.

Run your code in a "jail" or similar sandbox environment that enforces strict boundaries between the process and the operating system. This may effectively restrict which files can be accessed in a particular directory or which commands can be executed by your software.

OS-level examples include the Unix chroot jail, AppArmor, and SELinux. In general, managed code may provide some protection. For example, java.io.FilePermission in the Java SecurityManager allows you to specify restrictions on file operations.

This may not be a feasible solution, and it only limits the impact to the operating system; the rest of your application may still be subject to compromise.


### Reference


* [ https://community.owasp.org/attacks/Path_Traversal ](https://community.owasp.org/attacks/Path_Traversal)
* [ https://cwe.mitre.org/data/definitions/22.html ](https://cwe.mitre.org/data/definitions/22.html)


#### CWE Id: [ 541 ](https://cwe.mitre.org/data/definitions/541.html)


#### WASC Id: 33

#### Source ID: 1

### [ CSP: Wildcard Directive ](https://www.zaproxy.org/docs/alerts/10055/)



##### Medium (High)

### Description

Content Security Policy (CSP) is an added layer of security that helps to detect and mitigate certain types of attacks. Including (but not limited to) Cross Site Scripting (XSS), and data injection attacks. These attacks are used for everything from data theft to site defacement or distribution of malware. CSP provides a set of standard HTTP headers that allow website owners to declare approved sources of content that browsers should be allowed to load on that page — covered types are JavaScript, CSS, HTML frames, fonts, images and embeddable objects such as Java applets, ActiveX, audio and video files.

* URL: http://localhost:3000/booking
  * Node Name: `http://localhost:3000/booking`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MjkyYmE3ODItYTNkZC00OGRmLThiZWMtMTk0NWM4Y2ZiOTQx' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-ZmFiOTlhMjAtOTdmYS00YWVkLWEyNGUtMDA2YTAyNzY5MjIw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MTQwNGEwYmMtYWE3Ni00ZDU4LThiNTktZjBlODllZTg4NGNm' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-YmRmNTU3MjUtNmM3MC00MDIxLWJlMGUtNzYxZDZiNTVhYWI3' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `The following directives either allow wildcard sources (or ancestors), are not defined, or are overly broadly defined:
worker-src`
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-OWFmMjc0ZWUtNjZmYy00M2YxLWFlM2EtNzkxNmM2MzczYWNj' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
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
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MjkyYmE3ODItYTNkZC00OGRmLThiZWMtMTk0NWM4Y2ZiOTQx' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/booking/upload-receipt
  * Node Name: `http://localhost:3000/booking/upload-receipt`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-ZmFiOTlhMjAtOTdmYS00YWVkLWEyNGUtMDA2YTAyNzY5MjIw' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-MTQwNGEwYmMtYWE3Ni00ZDU4LThiNTktZjBlODllZTg4NGNm' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/rooms
  * Node Name: `http://localhost:3000/rooms`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-YmRmNTU3MjUtNmM3MC00MDIxLWJlMGUtNzYxZDZiNTVhYWI3' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
  * Other Info: `style-src includes unsafe-inline.`
* URL: http://localhost:3000/rooms/deluxe-room
  * Node Name: `http://localhost:3000/rooms/deluxe-room`
  * Method: `GET`
  * Parameter: `content-security-policy`
  * Attack: ``
  * Evidence: `default-src 'self'; script-src 'self' 'nonce-OWFmMjc0ZWUtNjZmYy00M2YxLWFlM2EtNzkxNmM2MzczYWNj' 'strict-dynamic' https://elfsightcdn.com https://*.elfsightcdn.com https://*.elfsight.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; img-src 'self' data: blob: https://res.cloudinary.com https://*.googleusercontent.com https://*.gstatic.com https://*.google.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; font-src 'self' data: https://fonts.gstatic.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; connect-src 'self' https://api.cloudinary.com https://*.elfsight.com https://elfsightcdn.com https://*.elfsightcdn.com; frame-src 'self' https://www.google.com https://maps.google.com https://*.elfsight.com; form-action 'self' https://accounts.google.com https://sandbox.payhere.lk https://www.payhere.lk; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`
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
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="M2M2ZTkxMjctM2ZjNi00YTk3LWFhNTUtOWEzNmJmMGExYjk2"/>`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="MTQwNGEwYmMtYWE3Ni00ZDU4LThiNTktZjBlODllZTg4NGNm"/>`
  * Other Info: ``
* URL: http://localhost:3000/home
  * Node Name: `http://localhost:3000/home`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: `<link rel="preload" href="https://elfsightcdn.com/platform.js" as="script" nonce="N2ExZWYwZDgtNmE1OS00YTIwLWJhYTctMDRmZmM4MjNmNTk0"/>`
  * Other Info: ``


Instances: 3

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

### [ Cookie Slack Detector ](https://www.zaproxy.org/docs/alerts/90027/)



##### Informational (Low)

### Description

Repeated GET requests: drop a different cookie each time, followed by normal request with all cookies to stabilize session, compare responses against original baseline GET. This can reveal areas where cookie based authentication/attributes are not actually enforced.

* URL: http://localhost:3000
  * Node Name: `http://localhost:3000`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Cookies that don't have expected effects can reveal flaws in application logic. In the worst case, this can reveal where authentication via cookie token(s) is not actually enforced.
These cookies affected the response: 
These cookies did NOT affect the response: nc_currency,nc_market
`
* URL: http://localhost:3000/
  * Node Name: `http://localhost:3000/`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Cookies that don't have expected effects can reveal flaws in application logic. In the worst case, this can reveal where authentication via cookie token(s) is not actually enforced.
These cookies affected the response: 
These cookies did NOT affect the response: nc_currency,nc_market
`
* URL: http://localhost:3000/_next
  * Node Name: `http://localhost:3000/_next`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Cookies that don't have expected effects can reveal flaws in application logic. In the worst case, this can reveal where authentication via cookie token(s) is not actually enforced.
These cookies affected the response: 
These cookies did NOT affect the response: nc_currency,nc_market
`
* URL: http://localhost:3000/_next/image%3Fq=75&url=%252Fimages%252Fteam%252F4.jpeg&w=640
  * Node Name: `http://localhost:3000/_next/image (q,url,w)`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Cookies that don't have expected effects can reveal flaws in application logic. In the worst case, this can reveal where authentication via cookie token(s) is not actually enforced.
These cookies affected the response: 
These cookies did NOT affect the response: nc_currency,nc_market
`
* URL: http://localhost:3000/_next/static
  * Node Name: `http://localhost:3000/_next/static`
  * Method: `GET`
  * Parameter: ``
  * Attack: ``
  * Evidence: ``
  * Other Info: `Cookies that don't have expected effects can reveal flaws in application logic. In the worst case, this can reveal where authentication via cookie token(s) is not actually enforced.
These cookies affected the response: 
These cookies did NOT affect the response: nc_currency,nc_market
`

Instances: Systemic


### Solution



### Reference


* [ https://cwe.mitre.org/data/definitions/205.html ](https://cwe.mitre.org/data/definitions/205.html)


#### CWE Id: [ 205 ](https://cwe.mitre.org/data/definitions/205.html)


#### WASC Id: 45

#### Source ID: 1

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

### [ User Agent Fuzzer ](https://www.zaproxy.org/docs/alerts/10104/)



##### Informational (Medium)

### Description

Check for differences in response based on fuzzed User Agent (eg. mobile sites, access as a Search Engine Crawler). Compares the response statuscode and the hashcode of the response body with the original response.

* URL: http://localhost:3000
  * Node Name: `http://localhost:3000`
  * Method: `GET`
  * Parameter: `Header User-Agent`
  * Attack: `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1)`
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000
  * Node Name: `http://localhost:3000`
  * Method: `GET`
  * Parameter: `Header User-Agent`
  * Attack: `Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 6.0)`
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000
  * Node Name: `http://localhost:3000`
  * Method: `GET`
  * Parameter: `Header User-Agent`
  * Attack: `Mozilla/4.0 (compatible; MSIE 8.0; Windows NT 6.1)`
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/
  * Node Name: `http://localhost:3000/`
  * Method: `GET`
  * Parameter: `Header User-Agent`
  * Attack: `Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 6.0)`
  * Evidence: ``
  * Other Info: ``
* URL: http://localhost:3000/
  * Node Name: `http://localhost:3000/`
  * Method: `GET`
  * Parameter: `Header User-Agent`
  * Attack: `Mozilla/4.0 (compatible; MSIE 8.0; Windows NT 6.1)`
  * Evidence: ``
  * Other Info: ``

Instances: Systemic


### Solution



### Reference


* [ https://owasp.org/projects/web-security-testing-guide ](https://owasp.org/projects/web-security-testing-guide)



#### Source ID: 1


