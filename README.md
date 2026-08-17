# SQL Injection Learning Log

A public log of my journey through PortSwigger's [SQL Injection](https://portswigger.net/web-security/sql-injection) module on Web Security Academy — written to document what I'm learning and to help other beginners in offensive security follow the same path.

Junior web pentester, still early in the journey — learning something new every day and writing about it as I go. This is my third public learning series, after [API Security](https://github.com/Daddypool-44418/api-security-learning-log) and [XSS](https://github.com/Daddypool-44418/xss-learning-log).

**No lab spoilers.** You won't find copy-paste payloads or step-by-step solutions to PortSwigger's labs here — solving them yourself is where the actual learning happens. What you will find is how I think through each concept, what I tried, what failed, and how it maps to real-world testing.

## Posts

Posts follow the PortSwigger SQL Injection module in order, so you can read along with the module section-by-section.

| # | Topic | Covers | Status |
|---|-------|--------|--------|
| 01 | [Starting SQL Injection: What It Actually Is](posts/01-starting-sql-injection.md) | What SQLi is, impact of a successful attack, how detection works, where it shows up in different parts of a query | ✅ Published |
| 02 | [Core SQLi Examples](posts/02-core-sqli-examples.md) | Retrieving hidden data, subverting application logic, second-order (stored) SQL injection | ✅ Published |
| 03 | [UNION Attacks](posts/03-union-attacks.md) | Determining column count, finding useful data types, retrieving data from other tables, combining multiple values in one column | ✅ Published |
| 04 | Examining the Database | Querying database type/version, listing tables and columns, platform differences | 🔜 Coming up |
| 05 | Blind SQL Injection | Conditional responses, error-based techniques, time delays, out-of-band (OAST) techniques | 🔜 Coming up |
| 06 | SQLi in Different Contexts & Preventing It | Injection via JSON/XML, obfuscating attacks, parameterized queries as the primary defense | 🔜 Coming up |

## About Me

Junior web pentester, still early in the journey — learning something new every day and writing about it as I go.

- LinkedIn: https://www.linkedin.com/in/dparas780/
- Bugcrowd: https://bugcrowd.com/h/dparas7808
- Also see: [API Security Learning Log](https://github.com/Daddypool-44418/api-security-learning-log), [XSS Learning Log](https://Daddypool-44418/YOUR_USERNAME/xss-learning-log)

## Why This Repo Exists

Most security learning happens in private — a lab gets solved, a certificate gets earned, and none of the actual thinking behind it is visible to anyone else. This repo is an attempt to make that thinking visible: partly to solidify my own understanding by writing it out, and partly because I wish more people documented their "still learning" phase instead of only their finished credentials.

If you're working through the same PortSwigger module, feel free to open an issue or reach out — happy to compare notes.
