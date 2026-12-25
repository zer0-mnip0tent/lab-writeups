# Natas 17 → Natas 18 — Blind SQL Injection with a Time Delay

## Objective

Get the password for `natas18` by testing the username field on Natas 17.

**Challenge URL:** `http://natas17.natas.labs.overthewire.org/`

## Observation

The page looks similar to the previous SQL level. It takes a username and checks it in the `users` table.

The source code shows that the username is added directly to the SQL query:

```php
$query = "SELECT * from users where username=\"".$_REQUEST["username"]."\"";
```

There is one important difference: the messages that normally say whether the user exists or does not exist have been commented out. This means the page no longer gives a clear message that can be used to tell whether an SQL condition is true or false.

The useful clue is that the page still runs the query. A condition can be made to pause the database for a few seconds when it is true. That delay becomes the signal.

## Approach

1. Open Natas 17 in **Burp Suite's built-in browser** and sign in with the credential from Natas 16.
2. Open **View sourcecode** and check the SQL query. Notice that the submitted `username` is placed directly inside it, but the normal result messages are disabled.
3. Test the idea with a time-based condition. The general idea is to check something about the `natas18` record and ask the database to wait when the condition is true. For example, MySQL's `IF()` can run `SLEEP(5)` when a condition matches. I tested this manually and could see the request take longer when the condition was true. I also worked out that the first character I was checking for was `f`.
4. I then used **Kali Linux and SQLmap** to test the POST parameter. The command I used was:

   ```bash
   sqlmap -u "http://natas17.natas.labs.overthewire.org/index.php" \
     --method=POST \
     --data="username=natas18" \
     --auth-type=Basic \
     --auth-cred="natas17:<NATAS17_PASSWORD>" \
     --dbms=MySQL \
     -p username \
     --technique=T \
     --time-sec=5 \
     --level=5 \
     --risk=1 \
     --batch \
     -v 2
   ```

   The password is left as a placeholder and is not included in this write-up. The command is shown as the detection attempt; the captured SQLmap output did not show a confirmed password dump.

5. For a focused extraction attempt, I added the database, table, columns and username filter to the same SQLmap command:

   ```bash
   -D natas17 -T users -C username,password \
   --where="username='natas18'" --dump --threads=1 --batch
   ```

   These are extra options for the main command, not a command on their own. They tell SQLmap which database, table, columns and username to focus on.

6. The test is time-based, so it can take longer than the earlier SQL levels. SQLmap sends many requests and looks for the delay caused by a true condition. The password is not reproduced here.

## What the SQLmap Options Mean

| Option | What it does |
|---|---|
| `-u` | The full page address being tested. Include `http://` and the correct Natas hostname. |
| `--method=POST` | Sends the form as a POST request. |
| `--data="username=natas18"` | Supplies the form field that the page actually checks. |
| `--auth-type=Basic` | Uses the HTTP Basic Authentication required by Natas. |
| `--auth-cred` | Supplies the current Natas username and password for that login. |
| `--dbms=MySQL` | Tells SQLmap that the database is MySQL, as shown by the PHP source. |
| `-p username` | Focuses testing on the `username` field. |
| `--technique=T` | Uses time-delay tests. |
| `--time-sec=5` | Sets the expected delay used by those tests. |
| `-D` | Selects the database. Here it is `natas17`. |
| `-T` | Selects the table. Here it is `users`. |
| `-C` | Selects the columns to read. |
| `--where` | Limits the result to the row for `natas18`. |
| `--dump` | Asks SQLmap to retrieve the selected data. |
| `--threads=1` | Keeps the extraction to one request at a time, which is useful when timing matters. |

## Why This Worked

The username is added directly to the SQL query, so it can change what the database is asked to do. The page hides the normal result message, but it does not stop the query from running.

A time-based test uses that difference. When a chosen condition is true, the database waits. When it is false, the database responds without that extra wait. By checking the response time, the condition can be tested even though the page displays no useful yes-or-no message.

SQLmap can automate these repeated tests and use the timing difference to retrieve the selected information.

## A Point That Can Trip Up Testers

This level can be confusing because the page may look exactly the same whether a guess is right or wrong. The difference is in how long the request takes, not in the text shown on the page.

I also ran into some SQLmap detection problems. One run reused an old saved result and then reported that the database was not MySQL. After I added `--flush-session`, SQLmap tested again but reported a possible false positive and said the parameter did not appear to be injectable. I then tried setting the opening quote and the end of the query with `--prefix` and `--suffix`. The captured output still did not show a confirmed password dump. These messages are worth keeping in mind: a saved result or an early injection warning is not the same as a successful extraction.

A few setup details matter with SQLmap:

- Use the full URL, including `http://` and `natas17.natas.labs.overthewire.org/index.php`.
- Keep `--method=POST` and `--data="username=natas18"`; otherwise SQLmap may test the wrong request.
- Keep the Natas 17 Basic Authentication details in `--auth-cred`.
- The source code tells us the database is named `natas17` and the table is named `users`. In SQLmap, `-D` means database, not challenge level.
- SQLmap can reuse an old saved result. `--flush-session` clears that saved result and makes it test again.
- Do not assume that adding more flags has fixed a problem. Check whether SQLmap actually confirms the injection and starts retrieving data.

Because every timing test waits for a response, this level can also be noticeably slower than a normal SQL injection challenge.

## Security Takeaway

A page does not have to show database results for SQL injection to be possible. Even when the normal messages are hidden, an unsafe query can still be tested through changes in response time. User input should be passed to the database using prepared statements, rather than added directly to the SQL query.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [SQLmap — Usage](https://github.com/sqlmapproject/sqlmap/wiki/Usage)
- [MySQL — `SLEEP()` function](https://dev.mysql.com/doc/refman/8.0/en/miscellaneous-functions.html#function_sleep)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
