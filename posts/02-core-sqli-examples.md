# Core SQLi Examples: Hidden Data, Bypassed Logic, and the Bug That Waits

Post 1 covered what SQL injection is at a high level. This post gets into the actual mechanics through three core examples that show up constantly in real testing: retrieving hidden data, subverting application logic, and the quieter second-order variant.

## Retrieving Hidden Data

Start with a simple case: a shopping application that displays products by category. Clicking a category sends something like:

https://insecure-website.com/products?category=Gifts

Behind the scenes, that request drives a query along these lines:

```sql
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```

The `released = 1` condition is there specifically to hide unreleased products from view. If the application does nothing to sanitize the `category` parameter before it reaches that query, an attacker can manipulate the query's structure directly. Submitting a category value ending in a SQL comment sequence effectively cuts off the rest of the query:

https://insecure-website.com/products?category=Gifts'--

Which reshapes the executed query into:

```sql
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```

Since `--` marks the start of a comment in SQL, everything after it — including `AND released = 1` — is simply never evaluated. The result: every product shows, released or not.

Push it slightly further with a always-true condition instead of just removing a clause:

https://insecure-website.com/products?category=Gifts'+OR+1=1--

This returns every row regardless of category, because `1=1` is always true and the `OR` means the condition is satisfied no matter what.

One caution worth flagging early: injecting a condition like `OR 1=1` can look harmless in the context you're testing, but the same user input sometimes gets reused elsewhere in the application — including in `UPDATE` or `DELETE` statements. If that same condition reaches one of those, the result isn't just "see extra data," it's potential data loss. Worth being deliberate about where and how this gets tested.

## Subverting Application Logic

A different, arguably more consequential example: authentication bypass. Consider a login flow where a submitted username and password build a query like:

```sql
SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```

If that query returns a matching row, the login succeeds. If not, it's rejected. Using the same comment technique from before, an attacker can submit a username of `administrator'--` with any password (or none at all), producing:

```sql
SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```

The password check never runs — it's been commented out — and the query simply returns the `administrator` row. The attacker is logged in as that user without ever knowing their actual password.

This is the same underlying mechanism as the hidden-data example — comment out the part of the query you don't want evaluated — just applied to a context where the consequence is full account takeover rather than seeing extra product listings. Worth noticing: it's not a different vulnerability, it's the same technique landing somewhere with much higher stakes.

## Second-Order SQL Injection

Both examples so far are what's called first-order injection: user input from a request flows directly and immediately into a query. Second-order (also called stored) SQL injection works differently, and is worth understanding as its own category rather than a variation on the same theme.

Here, the application takes input from one request and stores it — typically in a database — without anything unsafe happening at that storage step. Later, in response to a completely different request, the application retrieves that stored data and incorporates it into a SQL query in an unsafe way.

What makes this genuinely trickier to catch: it often happens in applications where developers were already aware of SQL injection and handled the initial input safely. Because the data passed safely into storage once, it gets treated as trusted from then on — and when it's later pulled back out and used in a new query, that assumption of trust is exactly what makes the injection possible. The vulnerability isn't in the storage step at all; it's in wrongly deciding that previously-stored data doesn't need the same scrutiny as fresh input.

## Why These Three Belong Together

All three examples come down to the same root cause — user input shaping a query's actual logic instead of just supplying a value — but they show up in meaningfully different places: directly in a request, in a security-critical authentication check, and delayed through storage into a completely separate request. Recognizing that it's the same underlying flaw wearing different shapes is what makes the rest of this series — UNION attacks, blind SQLi, different contexts — easier to reason about rather than memorize as unrelated techniques.

**Next up:** UNION attacks — using SQL injection not just to manipulate an existing query's logic, but to pull in entirely separate data from other tables in the database.
