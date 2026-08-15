# Starting SQL Injection: The Old-But-Gold Vulnerability

Third series, new topic: **SQL injection**. If XSS was about a browser trusting a server too much, and API testing was about a server trusting a client too much, SQLi is about an application trusting user input enough to let it become part of a database query. Different layer, same underlying pattern running through this whole learning log so far.

SQLi has been around for decades and is still one of the most consequential vulnerability classes out there — genuinely old, genuinely still relevant, which is exactly why it's worth a full series rather than a quick overview.

## What SQL Injection Actually Is

SQL injection (SQLi) is a web security vulnerability that lets an attacker interfere with the queries an application makes to its database. Instead of the query only ever containing what the developer intended, attacker-controlled input becomes part of the query's actual logic.

That interference can let an attacker view data they're not normally able to retrieve — data belonging to other users, or anything else the application has access to. In many cases, an attacker can go further and modify or delete that data, causing lasting changes to the application's content or behavior. In more severe cases, SQL injection can be escalated to compromise the underlying server or other back-end infrastructure, or used to carry out denial-of-service attacks.

## Why the Impact Matters

A successful SQL injection attack can expose genuinely sensitive data: passwords, credit card details, personal user information. That's exactly the kind of data that shows up in high-profile breaches — SQLi has been behind many of them, resulting in real reputational damage and regulatory fines for the organizations involved.

One detail worth sitting with: in some cases, an attacker can use SQL injection to establish a persistent backdoor into an organization's systems, leading to a long-term compromise that goes unnoticed for an extended period. This isn't just "attacker sees data once" — it can mean ongoing, undetected access.

## How SQLi Gets Detected

There's a fairly systematic set of tests that apply across entry points when checking for SQL injection:

- Submitting a single quote character and watching for errors or other anomalies in the response
- Submitting SQL syntax that evaluates to the original value versus a different value, and looking for systematic differences in how the application responds
- Submitting Boolean conditions such as `OR 1=1` and `OR 1=2`, and comparing the application's responses
- Submitting payloads designed to trigger time delays when executed within a query, and measuring differences in response time
- Submitting out-of-band (OAST) payloads designed to trigger a network interaction when executed within a query, and monitoring for that interaction

Each of these tests is really probing the same underlying question from a different angle: does this input actually reach a SQL interpreter, and does it have any influence over how the query executes?

## Where in the Query It Actually Shows Up

Most SQL injection vulnerabilities occur within the `WHERE` clause of a `SELECT` query — that's the classic, most commonly discussed case. But it's worth knowing upfront that SQLi isn't limited to that one spot. It can also occur:

- In `UPDATE` statements, within the updated values or the `WHERE` clause
- In `INSERT` statements, within the inserted values
- In `SELECT` statements, within the table or column name itself
- In `SELECT` statements, within the `ORDER BY` clause

That range matters for testing mindset: don't just check the obvious search box or filter parameter. Any point where user input eventually becomes part of a query — regardless of which clause or statement type — is a candidate.

## What This Series Will Cover

Following the module structure section by section:

1. **Core SQLi examples** — retrieving hidden data, subverting application logic, and second-order (stored) SQL injection
2. **UNION attacks** — determining column count, finding useful data types, and retrieving data from entirely different tables
3. **Examining the database** — querying database type and version, listing tables and columns, and how techniques differ across database platforms
4. **Blind SQL injection** — conditional responses, error-based techniques, time delays, and out-of-band (OAST) techniques for situations where the query results never appear in the response
5. **SQLi in different contexts, and prevention** — injection via JSON/XML instead of just the query string, obfuscating attacks against weak filters, and parameterized queries as the primary defense

## How I'll Be Writing This Series

Same rules as the last two series: no lab solutions, no handed-over payloads that map directly onto a specific PortSwigger lab. The value is in understanding *why* a given query structure is exploitable and *how* to reason toward a working technique — not memorizing one exact string.

Each post will cover:
- The underlying mechanism, explained plainly
- Why that particular technique or context exists — what about the application's design makes it possible
- How to recognize and test for it without giving away the exact exploit
- How it maps to real-world impact and real-world defense, not just passing a lab

**Next up:** the core SQLi examples — retrieving hidden data, subverting application logic, and the quieter, more dangerous second-order variant where the vulnerability doesn't even trigger at the point the data is first submitted.
