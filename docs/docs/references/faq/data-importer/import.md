# Common data import issues and questions

## The "state" returned from your server doesn't match the state that was sent?

One of the probable causes could be:

- The importer is opened at a different address than the callback. For example, you browse to `http://192.168.1.10:81` but the redirect URL in Firefly III is `http://localhost:81/callback`, or the other way round. Cookies are per host, so the callback arrives without the session. Fix: in Firefly III, under Profile → OAuth → OAuth Clients, make the client's redirect URL exactly `<the URL you type in your browser>/callback`, and always open the importer at that same URL.
- A reverse proxy without trusted proxies. Behind a proxy Firefly III can generate a `http://` or other URL that differs from the one you're using. Set `TRUSTED_PROXIES=*` in the importer's `.env`.
- HTTPS-only cookies over HTTP. If `SESSION_SECURE_COOKIE=true`, but you open the importer over plain `http://`, the browser never stores the cookie. Use HTTPS or unset it.

## Firefly III gives a page that says "Empty", and nothing else

1. Make sure you **uncheck** the "Confidential" checkbox in your OAuth Client settings.
2. Make sure the port is also present in the `VANITY_URL`, so `http://localhost:9001` (example)

## The data importer cannot deal with the amounts in my CSV file.

If your bank formats numbers like `3.000` (for "three thousand") and like this: `3.123,12` (for "three thousand one hundred..."), you can set `FALLBACK_LOCALE=de_DE` in your environment variables. This should allow the data importer to recognize the numbers properly.

## All transactions are imported as today?

Make sure that the date field in your CSV file (`2023-09-17`) is marked as the "Transaction" date, and make sure the format (`Y-m-d`) matches the actual content in the file. Follow the format in [this table](https://www.php.net/manual/en/datetime.format.php).

## I get 504 Gateway Timeout errors

When you use the web interface of the data importer, the web page will time out after about 600 seconds. Your reverse proxy (if present) may even be more strict. Although the import process continues in the background, the page is "lost" and you will not get status updates anymore. Please use smaller batches when importing data so the page does not time out.

## Mixed content

Some banks re-use the columns for different content. For example, "Sparkasse" (DE) uses the BIC column for other data if there is no BIC available. If your bank has similar issues, the import will probably fail. The best solution is to ignore the column entirely.

## Extra header rows (CSV only)

Some banks will insert an extra header-row (`Source,Amount,Destination`) every 100 rows. As if a computer would forget the column names. If your bank does this, those extra header rows will fail during the import.

## Not enough info to make rows unique

If you don't specifically configure the importer to import non-unique rows, open the file in Excel or Numbers and add a row with a basic sequence: 1,2,3,4 etc. That should be enough to make the rows unique.

## How do I do mass import for each account with individual config for each account?

You can do this by using different directories with a `_fallback.json` in each, and triggering the importer with POST requests, including the desired directory in each request.

## Missing data?

Some banks do not deliver enough data to make decent imports. You can see this when the following things happen:

- A lot of transactions where the opposing account is called `(no name)`
- A lot of transactions with `(no description)`

There is unfortunately not much I can do about it. Here are some tips that I hope will make life easier for you.

## Solution: create rules to append transactions

Even when there is the tiniest bit of information in your transactions, you can use the rule engine to append the transactions
and make them more complete. For example:

- If the description contains `SPRMKT`, set the description to `Groceries` and set the destination account to `Supermarket`.
- Every transaction of exactly `6.00` is probably Starbucks

## Solution: Destination / expense accounts

Some users make expense accounts for stores. You can also group transactions under "Groceries" and "Restaurant" and call it a day.
