# UNION Attacks: Pulling in Data From Tables You Were Never Meant to See

Post 2 covered manipulating an existing query's logic — removing conditions, bypassing checks. This post covers something more ambitious: using SQL injection to pull in data from **entirely different tables**, ones the original query never referenced at all.

## The Core Idea Behind UNION

SQL's `UNION` keyword lets you execute an additional `SELECT` query and append its results to an existing one. If an application is vulnerable to SQL injection and its responses actually reflect query results back to the user, `UNION` turns that vulnerability into a way to retrieve arbitrary data from anywhere in the database — not just the table the original query was written to touch.

That's the shift from Post 2 to this one: subverting logic changes *which rows* a query returns from the table it was already querying. A UNION attack changes *which table* the data even comes from.

## Why It's Not Just "Add UNION and Go"

`UNION` has a structural requirement that makes this more than a simple keyword injection: **the number of columns in both queries must match, and corresponding columns need compatible data types.** You can't blindly union a two-column query with a five-column `SELECT` and expect it to work — the database will reject it outright.

That constraint is exactly why UNION attacks follow a specific methodology rather than a single payload.

## Step 1: Determine the Number of Columns

Before you can construct a working UNION query, you need to know how many columns the original query selects. Two common ways to work this out:

- **Injecting `ORDER BY` with increasing numbers** — since `ORDER BY` can reference a column by its position number, incrementing this value until the query errors out reveals the column count (the error appears one number past the actual total).
- **Injecting UNION SELECT with an increasing number of null values** — nulls are useful here because they're compatible with virtually any data type, so a query with the wrong number of columns fails cleanly, while the right number succeeds without a data-type mismatch getting in the way and masking the actual column-count result.

Either approach gets you to the same answer: the exact number of columns your injected `SELECT` needs to match.

## Step 2: Find Columns With a Useful Data Type

Knowing the column count isn't enough — you also need to know which of those columns can actually hold the kind of data you want to extract, typically string data. A numeric-only column won't display a username or password cleanly.

The general approach: submit a UNION SELECT using a string value in each column position, one at a time, and see which ones don't error out. Any column that accepts a string without the database complaining about a type mismatch is a viable column to extract data into.

## Step 3: Retrieve Interesting Data

Once you know the column count and which columns accept string data, you can substitute those positions with a query against a completely different table. If the original query only ever touched a `products` table, nothing stops your injected `UNION SELECT` from targeting a `users` table instead — assuming you have the column count and types worked out correctly.

This is the point where a UNION attack goes from "proof that injection works" to "actual data exfiltration" — usernames, password hashes, whatever the target table happens to contain, appearing in a response that was only ever supposed to show product listings.

## Retrieving Multiple Values in a Single Column

A practical complication: what if you've found a usable string column, but only one? You still want to extract multiple pieces of data — say, both a username and a password — but you only have one usable slot to put them in.

The workaround is concatenation: combine multiple values into a single string, using a separator that lets you visually or programmatically split them back apart later. This gets around the column-count limitation entirely, since as far as the query structure is concerned, you're still only returning one value per column — it just happens to contain multiple pieces of information glued together.

## Why This Technique Matters So Much

UNION attacks are often the difference between "confirmed the injection point exists" and "extracted the entire user table." The methodology — determine columns, find usable types, then substitute in whatever table you actually want — is systematic enough to apply to almost any SQLi vulnerability where query results are reflected back to the user, regardless of what the original query was written to do.

That reflected-results requirement is also the natural limit of this technique, and exactly why it doesn't cover every SQLi scenario. When an application doesn't return query results directly, UNION attacks stop being useful — which is exactly the gap the next post picks up.

**Next up:** examining the database itself — once you can extract arbitrary data via UNION, the next question is what to actually go looking for: database type, version, table names, and column structure.
