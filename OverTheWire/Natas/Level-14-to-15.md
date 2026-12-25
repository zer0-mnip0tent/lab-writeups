# Natas 14 → Natas 15 — Getting Past the Login Check

## Objective

Retrieve the password for `natas15` by looking at how the Natas 14 login form checks the username and password.

**Challenge URL:** `http://natas14.natas.labs.overthewire.org/`

## Observation

Natas 14 presents a normal username-and-password form. The useful information is in **View sourcecode**.

The PHP code builds a database query by joining the values from the two form fields directly into the query:

```php
$query = "SELECT * from users where username=\"".$_REQUEST["username"]."\" and password=\"".$_REQUEST["password"]."\"";
```

This means the text entered in the form is added to the database query itself. The application does not safely separate the values from the rest of the query.

## Approach

1. Open Natas 14 in **Burp Suite's built-in browser** and sign in with the credential from Natas 13.
2. Open **View sourcecode** and find the part that builds the SQL query. Notice that both the username and password are added directly to it.
3. Use the username field for the SQL injection. The input used was:

   ```text
   " OR '1'='1' #
   ```

4. Submit the form. The password field does not need to contain a valid password for this input to work.
5. The application accepts the login query and displays the credential for `natas15`.

The password is not reproduced in this write-up.

## Why This Worked

The first double quote closes the username value that the application started in its query. The `OR '1'='1'` part adds a condition that is always true. The `#` tells MySQL to ignore the rest of that line, including the part of the query that checks the password.

Instead of checking a real username and password combination, the database receives a query whose condition is already true. The application sees a matching result and treats the login as successful.

## A Point That Can Trip Up Testers

The placement of the quote matters because the original query already puts quote marks around the username. The injected value needs to close that existing value before adding the `OR` condition.

The `#` is a MySQL comment marker. When sending the value manually in a URL, it may need URL encoding as `%23`; when entering it through the form, the browser handles the form encoding.

## Security Takeaway

The problem is that user input is being joined directly into an SQL query. The correct fix is to use a prepared statement with placeholders, so the username and password are treated as ordinary values instead of being allowed to change the query itself.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [MySQL manual — Comments](https://dev.mysql.com/doc/refman/8.0/en/comments.html)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

## Note on SQLmap

For this level, I used the direct login input above; SQLmap was not part of this particular solve. My Kali and SQLmap work belongs to Natas 15 → 16, where the page only gives a yes-or-no response and the password has to be extracted through blind SQL injection. That is where the exact SQLmap command, target URL, POST parameter, Basic Authentication settings, and the setup issues belong.
