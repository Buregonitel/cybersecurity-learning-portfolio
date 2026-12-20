# Шпаргалки по веб-уязвимостям

Практические шпаргалки по основным веб-уязвимостям.

Собрано на основе PortSwigger Web Security Academy и OWASP Juice Shop.

| Шпаргалка | Фокус |
|-----------|-------|
| [SQL Injection](./01-sql-injection.md) | Auth bypass, UNION, error-based, blind |
| [Cross-Site Scripting (XSS)](./02-xss.md) | Reflected, Stored, DOM |
| [Broken Access Control / IDOR](./03-access-control-idor.md) | Horizontal/vertical, mass assignment |
| [Broken Authentication](./04-broken-authentication.md) | Default creds, security questions, soft-delete |
| [CSRF](./05-csrf.md) | Обход токенов, зависимость от метода |
| [SSRF](./06-ssrf.md) | Localhost, обход blacklist, open redirect |
| [OS Command Injection](./07-os-command-injection.md) | Blind, time-based |
| [File Upload](./08-file-upload.md) | Web shell, unrestricted upload |

---

**Как пользоваться:** держи открытыми во время решения лаб. Схема: *обнаружение → payload → влияние → защита*.
