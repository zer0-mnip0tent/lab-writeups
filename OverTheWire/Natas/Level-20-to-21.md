# Natas 20 → Natas 21 — Changing What Gets Saved in a Session

## Objective

Get the credentials for `natas21` by making the Natas 20 page read an `admin` entry from the saved session.

**Challenge URL:** `http://natas20.natas.labs.overthewire.org/`

## Observation

Unlike the previous levels, this page does not ask for an admin username and password. It asks for a name and saves it in a PHP session.

The source code contains two important functions:

- `mywrite()` saves the session information in a file.
- `myread()` reads that file and puts the information back into the session.

The page also has this check:

```php
$_SESSION["admin"] == 1
```

That is what decides whether the page shows the next-level credentials.

The important part is how the session is saved. `mywrite()` writes each session entry on its own line, using this layout:

```text
name value
```

When the page reads the file again, `myread()` splits it at each new line and treats each line as a separate entry.

The name field is added to the session directly, and the page does not remove new lines from it. That means a name can be saved as more than one line.

## Approach

1. Open Natas 20 in **Burp Suite's built-in browser** and sign in using the credential from Natas 19.
2. Submit an ordinary name once and find that request in Burp's HTTP history.
3. Send the request to **Repeater** so the form data can be changed directly.
4. Add `?debug=1` to the page address. This makes the page show extra messages about reading and saving the session.
5. Keep the same `PHPSESSID` cookie and your Natas 20 authentication details. Make sure the POST request has this header:

   ```http
   Content-Type: application/x-www-form-urlencoded
   ```

6. Replace the POST body with:

   ```text
   name=guest%0Aadmin%201
   ```

7. Send the POST request once. The two important parts are:
   - `%0A` adds a new line.
   - `%20` adds a space.

   So the value is read as:

   ```text
   guest
   admin 1
   ```

8. The first request saves this value in the session file. The page may still show the regular-user message during this request because it reads the session before the new value has been saved.
9. Send a separate **GET** request to `/index.php?debug=1`. Keep the same `PHPSESSID` cookie and authentication details. Do not include a request body.
10. Check the debug messages. The reader should now show two separate entries:

    ```text
    DEBUG: Read [name guest]
    DEBUG: Read [admin 1]
    ```

11. The page now has an `admin` entry with the value `1`, so it can show the credentials for `natas21`.

The password is not included in this write-up.

## Why This Worked

The page saves the name exactly as it was entered. It uses a new line to separate one session entry from the next, but it does not stop a user from putting a new line inside the name.

When the session is read again, the page treats that new line as the start of another entry. This lets the name create an extra entry called `admin` with the value `1`.

The first request saves the changed session. The next request reads it back. That is why both requests need to use the same `PHPSESSID` cookie.

## A Point That Can Trip Up Testers

The main difficulty is getting the request format right.

- Put `Content-Type: application/x-www-form-urlencoded` in the **POST** request, not the GET request.
- Keep the form body on the POST request only.
- Let Burp update `Content-Length` automatically.
- Use `%0A` for a real new line; typing the two characters `\n` is not the same thing.
- Keep the same `PHPSESSID` for the write and read requests. If it changes, the second request looks at a different session file.

The first response may still say regular user. Check the second request's `DEBUG: Read [...]` lines to see how the saved session is being read.

## Security Takeaway

The page trusts the information it reads from its own session file, but it does not safely handle new lines in the name supplied by the user. That allows a normal name to create another session entry.

Session data should be saved in a format that safely handles special characters, and user input should not be allowed to change the structure of the saved data.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `session_set_save_handler()`](https://www.php.net/manual/en/function.session-set-save-handler.php)
- [PHP manual — Sessions](https://www.php.net/manual/en/book.session.php)
- [PortSwigger — Burp Repeater](https://portswigger.net/burp/documentation/desktop/tools/repeater)
