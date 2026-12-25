# Natas 10 → Natas 11 — Reading an Extra File Through the Search

## Objective

Retrieve the password for `natas11` by using the search box on the Natas 10 page.

**Challenge URL:** `http://natas10.natas.labs.overthewire.org/`

## Observation

Natas 10 looks much like the previous level. It has a search box that looks for words inside `dictionary.txt`.

The source code shows that the search is still handled by this command:

```php
passthru("grep -i $key dictionary.txt");
```

There is one new check before the command runs:

```php
preg_match('/[;|&]/', $key)
```

This blocks three characters: `;`, `|`, and `&`. These were useful for running another command in the previous level, so that approach is no longer available here.

## Approach

1. Open Natas 10 in **Burp Suite's built-in browser** and sign in using the credential from Natas 9.
2. Open **View sourcecode** and check how the search box is handled.
3. Notice that the page still uses `grep` to search `dictionary.txt`, but now blocks `;`, `|`, and `&`.
4. Instead of trying to run a second command, use the fact that `grep` can search more than one file at a time.
5. Enter this in the search box:

   ```text
   .* /etc/natas_webpass/natas11 #
   ```

6. Submit the search. The result includes the contents of the file for `natas11`.
7. Use the recovered credential to sign in to Natas 11.

The password is not included in this write-up.

## Why This Worked

The page takes what is entered in the search box and adds it to the `grep` command. The filter blocks a few special characters, but it does not stop someone from adding another file name to the search.

`grep` can search several files in one go. The payload gives it the password file as an extra file to check, so the page shows its contents along with the normal search results.

The `.*` part tells `grep` to match lines broadly, rather than looking for one particular word. The `#` at the end makes the shell ignore the `dictionary.txt` text that the page adds after the input.

## A Point That Can Trip Up Testers

It is easy to focus only on the characters that the page blocks and assume the search is now safe. The useful detail is that the page still lets the input affect the arguments given to `grep`. No command separator is needed for this approach; the existing search command is made to look in an extra file.

When entering the payload directly into the search box, keep the spaces between its parts. If sending it manually in an HTTP request, remember that spaces may need to be URL-encoded.

## Security Takeaway

Blocking a few characters is not enough to make a command safe. The page still places user input directly into a command, where it can change which files are searched. Applications should avoid building shell commands from user input and should use safer functions that keep the command separate from the supplied values.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP manual — `passthru()`](https://www.php.net/manual/en/function.passthru.php)
- [GNU grep manual](https://www.gnu.org/software/grep/manual/grep.html)
