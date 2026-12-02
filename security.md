# Security

Security rules for this repository. Marked blocks are maintained by Harness remediation. Text outside those blocks is left as written.


<!-- harness-remediation:sec-sql-bind -->
### sec-sql-bind — Bind SQL parameters

Request-derived values (cookies, form fields) are passed to DB.Query as bound arguments with ? placeholders, as SafeQueryGetData does. Never format them into SQL strings.
<!-- /harness-remediation -->

<!-- harness-remediation:sec-html-template-escaping -->
### sec-html-template-escaping — Let html/template escape request data

Handlers pass plain strings to templates and the markup or script lives in the .html files, so html/template applies HTML and JS-context escaping. Do not convert request data to template.HTML or build script text in Go.
<!-- /harness-remediation -->

<!-- harness-remediation:sec-env-secrets -->
### sec-env-secrets — Load credentials from the environment

DB, seed-user and OTP credentials are read from GOVWA_* environment variables at runtime and supplied through docker-compose, with the seed insert parameterized and failing closed when unset. Do not commit passwords or credential hashes to config files, code or the README.
<!-- /harness-remediation -->

<!-- harness-remediation:sec-cors-same-origin -->
### sec-cors-same-origin — Keep JSON responses same-origin

RenderAsJson no longer sets Access-Control-Allow-Origin: * or allows credentials. If cross-origin access is needed, use an explicit env-configured origin allowlist and never combine a wildcard with credentials.
<!-- /harness-remediation -->
